# 2장. Amazon S3와 객체 스토리지의 구조

연구실이 시퀀싱 센터에서 전장유전체(WGS) 30명분의 FASTQ 파일을 전달받았다. 샘플 하나당 약 100 GB여서 파일 묶음 전체가 3,000 GB에 이른다. 연구실 공용 서버에 이 파일을 내려받으면 여분의 디스크 공간이 곧바로 바닥난다. 여러 연구원이 같은 폴더에 정렬 중간 파일과 최종 결과를 함께 저장하다 원본 FASTQ를 실수로 덮어쓰는 사고도 생긴다. 하드디스크 한 장에 물리 고장이 발생하면 재시퀀싱이 어려운 임상 코호트 원본을 통째로 잃을 위험도 크다. AWS에서는 이런 대용량 유전체 파일을 특정 분석 서버의 디스크에 쌓기 전에 먼저 Amazon S3(Simple Storage Service)에 올려 둔다. Amazon S3는 서버를 켜지 않은 상태에서도 수 TB에서 수 PB의 데이터를 안전하게 보관하고 나중에 어떤 계산 서버를 띄우더라도 같은 주소로 데이터를 읽게 해 주는 객체 스토리지 서비스다. S3를 안전하고 경제적으로 운영하려면 AWS 계정과 리전, 가용 영역의 배치 원리를 알고 버킷과 키로 주소를 붙이는 방식, CLI 전송 명령과 버전 관리, 스토리지 클래스별 비용, 요청과 전송 요금, 기본 보안 설정까지 차례로 익힌다. S3에 올려 둔 FASTQ를 실제로 읽어 정렬을 실행할 가상 서버(Amazon EC2)는 3장, 작업용 블록 디스크(Amazon EBS)는 4장, 버킷 접근 범위를 통제하는 IAM과 IAM Role은 5장에서 이어서 다룬다.

---

## AWS 계정, 리전, 가용 영역

