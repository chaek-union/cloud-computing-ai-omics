# 9장. EMR과 Hail로 하는 대규모 WGS 분석

샘플 100명의 WGS 변이를 분석하던 서버에서 수천 명의 데이터를 처리하려면 디스크와 메모리가 부족하고 실행 시간도 길어진다. 새 샘플이 들어오면 genotype 표에 열이 하나 더해지고 그 사람에게서 처음 발견된 변이만큼 행도 늘어난다. HGDP와 1000 Genomes를 합친 데이터에서 변이 위치의 수는 샘플 수의 0.46제곱에 비례해 늘었고 모든 샘플의 genotype을 한 표에 적는 project VCF의 크기는 샘플 수보다 빠르게 커졌다 ([Poterba et al. 2024, The Scalable Variant Call Representation](https://doi.org/10.1093/bioinformatics/btae746)). 유전체 좌표를 여러 구간으로 나누고 서버 여러 대가 한 구간씩 맡으면 실행 시간을 줄일 수 있다. Spark는 이렇게 데이터를 나누어 여러 서버에서 동시에 계산하는 프로그램이다. 여러 서버를 직접 쓰는 연구자는 서버를 띄우고 Spark를 설치하며 실패한 작업의 로그를 모으고 분석이 끝난 서버를 끄는 일도 직접 맡는다. Hadoop은 여러 서버의 디스크와 CPU를 묶어 쓰게 하는 프로그램 모음이고 Amazon EMR은 Spark와 Hadoop이 설치된 클러스터를 만들고 관리하는 AWS 서비스다 ([AWS 2026, What is Amazon EMR?](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html)). Hail은 변이와 샘플의 행렬을 Spark로 나누어 계산하는 Python 라이브러리다. Hail의 VariantDataset(VDS)은 샘플이 수십만 명으로 늘어도 저장 용량이 샘플 수에 비례해 늘도록 만든 형식이며 gnomAD와 All of Us가 이 형식으로 변이를 저장했다.

---

## EMR 클러스터와 S3

EC2에서 실행하는 EMR 클러스터는 primary, core, task라는 세 종류의 노드로 이루어진다. Primary 노드는 작업을 나누어 주고 진행 상태와 노드의 이상을 확인한다. Core 노드는 계산을 실행하면서 클러스터의 분산 파일시스템인 HDFS에 데이터를 저장하고 task 노드는 계산만 실행한다 ([AWS 2026, Understand node types](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-master-core-task-nodes.html)). Core 노드가 갑자기 사라지면 그 노드에 있던 HDFS 데이터를 잃을 수 있지만 task 노드에는 HDFS 데이터가 없다. 그래서 Spot 인스턴스는 task 노드에 먼저 쓴다. EMR 6.x부터는 작업 전체를 관리하는 프로세스인 application master가 task 노드에서도 실행될 수 있고 이 프로세스가 있는 노드가 Spot 중단으로 종료되면 작업이 실패할 수 있다. Task 노드에 Spot을 쓸 때는 클러스터를 만들 때 `--configurations`의 `yarn-site`에서 YARN의 node label을 켜고(`yarn.node-labels.enabled: true`, `yarn.node-labels.am.default-node-label-expression: 'CORE'`) application master를 core 노드에서만 실행하게 한다. YARN은 클러스터의 CPU와 메모리를 작업에 나누어 주는 프로그램이다 ([AWS 2026, Cluster configuration guidelines](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-plan-instances-guidelines.html)). Spot 요금과 중단된 작업의 재시도는 8장에서 설명한다. HDFS에 저장한 데이터는 클러스터를 종료하면 사라지므로 원본 VCF와 분석 결과는 S3에 두고 HDFS에는 계산 중에만 쓰는 파일을 둔다. EMR에서 실행한 Spark는 `s3://` 경로를 파일 경로처럼 읽고 쓴다. EMR 7.10.0부터 EMRFS 대신 S3A라는 프로그램이 이 연결을 맡고 `s3://` 주소는 그대로 쓴다 ([AWS 2026, Working with storage and file systems](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-plan-file-systems.html)). 한 번 S3에 올린 VCF와 annotation 테이블은 새 클러스터를 만들 때마다 복사하지 않고 읽는다.

클러스터의 크기와 종료 시점은 설정으로 정한다. Managed scaling을 켜면 EMR이 작업량을 보고 정해 둔 범위 안에서 core와 task 노드의 수를 바꾼다. `MaximumCoreCapacityUnits`로 core 노드의 상한을 정하면 그 이상의 용량은 task 노드로 늘어난다 ([AWS 2026, Using managed scaling](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-managed-scaling.html)). EMR 요금은 EC2와 EBS 요금에 더해지고 최소 1분, 그 뒤로는 초 단위로 청구된다 ([AWS 2026, Amazon EMR pricing](https://aws.amazon.com/emr/pricing/)). 분석이 끝난 클러스터를 켜 두면 노드 수만큼 요금이 계속 나온다. 자동 종료 정책에 유휴 시간을 지정하면 그 시간 동안 작업이 없던 클러스터를 EMR이 종료한다 ([AWS 2026, Using an auto-termination policy](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-auto-termination-policy.html)). 작업 로그는 클러스터를 만들 때 `--log-uri`로 지정한 S3 경로에 저장되므로 종료한 뒤에도 실패 원인을 찾을 수 있다. Quota가 부족하면 노드를 요청한 만큼 띄우지 못하며 확인하고 늘리는 방법은 8장에서 다룬다.

---

## Hail의 자료구조와 파티션

Hail의 `MatrixTable`은 변이를 행, 샘플을 열로 둔 행렬이다(그림 9-1(a)). 변이 데이터에서는 행을 `locus`와 `alleles`로 찾고 열을 샘플 이름 `s`로 찾는다. 각 행과 열에 대응하는 entry에는 샘플마다 다른 값이 들어간다. `GT`는 genotype, `AD`는 allele별 리드 수, `DP`는 전체 리드 수, `GQ`는 genotype의 신뢰도다. 변이의 annotation은 행 필드에, 표현형과 공변량은 열 필드에, 데이터 전체에 하나뿐인 값은 global 필드에 둔다 ([Hail 2026, MatrixTable Overview](https://hail.is/docs/0.2/overview/matrix_table.html)). 유전자별 annotation이나 샘플 정보처럼 행만 있는 표는 `Table`로 읽고 키가 같은 행이나 열에 결합한다. Hail은 MatrixTable의 행을 파티션으로 나누어 저장하고 코어들이 파티션을 동시에 읽어 계산한다(그림 9-1(b)). 노드를 늘리면 동시에 계산하는 파티션이 늘어난다. 파티션이 코어보다 적으면 할 일이 없는 코어가 생기므로 코어 하나에 파티션을 적어도 2~4개 둔다 ([Hail 2026, MatrixTable.repartition](https://hail.is/docs/0.2/hail.MatrixTable.html#hail.MatrixTable.repartition)). 변이를 많이 걸러 내어 행이 얼마 없는 파티션이 늘었을 때는 파티션을 합치면 처리 시간을 줄일 수 있다.

![그림 9-1. MatrixTable과 EMR 클러스터의 파티션 처리](../assets/figures/ch09_fig01_hail-partitions.png)

**그림 9-1. MatrixTable과 EMR 클러스터의 파티션 처리.** (a) MatrixTable의 행, 열, entry, global 필드. 가로 점선은 파티션의 경계이고 파티션은 유전자와 관계없이 위치 순서로 나뉜다. `locus`에는 22번 염색체의 위치만 적었고 주황색은 참조와 다른 allele이 있는 genotype, `./.`은 판정하지 못한 genotype이다. (b) Core 노드와 task 노드에 있는 CPU 코어가 S3에 저장한 파티션을 하나씩 읽어 계산한다. 숫자는 파티션의 번호이고 초록색은 계산 중인 파티션, 회색은 대기 중인 파티션이다. (a)의 값과 (b)의 노드와 파티션 수는 가상의 예다.

행마다 따로 계산하는 필터는 한 파티션 안에서 끝난다. 변이를 유전자별로 묶거나 행의 키를 바꾸면 여러 파티션에 흩어진 행을 다시 모아야 하고 이 과정을 셔플(shuffle)이라고 한다. 셔플은 중간 결과를 디스크에 쓰고 네트워크로 옮기므로 Spark 연산 가운데 비용이 크다 ([Apache Spark 2026, Shuffle operations](https://spark.apache.org/docs/4.1.1/rdd-programming-guide.html#shuffle-operations)). 셔플이 긴 단계에서는 코어 수와 함께 노드의 메모리, 임시 디스크, 네트워크 대역폭을 확인한다. 계산이 많은 작업에는 CPU 비중이 큰 인스턴스가, 메모리를 많이 쓰는 작업에는 메모리 비중이 큰 인스턴스가 유리할 수 있으므로 대표 데이터로 시험 클러스터를 돌려 사용률을 보고 고른다 ([AWS 2026, Cluster configuration guidelines](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-plan-instances-guidelines.html)). 인스턴스 계열의 차이는 3장에서 설명한다. Hail은 `filter_rows`나 `annotate_rows`를 만나면 계산할 내용만 기록하고 `show`나 `count`나 `write`처럼 결과가 필요한 명령에서 한꺼번에 실행한다 ([Hail 2026, Expressions Overview](https://hail.is/docs/0.2/overview/expressions.html)). 같은 중간 결과를 여러 번 쓰는 분석에서는 `checkpoint`로 S3에 저장해 두어야 앞 단계를 되풀이해 계산하지 않는다.

---

## Project VCF와 VariantDataset

그림 9-2는 네 샘플의 같은 열두 위치를 project VCF와 VDS로 저장한 예다. Project VCF는 적어도 한 샘플에서 변이가 나온 위치만 행으로 두고 그 행에 모든 샘플의 genotype을 적는다(그림 9-2(a)). 한 사람에게만 있는 변이에도 모든 샘플의 칸이 생기므로 코호트가 커질수록 `0/0`을 적은 칸이 많아진다. 행이 없는 위치에서는 모든 샘플이 참조 염기를 가졌는지, 리드가 부족해 genotype을 정하지 못했는지 알 수 없다. VDS는 `variant_data`와 `reference_data`라는 두 MatrixTable로 이루어진다(그림 9-2(b)). `variant_data`에는 샘플마다 참조와 다른 genotype을 저장하고 변이를 찾는 프로그램에 따라 genotype을 정하지 못한 기록도 일부 들어간다. `reference_data`에는 reference block을 저장한다 ([Hail 2026, Variant Dataset](https://hail.is/docs/0.2/vds/index.html)). Reference block은 한 샘플에서 참조 염기로 판정된 이웃한 위치들을 시작 위치, 마지막 위치인 `END`, `DP`와 `GQ` 같은 품질 값으로 적은 한 줄의 기록이다. Hail 0.2.134부터는 VDS 파일에 `END` 대신 block의 길이인 `LEN`을 저장하고 읽을 때 `END`를 계산해 함께 보여 준다 ([Hail 2026, Change Log](https://hail.is/docs/0.2/change_log.html)). 이 block은 GVCF에서 온다. GVCF는 한 샘플의 변이와 참조 구간을 함께 적은 VCF이고 VDS는 여러 샘플의 GVCF를 `hl.vds.new_combiner`로 합쳐 만든다. GVCF에 있던 block을 그대로 옮기므로 VDS에서는 변이가 없는 위치에서도 샘플마다 참조로 판정했는지 확인할 수 있다.

![그림 9-2. 같은 네 샘플을 저장한 project VCF와 VDS](../assets/figures/ch09_fig02_pvcf-vds.png)

**그림 9-2. 같은 네 샘플을 저장한 project VCF와 VDS.** (a) Project VCF에는 변이가 나온 두 위치의 행만 있고 행마다 네 샘플의 genotype이 모두 있다. (b) VDS의 `reference_data`는 샘플별 reference block을, `variant_data`는 변이가 나온 샘플의 genotype을 저장한다. 막대 안에는 `GQ`와 `END`를 적었고 `variant_data`의 빈 칸은 저장하지 않은 값이며 그 샘플이 참조로 판정되었는지는 `reference_data`에서 확인한다. S4는 9~12번 위치에 리드가 없다. (c) gnomAD v4.0의 엑솜 955,213개를 VDS로 저장한 용량과 project VCF로 저장했을 때의 추정 용량. (a)와 (b)는 가상의 GVCF 네 개를 Hail로 합쳐 얻은 결과다.

한 샘플의 GVCF에서 `GQ`가 같은 구간에 드는 것처럼 품질이 비슷한 이웃 위치는 한 block으로 묶인다. 애니메이션 9-1은 위치마다 있던 기록이 block으로 묶이는 과정과 다른 샘플에서 변이가 나온 위치의 genotype을 block에서 찾는 과정을 보여 준다. 변이가 드물고 품질이 고른 구간일수록 한 줄로 묶이는 위치가 많아진다. 엑솜 955,213개를 모은 gnomAD v4.0은 VDS로 18 TB였고 project VCF로 만들었다면 897 TB가 필요했을 것으로 추정되었다(그림 9-2(c)) ([gnomAD Production Team 2023, gnomAD v4.0](https://gnomad.broadinstitute.org/news/2023-11-gnomad-v4-0/)). All of Us의 전장유전체 245,350명은 GVCF로 292.6 TiB, VDS로 20.95 TiB였다. 형식마다 저장한 필드와 block을 나눈 `GQ` 간격이 다르므로 두 용량의 차이에는 이 선택의 영향도 들어 있다 ([Poterba et al. 2024](https://doi.org/10.1093/bioinformatics/btae746)). 뒤이어 공개된 gnomAD v4.1은 VDS에 있는 참조 정보를 써서 변이가 나오지 않은 위치까지 allele number(AN)를 계산해 공개했다 ([gnomAD Production Team 2024, gnomAD v4.1](https://gnomad.broadinstitute.org/news/2024-04-gnomad-v4-1/)). AN은 그 위치에서 genotype을 판정한 allele의 총수이므로 변이가 없다는 결과가 몇 명을 판정해 얻은 것인지 알려 준다. 그림 9-2의 11번 위치에서는 S1, S2, S3에만 reference block이 있고 한 사람의 allele은 두 개이므로 AN이 6이다. S3에 올라간 gnomAD의 경로와 배포 형식은 11장에서 설명한다.

<iframe src="../assets/animations/ch09-reference-block.html" title="위치별 참조 기록이 reference block으로 묶이고 다른 샘플의 변이 위치를 block에서 찾는 과정" loading="lazy" style="display:block;width:100%;height:495px;margin:1.5em 0 1em;border:0">

![위치별 참조 기록이 reference block으로 묶이고 다른 샘플의 변이 위치를 block에서 찾는 과정](../assets/animations/ch09-reference-block.png)

</iframe>

**애니메이션 9-1. Reference block의 생성과 조회.** S1의 GVCF에서 참조 염기로 판정된 이웃 위치들이 두 block으로 묶이고 4번 위치의 변이는 `variant_data`에 저장된다. S3에서 변이가 나온 9번 위치의 S1 genotype은 5번에서 시작해 12번에서 끝나는 block을 찾아 `0/0`으로 채운다. 그림 9-2의 네 샘플 가운데 S1과 S3만 그렸다.

---

## Local allele과 dense 변환

많은 사람을 모으면 한 위치에서 여러 allele이 발견된다. VCF의 `AD`는 allele마다 값을 하나씩 적고 `PL`은 가능한 이배체 genotype마다 리드와 얼마나 맞는지를 나타내는 값을 하나씩 적는다. Allele이 n개일 때 `PL` 값은 n(n+1)/2개이므로 allele이 2개이면 3개, 10개이면 55개, 100개이면 5,050개가 된다(그림 9-3(b)). 한 사람은 그 가운데 많아야 두 종류를 가지므로 배열의 값 대부분은 그 사람에게 없는 allele을 가리킨다. 코호트에서 발견된 allele에 차례로 붙인 번호를 전역 번호라고 하면 VDS는 샘플마다 필요한 allele의 전역 번호만 `LA`에 적는다. `LA` 안에서의 순서가 그 샘플의 지역 번호이고 VDS는 지역 번호에 맞춘 `LGT`, `LAD`, `LPL`을 저장한다. 예를 들어 A, AA, AAA, AAAA, AAAAA가 발견된 위치에서 AA와 AAAA를 가진 샘플은 `LA=[0,1,3]`과 `LAD=[0,14,16]`으로 기록되고 전역 번호를 쓰면 `AD=[0,14,0,16,0]`이 된다(그림 9-3(a)) ([Poterba et al. 2024](https://doi.org/10.1093/bioinformatics/btae746)). `LGT=1/2`의 1과 2는 지역 번호이므로 전역 genotype은 `1/3`이다. `hl.vds.local_to_global`은 지역 배열을 전역 배열로 펼친다. 이 변환은 정보를 더하지 않으면서 데이터를 크게 불릴 수 있으므로 project VCF를 만들 때처럼 전역 배열이 필요한 경우에만 쓴다 ([Hail 2026, local_to_global](https://hail.is/docs/0.2/vds/hail.vds.local_to_global.html)).

![그림 9-3. Local allele의 번호와 PL 배열의 길이](../assets/figures/ch09_fig03_local-alleles.png)

**그림 9-3. Local allele의 번호와 PL 배열의 길이.** (a) Allele 다섯 개가 발견된 위치에서 AA와 AAAA를 가진 샘플의 `AD`를 전역 번호와 지역 번호로 저장한 예. 주황색은 샘플이 가진 allele, 흰색은 참조 allele, 회색은 샘플에 없는 비참조 allele이다. (b) Allele 수에 따라 샘플 하나에 저장하는 값의 수. 가로축과 세로축은 로그 눈금이고 회색 점은 `PL`, 남색 점은 `LPL`이다. 두 선의 간격은 `LPL`을 써서 줄어드는 비율이다. `LPL`은 지역 번호로 저장한 `PL`이고 allele이 3개 이상일 때는 참조와 비참조 allele 두 개를 저장한 경우의 값이다. Allele이 2개나 3개이면 두 값이 같다.

모든 변이와 모든 샘플의 genotype이 함께 필요한 분석에서는 `hl.vds.to_dense_mt`로 VDS를 dense MatrixTable로 바꾼다. 이 함수는 변이가 있는 행마다 각 샘플의 reference block을 찾아 `0/0`을 채운다. 어떤 위치를 덮는 block은 그 위치나 더 앞쪽에서 시작하므로 Hail은 앞쪽 행을 거슬러 읽어야 하고 전체 코호트를 dense로 바꾸는 작업은 느리고 비용이 많이 든다 ([Poterba et al. 2024](https://doi.org/10.1093/bioinformatics/btae746)). 분석할 샘플과 구간을 먼저 고르면 변환할 양이 줄어든다. `hl.vds.truncate_reference_blocks`로 긴 block을 정해 둔 길이에서 나누어 두면 앞쪽을 어디까지 읽을지 정해져 좁은 구간을 빠르게 찾을 수 있다 ([Hail 2026, truncate_reference_blocks](https://hail.is/docs/0.2/vds/hail.vds.truncate_reference_blocks.html)). Block의 최대 길이가 기록되지 않은 VDS에서는 `filter_intervals`가 `reference_data` 전체를 읽는다. 이때는 `hl.vds.store_ref_block_max_length`로 최대 길이를 기록해 둔다 ([Hail 2026, store_ref_block_max_length](https://hail.is/docs/0.2/vds/hail.vds.store_ref_block_max_length.html)). Rare variant를 가진 사람을 세는 burden 분석은 `variant_data`만, coverage 분석은 `reference_data`만 읽어도 된다 ([Hail 2026, Variant Dataset](https://hail.is/docs/0.2/vds/index.html)). 아래 코드는 샘플 목록과 한 구간을 고른 뒤 dense로 바꾼다. `lgt_to_gt`는 지역 번호로 적힌 `LGT`를 전역 번호의 `GT`로 바꾼다. 버킷 이름은 가상의 값이다.

```python
import hail as hl

vds = hl.vds.read_vds("s3://my-cohort-bucket/vds/cohort.vds")
samples = hl.import_table("s3://my-cohort-bucket/meta/samples.tsv", key="s")
interval = hl.parse_locus_interval("chr22:20000001-20100000", reference_genome="GRCh38")

vds = hl.vds.filter_samples(vds, samples, keep=True)
vds = hl.vds.filter_intervals(vds, [interval], keep=True)

mt = hl.vds.to_dense_mt(vds)
mt = mt.annotate_entries(GT=hl.vds.lgt_to_gt(mt.LGT, mt.LA))
```

---

## VCF import에서 association 검정까지

Project VCF로 받은 데이터는 `hl.import_vcf`로 읽어 MatrixTable로 저장한 뒤 분석한다. VCF는 읽을 때마다 압축을 풀고 글자를 숫자로 바꾸어야 하므로 처음 한 번만 읽고 다음 단계부터는 S3에 저장한 `.mt`를 읽는다. 입력은 `.vcf`이거나 bgzip으로 압축한 `.vcf.bgz`여야 여러 코어가 나누어 읽는다. 파일 이름이 `.vcf.gz`이면 기본 설정에서 오류가 난다. 확장자만 `.gz`이고 bgzip으로 압축한 파일이면 `force_bgz=True`를 주거나 이름을 `.vcf.bgz`로 바꾼다. 일반 gzip 파일은 `force=True`로 읽을 수 있지만 파일 하나를 코어 하나가 처리하므로 bgzip으로 다시 압축한다 ([Hail 2026, import_vcf](https://hail.is/docs/0.2/methods/impex.html#hail.methods.import_vcf)). `split_multi_hts`는 allele이 셋 이상인 행을 allele 두 개씩의 행으로 나눈다. 아래 코드는 22번 염색체의 VCF를 읽어 MatrixTable로 저장하고 샘플 정보를 열 필드로 결합한다. 샘플 표에는 샘플 이름 `s`, 표현형 `phenotype`, 성별 `is_female`, principal component analysis (PCA) 점수인 `PC1`과 `PC2`가 있다고 가정한다. `impute=True`는 열의 자료형을 값에서 추정하므로 숫자로만 된 샘플 이름을 정수로 읽지 않도록 `s`의 자료형은 문자열로 지정한다. 버킷 이름은 가상의 값이다.

```python
import hail as hl

bucket = "s3://my-cohort-bucket"
hl.init(app_name="wgs-chr22", tmp_dir=f"{bucket}/tmp/")
hl.default_reference("GRCh38")

mt = hl.import_vcf(f"{bucket}/vcf/chr22.vcf.bgz", array_elements_required=False)
mt = hl.split_multi_hts(mt)
mt.write(f"{bucket}/mt/chr22.mt", overwrite=True)

mt = hl.read_matrix_table(f"{bucket}/mt/chr22.mt")
samples = hl.import_table(f"{bucket}/meta/samples.tsv", key="s", impute=True,
                          types={"s": hl.tstr})
mt = mt.annotate_cols(**samples[mt.s])
```

품질 관리에서는 샘플과 변이를 차례로 거른다. Call rate는 genotype이 정해진 비율이다. `sample_qc`는 샘플마다 call rate와 평균 depth 같은 값을 계산해 열 필드에 더하고 `variant_qc`는 변이마다 call rate와 allele frequency 같은 값을 행 필드에 더한다. 샘플을 거른 뒤에 변이 지표를 계산하므로 제외한 샘플이 변이의 call rate와 빈도에 들어가지 않는다. VCF의 `FILTER`가 `PASS`인 행은 `mt.filters`가 빈 집합이므로 `hl.len(mt.filters) == 0`으로 고른다. `FILTER`가 `.`인 행은 값이 비어 있어 이 조건에서 함께 빠진다. 코드의 0.97과 0.9는 예로 든 기준이며 실제 기준은 자기 데이터에서 지표의 분포를 보고 정한다. Annotation 테이블을 `locus`와 `alleles`를 키로 만들어 두면 변이마다 유전자 이름과 예측된 영향을 행 필드로 결합할 수 있다.

```python
mt = mt.filter_rows(hl.len(mt.filters) == 0)
mt = hl.sample_qc(mt)
mt = mt.filter_cols(mt.sample_qc.call_rate >= 0.97)
mt = hl.variant_qc(mt)
mt = mt.filter_rows(mt.variant_qc.call_rate >= 0.9)

ann = hl.read_table(f"{bucket}/annotation/chr22_consequence.ht")
mt = mt.annotate_rows(gene=ann[mt.row_key].gene,
                      consequence=ann[mt.row_key].consequence)
mt = mt.checkpoint(f"{bucket}/mt/chr22.qc.mt", overwrite=True)
```

Rare variant는 가진 사람이 적어 변이 하나씩 검정하면 차이를 찾기 어려우므로 유전자별로 모아 검정한다. 분석 조건에 맞아 검정에 넣는 변이를 qualifying variant라고 하고 아래 예에서는 코호트의 allele frequency가 0.001보다 낮은 `stop_gained` 변이를 고른다. `group_rows_by`와 `aggregate`는 같은 유전자의 변이를 모아 샘플마다 비참조 allele의 수를 센다. 유전자마다 행을 다시 모으는 단계라서 셔플이 생기지만 앞에서 qualifying variant만 골랐으므로 옮길 행이 적다. 마지막으로 `linear_regression_rows`가 유전자마다 비참조 allele의 수와 연속형 표현형의 관계를 검정한다. 공변량의 첫 값 `1.0`은 절편이다. 환자와 대조군처럼 두 값만 있는 표현형에는 `logistic_regression_rows`를 쓰고 `test="wald"`처럼 검정 방법을 지정한다 ([Hail 2026, linear_regression_rows](https://hail.is/docs/0.2/methods/stats.html#hail.methods.linear_regression_rows)). 결과 표는 S3에 내보내므로 클러스터를 종료한 뒤에도 연구실 서버나 노트북에서 읽을 수 있다.

```python
rare = mt.filter_rows((mt.variant_qc.AF[1] > 0) & (mt.variant_qc.AF[1] < 0.001)
                      & (mt.consequence == "stop_gained"))
burden = rare.group_rows_by(rare.gene).aggregate(
    n_alt=hl.agg.sum(rare.GT.n_alt_alleles()))

result = hl.linear_regression_rows(
    y=burden.phenotype,
    x=burden.n_alt,
    covariates=[1.0, burden.is_female, burden.PC1, burden.PC2])
result.export(f"{bucket}/results/chr22_stop_gained_burden.tsv.bgz")
```

---

## EMR의 세 실행 형태

EMR은 EC2, EKS, Serverless의 세 형태로 실행할 수 있다(표 9-1). EMR on EC2에서는 노드의 인스턴스 종류와 수를 정하고 노드에 접속하며 클러스터가 시작될 때 실행할 설치 스크립트(bootstrap action)를 지정한다. EMR on EKS는 이미 운영하는 Amazon EKS 클러스터에서 Spark 작업을 실행하므로 컨테이너를 여러 서버에 배치하는 프로그램인 Kubernetes에서 도는 다른 작업과 서버를 함께 쓸 수 있다 ([AWS 2026, Amazon EMR on EKS](https://docs.aws.amazon.com/emr/latest/EMR-on-EKS-DevelopmentGuide/emr-eks.html)). EMR Serverless는 작업을 제출하면 worker를 띄우고 기본 설정에서는 15분 동안 쓰지 않은 application을 멈춘다 ([AWS 2026, Application behavior](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/app-behavior.html)). Application은 EMR 버전과 worker의 상한을 정해 두고 작업을 제출하는 단위다. Serverless worker 하나는 최대 32 vCPU와 메모리 244 GB를 쓰고 표준 임시 디스크의 크기는 20~200 GB에서 정한다. 큰 테이블을 셔플할 때는 이 메모리와 디스크로 충분한지 시험한다. 작업의 기본 제한 시간은 12시간이며 `executionTimeoutMinutes`로 바꾼다 ([AWS 2026, Running jobs from the AWS CLI](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-cli.html)). EKS에서는 Hail을 넣은 컨테이너 이미지를 만들어 지정한다 ([AWS 2026, Customizing Docker images](https://docs.aws.amazon.com/emr/latest/EMR-on-EKS-DevelopmentGuide/docker-custom-images.html)). Serverless에서는 컨테이너 이미지를 지정하거나 ([AWS 2026, Customizing an EMR Serverless image](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/application-custom-image.html)) Python 라이브러리를 설치한 가상환경을 묶어 S3에 올리고 작업에 지정한다 ([AWS 2026, Using Python libraries](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/using-python-libraries.html)). BLAS와 LAPACK 같은 시스템 라이브러리는 Python 가상환경에 들어가지 않으므로 Hail에는 컨테이너 이미지를 먼저 고려한다.

**표 9-1. EMR의 세 실행 형태.**

| 형태 | 연구자가 관리하는 것 | Hail을 넣는 방법 | 제한과 준비 | 맞는 상황 |
|---|---|---|---|---|
| EMR on EC2 | 노드의 종류와 수, 종료 시점 | Primary 노드에 설치하고 bootstrap action으로 모든 노드에 라이브러리 설치 | HDFS 데이터는 클러스터와 함께 삭제 | Hail 클러스터를 처음 만들 때, 노드 구성을 바꾸며 시험할 때 |
| EMR on EKS | EKS 클러스터와 컨테이너 이미지 | 컨테이너 이미지 | EKS를 운영할 사람이 필요 | 기관이 이미 EKS를 운영할 때 |
| EMR Serverless | 작업 설정과 실행 환경 | 컨테이너 이미지나 묶어 올린 Python 가상환경 | Worker당 최대 32 vCPU와 244 GB, 기본 제한 시간 12시간 | 작업을 가끔 제출하고 노드를 관리할 사람이 없을 때 |

Hail을 처음 쓰는 연구실에는 EMR on EC2가 맞다. Spark 클러스터의 노드에 Hail을 설치하는 공식 절차를 따를 수 있고 문제가 생기면 노드에 접속해 로그를 확인할 수 있다 ([Hail 2026, Install Hail on a Spark Cluster](https://hail.is/docs/0.2/install/other-cluster.html)). Hail에는 EMR용 도구가 들어 있지 않고 공식 문서는 Avillach Lab의 도구를 소개한다. 이 도구는 AWS 자원을 설정 파일대로 만드는 서비스인 CloudFormation으로 클러스터를 띄운다 ([Hail 2026, Amazon Web Services](https://hail.is/docs/0.2/cloud/amazon_web_services.html)). 이 도구의 [저장소](https://github.com/hms-dbmi/hail-on-AWS-spot-instances)는 2020년 6월 뒤로 갱신되지 않았으므로 지금의 Hail과 맞는지 먼저 확인한다. 기관에 EKS를 운영하는 팀이 있으면 그 팀이 쓰는 이미지 빌드와 권한 설정에 Hail을 더하는 방법이 있다. Serverless로 옮길 때는 계정에서 동시에 쓸 수 있는 vCPU의 quota를 확인한다. 기본값은 계정 전체에서 16이므로 worker들의 vCPU를 더해 16을 넘기려면 먼저 늘려야 한다 ([AWS 2026, Endpoints and quotas](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/endpoints-quotas.html)). 실행 형태를 바꾸면 Hail을 설치하는 방법, 작업을 제출하는 명령, 메모리와 디스크 설정을 고친다.

---

## 로컬 실습의 EMR 이전

[`joonan-lab/hail_tutorial`](https://github.com/joonan-lab/hail_tutorial)은 1000 Genomes의 22번 염색체 일부를 개인 컴퓨터나 Colab에서 분석하는 Hail 실습이다. VCF를 읽어 가계와 샘플 정보를 결합하고 샘플과 변이의 품질을 확인하며 PCA와 annotation을 거쳐 de novo variant (DNV)와 rare variant를 고른 뒤 회귀 분석을 실행한다. 이 순서와 Hail 함수는 EMR에서도 같다. EMR로 옮길 때는 입력과 출력 경로를 S3로 바꾸고 `hl.init`의 `tmp_dir`에 모든 노드가 읽고 쓸 수 있는 S3나 HDFS 경로를 지정한다. 노드 하나의 로컬 디스크를 임시 경로로 쓰면 다른 노드가 그 파일을 찾지 못한다. Hail과 Spark의 버전도 맞춘다. 2022년에 만든 실습은 Java 8을 쓰지만 2026년 11월에 나온 Hail 0.2.140은 Spark 4.1, Scala 2.13, Java 17 이상, Python 3.12 이상이 필요하다 ([Hail 2026, Change Log](https://hail.is/docs/0.2/change_log.html)). 아래에서는 EMR의 장기 지원 버전인 `emr-spark-8.1.0`을 쓴다. 이 버전은 Spark 4.1.1과 Java 17을 담고 있고 Python은 3.11과 3.13을 함께 설치한다 ([AWS 2026, emr-spark-8.1.0](https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-spark810-release.html)). `emr-spark-8.x`의 운영체제인 Amazon Linux 2023의 `python3`는 3.9이고 PySpark의 기본 Python은 3.11이다 ([AWS 2026, emr-spark-8.0.0](https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-spark800-release.html)). 두 버전 모두 Hail의 요구보다 낮으므로 Hail을 빌드할 때와 실행할 때 3.13을 지정한다. Spark 3.5를 담은 `emr-7.14.0`에서는 0.2.139까지의 Hail을 쓴다 ([AWS 2026, Application versions in Amazon EMR 7.x releases](https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-release-app-versions-7.x.html)).

Hail을 클러스터에 설치하려면 primary 노드에서 Java 21 JDK로 Hail을 소스에서 빌드하고 모든 core와 task 노드에 선형대수 라이브러리인 BLAS와 LAPACK을 설치한다 ([Hail 2026, Install Hail on a Spark Cluster](https://hail.is/docs/0.2/install/other-cluster.html)). Hail 문서의 `apt-get` 명령은 Debian용이고 Amazon Linux 2023에서는 `dnf`를 쓴다. 노드마다 해야 하는 라이브러리 설치는 스크립트로 만들어 S3에 올리고 bootstrap action으로 지정한다. 아래 명령에서 쓰는 `install-blas.sh`에는 `#!/bin/bash`와 `sudo dnf install -y blas lapack` 두 줄을 적는다. Bootstrap action은 EMR이 Spark를 설치하기 전에 모든 노드에서 실행되고 나중에 늘어난 노드에서도 실행된다 ([AWS 2026, Create bootstrap actions](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-plan-bootstrap.html)). 아래 명령은 primary 노드 하나와 core 노드 두 개로 시험용 클러스터를 만들고 두 시간 동안 쓰지 않으면 종료하게 한다. 버킷, 키, 서브넷, 역할의 이름은 자기 계정의 값으로 바꾸고 `--service-role`과 `InstanceProfile`에 적은 역할은 미리 만들어 둔다. `--tags`에 적은 태그는 EMR의 기본 정책이 요구하므로 서브넷과 이미 있는 보안 그룹에도 같은 태그를 단다. EMR이 보안 그룹을 새로 만들게 하려면 VPC에도 단다 ([AWS 2026, Getting started with Amazon EMR](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-gs.html)).

```bash
aws emr create-cluster \
  --name "hail-chr22-test" \
  --release-label emr-spark-8.1.0 \
  --applications Name=Spark \
  --service-role EMR_DefaultRole_V2 \
  --ec2-attributes 'KeyName=my-key,SubnetId=subnet-0123456789abcdef0,InstanceProfile=EMR_EC2_DefaultRole' \
  --instance-type m5.xlarge \
  --instance-count 3 \
  --bootstrap-actions Path="s3://my-cohort-bucket/bootstrap/install-blas.sh" \
  --log-uri s3://my-cohort-bucket/logs/ \
  --tags for-use-with-amazon-emr-managed-policies=true \
  --auto-termination-policy IdleTimeout=7200
```

클러스터가 준비되면 primary 노드에 사용자 이름 `hadoop`으로 SSH 접속해 아래 첫 번째 블록으로 Hail을 빌드한다. 접속하려면 primary 노드의 보안 그룹에서 자기 IP 주소에 22번 포트를 열어 둔다 ([AWS 2026, Getting started with Amazon EMR](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-gs.html)). 첫 번째 블록은 Hail 설치 문서의 예에 이 클러스터의 Spark와 Python 버전을 적용했다. 환경변수 `JAVA_HOME`에는 앞줄에서 설치한 JDK 21의 경로를 지정한다. 빌드는 YARN에서 도는 작업이 아니어서 그동안에도 유휴 시간이 쌓이므로 `IdleTimeout`을 빌드에 걸리는 시간보다 길게 잡는다 ([AWS 2026, Using an auto-termination policy](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-auto-termination-policy.html)). 빌드가 끝나면 두 번째 블록의 `spark-submit`으로 Hail 스크립트를 제출한다. 두 번째 블록은 Hail 설치 문서의 예에서 JAR 파일의 경로를 이 설치에 맞게 고치고 driver와 executor 모두 Python 3.13을 쓰도록 지정했다. JAR 파일에는 Hail의 Java 코드가 들어 있고 Kryo는 노드 사이에 보낼 데이터를 바이트로 바꾸는 라이브러리다. 두 블록 모두 실제 클러스터에서 확인하지 않았으므로 작은 클러스터에서 빌드가 끝나는지 먼저 본다. `extraClassPath`를 새로 지정하면 EMR이 넣어 둔 기본값이 빠질 수 있으므로 S3 파일을 읽는 작은 스크립트로 먼저 시험한다. 이어서 22번 염색체의 작은 구간만 잘라 낸 VCF를 `import_vcf`로 읽고 `mt.count()`가 끝나는지 확인한 뒤 `VCF import에서 association 검정까지` 절의 코드를 실행한다. 22번 염색체를 분석한 시간에 전체 변이 수와 22번 염색체 변이 수의 비율을 곱하면 같은 크기의 클러스터에서 걸릴 시간을 어림할 수 있다 ([Hail 2026, General Advice](https://hail.is/docs/0.2/cloud/general_advice.html)). PCA처럼 계산량이 데이터 크기에 비례하지 않는 단계는 이 방법으로 어림할 수 없으므로 크기가 다른 표본에서 시간을 따로 잰다.

```bash
# primary 노드에서 Hail을 빌드한다
sudo dnf install -y git make gcc-c++ java-21-amazon-corretto-devel lz4-devel python3.13-pip
git clone --branch 0.2.140 https://github.com/hail-is/hail.git
cd hail/hail
python3.13 -m pip install build uv
export PATH="$HOME/.local/bin:$PATH"
JAVAC=$(rpm -ql java-21-amazon-corretto-devel | grep '/bin/javac$' | head -n 1)
export JAVA_HOME="${JAVAC%/bin/javac}"
make install-on-cluster HAIL_BUILD_MODE=Release HAIL_COMPILE_NATIVES=1 \
  SPARK_VERSION=4.1.1 HAIL_PYTHON3=python3.13
```

```bash
# primary 노드에서 Hail 스크립트를 제출한다
HAIL_HOME=$(python3.13 -m pip show hail | awk '/^Location:/ {print $2 "/hail"}')
JAR="$HAIL_HOME/backend/hail-all-spark.jar"
PY313=$(command -v python3.13)
spark-submit \
  --jars "$JAR" \
  --conf spark.driver.extraClassPath="$JAR" \
  --conf spark.executor.extraClassPath=./hail-all-spark.jar \
  --conf spark.serializer=org.apache.spark.serializer.KryoSerializer \
  --conf spark.kryo.registrator=is.hail.kryo.HailKryoRegistrator \
  --conf spark.pyspark.python="$PY313" \
  --conf spark.pyspark.driver.python="$PY313" \
  hail-script.py
```
