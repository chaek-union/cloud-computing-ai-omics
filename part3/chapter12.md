# 12장. 공용 오믹스 데이터의 AWS 반입 - SRA와 Open Data

연구실에서 환자의 전장 유전체를 분석하다 보면 같은 방법으로 시퀀싱한 공개 데이터와 비교할 일이 생긴다. NCBI의 SRA(Sequence Read Archive)는 전 세계 연구자가 제출한 원시 시퀀싱 데이터를 모은 공개 저장소다. 라이브러리 하나를 시퀀싱해 얻은 데이터 파일의 묶음을 run이라 하고 run마다 `SRR`, `ERR`, `DRR`로 시작하는 고유 번호인 accession을 붙인다. 2026년 12월 24일에 배포된 SRA 메타데이터에는 run이 46,055,050개 있다. 이 가운데 사람의 DNA 조각을 Illumina 장비로 양쪽 끝에서 읽은(paired-end) 전장 유전체 시퀀싱(WGS)이고 승인 없이 쓸 수 있으며 염기 수가 90 Gb(900억 염기, 평균 깊이 약 30배) 이상인 run은 17,362개다. 파일 크기를 모두 더하면 약 770 TB이고 1 Gbps 회선을 쉬지 않고 써도 내려받는 데 약 71일이 걸린다. NCBI는 2018년 NIH의 STRIDES 사업으로 SRA를 클라우드로 옮기기 시작했고 AWS는 Open Data 프로그램으로 이 데이터를 공개한다 ([Amazon Science 2020, AWS democratizes access to the largest genomic sequences repository](https://www.amazon.science/latest-news/aws-democratizes-access-to-the-largest-genomic-sequences-repository-nihs-sequence-read-archive)). NCBI는 공개된 SRA 리드를 Amazon S3와 Google Cloud에 올려 두었으므로 연구자는 기관 서버로 전부 내려받지 않고 클라우드에서 바로 계산할 수 있다 ([NCBI 2022, SRA in the Cloud](https://www.ncbi.nlm.nih.gov/sra/docs/sra-cloud/)). 분석을 시작하려면 먼저 조건에 맞는 run을 고르고 파일 형식에 맞는 도구로 읽는다. 공개 버킷에 없는 파일은 따로 신청한다. 연구실이 직접 만든 데이터는 DataSync로 AWS에 보낸다. 변이와 빈도로 정리된 공개 데이터인 gnomAD는 11장에서 설명했다.

---

## SRA의 파일 형식과 공개 S3 버킷

SRA는 제출받은 리드를 세 가지 파일로 제공한다. SRA Normalized Format은 염기, 염기마다의 quality score, 정렬 정보를 담은 압축 파일이다. SRA Lite는 염기별 quality score를 리드마다의 통과 여부로 단순화한 형식이며 파일이 약 60% 작다. SRA Lite로 FASTQ를 만들면 통과한 리드의 모든 염기에 30, 통과하지 못한 리드의 모든 염기에 3이 적히므로 염기별 quality score를 계산에 쓰는 분석에는 Normalized Format을 고른다. 세 번째는 제출자가 올린 FASTQ, BAM, CRAM 원본이다 ([NCBI 2022, SRA Data Formats](https://www.ncbi.nlm.nih.gov/sra/docs/sra-data-formats/)). AWS에서는 Normalized Format 파일과 제출 원본이 `us-east-1` 리전의 여러 버킷에 나뉘어 있다(**표12-1**). `sra-pub-run-odp`에는 공개 run의 Normalized Format 파일이 있고 매일 새 run이 올라온다. 일부 run은 유럽의 ENA(European Nucleotide Archive)에만 파일이 있으므로 받기 전에 메타데이터의 `datastore_region` 열을 확인한다. SRA 검색에 먼저 나온 accession이 이 버킷에 올라오기까지 하루나 이틀이 걸릴 수 있다. 원본 버킷인 `sra-pub-src-1`과 `sra-pub-src-2`에는 PacBio, Oxford Nanopore, 10x Genomics 같은 장비로 만든 제출 파일의 일부만 있다 ([AWS Open Data Registry 2026, NIH NCBI Sequence Read Archive (SRA) on AWS](https://registry.opendata.aws/ncbi-sra/)). 표의 마지막 버킷은 dbGaP(database of Genotypes and Phenotypes)의 데이터를 담는다. NCBI가 운영하는 dbGaP은 사람의 genotype과 표현형 데이터를 보관하고 승인받은 연구자에게 제공한다.

**표 12-1. SRA 데이터를 담은 AWS 버킷.**

| 버킷 | 담긴 파일 | 접근 조건 |
|---|---|---|
| `sra-pub-run-odp` | 공개 run의 SRA Normalized Format 파일 | AWS 계정 없이 읽기 |
| `sra-pub-src-1`, `sra-pub-src-2` | 제출자가 올린 BAM, CRAM, FASTQ 원본의 일부 | AWS 계정 없이 읽기 |
| `sra-pub-metadata-us-east-1` | Athena로 질의하는 run 메타데이터 | AWS 계정 없이 읽기 |
| `sra-pub-sars-cov2` | SARS-CoV-2 run에서 만든 VCF | AWS 계정 없이 읽기 |
| `sra-ca-run-odp` | dbGaP 승인이 필요한 run의 SRA Normalized Format 파일 | dbGaP 승인을 받은 사용자 |

AWS CLI는 기본 설정에서 계정의 자격 증명으로 API 요청에 서명한다. `--no-sign-request`를 주면 자격 증명을 읽지 않고 서명 없이 요청을 보내므로 AWS 계정이 없어도 공개 버킷의 목록을 보고 파일을 받을 수 있다 ([AWS 2026, Command line options in the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-options.html)). 버킷 소유자가 누구나 읽도록 허용한 버킷에서만 통하며 `sra-ca-run-odp`에 같은 요청을 보내면 `AccessDenied` 오류가 난다. 11장의 gnomAD 버킷도 이 옵션으로 읽는다. Run 파일의 객체 키는 `sra/<accession>/<accession>`이고 파일 이름에 확장자가 없다. 아래 명령은 *Salmonella enterica*의 전장 유전체를 MiSeq으로 시퀀싱한 SRR10173704의 크기를 확인하고 약 267 MB인 파일을 SRA Toolkit이 알아보는 폴더와 이름으로 복사한다. `aws s3 ls`가 돌려주는 한 줄에는 파일을 올린 시각, byte 단위의 크기, 이름이 차례로 나온다. Run마다 폴더가 따로 있으므로 accession을 적어 필요한 run만 받을 수 있다.

```bash
aws s3 ls s3://sra-pub-run-odp/sra/SRR10173704/ --no-sign-request
aws s3 cp s3://sra-pub-run-odp/sra/SRR10173704/SRR10173704 \
  SRR10173704/SRR10173704.sra --no-sign-request
```

공개 버킷은 AWS Open Data로 제공되어 AWS 계정이 없어도 서명 없는 요청으로 바로 읽는다. 다른 리전의 EC2에서도 S3 URL로 읽을 수 있으나 네트워크 지연이 커진다. 그래서 NCBI는 데이터가 있는 `us-east-1`에 EC2 인스턴스를 만들도록 권한다 ([NCBI 2026, Download SRA sequence data using Amazon Web Services (AWS)](https://www.ncbi.nlm.nih.gov/sra/docs/sra-aws-download/)). EC2와 AWS Batch의 작업은 연구실 버킷에 사본을 두지 않고 각자 필요한 run만 이 버킷에서 바로 읽는다. 원본 버킷의 FASTQ와 BAM은 형식을 바꾸지 않고 분석 도구에 넣을 수 있다. 다만 객체 이름이 `sample.bam.1`처럼 번호로 끝나므로 받을 때 번호를 떼고 저장한다. `sra-pub-run-odp`에서 받은 파일은 SRA 고유 형식이어서 정렬 도구에 넣기 전에 SRA Toolkit으로 FASTQ나 SAM으로 바꾼다. 공개 버킷에 없는 제출 원본은 Cloud Data Delivery로 신청한다. **그림12-1**에 공개 버킷을 직접 읽는 경로, SRA Toolkit으로 변환하는 경로, 연구실 버킷으로 전달받는 경로를 함께 그렸다.

![그림 12-1. SRA 데이터를 읽는 세 경로](../assets/figures/ch12_fig01_sra-access-routes_v2.png)

**그림 12-1. SRA 데이터를 읽는 세 경로.** (a) 원본 버킷의 FASTQ와 BAM은 EC2로 복사해 변환 없이 분석 도구에 넣는다. 정렬 그림의 맨 위 막대는 참조 서열, 아래 막대는 리드, 분홍색 칸은 참조 서열과 다른 염기다. (b) SRA Normalized Format 파일은 `prefetch`로 받고 `fasterq-dump`로 read 1과 read 2의 FASTQ를 만든다. FASTQ의 서열과 quality score는 가상의 예이고 이름 줄은 줄여 적었다. (c) 공개 버킷에 없는 제출 원본은 Run Selector에서 신청하면 최대 48시간 안에 `us-east-1`의 연구실 버킷으로 복사된다.

---

## Athena를 이용한 메타데이터 질의와 코호트 선별

SRA는 리드 파일과 별도로 run의 정보를 정리한 `metadata` 테이블을 매일 S3에 올린다. 2026년 12월 24일 배포본은 열 단위로 저장하는 형식인 Parquet 파일 30개로 이루어졌고 전체 크기는 14.4 GB다. 한 행이 run 하나이며 accession(`acc`), 생물종(`organism`), 실험 종류(`assay_type`), 시퀀싱 플랫폼(`platform`), single-end와 paired-end의 구분(`librarylayout`), 이용 동의 범위(`consent`), 100만 염기 단위의 염기 수(`mbases`), MB 단위의 파일 크기(`mbytes`), 연구 번호(`bioproject`)가 열로 들어 있다. 조직, 성별, 질병처럼 제출자가 자유롭게 적은 항목은 이름과 값의 쌍으로 `attributes` 배열에 모여 있고 Athena에서는 `CROSS JOIN UNNEST(attributes)`로 펼쳐 검색한다 ([NCBI 2020, Cloud-based Metadata Table](https://www.ncbi.nlm.nih.gov/sra/docs/sra-cloud-based-metadata-table/)). Amazon Athena는 S3에 있는 파일을 SQL로 질의하는 서비스여서 이 테이블을 연구실 버킷으로 복사하지 않고 조회한다. 먼저 AWS Glue crawler를 실행한다. Crawler는 `s3://sra-pub-metadata-us-east-1/sra/metadata/`의 파일을 읽어 열 이름과 자료형을 알아내고 자기 계정의 Glue Data Catalog에 테이블 정의를 등록한다. Glue crawler는 메타데이터 구조가 바뀔 때 한 번씩만 실행하면 된다. 질의 결과를 저장할 버킷도 `us-east-1`에 만든다 ([NCBI 2026, Get Started in Athena](https://www.ncbi.nlm.nih.gov/sra/docs/sra-athena/)). 테이블 이름 `metadata`는 NCBI가 정했고 데이터베이스 이름은 등록할 때 사용자가 정한다 ([NCBI 2026, Search in Athena](https://www.ncbi.nlm.nih.gov/sra/docs/sra-athena-examples/)). 아래 질의는 데이터베이스 이름을 `sra_meta`로 정했을 때 도입에서 말한 17,362개의 run을 고른다.

```sql
SELECT acc, bioproject, mbases, mbytes
FROM sra_meta.metadata
WHERE organism = 'Homo sapiens'
  AND assay_type = 'WGS'
  AND platform = 'ILLUMINA'
  AND librarylayout = 'PAIRED'
  AND consent = 'public'
  AND mbases >= 90000;
```

애니메이션 12-1은 `WHERE` 절에 조건을 하나씩 더할 때 결과에 들어가는 run의 수를 보여 준다. 전체 46,055,050개에서 사람의 run은 8,494,869개이고 그중 WGS는 1,246,960개다. Illumina paired-end로 한정하면 941,229개가 된다. 여기에 `consent = 'public'`을 더하면 428,799개로 줄어드는데 나머지 54%는 dbGaP에서 이용 승인을 받아야 하는 run이다. 마지막으로 염기 수 조건을 더하면 17,362개만 고르게 된다. 메타데이터는 매일 바뀌므로 같은 질의도 실행한 날짜에 따라 결과가 달라진다. 질의문, 실행한 날짜, 결과로 나온 `acc` 목록을 함께 저장하면 나중에 같은 코호트를 다시 분석할 수 있다. 한 시료를 여러 run으로 나누어 올린 경우도 있으므로 시료 수는 `biosample` 열의 값을 중복 없이 세어 구한다. 위 결과의 run 17,362개는 시료 15,555개에서 나왔다. 염기 수 조건은 run마다 적용되므로 이렇게 나누어 올린 시료는 합계가 90 Gb를 넘어도 빠질 수 있다. 시료 단위로 고르려면 `biosample`로 묶어 `mbases`를 더한다. `bioproject` 열로 결과를 묶어 보면 어느 연구에서 온 run인지 확인하고 연구마다 다른 시료 조건과 라이브러리 제작 방법을 찾아볼 수 있다.

<iframe src="../assets/animations/ch12-cohort-filter.html" title="SQL 조건을 더할 때마다 코호트에 들어가는 run이 줄어드는 과정" loading="lazy" style="display:block;width:100%;height:535px;margin:1.5em 0 1em;border:0">

![SQL 조건을 더할 때마다 코호트에 들어가는 run이 줄어드는 과정](../assets/animations/ch12-cohort-filter.png)

</iframe>

**애니메이션 12-1. SQL 조건에 따른 코호트 선별.** 표의 행은 2026년 12월 24일 SRA 메타데이터에서 뽑은 실제 run이다. 격자는 전체 run을 나타내며 칸 하나가 run 10만 개다. 조건을 더할 때마다 그 조건에서 처음 탈락한 행이 흐려지고 탈락하게 한 값이 붉게 표시되며 색칠한 칸이 줄어든다. 마지막에 청록 띠를 두른 행이 모든 조건을 만족한 run이다.

Athena는 질의를 실행할 때 필요한 열과 파일만 S3에서 읽어 들인다. Parquet은 같은 열의 값을 모아 저장하므로 질의에 적은 열만 선택해 스캔한다. `metadata` 테이블에서는 제출자가 적은 항목을 배열과 JSON으로 담은 `attributes`와 `jattr` 두 열이 전체 크기의 81%를 차지한다(**그림12-2**). 위 질의에 나온 아홉 열의 크기를 더하면 0.57 GB로 전체 14.4 GB의 약 4%에 불과해 스캔량을 96% 줄인다. 반대로 `SELECT *`로 모든 열을 읽으면 불필요한 열까지 포함한 14.4 GB 전체를 스캔하므로 응답 시간과 읽기량이 크게 늘어난다. 고른 run의 파일이 어디에 있는지는 `datastore_region` 열로 확인한다. 17,362개 가운데 17,350개에 `s3.us-east-1`이 적혀 있어 같은 리전의 계산 작업이 바로 읽을 수 있다. 나머지 12개는 ENA에만 CRAM 파일이 있어 SRA 버킷에서 읽을 수 없다. 저장한 `acc` 목록은 다음 단계의 입력 파일이 된다. 목록의 한 줄을 작업 하나에 맡기면 run마다 독립적으로 내려받고 변환할 수 있으며 이런 작업 묶음을 실행하는 방법은 7장과 8장에서 설명한다.

![그림 12-2. SRA 메타데이터 질의와 분석 작업의 연결](../assets/figures/ch12_fig02_metadata-query-to-jobs_v2.png)

**그림 12-2. SRA 메타데이터 질의와 분석 작업의 연결.** (a) `metadata` 테이블의 열별 크기. 막대 길이는 2026년 12월 24일 배포본 Parquet 파일의 압축 크기에 비례하고 남색은 본문의 질의가 읽는 아홉 열이다. 아래 막대는 위 막대의 남색 구간을 약 23배로 확대한 것이다. (b) Athena가 돌려준 `acc` 목록의 한 줄이 계산 작업 하나의 입력이 되고 각 작업은 `sra-pub-run-odp`에서 자기 run만 읽는다.

---

## SRA Toolkit을 이용한 내려받기와 FASTQ 변환

SRA Toolkit은 NCBI가 배포하는 명령줄 도구 모음이며 SRA 파일을 FASTQ나 SAM으로 바꾼다. `prefetch`는 run 파일과 변환에 필요한 참조 서열을 accession 이름의 폴더에 받는다. 전송이 끊기면 같은 명령을 다시 실행해 이어받고 다 받은 뒤에는 `vdb-validate`로 파일이 온전한지 검사한다. `fasterq-dump`는 받은 파일을 FASTQ로 바꾸면서 paired-end 리드를 `_1.fastq`와 `_2.fastq`로 나누고 짝이 없는 리드가 있으면 별도 파일에 쓴다. `prefetch`를 생략하고 `fasterq-dump`에 accession을 바로 줄 수도 있지만 네트워크로 조금씩 읽느라 느리고 시간 초과로 실패할 수 있다 ([NCBI 2026, prefetch and fasterq-dump](https://github.com/ncbi/sra-tools/wiki/08.-prefetch-and-fasterq-dump)). SAM이 필요하면 `sam-dump`를 쓴다. `fasterq-dump`에는 압축 옵션이 없으므로 `gzip`을 따로 실행한다. 앞에서 `aws s3 cp`로 받은 파일도 accession 이름의 폴더에 있으면 같은 명령으로 변환한다. 정렬된 리드를 담은 run은 참조 서열도 필요하므로 `prefetch`로 받는다. 옛 문서에 자주 나오는 `fastq-dump`는 같은 변환을 하는 이전 도구이며 `fasterq-dump`가 여러 thread를 써서 더 빠르다. 아래 명령은 SRR10173704를 받아 검사하고 압축된 FASTQ를 만든다. `/scratch`는 자기 서버의 임시 디스크 경로로 바꾼다.

```bash
prefetch SRR10173704
vdb-validate SRR10173704
fasterq-dump SRR10173704 --threads 8 --temp /scratch --outdir fastq
gzip fastq/SRR10173704*.fastq
```

큰 run을 받을 때는 크기 제한과 디스크 공간을 먼저 확인한다. `prefetch`는 기본으로 20 GB보다 큰 파일을 받지 않는다. 앞에서 고른 WGS run은 평균 44 GB이고 약 73%가 20 GB를 넘으며 가장 큰 파일은 약 490 GB다. 이럴 때는 `--max-size 500g`처럼 상한을 올리거나 `--max-size u`로 제한을 없앤다. NCBI는 FASTQ가 SRA 파일의 약 7배이고 변환 중에는 임시 파일까지 합쳐 약 17배의 공간이 필요하다고 안내한다 ([NCBI 2026, prefetch and fasterq-dump](https://github.com/ncbi/sra-tools/wiki/08.-prefetch-and-fasterq-dump)). 44 GB인 run 하나라면 약 750 GB다. `fasterq-dump`는 2.11.4판부터 변환을 시작하기 전에 공간이 충분한지 검사한다. 사용자별 할당량이 있는 서버에서는 빈 공간을 잘못 읽을 수 있으므로 쓸 수 있는 양을 `--disk-limit`으로 직접 적는다 ([NCBI 2023, HowTo: fasterq-dump](https://github.com/ncbi/sra-tools/wiki/HowTo:-fasterq-dump)). `--temp`에는 출력과 다른 빠른 디스크를 지정하며 EC2에서 이런 디스크를 고르고 연결하는 방법은 6장에서 설명한다. EC2에서 Toolkit을 처음 쓸 때는 `vdb-config --interactive`를 열어 Remote Access를 켜고 AWS 항목의 `report cloud instance identity`를 허용한다. 이 설정은 계산이 AWS 안에서 실행된다는 사실만 NCBI에 알리고 Toolkit은 이 정보로 같은 클라우드 안에 있는 공개 버킷의 파일을 직접 읽는다 ([NCBI 2021, Quick Toolkit Configuration](https://github.com/ncbi/sra-tools/wiki/03.-Quick-Toolkit-Configuration)).

---

## Cloud Data Delivery와 접근 제한 데이터

공개 버킷에는 제출 원본의 일부만 있고 SRA Toolkit으로도 모든 원본을 받을 수는 없다. Cloud Data Delivery Service는 이런 파일을 NCBI의 콜드 스토리지(꺼내는 데 시간이 걸리는 장기 보관 저장소)에서 꺼내 연구자의 AWS나 GCP 버킷으로 복사한다. MyNCBI 계정으로 로그인한 뒤 SRA Run Selector에서 run을 고르고 `Deliver Data`를 누르면 신청 화면이 열린다. 여기서 받을 버킷과 파일 종류를 정하고 파일 수와 크기를 확인한다. AWS에서는 `us-east-1` 리전의 버킷으로만 받을 수 있으며 버킷에 필요한 권한은 신청 화면의 안내에 따라 설정한다. 파일이 도착하기까지 최대 48시간이 걸린다. 한 사람이 30일 동안 받을 수 있는 양은 콜드 스토리지에서 5 TB, 일반 전달로 20 TB이고 공개 데이터와 dbGaP 데이터의 한도는 따로 계산한다 ([NCBI 2026, Cloud Data Delivery Service](https://www.ncbi.nlm.nih.gov/sra/docs/data-delivery/)). 전달이 끝나 연구실 버킷에 도착한 파일은 연구실이 직접 관리하는 사본이 되므로 분석 뒤 보관이나 삭제 정책도 버킷 주인이 정한다. 신청하기 전에 원본 버킷인 `sra-pub-src-1`과 `sra-pub-src-2`에 같은 파일이 있는지 `aws s3 ls`로 확인하면 기다리는 시간을 줄일 수 있다.

사람의 유전체 데이터 가운데 접근을 제한해 공유하는 것은 dbGaP에서 이용 승인을 받아야 쓸 수 있다. 메타데이터의 `consent` 열이 `public`이면 승인 없이 쓴다. 다른 값은 승인받은 뒤에 허용되는 이용 범위를 나타낸다. `GRU`(General Research Use)는 연구 주제를 한정하지 않고 `HMB`(Health/Medical/Biomedical)는 보건과 의생명 연구로, `DS`(Disease-Specific)로 시작하는 값은 특정 질병 연구로 한정한다 ([NCBI 2026, dbGaP Study Submission Guide](https://www.ncbi.nlm.nih.gov/gap/docs/submissionguide/)). 승인을 받은 run은 AWS에서도 SRA Toolkit으로 읽는다. Run Selector에서 run을 골라 JWT cart 파일을 내려받고 EC2에서 `prefetch --perm jwt.cart`를 실행한다. JWT cart는 고른 run의 목록과 접근 권한을 담은 임시 파일이며 발급한 지 1시간이 지나면 만료된다. 기관 서버로 받을 때는 JWT cart 대신 승인받은 dbGaP 과제의 접근 권한을 담은 NGC 파일을 쓴다 ([NCBI 2020, Downloading dbGaP data with JWT or NGC](https://www.ncbi.nlm.nih.gov/sra/docs/sra-dbGAP-cloud-download/)). 승인받은 데이터의 제출 원본은 Cloud Data Delivery로도 받을 수 있다. 받은 파일을 담을 버킷의 권한과 암호화는 19장에서 설명한다. **표12-2**에 데이터의 종류에 따라 고를 경로를 정리했다.

**표 12-2. SRA 데이터의 종류와 접근 경로.**

| 필요한 데이터 | 경로 | 시작하는 방법 |
|---|---|---|
| 공개 버킷에 있는 제출 원본 | S3 직접 읽기 | `aws s3 ls s3://sra-pub-src-2/<accession>/ --no-sign-request` |
| 공개 run의 FASTQ나 SAM | SRA Toolkit | `prefetch`, `fasterq-dump`, `sam-dump` |
| dbGaP 승인을 받은 run의 FASTQ나 SAM | SRA Toolkit과 JWT cart | `prefetch --perm jwt.cart` |
| 공개 버킷에 없는 제출 원본 | Cloud Data Delivery | Run Selector의 `Deliver Data` |

---

## DataSync를 이용한 연구실 데이터 반입

연구실 서버에 있는 FASTQ, BAM, CRAM을 AWS에서 분석하려면 먼저 S3로 옮긴다. 파일이 몇 개뿐이면 `aws s3 cp`나 새 파일과 바뀐 파일만 복사하는 `aws s3 sync`로 충분하다. 수 TB를 정해진 시각마다 옮기고 예약, 전송, 검증을 한곳에서 관리하려면 AWS DataSync를 쓴다. DataSync는 NFS와 SMB 같은 파일 공유 서버, Hadoop의 분산 파일 시스템인 HDFS, 객체 스토리지와 AWS의 S3, EFS, FSx 사이에서 파일을 옮기는 관리형 전송 서비스다. Google Cloud, Microsoft Azure, NAVER Cloud 같은 다른 클라우드의 스토리지에서도 데이터를 가져온다 ([AWS 2026, What is AWS DataSync?](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html)). 연구실 서버에서 보낼 때는 스토리지를 읽는 가상 머신인 agent를 VMware ESXi, KVM, Nutanix AHV, Hyper-V 가운데 하나에 설치한다. 그다음 원본과 대상의 주소를 location으로 하나씩 등록하고 두 location과 전송 옵션을 묶어 task를 만든다. DataSync는 agent와 AWS 사이의 데이터를 TLS로 암호화해 보낸다 ([AWS 2026, How AWS DataSync works](https://docs.aws.amazon.com/datasync/latest/userguide/how-datasync-transfer-works.html)). 같은 계정의 AWS 스토리지끼리 옮길 때는 agent 없이 실행한다. 다른 클라우드의 객체 스토리지에서 S3로 옮기는 Enhanced 모드 task도 agent 없이 실행한다 ([AWS 2026, Do I need an AWS DataSync agent?](https://docs.aws.amazon.com/datasync/latest/userguide/do-i-need-datasync-agent.html)). 시퀀싱 회사가 연구실의 S3 버킷으로 직접 납품하는 과정은 10장에서 설명한다.

Task를 실행하면 DataSync는 원본과 대상을 비교해 내용이나 메타데이터가 다른 파일만 보내고 보낸 파일의 체크섬(파일 내용으로 계산한 짧은 값)을 양쪽에서 계산해 대조한다(**그림12-3**). 시퀀싱 결과가 매일 쌓이는 폴더라면 밤마다 한 번 실행하도록 예약해 그날 추가된 파일만 복사할 수 있다. 예약 간격은 1시간이 최소다 ([AWS 2026, Scheduling when your AWS DataSync task runs](https://docs.aws.amazon.com/datasync/latest/userguide/task-scheduling.html)). 전송 중에 시퀀서가 계속 쓰고 있던 파일은 검증 단계에서 불일치로 나타날 수 있으므로 쓰기가 끝난 뒤 task를 다시 실행한다. 연구실 서버에서 지운 파일은 기본 설정에서 S3에 그대로 보존된다. Task는 Enhanced와 Basic 가운데 한 모드로 만들고 나중에 바꿀 수 없다. Enhanced는 목록 작성, 전송, 검증을 동시에 진행하고 파일 수의 제한이 사실상 없으며 Basic은 순서대로 진행하고 파일 수에 상한(quota)이 있다 ([AWS 2026, Choosing a task mode for your data transfer](https://docs.aws.amazon.com/datasync/latest/userguide/choosing-task-mode.html)). NFS나 SMB 서버에서 Enhanced 모드로 보내려면 agent도 Enhanced 모드용으로 설치한다. Enhanced 모드 task를 만드는 사용자에게는 IAM 권한 `iam:CreateServiceLinkedRole`이 필요하다. 두 location을 먼저 만들어 두고 아래 명령을 실행하면 매일 17:00 UTC(한국 시각 새벽 2시)에 실행되는 task가 등록된다. 계정 번호와 location 번호는 가상의 값이므로 자기 값으로 바꾼다.

```bash
aws datasync create-task \
  --name nightly-fastq \
  --source-location-arn arn:aws:datasync:ap-northeast-2:111122223333:location/loc-0123456789abcdef0 \
  --destination-location-arn arn:aws:datasync:ap-northeast-2:111122223333:location/loc-0fedcba9876543210 \
  --task-mode ENHANCED \
  --options TransferMode=CHANGED,VerifyMode=ONLY_FILES_TRANSFERRED \
  --schedule "ScheduleExpression=cron(0 17 * * ? *)"
```

![그림 12-3. DataSync의 증분 전송과 검증](../assets/figures/ch12_fig03_datasync-incremental_v2.png)

**그림 12-3. DataSync의 증분 전송과 검증.** (a) 연구실에 설치한 agent가 NFS 서버의 파일을 읽어 TLS로 암호화된 연결로 보내고 DataSync가 이 파일을 S3에 쓴다. (b) 첫 실행은 모든 파일을 보낸다. 둘째 실행은 원본과 대상을 비교해 그 사이에 추가된 파일만 보낸다. 남색은 그 실행에서 보낸 파일이고 보낸 파일은 원본과 대상의 체크섬을 비교한다. 파일 이름과 크기는 가상의 예다.

---

## 공개 데이터 접근 권한과 운영 책임

공개 SRA 파일의 보관과 공개 배포는 AWS Open Data Sponsorship Program이 맡는다 ([AWS 2026, Open Data Sponsorship Program](https://aws.amazon.com/opendata/open-data-sponsorship-program/)). 이용자는 자기 계정에서 실행하는 계산 환경, 질의 결과, 사본 버킷과 전송 작업의 운영 책임을 진다(**표12-3**). SRA 파일을 `us-east-1`의 EC2에서 바로 읽고 최종 결과 파일만 연구실 버킷에 저장하면 연구실이 관리할 저장 공간과 데이터 이동 범위를 작게 유지할 수 있다. Cloud Data Delivery로 전달받은 사본은 연구실 버킷에 저장되므로 분석이 끝난 뒤 직접 정리하기 전까지 버킷 공간을 계속 차지한다. 이 사본을 AWS 밖의 기관 서버로 내려받으면 외부 네트워크 대역폭을 크게 쓰고 관리해야 할 사본이 한 벌 더 늘어난다. 다른 기관이 공유한 버킷에는 공개 Open Data 버킷과 다른 접근 규칙이 붙을 수 있다. Requester Pays로 설정한 버킷은 데이터를 요청하는 계정이 접근과 전송 책임을 지도록 정한 버킷이다. 이런 버킷은 서명 없는 요청을 받지 않으므로 `--no-sign-request`를 빼고 자기 계정의 자격 증명과 `--request-payer requester` 옵션을 함께 적어 접근한다 ([AWS 2026, Using Requester Pays general purpose buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/RequesterPaysBuckets.html)). DataSync로 연구실의 대용량 데이터를 반입할 때는 agent 실행 환경, 전송 대상 버킷, 완료 뒤 무결성 검증과 재전송 규칙을 연구실이 관리한다. SRA에서 변환해 만든 FASTQ는 accession과 변환 명령만 있으면 언제든 다시 만들 수 있으므로 분석이 끝나면 중간 FASTQ를 지우고 accession 목록, 실행 명령, SRA Toolkit의 판 번호를 기록해 두어 저장 공간을 아낀다. 오래된 파일과 중간 사본을 자동으로 정리하거나 아카이브 클래스로 옮기는 lifecycle 설정은 23장에서 설명한다.

**표 12-3. 공개 데이터와 연구실 데이터 접근 단계별 운영 책임과 데이터 위치.**

| 단계 | 데이터 위치 | 접근 방식 | 연구실이 관리할 자원 |
|---|---|---|---|
| 메타데이터 질의 | NCBI 공개 메타데이터 버킷(`us-east-1`) | Glue Data Catalog와 Athena SQL 조회 | Glue 테이블 정의, 질의 결과 버킷 |
| 공개 버킷 읽기 | NCBI 공개 S3 버킷(`us-east-1`) | `--no-sign-request` 또는 SRA Toolkit 직접 읽기 | EC2와 EBS, 분석 결과 S3 버킷 |
| Requester Pays 읽기 | 외부 기관 공유 S3 버킷 | 자격 증명과 `--request-payer requester` | 호출 계정의 IAM 권한, 분석 결과 버킷 |
| Cloud Data Delivery | `us-east-1` 연구실 버킷으로 사본 전달 | Run Selector 신청 뒤 48시간 이내 수신 | 전달 버킷 권한, 도착한 사본의 보관과 삭제 |
| DataSync 반입 | 기관 서버에서 연구실 S3 버킷으로 복사 | DataSync agent와 task 동기화 | agent 환경, 반입 버킷의 저장과 수명 주기 |