AWS에서 데이터를 저장하거나 서버를 만들 때 가장 먼저 마주치는 행정과 물리 경계가 계정, 리전, 가용 영역이다. 계정(account)은 AWS 자원을 담는 최상위 단위이며 모든 서비스의 이용 요금 청구서와 접근 권한 경계가 계정별로 나뉜다 ([AWS 2026, What is an AWS account?](https://docs.aws.amazon.com/accounts/latest/reference/accounts-welcome.html)). 연구실의 과제별 예산을 분리하거나 외부 협업자와 데이터 공간을 격리할 때 계정이 기준 단위가 되며 여러 계정을 조직으로 묶어 운영하는 방법은 20장에서 다룬다. 리전(region)은 AWS가 실제 물리 데이터센터를 운영하는 지리적 영역이다. 서울 리전의 코드는 `ap-northeast-2`이고 미국 버지니아 북부 리전의 코드는 `us-east-1`이다. 각 리전은 서로 완전히 격리되어 있어 한 리전에 만든 버킷이나 파일을 AWS가 다른 리전으로 자동 복제하지 않는다 ([AWS 2026, Regions and Zones](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)). 가용 영역(Availability Zone, AZ)은 한 리전 안에서 전력, 냉각, 네트워크 설비를 서로 따로 둔 물리 데이터센터 묶음이며 `ap-northeast-2a`, `ap-northeast-2b`, `ap-northeast-2c`처럼 리전 코드 뒤에 알파벳을 붙여 부른다. 한 건물에 정전이나 침수가 발생해도 같은 리전의 다른 가용 영역은 독립적으로 가동된다. Amazon S3 버킷은 리전을 지정해 만들며 `S3 Standard`를 비롯한 다중 가용 영역 클래스는 저장한 객체를 한 리전 안의 세 개 이상 가용 영역에 자동 분산 복제한다 ([AWS 2026, Data protection in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DataDurability.html)). 3장과 4장에서 다루는 EC2 서버와 기본 EBS 볼륨이 하나의 가용 영역 안에 놓이는 구조와 뚜렷하게 구분된다.

유전체 파일은 용량이 커서 버킷의 리전을 잘못 고르면 데이터 전송 요금과 대기 시간이 함께 늘어난다. 같은 리전의 S3 버킷에서 같은 리전의 EC2 서버로 FASTQ를 읽을 때는 데이터 전송 요금이 0달러다 ([AWS 2026, Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)). 2026년 12월 기준 서울 리전(`ap-northeast-2`)의 S3 객체를 미국 버지니아 북부 리전(`us-east-1`)으로 보내면 GB당 0.08달러가 청구된다 ([AWS 2026, Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)). 샘플당 100 GB인 WGS FASTQ 30개(총 3,000 GB)를 서울에서 `us-east-1`로 한 번 옮기면 전송 요금만 240달러가 나오고 미국 리전의 분석 서버가 서울 버킷을 매번 직접 읽으면 분석을 반복할 때마다 240달러가 다시 쌓인다. 미국 버지니아 북부 리전에서 서울 리전으로 보낼 때는 GB당 0.02달러여서 같은 3,000 GB 전송에 60달러가 든다. AWS 밖의 연구실 서버나 노트북으로 파일을 내려받는 인터넷 반출 요금은 월 100 GB의 글로벌 무료 사용량을 넘은 뒤 첫 10 TB 구간에서 서울 리전이 GB당 0.126달러, `us-east-1`이 GB당 0.09달러다. 서울 리전에 보관한 3,000 GB 원본을 연구실로 전부 내려받으면 무료 100 GB를 제외한 2,900 GB에 대해 365.40달러가 청구된다. 버킷을 만들기 전에 입력 데이터가 놓인 리전과 계산 서버를 실행할 리전을 확인해 같은 리전으로 맞추면 불필요한 전송비를 막는다. 공개 유전체 자원인 gnomAD나 SRA처럼 미국 리전에 놓인 데이터를 자주 읽는 분석이라면 계산 서버와 결과 버킷도 같은 리전에 두어 전송비를 없애며 공개 데이터의 리전과 접근 경로는 11장과 12장에서 다룬다. 그림 2-1a에 서울 리전 세 가용 영역의 S3 복제 구조와 같은 리전 무료 읽기, 타 리전 전송 요금의 차이를 그렸다.

---

## 버킷, 객체, 키, Prefix의 구조

노트북 하드디스크나 연구실 리눅스 서버는 폴더 안에 하위 폴더와 파일이 들어가는 계층형 파일시스템을 쓰며 파일 위치가 디렉터리 트리에 기록된다. Amazon S3는 각 파일을 하나의 객체(object)로 저장하고 고유한 문자열 키(key)로 찾는 객체 스토리지(object storage)다. 객체는 FASTQ나 BAM 같은 실제 파일 데이터와 함께 크기, 마지막 수정 시각, ETag, 스토리지 클래스, 사용자 정의 태그 같은 메타데이터(metadata)를 한 묶음으로 보관한다 ([AWS 2026, Working with object metadata](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingMetadata.html)). 객체를 담는 최상위 컨테이너가 버킷(bucket)이며 일반 용도(general purpose) 버킷의 이름은 전 세계 모든 AWS 계정에서 중복될 수 없고 생성 시 고른 리전에 고정된다 ([AWS 2026, General purpose bucket naming rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html)). 가상의 연구실 버킷 `example-lab-wgs` 안에 `cohortA/raw/S01_R1.fastq.gz`라는 키로 파일을 올리면 전체 S3 주소(URI)는 `s3://example-lab-wgs/cohortA/raw/S01_R1.fastq.gz`가 된다. S3 웹 콘솔은 키 앞부분의 공통 문자열인 prefix를 슬래시(`/`) 기준으로 묶어 화면에 표시하므로 `cohortA/`와 `raw/`가 폴더처럼 보인다 ([AWS 2026, Organizing objects in the Amazon S3 console by using folders](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-folders.html)). S3 내부에서는 물리적인 하위 폴더를 따로 만들지 않고 경로 구분자까지 포함한 `cohortA/raw/S01_R1.fastq.gz` 문자열 전체를 하나의 평평한 키로 관리한다. 로컬 디스크에서는 폴더 이름 변경이 메타데이터 한 줄 수정으로 끝나지만 S3에서는 해당 prefix 아래의 모든 객체를 새 키로 복사한 뒤 원래 객체를 삭제해야 하므로 처음부터 과제명과 분석 단계를 반영한 prefix 구조를 미리 정한다. 조직 단위 prefix 규칙과 태그는 20장에서, S3를 리눅스 폴더처럼 연결하는 마운트 도구와 그 제약은 14장에서 다룬다. 그림 2-1b는 가상 S3 주소 하나가 버킷, prefix, 키, FASTQ 리드 데이터와 메타데이터로 나뉘는 구조를 분해한다.

![그림 2-1. AWS 리전과 가용 영역의 S3 복제 구조와 객체 주소 분해](../assets/figures/ch02_fig01_region-az-s3.png)

**그림 2-1. AWS 리전과 가용 영역의 S3 복제 구조와 객체 주소 분해.** (a) 한 AWS 계정 안에서 서울 리전(`ap-northeast-2`)의 S3 버킷은 FASTQ 객체를 세 개 이상 가용 영역에 자동 복제한다. 같은 서울 리전의 EC2 서버는 전송 요금 0달러로 읽고 미국 버지니아 북부(`us-east-1`)로 3,000 GB를 전송하면 GB당 0.08달러씩 240달러가 청구된다. (b) 가상의 주소 `s3://example-lab-wgs/cohortA/raw/S01_R1.fastq.gz`는 버킷 이름, prefix, 전체 객체 키로 나뉘며 각 객체는 실제 FASTQ 리드 데이터와 크기, ETag, 체크섬, 스토리지 클래스 같은 메타데이터를 함께 담는다. 버킷과 파일 이름은 가상의 예다.

S3 객체는 한 번 저장하면 파일 중간의 일부 바이트만 골라 수정할 수 없는 불변(immutable) 단위로 작동한다. 50 GB짜리 VCF 파일의 헤더 한 줄만 고치거나 로그 파일 끝에 한 줄을 덧붙이려면 로컬 디스크에서 파일을 수정한 뒤 같은 키로 전체 객체를 다시 올리며 버전 관리를 켜지 않은 버킷에서는 새 객체가 기존 객체를 대체한다 ([AWS 2026, Uploading objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html)). `samtools sort`처럼 임시 파일을 초당 수천 번씩 읽고 덮어쓰는 계산 작업은 4장의 EBS 볼륨이나 instance store에서 처리하고 생성 뒤 읽기 위주로 오래 보관할 원본 FASTQ, 완성된 CRAM과 VCF, 참조 유전체를 S3에 둔다. `S3 Standard`, `S3 Intelligent-Tiering`, `S3 Standard-IA`, Glacier 계열 같은 다중 가용 영역 클래스는 객체를 한 리전 안의 최소 세 개 가용 영역에 있는 여러 저장 장치에 자동 분산 저장해 연간 99.999999999%(9가 11개 이어지는 11 nines)의 내구성(durability)을 목표로 설계되었다 ([AWS 2026, Data protection in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DataDurability.html)). 이 수치는 객체 1,000만 개를 10,000년 동안 보관할 때 평균 1개 정도만 손실될 확률에 해당하며 한 가용 영역의 데이터센터에 장애가 생겨도 다른 가용 영역의 복제본으로 원본 데이터를 지킨다. 내구성은 저장 장치나 데이터센터 고장으로부터 파일을 보호하는 지표이므로 사람이 실수로 객체를 지우거나 덮어쓰는 사고는 다음 절의 버전 관리와 5장의 권한 정책으로 막는다. 일반 용도 버킷 이름은 3~63자의 영문 소문자, 숫자, 마침표(`.`), 붙임표(`-`)만 허용되며 영문 소문자나 숫자로 시작하고 끝나야 하고 다른 AWS 계정과의 이름 충돌을 피하려면 연구실 약어, 과제명, 리전 코드를 조합해 짓는다. 객체 키 길이는 prefix를 모두 포함해 UTF-8 인코딩 기준 최대 1,024바이트이고 대소문자를 구분한다 ([AWS 2026, Naming Amazon S3 objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-keys.html)). 단일 객체 크기는 0바이트부터 multipart upload 기준 최대 50 TB(48.8 TiB)까지 지원하며 표 2-1에 S3 버킷과 객체의 주요 규칙과 한도를 정리했다 ([AWS 2026, Amazon S3 multipart upload limits](https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html)).

**표 2-1. Amazon S3 버킷과 객체의 주요 규칙과 한도.** 일반 용도(general purpose) 버킷의 2026년 12월 공식 문서 기준이다.

| 항목 | 기준과 한도 | 유전체 분석에서의 의미 |
|---|---|---|
| 버킷 이름 | 3~63자, 영문 소문자, 숫자, `.`, `-`만 허용, 전 세계 고유 | `example-lab-wgs-apne2`처럼 연구실과 리전을 조합해 충돌 방지 |
| 버킷 리전 | 생성 시 1개 리전 고정, 생성 후 변경 불가 | 입력 데이터와 분석 서버가 있는 리전에 맞춰 생성 |
| 객체 키 길이 | UTF-8 기준 최대 1,024바이트(prefix 포함), 대소문자 구분 | `cohortA/raw/S01_R1.fastq.gz` 전체 경로 길이에 적용 |
| 단일 PUT 업로드 | 1회 요청 최대 5 GB | 5 GB를 넘는 FASTQ, BAM은 multipart upload 필수 |
| 단일 객체 최대 크기 | 0바이트~50 TB(48.8 TiB, multipart upload 기준) | 대형 코호트 CRAM, VCF, 압축 아카이브도 단일 객체로 저장 |
| 다중 AZ 내구성 | 연간 99.999999999%(최소 3개 AZ 분산 저장) | 디스크 고장이나 단일 데이터센터 장애로부터 원본 데이터 보호 |
| 객체 수정 방식 | 불변(부분 수정 불가, 같은 키로 전체 재업로드) | 반복 쓰기 중간 파일은 EBS나 instance store에서 처리(4장) |

---

## S3 파일 전송과 버전 관리

S3 웹 콘솔은 파일 몇 개를 확인하거나 버킷 설정을 점검할 때 편리하지만 수십 개 샘플의 FASTQ와 BAM을 옮길 때는 AWS CLI의 고수준 `aws s3` 명령을 쓴다 ([AWS 2026, Using high-level (s3) commands in the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-services-s3-commands.html)). `aws s3 ls`는 버킷이나 특정 prefix 아래의 객체 목록을 출력하며 `--human-readable`과 `--summarize` 옵션을 붙이면 바이트 숫자를 GiB 단위로 읽기 쉽게 바꾸고 전체 객체 수와 합계 용량까지 함께 출력한다 ([AWS 2026, aws s3 ls](https://docs.aws.amazon.com/cli/latest/reference/s3/ls.html)). `aws s3 cp`는 로컬 디스크와 S3 사이, 또는 서로 다른 S3 경로 사이에서 파일 하나를 복사하고 `--recursive` 옵션을 붙이면 하위 prefix 전체를 한꺼번에 복사한다 ([AWS 2026, aws s3 cp](https://docs.aws.amazon.com/cli/latest/reference/s3/cp.html)). `aws s3 sync`는 출발지와 목적지의 파일 이름, 크기, 수정 시각을 비교해 새로 생겼거나 바뀐 파일만 골라 전송하므로 30명분 FASTQ 가운데 10명분이 먼저 올라간 뒤 나머지를 이어 올릴 때 중복 전송을 피할 수 있다 ([AWS 2026, aws s3 sync](https://docs.aws.amazon.com/cli/latest/reference/s3/sync.html)). `aws s3 sync`에 `--delete` 옵션을 붙이면 출발지에 없는 객체가 목적지에서도 지워지고 `aws s3 rm --recursive`는 지정한 prefix 아래의 모든 객체를 삭제한다 ([AWS 2026, aws s3 rm](https://docs.aws.amazon.com/cli/latest/reference/s3/rm.html)). 대량 동기화나 삭제 명령을 실행하기 전에는 반드시 `--dryrun` 옵션을 먼저 붙여 실제로 복사되거나 삭제될 객체 목록을 화면에서 확인한다. 아래 예제는 가상의 연구실 버킷 `s3://example-lab-wgs`에서 목록 조회, 단일 파일 업로드, 증분 동기화 미리 보기, 임시 폴더 삭제 미리 보기를 순서대로 제시한다. 실제 작업에서는 `example-lab-wgs`를 자기 연구실의 버킷 이름으로 바꾸고 5장에서 다룰 최소 권한 자격 증명이 설정된 터미널에서 실행한다.

```bash
# 1. 특정 prefix 아래의 객체 목록과 전체 용량 확인
aws s3 ls s3://example-lab-wgs/cohortA/raw/ --human-readable --summarize

# 2. 단일 FASTQ 업로드 (8 MB 이상이면 자동으로 multipart upload 사용)
aws s3 cp ./S01_R1.fastq.gz s3://example-lab-wgs/cohortA/raw/S01_R1.fastq.gz

# 3. 로컬 폴더와 S3 prefix 증분 동기화 미리 보기 (--dryrun 제거 시 실제 전송)
aws s3 sync ./raw_fastq/ s3://example-lab-wgs/cohortA/raw/ --dryrun

# 4. 임시 prefix 삭제 전 대상 객체 먼저 확인 (--dryrun 제거 시 실제 삭제)
aws s3 rm s3://example-lab-wgs/cohortA/tmp/ --recursive --dryrun
```

단일 PUT 요청으로 S3에 올릴 수 있는 객체는 최대 5 GB여서 50 GB짜리 FASTQ나 100 GB BAM을 단일 요청으로 올리면 오류가 발생한다 ([AWS 2026, Uploading objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html)). AWS는 100 MB 이상 파일에 multipart upload 사용을 권하며 이 방식은 파일 하나를 5 MiB에서 5 GiB 사이의 조각 최대 10,000개로 나누어 병렬 전송한 뒤 마지막에 하나의 객체로 합쳐 최대 50 TB(48.8 TiB) 객체까지 올릴 수 있게 한다 ([AWS 2026, Uploading and copying objects using multipart upload in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html); [AWS 2026, Amazon S3 multipart upload limits](https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html)). AWS CLI의 `aws s3 cp`와 `aws s3 sync`는 기본 설정에서 파일 크기가 `multipart_threshold`인 8 MB를 넘으면 자동으로 8 MB 단위(`multipart_chunksize`) multipart upload로 전환한다 ([AWS 2026, AWS CLI S3 Configuration](https://docs.aws.amazon.com/cli/latest/topic/s3-config.html)). 전송 도중 네트워크가 끊기거나 터미널을 강제 종료하면 이미 올라간 조각들이 미완료 multipart upload 상태로 버킷에 누적되어 저장 요금이 청구되므로 일정 기간이 지난 미완료 조각을 자동으로 정리하는 lifecycle 규칙을 함께 둔다(규칙 설정은 23장에서 다룬다). 대용량 유전체 파일을 전송한 뒤에는 네트워크 구간에서 비트가 손상되지 않았는지 체크섬으로 무결성을 검증한다. S3는 기본 체크섬 알고리즘으로 `CRC64NVME`를 사용하며 `CRC32`, `CRC32C`, `SHA1`, `SHA256`도 지원해 업로드와 다운로드 과정에서 파일 변조나 손상을 검출한다 ([AWS 2026, Checking object integrity in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/checking-object-integrity.html)). SSE-S3 기본 암호화로 단일 PUT 업로드한 객체의 ETag는 파일 전체의 MD5 해시와 같지만 SSE-KMS나 SSE-C로 암호화했거나 multipart upload로 올린 객체의 ETag는 로컬 `md5sum` 출력과 일치하지 않으므로 무결성 검증에는 ETag 대신 S3 체크섬 기능(`--checksum-algorithm SHA256` 등)을 쓴다 ([AWS 2026, Amazon S3 API Object](https://docs.aws.amazon.com/AmazonS3/latest/API/API_Object.html)). 실수로 같은 키에 다른 FASTQ를 덮어쓰거나 `aws s3 rm`으로 원본을 지우는 사고에 대비하려면 버킷의 S3 Versioning(버전 관리)을 켤 수 있다 ([AWS 2026, Retaining multiple versions of objects with S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)). 새 버킷은 기본값이 버전 관리 꺼짐(unversioned) 상태이며 버전 관리를 켜면 같은 키로 파일을 다시 올려도 이전 버전에 고유한 버전 ID를 붙여 보존하고 일반 삭제 명령을 내려도 파일을 영구 삭제하지 않고 delete marker를 추가해 숨길 뿐이어서 이전 버전을 복구할 수 있다. 한 번 버전 관리를 켠 버킷은 완전히 끌 수 없고 일시 중지(suspended) 상태만 선택할 수 있으며 현재 버전과 모든 이전 버전(noncurrent version)에 각각 전체 크기의 저장 요금이 청구되므로 원본 FASTQ처럼 보호가 꼭 필요한 버킷에만 켜고 오래된 이전 버전은 23장의 lifecycle 규칙으로 만료시킨다 ([AWS 2026, Deleting object versions from a versioning-enabled bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DeletingObjectVersions.html)). 애니메이션 2-1에 100 GB WGS FASTQ가 여섯 조각으로 나뉘어 `CRC64NVME` 체크섬 검증을 거쳐 S3에 합쳐지고 세 가용 영역에 복제된 뒤 한 가용 영역 장애 중에도 EC2 읽기가 이어지는 과정을 담았다.

<iframe src="../assets/animations/ch02-s3-multipart-az.html" title="100 GB FASTQ의 multipart upload, 체크섬 검증, 3개 가용 영역 복제와 장애 대응" loading="lazy" style="display:block;width:100%;height:544px;margin:1.5em 0 1em;border:0">

![100 GB FASTQ의 multipart upload, 체크섬 검증, 3개 가용 영역 복제와 장애 대응](../assets/animations/ch02-s3-multipart-az.png)

</iframe>

**애니메이션 2-1. 100 GB FASTQ의 multipart upload, 체크섬 검증, 3개 가용 영역 복제와 장애 대응.** 100 GB WGS FASTQ가 여섯 조각으로 나뉘어 `CRC64NVME` 체크섬 검증을 통과한 뒤 S3 단일 객체로 합쳐지고 서울 리전의 세 가용 영역(`ap-northeast-2a`, `b`, `c`)에 자동 복제된다. EC2 정렬 서버가 FASTQ를 읽는 도중 `ap-northeast-2b`에 장애가 발생해도 나머지 두 가용 영역의 복제본으로 읽기가 중단 없이 완료된다. 버킷과 파일 이름은 가상의 예다.

---

## S3 스토리지 클래스와 비용 계산

S3는 같은 버킷 안에서도 객체마다 서로 다른 S3 스토리지 클래스를 지정할 수 있고 클래스에 따라 월 저장 요금, 데이터를 꺼내는 요금(retrieval fee), 최소 보관 기간, 읽기까지 걸리는 시간이 달라진다 ([AWS 2026, Understanding and managing Amazon S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)). 기본 클래스인 `S3 Standard`는 꺼내는 요금과 최소 보관 기간이 없으며 요청 즉시 밀리초 단위로 읽을 수 있다. `S3 Standard-IA`와 Glacier 계열은 저장 요금이 `S3 Standard`보다 낮은 대신 데이터를 꺼낼 때 GB당 요금을 받고 정해진 최소 보관 기간(`Standard-IA` 30일, `Glacier Instant Retrieval`과 `Glacier Flexible Retrieval` 90일, `Glacier Deep Archive` 180일)보다 일찍 지워도 남은 일수만큼 저장 요금을 일할 계산해 청구한다. `S3 Standard-IA`와 `Glacier Instant Retrieval`은 밀리초 안에 바로 읽을 수 있고 `Glacier Flexible Retrieval`과 `Glacier Deep Archive`는 아카이브 상태여서 먼저 복원 요청을 보내고 대기 시간이 지난 뒤에야 읽을 수 있다 ([AWS 2026, Understanding archive retrieval options](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects-retrieval-options.html)). `S3 Intelligent-Tiering`은 객체마다 마지막으로 읽은 날을 추적해 30일 동안 읽지 않으면 저빈도 접근(Infrequent Access), 90일 동안 읽지 않으면 아카이브 즉시 접근(Archive Instant Access) 구간으로 자동 이동시킨다 ([AWS 2026, How S3 Intelligent-Tiering works](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-overview.html)). 객체를 다시 읽으면 즉시 빈번 접근(Frequent Access) 구간으로 돌아오며 꺼내는 요금과 최소 보관 기간이 없는 대신 128 KB 이상 객체 1,000개당 월 0.0025달러의 모니터링 요금을 낸다. 한 가용 영역에만 저장하는 One Zone 계열(`S3 One Zone-IA`, `S3 Express One Zone`)은 다중 가용 영역 내구성을 포기하는 대신 비용이나 지연 시간을 줄이는 특수 용도이므로 원본 유전체 데이터 보관에서는 다중 가용 영역 6개 클래스를 먼저 비교한다. 표 2-2에 2026년 12월 `us-east-1` 가격 기준으로 6개 S3 스토리지 클래스의 저장 요금, 꺼내는 요금, 최소 보관 기간, 읽기 대기 시간을 정리했다 ([AWS 2026, Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)).

**표 2-2. S3 스토리지 클래스의 요금과 제한.** 2026년 12월 `us-east-1` 가격이며 API 요청 요금과 `S3 Intelligent-Tiering` 모니터링 요금(1,000개당 월 0.0025달러)은 뺐다. 저장 요금은 GB당 월 요금이고 0.023달러는 첫 50 TB 구간의 값이다. Glacier의 꺼내는 요금과 시간은 Standard 복원 기준이며 한 가용 영역에만 저장하는 One Zone 계열은 뺐다.

| 클래스 | 저장 요금(GB당 월) | 꺼내는 요금(GB당) | 최소 보관 기간 | 읽기까지 걸리는 시간 |
|---|---|---|---|---|
| `S3 Standard` | 0.023달러 | 없음 | 없음 | 밀리초 |
| `S3 Intelligent-Tiering` | 0.023, 0.0125, 0.004달러 | 없음 | 없음 | 밀리초 |
| `S3 Standard-IA` | 0.0125달러 | 0.01달러 | 30일 | 밀리초 |
| `S3 Glacier Instant Retrieval` | 0.004달러 | 0.03달러 | 90일 | 밀리초 |
| `S3 Glacier Flexible Retrieval` | 0.0036달러 | 0.01달러 | 90일 | 3~5시간 |
| `S3 Glacier Deep Archive` | 0.00099달러 | 0.02달러 | 180일 | 보통 12시간 이내 |

저장 단가만 보고 저렴한 클래스를 고르면 데이터를 자주 읽는 연구 단계에서 전체 비용이 더 커질 수 있다. WGS FASTQ 1,000 GB를 `us-east-1`의 `S3 Standard`에 두면 한 달에 몇 번을 읽어도 꺼내는 요금 없이 월 저장 요금 23.00달러만 낸다. 같은 1,000 GB를 `S3 Standard-IA`에 두면 월 저장 요금은 12.50달러지만 전체를 한 번 읽을 때 10.00달러를 더 내므로 한 달에 1회 전부 읽으면 22.50달러로 `S3 Standard`와 비슷하고 2회 읽으면 32.50달러로 더 비싸진다. `S3 Glacier Instant Retrieval`은 월 저장 요금이 4.00달러로 낮지만 전체를 한 번 꺼내는 요금이 30.00달러여서 한 달에 한 번만 전부 읽어도 34.00달러가 든다. `S3 Glacier Deep Archive`의 월 저장 요금은 0.99달러지만 Standard 방식으로 전체를 한 번 꺼내는 요금은 20.00달러이고 보통 12시간 이내에 복원이 끝나며 더 느린 Bulk 방식은 2.50달러에 보통 48시간 이내에 끝난다. 아카이브 객체를 복원해 두는 기간에는 임시 사본의 저장 요금도 별도로 청구된다 ([AWS 2026, Restoring an archived object](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects.html)). 12개월 누적 비용으로 넓혀 보면 차이는 더 뚜렷해져 1,000 GB를 1년 동안 한 번도 읽지 않고 보관만 하면 `S3 Standard` 276.00달러, `S3 Standard-IA` 150.00달러, `S3 Glacier Deep Archive` 11.88달러로 23배 이상 벌어진다. 같은 1,000 GB를 분기마다 1회씩 1년에 총 4회 전부 읽으면(Standard 복원 기준, 임시 사본 보관료 제외) `S3 Standard`는 276.00달러 그대로 유지되고 `S3 Standard-IA`는 190.00달러, `S3 Glacier Deep Archive`는 꺼내는 요금 80.00달러가 더해져 91.88달러가 된다. 정렬과 QC, 재분석이 이어지는 진행 중 데이터는 `S3 Standard`에 두고 다음 읽기 시기를 예상하기 어려운 공유 코호트는 `S3 Intelligent-Tiering`을 쓰며 논문 출판이 끝나 거의 읽지 않는 원본 FASTQ는 Glacier 계열로 옮긴다. 크기가 128 KB보다 작은 객체는 `S3 Standard-IA`와 `S3 Glacier Instant Retrieval`에서 모두 128 KB로 계산하고 `S3 Intelligent-Tiering`에서는 자동 이동과 모니터링 대상에서 제외되며 `S3 Glacier Flexible Retrieval`과 `S3 Glacier Deep Archive`는 객체마다 40 KB의 메타데이터 저장 요금을 더 받으므로 작은 로그 파일이 많으면 먼저 `tar.gz`로 묶어 올린다. 그림 2-2는 1,000 GB FASTQ 기준 6개 클래스의 월 보관료, 꺼내는 요금, 최소 보관 기간과 12개월 누적 비용을 비교하며 정한 기간이 지난 객체를 자동으로 다른 클래스로 옮기는 lifecycle 규칙과 1 PB 규모 계산은 23장에서 다룬다. 애니메이션 2-2는 1,000 GB WGS FASTQ를 12개월 동안 `S3 Standard`, `S3 Standard-IA`, `S3 Glacier Deep Archive`로 단계별 전환할 때의 누적 비용 변화와 11월 재분석 요청 시 즉시 읽기와 12시간 복원의 차이를 대조한다.

![그림 2-2. WGS FASTQ 1,000 GB 기준 S3 스토리지 클래스별 비용과 12개월 누적 비교](../assets/figures/ch02_fig02_storage-classes.png)

**그림 2-2. WGS FASTQ 1,000 GB 기준 S3 스토리지 클래스별 비용과 12개월 누적 비교.** (a) 2026년 12월 `us-east-1` 가격 기준으로 6개 S3 스토리지 클래스의 월 보관료(초록 막대), 전체 1회 꺼내기 요금(빨강 막대, Glacier는 Standard 복원 기준), 최소 보관 기간(30, 90, 180일 띠), 읽기 대기 시간을 나란히 비교했다. `S3 Intelligent-Tiering`의 월 보관료는 접근 빈도에 따라 4.00~23.00달러 사이에서 자동 조정된다. (b) 1,000 GB를 12개월간 0회 읽었을 때(왼쪽)와 분기별 4회 전체 읽었을 때(오른쪽, 임시 사본 보관료와 API 요청 요금 제외)의 누적 비용 추이다.

<iframe src="../assets/animations/ch02-s3-storage-lifecycle.html" title="1,000 GB FASTQ의 12개월 S3 스토리지 클래스 전환과 재분석 복원 비용 비교" loading="lazy" style="display:block;width:100%;height:577px;margin:1.5em 0 1em;border:0">

![1,000 GB FASTQ의 12개월 S3 스토리지 클래스 전환과 재분석 복원 비용 비교](../assets/animations/ch02-s3-storage-lifecycle.png)

</iframe>

**애니메이션 2-2. 1,000 GB FASTQ의 12개월 S3 스토리지 클래스 전환과 재분석 복원 비용 비교.** 1,000 GB WGS FASTQ 코호트가 12개월 동안 `S3 Standard`(1~3개월, 월 23.00달러), `S3 Standard-IA`(4~6개월, 월 12.50달러), `S3 Glacier Deep Archive`(7~12개월, 월 0.99달러)로 이동하며 월 보관료가 내려간다. 11월에 리뷰어 재분석 요청이 도착하면 `S3 Standard`의 즉시 읽기(0달러)와 `S3 Glacier Deep Archive`의 12시간 복원 및 20.00달러 꺼내기 요금을 대조한다. 2026년 12월 `us-east-1` 단가 기준이며 임시 사본 보관료와 API 요청 요금은 제외했다.

---

## 요청 요금, 데이터 전송, 기본 보안 설정

S3 청구서에는 저장 용량(GB)과 스토리지 클래스별 복원 요금 외에도 API 요청 요금과 데이터 전송 요금이 별도 항목으로 누적된다 ([AWS 2026, Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)). `us-east-1`의 `S3 Standard`에서 `PUT`, `COPY`, `POST`, `LIST` 요청은 1,000건당 0.005달러이고 `GET`과 `SELECT` 같은 읽기 요청은 1,000건당 0.0004달러이며 `DELETE`와 `CANCEL` 요청은 무료다. 서울 리전(`ap-northeast-2`)의 `S3 Standard`는 저장 요금이 첫 50 TB 구간 GB당 월 0.025달러이고 `PUT`, `COPY`, `POST`, `LIST` 요청이 1,000건당 0.0045달러, `GET` 요청이 1,000건당 0.00035달러로 리전마다 단가가 조금씩 다르다. `S3 Standard-IA`와 `S3 Glacier Instant Retrieval`은 쓰기와 목록 조회(`PUT`, `LIST`) 단가가 `us-east-1` 기준 1,000건당 각각 0.01달러와 0.02달러로 `S3 Standard`의 2배에서 4배에 이르며 `S3 Glacier Deep Archive`의 쓰기와 전환 요청은 1,000건당 0.05달러다. 10 KB짜리 QC 보고서와 작은 중간 파일 100,000개(전체 용량 1 GB)를 낱개로 올리면 `us-east-1` `S3 Standard` 월 보관료는 0.023달러에 불과하지만 `PUT` 요청 요금만 0.50달러가 나오고 같은 100,000개 파일을 `S3 Glacier Deep Archive`로 올리면 요청 요금 5.00달러와 객체당 40 KB씩 총 4 GB의 메타데이터 저장 요금이 함께 청구된다. 같은 파일 100,000개를 하나의 `tar.gz` 묶음(1 GB)으로 압축해 올리면 multipart upload 조각 약 130건의 요청 요금(0.001달러 미만)으로 줄어드므로 작은 파일이 대량으로 생기는 파이프라인은 묶어서 저장한다. 데이터 전송 방향에 따른 요금 차이도 크다. 인터넷에서 S3로 파일을 올리는 반입(Data Transfer IN)과 같은 리전의 S3에서 EC2로 읽는 내부 전송은 무료지만 다른 리전으로 보내는 전송(`ap-northeast-2`에서 `us-east-1`은 GB당 0.08달러, `us-east-1`에서 `ap-northeast-2`는 GB당 0.02달러)과 인터넷으로 내려받는 반출(월 100 GB 무료 초과분 첫 10 TB 구간 서울 GB당 0.126달러, `us-east-1` GB당 0.09달러)에는 GB당 요금이 붙는다. 표 2-3에 저장 용량 외에 S3 청구서에 반영되는 요청 요금과 데이터 전송 요금을 정리했다.

**표 2-3. S3 요청 요금과 데이터 전송 요금.** 2026년 12월 AWS 공식 가격 기준이며 API 요청 단가는 `us-east-1`을 기준으로 적었다.

| 구분 | 세부 항목 | 요금 기준 | 실무 주의 사항 |
|---|---|---|---|
| API 요청(`S3 Standard`) | `PUT`, `COPY`, `POST`, `LIST` | 1,000건당 0.005달러 | 작은 파일 10만 개 낱개 업로드 시 0.50달러 발생 |
| API 요청(`S3 Standard`) | `GET`, `SELECT` 및 기타 읽기 | 1,000건당 0.0004달러 | `LIST`가 `GET`보다 12.5배 비싸므로 불필요한 목록 조회 최소화 |
| API 요청(저빈도, 아카이브) | `Standard-IA` / `Glacier Instant` / `Deep Archive` 쓰기 | 1,000건당 0.01 / 0.02 / 0.05달러 | 작은 파일은 `tar.gz`로 묶은 뒤 저장하거나 전환 |
| API 요청(삭제) | `DELETE`, `CANCEL` | 무료 | 최소 보관 기간 이전 삭제 시 조기 삭제 보관료 별도 부과 |
| 데이터 전송(반입) | 인터넷에서 S3 업로드 | 무료 | 시퀀싱 센터나 연구실 서버에서 올릴 때 전송료 없음 |
| 데이터 전송(같은 리전) | 같은 리전 S3와 EC2 간 전송 | 무료 | 저장 버킷과 계산 서버의 리전 일치 필수 |
| 데이터 전송(다른 리전) | `ap-northeast-2` → `us-east-1` (`us-east-1` → `ap-northeast-2`) | GB당 0.08달러(0.02달러) | 3,000 GB 서울→버지니아 전송 시 240달러 발생 |
| 데이터 전송(인터넷 반출) | S3에서 외부 다운로드(월 100 GB 초과, 첫 10 TB) | 서울 GB당 0.126달러(`us-east-1` 0.09달러) | 대용량 FASTQ, BAM은 내려받지 않고 AWS 안에서 분석 |

유전체 데이터에는 개인 식별 위험이 따르므로 S3에 파일을 올리는 시점부터 기본 보안 설정이 어떻게 작동하는지 확인한다. AWS는 2023년 1월 5일부터 모든 S3 버킷에 업로드되는 신규 객체에 Amazon S3 관리형 키를 쓰는 서버 측 암호화(`SSE-S3`, AES-256)를 추가 비용과 성능 저하 없이 기본 적용하고 있다 ([AWS 2026, Protecting data with server-side encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/serv-side-encryption.html)). 사용자가 별도 암호화 옵션을 적지 않아도 파일이 저장 장치에 기록될 때 자동 암호화되고 권한 있는 주체가 읽을 때 자동 복호화된다. 기관의 감사 규정이나 암호화 키 교체 주기를 직접 통제해야 하는 임상 코호트에서는 AWS KMS 키를 쓰는 `SSE-KMS`를 선택할 수 있으며 KMS 키 정책과 CloudTrail 접근 로그는 19장에서 자세히 다룬다. 공개 노출을 막는 안전장치도 새 버킷에 기본으로 켜져 있다. AWS는 새로 생성하는 모든 S3 버킷에 S3 Block Public Access의 네 가지 차단 설정을 기본 활성화하고 객체 소유권(Object Ownership)을 Bucket owner enforced로 지정해 오래된 접근 제어 목록(ACL)을 비활성화한다 ([AWS 2026, Blocking public access to your Amazon S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html); [AWS 2026, Controlling ownership of objects and disabling ACLs for your bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html)). 이 기본 설정 덕분에 버킷 정책이나 ACL을 실수로 느슨하게 변경하더라도 외부 인터넷 사용자가 연구실 FASTQ 버킷을 열어 보는 사고를 일차적으로 차단한다. 공개 참조 데이터 배포처럼 외부 공개가 꼭 필요한 특수 버킷을 제외하면 연구실 버킷에서는 Block Public Access 네 가지 설정을 모두 켠 상태로 유지한다. 계정 안의 연구원이나 분석 서버에 버킷별 읽기, 쓰기, 삭제 범위를 세밀하게 나누어 주는 IAM 정책과 IAM Role 설정은 5장에서, S3에 올려 둔 데이터를 읽어 정렬을 수행할 EC2 가상 서버는 다음 3장에서 다룬다.
