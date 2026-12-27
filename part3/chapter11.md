# 11장. S3에서 직접 읽는 공개 데이터 - gnomAD

희귀질환 환자의 exome에서 후보 변이를 찾으면 그 변이가 일반 인구에 얼마나 흔한지 확인한다. 이때 쓰는 참조 자료가 여러 시퀀싱 연구의 데이터를 모아 변이별 빈도를 계산한 gnomAD(Genome Aggregation Database)다. 2026년 3월에 나온 v4.1.1에는 730,947명의 exome과 76,215명의 genome에서 구한 빈도가 들어 있다 ([gnomAD 2026, Data](https://gnomad.broadinstitute.org/downloads#v4)). 변이 몇 개는 gnomAD 웹 브라우저에서 검색하면 된다. 수천 개를 한꺼번에 거르려면 파일이 필요한데, v4.1.1의 exome과 genome VCF는 압축한 크기가 모두 765 GB다. 연구실마다 이 파일을 내려받으면 같은 데이터가 여러 서버에 쌓이고 새 버전이 나올 때마다 내려받기를 되풀이한다. 같은 파일이 AWS의 공개 S3 버킷에도 올라와 있으므로 연구자는 자기 복사본을 만들지 않고 필요한 부분만 원격으로 읽을 수 있다. 연구실 컴퓨터에서 유전자 PCSK9 구간의 exome 변이를 조회했더니 전송된 데이터는 약 11 MB였다.

---

## 내려받는 방식과 S3에서 읽는 방식

예전에는 공개 유전체 데이터를 쓰려면 FTP나 Globus로 파일을 기관 서버에 내려받고 그 복사본으로 분석했다. 파일이 작고 새 버전이 드물게 나오면 이 방식으로 충분하다. 코호트가 수십만 명으로 커지면 내려받는 시간과 기관 저장 공간 점유가 함께 늘고 연구실마다 받은 때가 달라 서로 다른 버전으로 분석하는 일도 생긴다. 2020년 10월에 gnomAD 팀은 AWS, Microsoft Azure, Google Cloud의 공개 저장소에서 누구나 전체 데이터를 직접 읽을 수 있게 공개했다. 클라우드 안에 연구실별 복사본을 따로 쌓지 않아 중복 저장과 반복 전송을 줄이고 같은 클라우드에 있는 다른 유전체 데이터와 함께 분석하기도 쉽다는 이유였다 ([gnomAD 2020, Open access to gnomAD data on multiple cloud providers](https://gnomad.broadinstitute.org/news/2020-10-open-access-to-gnomad-data-on-multiple-cloud-providers/)). Azure에서는 2025년 8월 15일에 제공이 끝났고 지금은 AWS와 Google Cloud에서 읽을 수 있다 ([gnomAD 2025, Deprecation of gnomAD Data on Azure Open Datasets](https://gnomad.broadinstitute.org/news/2025-07-azure-open-datasets-deprecation/)). AWS에서는 Open Data Sponsorship Program이 공개 버킷의 호스팅과 데이터 배포를 운영한다 ([AWS 2026, AWS Open Data Sponsorship Program FAQs](https://aws.amazon.com/opendata/faqs/)). 연구자는 자기 계정에서 실행한 분석 서버와 저장한 조회 결과만 관리한다. **그림11-1**은 세 연구실이 각자 파일을 내려받을 때와 같은 S3 경로를 읽을 때를 비교한다.

![연구실마다 내려받은 복사본과 여러 계정이 함께 읽는 S3 경로](../assets/figures/ch11_fig01_copy-or-read_v2.png)

**그림 11-1. 전체 VCF를 내려받는 방식과 S3에서 읽는 방식.** (a) 연구실이 전체 파일을 내려받는 방식. 받은 때가 다르면 서버에 있는 버전도 다르다. 화살표의 굵기는 파일 크기에 비례한다. (b) 여러 AWS 계정의 EC2 인스턴스가 같은 S3 경로에서 필요한 줄만 읽는 방식. 연구실과 계정은 가상의 예이고 (a)의 크기는 버전마다 exome과 genome VCF를 더한 값이다.

**표11-1**은 두 방식에서 연구자가 하는 일을 비교한다. S3에서 읽으면 새 버전이 나와도 전체 파일을 다시 옮기지 않고 경로의 버전 번호만 바꾼다. 애니메이션 11-1은 v4.0, v4.1, v4.1.1이 나오는 동안 전송량이 어떻게 늘어나는지 보여 준다. 두 VCF(exome과 genome)의 크기는 v4.0이 1,195 GB, v4.1이 761 GB, v4.1.1이 765 GB다. 세 버전을 모두 내려받은 연구실은 약 2.7 TB를 전송하고 버전마다 PCSK9 구간의 exome 변이만 조회한 연구실은 모두 합쳐 약 39 MB를 전송한다. 전체 파일과 유전자 하나를 비교한 값이므로 조회할 유전자가 늘어나면 차이는 줄어든다. 인터넷이 막힌 서버에서 분석하거나 같은 파일을 처음부터 끝까지 여러 번 읽는 작업이라면 복사본을 하나 두면 더 빠를 수 있다. EC2에서 읽을 때는 버킷과 같은 us-east-1 리전에서 인스턴스를 켠다. 같은 리전 안에서는 S3와 EC2가 AWS 내부 고속 네트워크로 직접 연결되어 지연 시간이 짧으며 버킷이 다른 계정에 있어도 같은 경로로 읽는다 ([AWS 2026, AWS Open Data Sponsorship Program FAQs](https://aws.amazon.com/opendata/faqs/)).

**표 11-1. 전체 VCF를 내려받을 때와 S3에서 직접 읽을 때의 비교.**

| 항목 | 내려받은 복사본 | S3에서 직접 읽기 |
|---|---|---|
| 처음 하는 일 | 전체 파일을 기관 서버로 전송한다 | S3 경로와 조회할 구간을 지정한다 |
| 연구실의 저장 공간 | 버전마다 전체 파일 크기만큼 쓴다 | 조회 결과만 저장한다 |
| 새 버전이 나왔을 때 | 전체 파일을 다시 전송한다 | 경로의 버전 번호를 바꾼다 |
| 공동 연구자와 맞추는 방법 | 서로 가진 버전을 확인한다 | 같은 경로를 알려 준다 |
| 연구실이 관리할 자원 | 기관 저장 장치와 분석 서버 | 분석에 쓴 서버와 조회 결과 파일 |

<iframe src="../assets/animations/ch11-copy-or-read.html" title="gnomAD의 새 버전이 나올 때마다 늘어나는 전송량" loading="lazy" style="display:block;width:100%;height:540px;margin:1.5em 0 1em;border:0">

![gnomAD의 새 버전이 나올 때마다 늘어나는 전송량](../assets/animations/ch11-copy-or-read.png)

</iframe>

**애니메이션 11-1. 새 버전이 나올 때마다 늘어나는 전송량.** 한 연구실은 exome과 genome VCF 전체를 내려받고 다른 연구실은 chr1 exome VCF에서 PCSK9 구간만 조회한다. 움직이는 속도는 실제 전송 시간과 관계없고 두 디스크 그림의 눈금은 같다. 전체 크기는 버킷의 파일 크기를 더한 값이고 조회한 양은 2026년 12월에 bcftools 1.25로 직접 잰 값이다.

---

## 공개 버킷의 gnomAD 버전과 경로

AWS의 공개 데이터 목록에 등록된 gnomAD 버킷은 `gnomad-public-us-east-1`이고 us-east-1 리전에 있다 ([Registry of Open Data on AWS 2026, Genome Aggregation Database (gnomAD)](https://registry.opendata.aws/broad-gnomad/)). S3 경로에서 버킷 이름 뒤에 오는 문자열 전체가 객체 하나를 가리키는 키다. 키에 들어 있는 `/`를 기준으로 목록을 묶어 볼 수 있어서 폴더처럼 보인다 ([AWS 2026, Organizing objects using prefixes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-prefixes.html)). 키의 앞부분에 버전, 파일 형식, 자료 종류가 차례로 들어 있으므로 경로만 보아도 무슨 파일인지 알 수 있다. **그림11-2**는 `release/` 아래의 최근 버전과 chr1 exome VCF의 경로를 나누어 그렸다. 버전을 고를 때는 reference genome도 확인한다. 버전 2는 GRCh37, 버전 4는 GRCh38의 좌표를 쓴다. 버전 2.1에는 exome 125,748명과 genome 15,708명이 들어 있고 그 데이터의 대부분이 v4.1에도 포함되었다 ([gnomAD 2026, What's the difference between the different versions of gnomAD?](https://gnomad.broadinstitute.org/help/whats-the-difference-between-the-different-versions-of-gnomad)). 환자 데이터를 GRCh37로 정렬했다면 v2를 쓰거나 좌표를 GRCh38로 변환한 뒤 v4와 비교한다.

![gnomAD 버킷의 버전별 폴더와 객체 경로의 구성](../assets/figures/ch11_fig02_bucket-paths_v2.png)

**그림 11-2. 공개 버킷의 폴더와 객체 경로.** (a) `release/` 아래의 최근 버전과 버전마다 들어 있는 주요 파일. AN은 allele number이고 constraint의 크기는 TSV 파일의 값이며 4.1.1과 4.1.2의 파일은 압축되어 있다. (b) v4.1.1의 chr1 exome VCF를 가리키는 경로. 크기는 2026년 12월에 버킷에서 조회했다.

버킷의 목록은 AWS 계정이 없어도 볼 수 있다. 아래 첫 명령은 버전 목록을, 둘째 명령은 v4.1.1 exome VCF의 파일 이름과 크기를 출력한다. `--no-sign-request`는 자격 증명 없이 요청하는 옵션이며 12장에서 자세히 설명한다. 출력에는 2.0.1부터 4.1.2까지의 버전이 나오며 바뀐 파일만 담은 작은 버전이 따로 올라오므로 자료마다 최신 버전 번호가 다르다. 4.1.2에는 유전자별 constraint 지표만 있고 변이 빈도를 담은 최신 VCF는 4.1.1에 있다. 두 데이터(exome과 genome)를 합친 통합 빈도(joint frequency)와 모든 위치의 allele number는 4.1에 있다. **표11-2**에 v4에서 자주 쓰는 파일의 경로와 크기를 정리했다. Hail Table은 파일 하나처럼 보이지만 수만 개의 객체로 이루어진 폴더이므로 내려받는다면 폴더 전체를 받아야 한다.

```bash
aws s3 ls s3://gnomad-public-us-east-1/release/ --no-sign-request
aws s3 ls s3://gnomad-public-us-east-1/release/4.1.1/vcf/exomes/ --no-sign-request --human-readable
```

**표 11-2. 자주 쓰는 gnomAD v4 파일.** 경로는 `s3://gnomad-public-us-east-1/release/` 뒤에 이어진다. 크기는 2026년 12월에 조회했고 1 GB는 10억 바이트다.

| 자료 | 경로 | 크기 | 쓰는 일 |
|---|---|---|---|
| Exome VCF | `4.1.1/vcf/exomes/` | 199 GB(염색체별 24개) | 유전자나 좌표로 변이 조회 |
| Genome VCF | `4.1.1/vcf/genomes/` | 566 GB(염색체별 24개) | Noncoding 영역의 변이 조회 |
| Exome Hail Table | `4.1.1/ht/exomes/` | 258 GB | 많은 변이의 필터링과 집계 |
| Genome Hail Table | `4.1.1/ht/genomes/` | 708 GB | 많은 변이의 필터링과 집계 |
| 통합 빈도 VCF | `4.1/vcf/joint/` | 877 GB | Exome과 genome을 합친 빈도 |
| 모든 위치의 allele number | `4.1/tsv/` | Exome 1.1 GB, genome 12 GB | 변이가 없는 위치에서 검사한 사람 수 확인 |
| 유전자별 constraint | `4.1.2/constraint/` | TSV 575 MB | LOEUF 같은 유전자 지표 |

---

## 유전자 하나의 원격 조회

VCF와 인덱스 파일(`.tbi`)이 S3에 함께 있으면 bcftools는 전체 파일을 내려받지 않고 지정한 구간만 읽는다. 아래 명령은 v4.1.1의 chr1 exome VCF에서 PCSK9 구간(GRCh38, chr1:55,039,445-55,064,852)을 골라 여덟 개 열만 저장한다. 버킷이 공개되어 있으므로 HTTPS 주소를 그대로 쓰고 자격 증명은 필요하지 않다. 염색체 1번(chr1) 파일의 크기는 18.9 GB인데 이 조회에서 전송된 데이터는 인덱스와 VCF 머리글을 포함해 약 11 MB였다. 결과는 9,187줄이고 품질 기준을 통과해 `FILTER`가 `PASS`인 변이는 4,435개다. 그 가운데 4,199개는 AF가 0.0001보다 낮다. `AC0`은 품질이 낮은 genotype을 뺀 뒤 alternate allele이 하나도 없다는 표시이므로 빈도를 비교하기 전에 `FILTER`를 확인한다. 같은 위치에도 염기가 다른 변이가 여러 줄로 들어 있으므로 환자의 후보 변이와 비교할 때는 위치, REF, ALT가 모두 같은 줄을 찾는다. 인덱스로 필요한 부분을 찾는 원리는 13장에서 설명한다.

```bash
URL=https://gnomad-public-us-east-1.s3.us-east-1.amazonaws.com/release/4.1.1/vcf/exomes/gnomad.exomes.v4.1.1.sites.chr1.vcf.bgz

bcftools query -r chr1:55039445-55064852 \
  -f '%CHROM\t%POS\t%REF\t%ALT\t%FILTER\t%AC\t%AN\t%AF\n' \
  "$URL" > pcsk9.gnomad-4.1.1.tsv
```

---

## VDS로 만든 callset과 공개되는 사이트 표

여러 사람의 genotype을 변이마다 집계한 표를 사이트 표라고 한다. 앞에서 조회한 gnomAD VCF가 사이트 표이며 한 줄에 변이 하나의 위치와 빈도가 들어 있다. **그림11-3a**처럼 alternate allele의 수(allele count, AC)를 genotype이 확인된 allele의 수(allele number, AN)로 나누면 allele frequency(AF)가 된다. 해당 위치의 genotype을 읽지 못한 사람은 AN에서 빠지므로 위치마다 AN이 다르다. **그림11-3b**에 표시한 PCSK9의 p.Arg46Leu 변이는 exome에서 AC가 21,634, AN이 1,428,186이고 AF는 약 0.015다. 개인별 genotype은 gnomAD에서 제공하지 않는다 ([gnomAD 2026, Can I get access to individual-level genotype data from gnomAD?](https://gnomad.broadinstitute.org/help/can-i-get-access-to-individual-level-genotype-data-from-gnomad)). 개인별 genotype이 필요하면 gnomAD v3.1.2와 함께 공개된 Human Genome Diversity Project와 1000 Genomes Project의 callset을 쓴다. 자기 코호트의 변이를 거르거나 빈도를 비교하는 일에는 사이트 표로 충분하다.

![여러 사람의 genotype이 AC, AN, AF로 집계되는 과정과 PCSK9 변이의 빈도](../assets/figures/ch11_fig03_genotypes-to-sites_v2.png)

**그림 11-3. 개인 genotype에서 사이트 표까지.** (a) 여섯 사람의 genotype을 위치마다 집계한 가상의 예. 원 하나가 allele 하나다. 해당 위치의 genotype을 읽지 못한 사람은 AN에서 빠지고 변이가 없는 위치의 AN은 별도 파일에 있다. (b) 앞 절의 명령으로 조회한 gnomAD v4.1.1 exome의 PCSK9 변이 가운데 `PASS`인 4,435개. 점 하나가 변이 하나이고 세로축은 로그 눈금이다. Exon은 Ensembl의 ENST00000302118에서 가져왔다. 표시한 exon 밖인 55.051 Mb 부근의 변이는 대부분 다른 transcript(ENST00000490692)의 exon에 있다.

사이트 표를 만들려면 먼저 모든 사람의 genotype을 한 데이터로 묶은 callset이 필요하다. 버전 4의 exome callset은 730,947명을 공개 대상으로 고르기 전에 955,213명을 처리했고 이 전체 데이터를 Hail의 VDS(VariantDataset)로 저장했다. VDS의 크기는 18 TB였으며 같은 데이터를 project VCF로 만들면 897 TB가 될 것으로 추산했다 ([gnomAD 2023, gnomAD v4.0](https://gnomad.broadinstitute.org/news/2023-11-gnomad-v4-0/)). VDS는 변이가 없는 구간에서 genotype을 확인했다는 기록도 보존하므로 변이가 한 번도 나오지 않은 위치의 AN을 계산할 수 있다. 이 계산은 v4.1부터 모든 callable site에 적용되었다. 이전에는 exome에서만 발견된 변이에 exome의 AN만 적었다. 1-55039909-TC-T 변이의 경우 v4.1은 exome의 AN 1,413,216과 genome의 AN 152,174를 더해 1,565,390으로 적는다 ([gnomAD 2024, gnomAD v4.1](https://gnomad.broadinstitute.org/news/2024-04-gnomad-v4-1)). 환자의 변이가 gnomAD에 없을 때도 모든 위치의 AN 파일을 확인한다. 그 위치의 AN이 크면 많은 사람을 검사했는데 나오지 않은 변이이고 파일에 위치 자체가 없으면 genotype이 확인된 사람이 한 명도 없다. VDS의 내부 구조와 Hail에서 다루는 방법은 9장에서 설명한다.

---

## 버전 기록과 재현성

같은 유전자를 조회해도 gnomAD의 버전이 다르면 결과가 달라질 수 있다. 버전 4.0은 allele number 계산에 문제가 있어 v4.1에서 고쳤다 ([gnomAD 2024, gnomAD v4.1](https://gnomad.broadinstitute.org/news/2024-04-gnomad-v4-1)). 버전 4.1.1에서는 loss-of-function 변이의 신뢰도를 정하는 LOFTEE의 기준을 바꾸어 exome 변이 79,920개가 high confidence에서 low confidence로 바뀌었다. 유전자의 constraint를 나타내는 LOEUF의 권장 기준도 v2의 0.35 미만에서 0.45 미만으로 바뀌었다 ([gnomAD 2026, gnomAD v4.1.1](https://gnomad.broadinstitute.org/news/2026-03-gnomad-v4-1-1/)). 여섯 달 뒤에 나온 v4.1.2는 v4.1.1 constraint 파일에서 순위와 구간을 적은 열의 오류를 고쳤다 ([gnomAD 2026, gnomAD v4.1.2](https://gnomad.broadinstitute.org/news/2026-09-gnomad-v4-1-2/)). 논문의 방법에는 버전 번호가 들어 있는 전체 S3 경로, 조회한 구간, 조회한 날짜, bcftools나 Hail의 버전을 함께 적는다. `gnomAD v4`라는 표기만 있으면 다른 사람이 v4.0, v4.1, v4.1.1 가운데 어느 파일을 읽어야 하는지 알기 어렵다. 예전 버전도 버킷에 있으므로 경로를 알면 같은 파일로 다시 분석할 수 있다. 아래 명령이 출력하는 `ETag`, `VersionId`, `ContentLength`를 적어 두면 나중에 같은 객체인지 비교할 수 있다. 공개 데이터의 제공이 끝나는 일도 있으므로 논문에 쓴 조회 결과는 연구실 버킷에 따로 저장한다. 분석 프로그램의 버전을 컨테이너로 고정하는 방법은 19장에서 다룬다.

```bash
aws s3api head-object --no-sign-request \
  --bucket gnomad-public-us-east-1 \
  --key release/4.1.1/vcf/exomes/gnomad.exomes.v4.1.1.sites.chr1.vcf.bgz
```

---

## 질의 규모에 맞는 도구

조회할 변이가 몇 개인지, 전체 데이터를 집계하는지에 따라 쓸 도구가 다르다. **표11-3**에 네 가지 경우를 정리했다. 변이 수십 개는 gnomAD 브라우저나 그 브라우저가 쓰는 API로 확인한다 ([gnomAD 2026, Data](https://gnomad.broadinstitute.org/downloads)). 유전자 몇 개는 `유전자 하나의 원격 조회` 절의 bcftools 명령으로 조회한다. 모든 유전자의 변이를 빈도 구간별로 세는 작업처럼 전체 데이터를 읽어야 하면 Hail Table과 Spark 클러스터를 쓴다. 아래 코드는 S3의 Hail Table에서 PCSK9 구간을 골라 bcftools로 조회할 때와 같은 열을 저장한다. `freq`는 샘플 묶음별 빈도를 담은 배열이고 `adj`는 품질 기준을 통과한 genotype만 센 묶음이다 ([gnomAD 2026, gnomAD v4 Hail Tables](https://gnomad.broadinstitute.org/help/v4-hts)). 실행하면 bcftools의 결과와 같은 9,187줄이 나오며 `PASS`인 변이는 `filters`가 빈 목록으로 표시된다. `s3a://`로 시작하는 경로는 Hadoop의 S3 커넥터가 읽으므로 이 커넥터를 갖춘 Spark 환경에서 실행한다. EMR에서 Hail을 실행하는 방법은 9장에 있다.

```python
import hail as hl

path = ("s3a://gnomad-public-us-east-1/release/4.1.1/ht/exomes/"
        "gnomad.exomes.v4.1.1.sites.ht")
ht = hl.read_table(path)

pcsk9 = hl.parse_locus_interval("[chr1:55039445-chr1:55064852]", reference_genome="GRCh38")
ht = hl.filter_intervals(ht, [pcsk9])

adj = ht.freq[ht.freq_index_dict["adj"]]
ht = ht.select("filters", AC=adj.AC, AN=adj.AN, AF=adj.AF)
ht.export("pcsk9.gnomad-4.1.1.hail.tsv")
```

**표 11-3. 질의 규모에 따라 고르는 도구.**

| 하려는 일 | 도구 | 읽는 데이터 |
|---|---|---|
| 변이 수십 개의 빈도 확인 | gnomAD 브라우저와 API | 웹에서 제공하는 데이터 |
| 유전자 몇 개의 변이 목록 | bcftools | S3의 VCF와 인덱스 |
| 전체 변이의 필터링과 집계 | Hail과 Spark | S3의 Hail Table |
| 자기 코호트의 변이 표와 SQL로 결합 | Athena | 필요한 열을 뽑아 자기 버킷에 저장한 Parquet |

웹에서 보던 내용을 분석 코드에서 쓸 수 있게 하는 파일과 도구도 gnomAD 팀이 공개한다. 2024년 8월에는 브라우저가 쓰는 Hail Table을 공개했다. 이 표에서는 exome, genome, joint 빈도를 한 줄에서 찾을 수 있다 ([gnomAD 2024, Release gnomAD browser tables](https://gnomad.broadinstitute.org/news/2024-08-release-gnomad-browser-tables/)). 2025년 1월에 나온 gnomAD toolbox는 유전자, VEP 결과, 빈도로 변이를 거르는 Python 함수를 모은 패키지다. 연구자의 컴퓨터에 gnomAD 복사본을 두지 않고 질의하도록 만들었지만 안내 문서는 큰 질의를 개인 컴퓨터에서 실행하지 말라고 권한다 ([gnomAD 2025, gnomAD toolbox](https://gnomad.broadinstitute.org/news/2025-01-gnomad-toolbox/); [Broad Institute 2026, gnomad-toolbox README](https://github.com/broadinstitute/gnomad-toolbox)). 설치 안내는 Google Cloud Storage에 있는 Hail Table을 읽도록 되어 있다. 이 패키지가 내부에서 부르는 `gnomad` 패키지는 환경 변수 `GNOMAD_DEFAULT_PUBLIC_RESOURCE_SOURCE`를 `Registry of Open Data on AWS`로 정하면 S3 경로를 쓴다 ([Broad Institute 2026, gnomad_methods 설정 코드](https://github.com/broadinstitute/gnomad_methods/blob/main/gnomad/resources/config.py)). AWS가 gnomAD v3.1을 Parquet으로 바꾸어 Athena에서 바로 질의하게 했던 공개 데이터는 제공이 끝났다 ([Registry of Open Data on AWS 2026, gnomAD - Data Lakehouse Ready](https://registry.opendata.aws/gnomad-data-lakehouse-ready/)). SQL로 자기 코호트의 변이와 gnomAD 빈도를 결합하려면 필요한 열만 뽑아 자기 버킷에 Parquet으로 저장하고 Athena 테이블로 등록한다. 테이블을 만드는 과정은 18장에서 다룬다.
