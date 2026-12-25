# 23장. 대규모 스토리지와 자원 낭비의 진단 - 1PB WGS 운영 사례

논문을 투고하고 EC2 인스턴스를 모두 종료했는데도 S3 버킷의 실제 점유 저장량이 거의 줄지 않는 일이 자주 생긴다. 버킷 안에는 joint genotyping에 쓴 중간 데이터베이스가 그대로 들어 있고 납품을 받다가 끊긴 업로드의 조각도 숨어 있다. 객체 목록을 뽑아 크기를 더한 합계보다 버킷 지표에 잡히는 실제 점유 저장량이 더 크게 나온다. 컴퓨팅 자원은 인스턴스를 종료하면 즉시 해제되지만 스토리지와 로그 그룹은 삭제 규칙을 정해 두기 전까지 계속 공간을 차지한다. 약 1PB 규모의 코호트를 모두 S3 Standard에 쌓아 두고 관리하지 않으면 활성 저장 공간이 불필요하게 비대해지고 후속 작업의 목록 조회와 데이터 이동까지 느려진다. 대규모 프로젝트에서 자원이 어디서 새는지 찾으려면 저장 용량, 객체 수와 API 요청, 인스턴스 크기와 재실행, 네트워크 전송 경로, 로그 보관 기간의 다섯 갈래로 나누어 점검한다. 11,238명의 WGS를 분석한 공개 연구의 실제 파일 용량과 파일 수를 기준으로 각 단계의 자원 낭비 원인을 짚어 본다. 먼저 파일 구성과 보이지 않는 multipart 조각을 확인한 뒤 prefix별 lifecycle 규칙, 작은 객체 묶기, 작업 재개 설계, VPC 내부 경로 구성을 차례로 적용한다. 끝으로 1PB 데이터를 계층별로 재배치해 활성 표준 스토리지 점유를 크게 줄이는 절차와 사용량 지표에서 이상 신호를 읽는 방법을 정리한다.

---

## 1PB WGS 프로젝트의 파일 구성

일본의 한 연구에서 기관 서버, 대학 슈퍼컴퓨터, 학술 클라우드, AWS를 함께 써서 11,238명의 WGS를 정렬부터 변이 annotation까지 분석했을 때 단계별 입력과 결과 파일은 모두 1,046.8 TB였다 ([Nagasaki et al. 2023, Human Genome Variation](https://doi.org/10.1038/s41439-023-00231-2)). 그림 23-1은 이 용량을 파일 종류별로 나눈 결과를 보인다. FASTQ가 480.2 TB로 가장 크고 CRAM이 240.4 TB, 샘플별 gVCF가 123.5 TB다. 샘플별 gVCF를 모아 만든 GenomicsDB는 186.8 TB로 gVCF보다 크다. 최종 결과인 코호트 VCF는 변이 품질 점수를 계산하기 전과 후의 파일을 합쳐 15.8 TB이고 annotation을 단 TSV는 0.1 TB다. 최종 결과는 전체의 1.5%다. 한 사람당 FASTQ가 약 44 GB, CRAM이 약 22 GB이고 모든 단계를 더하면 약 95 GB다. 같은 구성이라면 1,000명은 약 93 TB이고 1PB는 약 11,000명 규모다. 이 합계에는 정렬 도중에 생겼다가 지워진 BAM과 임시 파일이 없으므로 분석이 진행되는 동안의 최대 용량은 더 클 수 있다. 한 사람의 용량은 시퀀싱 깊이와 염기 품질값을 저장하는 방식에 따라 달라지므로 자기 프로젝트의 파일 몇 개를 재서 다시 계산한다.

![11,238명 WGS 분석의 파일 종류별 용량과 파일 수](../assets/figures/ch23_fig01_files-in-1pb.png)

**그림 23-1. 11,238명 WGS 분석의 파일 구성.** (a) 파일 종류별 용량. 사각형의 넓이가 용량에 비례한다. 회색은 원본, 연한 파란색은 다시 쓰는 처리 결과, 남색은 최종 결과이고 붉은색은 joint genotyping이 끝나면 다시 쓰지 않는 중간 파일이다. 사각형 안에는 파일의 내용을 단순하게 그렸다. FASTQ의 회색 막대는 염기 품질값, CRAM의 짙은 막대는 리드를 정렬한 참조 유전체, 흰 막대는 리드다. (b) 파일 종류별 파일 수. 가로축은 로그 눈금이다. 자료: Nagasaki et al. 2023.

FASTQ는 정렬이 끝나면 정렬 방법이나 참조 유전체를 바꿀 때에야 다시 읽는다. CRAM은 새로운 variant caller를 시험하거나 특정 영역의 리드를 확인할 때 읽고 gVCF는 샘플을 더해 joint genotyping을 다시 할 때 읽는다. GenomicsDB는 GATK가 joint genotyping을 하려고 유전체 구간별로 gVCF를 모아 만든 데이터베이스이며 gVCF가 있으면 다시 만들 수 있다. 코호트 VCF와 TSV는 논문을 쓰는 동안 계속 읽는다. 버킷에 생애주기 규칙을 정해 두지 않으면 접근 빈도가 전혀 다른 다섯 종류의 파일이 모두 활성 표준 계층인 S3 Standard에 함께 쌓인다. 파일 수의 분포는 용량 분포와 크게 다르다. GenomicsDB의 용량은 전체의 17.8%이지만 파일 수는 28,269,278개로 전체의 98.9%를 차지한다. 용량은 버킷의 실제 점유 저장량과 네트워크 전송 시간을 좌우하고 파일 수는 S3 API 요청 횟수와 스토리지 클래스 전환 작업 수를 좌우한다. 대규모 유전체 저장소를 운영할 때는 파일별 용량과 함께 파일 수와 재접근 빈도를 같이 따진다.

---

## 완료되지 않은 multipart upload

객체 목록의 합계보다 버킷 지표의 실제 점유 저장량이 크면 완료되지 않은 multipart upload부터 찾는다. 큰 파일을 S3에 올리면 AWS CLI와 콘솔은 파일을 여러 part로 나누어 올리고 모든 part가 도착하면 CompleteMultipartUpload 요청을 보내 객체 하나로 합친다. 이 요청이 도착하지 않으면 S3는 완성된 객체를 만들지 않은 채 이미 받은 part를 별도 영역에 보관하며 업로드를 완료하거나 중단할 때까지 그 용량이 실제 점유 저장량에 포함된다 ([AWS 2026, Uploading and copying objects using multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)). `aws s3 cp`는 시간 초과로 실패하거나 사용자가 취소하면 part를 스스로 정리한다. 프로세스가 `kill`로 종료되거나 서버 전원이 꺼지면 정리 요청을 보내지 못해 part가 버킷에 그대로 쌓인다. AWS CLI는 끊긴 업로드를 이어서 올리지 못하므로 같은 명령을 다시 실행하면 처음 part부터 새로 올린다 ([AWS 2026, Using high-level S3 commands](https://docs.aws.amazon.com/cli/latest/userguide/cli-services-s3-commands.html)). 두 번째 업로드가 성공하면 객체 목록에는 정상 파일 하나만 보이고 첫 번째 업로드의 part는 목록에 나타나지 않지만 실제 점유 저장량은 두 몫을 합친 크기로 유지된다(애니메이션 23-1). 40 GB FASTQ를 절반쯤 올리다 끊긴 업로드가 1,000번 쌓이면 눈에 보이지 않는 미완료 part만으로 20,000 GB의 저장 공간이 점유된다. 이런 미완료 용량은 `aws s3 ls` 결과에 잡히지 않으므로 주기적으로 미완료 업로드 목록을 조회하거나 자동 정리 규칙을 걸어 둔다.

<iframe src="../assets/animations/ch23-incomplete-multipart-upload.html" title="끊긴 multipart upload의 part가 쌓이고 lifecycle rule이 지우는 과정" loading="lazy" style="display:block;width:100%;height:527px;margin:1.5em 0 1em;border:0">

![끊긴 multipart upload의 part가 쌓이고 lifecycle rule이 지우는 과정](../assets/animations/ch23-incomplete-multipart-upload.png)

</iframe>

**애니메이션 23-1. 끊긴 업로드의 part와 lifecycle rule.** FASTQ 파일 하나를 올리다 서버가 꺼져 같은 날 다시 올린 경우다. 객체 목록에는 완성된 파일 하나만 보이지만 첫 업로드의 part 25 GB도 버킷의 실제 점유 저장량에 더해진다. 업로드를 시작한 지 7일이 지나면 lifecycle rule이 첫 업로드를 중단하고 part를 지워 실제 점유 저장량이 40 GB로 돌아온다. 파일 크기와 날짜는 가상의 예이고 part의 수는 줄여서 그렸다.

진행 중인 업로드는 `list-multipart-uploads`로 확인한다. 버킷이 여러 개이면 S3 Storage Lens의 기본 지표에서 `Incomplete multipart upload bytes`를 보고 미완료 용량이 큰 버킷부터 확인한다 ([AWS 2026, S3 Storage Lens metrics glossary](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage_lens_metrics_glossary.html)). 지울 때는 버킷에 `AbortIncompleteMultipartUpload` 규칙을 하나 만든다. 이 규칙은 업로드를 시작한 날부터 정한 일수가 지난 미완료 업로드를 중단하고 part를 지우며 이미 쌓인 업로드에도 적용된다. 완성된 객체는 건드리지 않고 미완료 part를 정리할 때는 최소 보관 기간 제약도 적용되지 않는다 ([AWS 2026, Configuring a bucket lifecycle configuration to delete incomplete multipart uploads](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpu-abort-incomplete-mpu-lifecycle-config.html)). AWS 문서의 예시는 7일이다. 시퀀싱 센터의 납품처럼 업로드 하나가 며칠씩 걸리면 가장 오래 걸리는 업로드보다 긴 기간으로 정한다. 기간을 너무 짧게 잡으면 정상적으로 진행 중인 대용량 업로드가 중간에 중단된다. 버킷에 lifecycle rule이 설정되어 있는지는 AWS Config의 관리형 규칙 [`s3-lifecycle-policy-check`](https://docs.aws.amazon.com/config/latest/developerguide/s3-lifecycle-policy-check.html)로 계정 전체에서 검사할 수 있다.

```bash
# my-lab-wgs는 가상의 버킷 이름이다. 시작 시각, 객체 키, 업로드 ID를 출력한다
aws s3api list-multipart-uploads \
  --bucket my-lab-wgs \
  --query 'Uploads[].[Initiated,Key,UploadId]' \
  --output table
```

---

## 중간 파일의 보관 기간과 lifecycle rule

중간 파일은 분석을 시작할 때 저장 위치와 지울 날짜를 함께 정한다. S3 lifecycle rule은 객체 키의 앞부분(prefix), 태그, 크기로 대상을 고르므로 원본, 중간 파일, 결과를 서로 다른 prefix에 두면 규칙 몇 개로 버킷 전체를 관리할 수 있다. 표 23-1은 그림 23-1의 파일에 적용할 규칙의 예다. GenomicsDB와 정렬 중간 파일은 `intermediate/`에 쓰고 30일 뒤 지운다. FASTQ는 정렬 결과를 확인할 30일을 둔 뒤 S3 Glacier Deep Archive로 옮긴다. CRAM은 S3 Glacier Instant Retrieval로 옮기면 활성 표준 스토리지 점유를 줄이면서 필요할 때 밀리초 단위로 바로 읽을 수 있다. 코호트 VCF와 보고서는 S3 Standard에 둔다. 보관 기간은 재분석 계획과 기관의 자료 보존 규정에 맞게 바꾼다. Nextflow의 작업 폴더를 `intermediate/`에 두었다면 폴더가 지워진 뒤에는 `-resume`으로 이어서 실행할 수 없다 ([Nextflow, Caching and resuming](https://www.nextflow.io/docs/latest/cache-and-resume.html)). 논문 심사 중에 다시 실행할 단계가 있으면 그 단계의 입력 파일을 다른 prefix에 복사하거나 심사가 끝날 때까지 삭제 기한을 늘린다.

**표 23-1. 파일 종류별 lifecycle rule의 예.**

| 파일 | prefix | 규칙 | 다시 읽는 경우 |
|---|---|---|---|
| FASTQ | `raw/fastq/` | 30일 뒤 Glacier Deep Archive | 정렬 방법이나 참조 유전체를 바꿀 때 |
| CRAM | `processed/cram/` | 30일 뒤 Glacier Instant Retrieval | 변이를 다시 찾거나 리드를 확인할 때 |
| gVCF | `processed/gvcf/` | 30일 뒤 Standard-IA | 샘플을 더해 joint genotyping을 다시 할 때 |
| GenomicsDB, 임시 파일 | `intermediate/` | 30일 뒤 삭제 | gVCF에서 다시 만든다 |
| 코호트 VCF, TSV | `results/` | S3 Standard 유지 | 논문을 쓰는 동안 계속 |
| 완료되지 않은 업로드 | 버킷 전체 | 시작 7일 뒤 중단 | 없음 |

```json
{
  "Rules": [
    {
      "ID": "abort-incomplete-uploads",
      "Status": "Enabled",
      "Filter": {"Prefix": ""},
      "AbortIncompleteMultipartUpload": {"DaysAfterInitiation": 7}
    },
    {
      "ID": "delete-intermediate",
      "Status": "Enabled",
      "Filter": {"Prefix": "intermediate/"},
      "Expiration": {"Days": 30},
      "NoncurrentVersionExpiration": {"NoncurrentDays": 7}
    },
    {
      "ID": "archive-fastq",
      "Status": "Enabled",
      "Filter": {"Prefix": "raw/fastq/"},
      "Transitions": [{"Days": 30, "StorageClass": "DEEP_ARCHIVE"}]
    },
    {
      "ID": "move-cram",
      "Status": "Enabled",
      "Filter": {"Prefix": "processed/cram/"},
      "Transitions": [{"Days": 30, "StorageClass": "GLACIER_IR"}]
    },
    {
      "ID": "move-gvcf",
      "Status": "Enabled",
      "Filter": {"Prefix": "processed/gvcf/"},
      "Transitions": [{"Days": 30, "StorageClass": "STANDARD_IA"}]
    }
  ]
}
```

위 내용을 `lifecycle.json`으로 저장하고 `put-bucket-lifecycle-configuration`으로 버킷에 적용한다. 이 명령은 버킷에 이미 있던 lifecycle 설정을 통째로 덮어쓰므로 먼저 `get-bucket-lifecycle-configuration`으로 현재 규칙을 받아 새 파일에 합친다 ([AWS CLI, put-bucket-lifecycle-configuration](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-bucket-lifecycle-configuration.html)). 규칙은 새 객체와 이미 있는 객체에 모두 적용된다. `intermediate/`로 시작하는 결과 파일이 있으면 30일이 지난 것부터 바로 삭제 대상이 되므로 적용하기 전에 그 prefix의 목록을 확인한다. 조건을 채운 객체가 물리적으로 지워지기까지 며칠에서 몇 주가 걸릴 수 있지만 만료 시점부터 활성 객체 목록과 지표에서 제외된다 ([AWS 2026, Setting an S3 Lifecycle configuration on a bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/how-to-set-lifecycle-configuration-intro.html)). 버전 관리를 켠 버킷에서는 `Expiration`이 현재 버전에 delete marker만 더하므로 이전 버전이 버킷 저장 공간을 계속 차지한다 ([AWS 2026, Expiring objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-expire-general-considerations.html)). 예시의 `NoncurrentVersionExpiration`이 7일 뒤 이전 버전까지 지운다. 스토리지 클래스마다 최소 보관 기간도 정해져 있다. Standard-IA는 30일, Glacier Instant Retrieval은 90일, Glacier Deep Archive는 180일이므로 며칠 뒤 지울 단기 중간 파일에는 적합하지 않다 ([AWS 2026, Understanding and managing Amazon S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)). 금방 지울 중간 파일은 S3 Standard에 두었다가 바로 삭제하며 스토리지 클래스를 고르는 원리는 2장에서 설명했다.

```bash
aws s3api get-bucket-lifecycle-configuration --bucket my-lab-wgs
aws s3api put-bucket-lifecycle-configuration \
  --bucket my-lab-wgs \
  --lifecycle-configuration file://lifecycle.json
```

---

## 객체 수와 S3 API 요청 증폭

S3는 저장 용량과 별도로 PUT, COPY, POST, LIST, GET 같은 API 요청 횟수와 prefix 처리 한도에 영향을 받는다. 대용량 CRAM이나 FASTQ처럼 수십 GB짜리 큰 파일 몇만 개를 다룰 때는 전체 용량에 비해 API 요청 수가 작다. 객체 크기가 작아지면 같은 용량을 저장하고 읽는 데 필요한 요청 수가 기하급수적으로 늘어난다. 1 TB 데이터를 100 KB 객체로 잘게 나누면 객체 수가 약 1,074만 개에 이르러 한 번 쓰고 읽는 데만 각각 천만 건이 넘는 API 호출이 발생한다. 같은 1 TB를 100 MB 객체로 묶으면 객체 수가 약 1만 개로 줄어 요청 수가 1,000배 가까이 감소한다. AWS CLI가 100 MB 객체를 기본 8 MB part로 나누어 multipart 업로드하더라도 전체 PUT 요청은 수십만 건 수준에 그쳐 100 KB 조각보다 수십 배 적다 ([AWS CLI, S3 configuration](https://docs.aws.amazon.com/cli/latest/topic/s3-config.html)). 게다가 S3는 prefix마다 초당 PUT 3,500건, GET 5,500건의 기본 요청 처리율을 기준으로 동작하므로 작은 객체 수백만 개를 한 prefix에 몰아 쓰면 요청 지연과 재시도(`503 SlowDown`)가 잦아진다 ([AWS 2026, Best practices design patterns: optimizing Amazon S3 performance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)). 같은 객체를 분석할 때마다 반복해 읽거나 버킷 목록(`LIST`)을 자주 조회하면 요청 증폭은 실행 횟수만큼 더 커진다.

작은 객체가 수천만 개에 이르면 스토리지 클래스를 옮기는 lifecycle 전환 작업 수도 함께 폭증한다. 그림 23-1의 GenomicsDB는 파일이 28,269,278개이지만 유전체 구간별로 압축 파일 하나로 묶으면 3,169개로 줄어 객체 수와 전환 작업 수가 약 8,900배 감소한다. 앞의 11,238명 연구에서도 기관 서버에서 AWS로 보내기 전에 구간별 GenomicsDB를 `tgz` 파일 하나로 묶어 전송했다 ([Nagasaki et al. 2023](https://doi.org/10.1038/s41439-023-00231-2)). 수많은 작은 파일을 개별 전송할 때 생기는 I/O와 네트워크 병목을 피하려고 묶었으며 S3에 저장할 때는 API 요청 수와 메타데이터 관리 부담도 함께 줄어든다. 128 KB보다 작은 객체는 기본 설정에서 S3 lifecycle rule이 Standard-IA나 Glacier 계열 클래스로 전환하지 않는다 ([AWS 2026, Transitioning objects using Amazon S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html)). Standard-IA와 Glacier Instant Retrieval은 객체당 최소 128 KB 용량 단위를 적용하므로 작은 조각을 직접 넣으면 객체 하나가 128 KB로 집계된다 ([AWS 2026, Understanding and managing Amazon S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)). 파이프라인이 생성하는 작은 로그와 중간 조각은 작업이 끝날 때 묶어서 보관하거나 삭제 규칙으로 정리한다. 배열 데이터의 chunk 크기는 조회 지연과 병렬 읽기 효율에도 영향을 주므로 16장의 기준과 함께 정한다. 버킷에서 API 요청 증폭이 일어나고 있는지는 S3 사용 유형 지표에서 `Requests-Tier1`과 `Requests-Tier2`의 호출 건수를 확인하면 알 수 있다. S3 Standard의 `Requests-Tier1`은 PUT, COPY, POST, LIST 요청을, `Requests-Tier2`는 GET과 그 밖의 읽기 요청을 집계한다 ([AWS 2026, Understanding your AWS billing and usage reports for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/aws-usage-report-understand.html)).

---

## 인스턴스 크기 과다 할당과 재실행 낭비

EC2 인스턴스는 작업이 실제로 쓴 CPU와 메모리와 관계없이 할당한 크기와 켜 둔 시간만큼 컴퓨팅 자원을 점유한다. `r7i.8xlarge`는 vCPU 32개와 메모리 256 GiB를 제공하고 `c7i.8xlarge`는 같은 vCPU 32개에 메모리 64 GiB를 제공한다. 실제로 메모리를 50 GiB만 쓰는 작업을 `r7i.8xlarge`에서 실행하면 메모리 206 GiB가 작업 내내 유휴 상태로 묶인다. 반대로 작업이 디스크 I/O를 기다리느라 느리다면 vCPU를 늘려도 실행 시간은 거의 줄지 않고 유휴 코어만 늘어난다. 그래서 전체 샘플을 실행하기 전에 샘플 몇 개로 CPU, 메모리, 디스크 처리량의 실제 사용률을 잰다. CPU 사용률은 CloudWatch의 기본 지표로 수집되고 메모리 사용률은 인스턴스에 CloudWatch agent를 설치해야 기록된다. AWS Compute Optimizer는 이 지표를 분석해 실제 사용량에 맞는 인스턴스 유형을 추천하며 메모리 사용률은 agent나 외부 모니터링 도구의 지표를 연결한 인스턴스에서 반영한다 ([AWS 2026, EC2 instance metrics](https://docs.aws.amazon.com/compute-optimizer/latest/ug/ec2-metrics-analyzed.html)). 인스턴스 패밀리를 고르는 실례는 6장에서, 메모리 크기에 따른 정렬 실패와 격리는 3장에서 다룬다. 작업이 끝난 뒤에는 인스턴스를 종료하고 연결이 끊긴 채 `available` 상태로 방치된 EBS 볼륨까지 함께 정리한다.

실패한 작업을 처음부터 다시 실행하면 이미 끝낸 계산 시간을 그대로 허비하게 된다. 앞의 11,238명 연구에서는 joint genotyping 구간 3,169개 가운데 2,371개를 AWS의 Spot Instance에서 실행했다 ([Nagasaki et al. 2023](https://doi.org/10.1038/s41439-023-00231-2)). 논문의 표에 적힌 작업의 평균 실행 시간은 1,154.7분으로 약 19시간이다. 2,371개 구간 가운데 1,403개는 한 번에 끝났고 968개(40.8%)는 Spot 중단으로 한 번 이상 이어서 실행했다. 전체 구간을 끝내는 데 모두 3,637개의 작업이 필요했고 가장 많이 재개한 구간은 다섯 번이었다. 연구진의 스크립트는 이미 처리한 유전체 영역을 건너뛰고 중단 직전 구간부터 계산을 이어 갔다. 이런 checkpoint 재개 기능이 없으면 평균 19시간짜리 작업이 중단될 때마다 처음부터 다시 계산해야 하므로 총 실행 시간과 클러스터 점유가 몇 배로 불어난다. 작업 단위를 잘게 쪼개고 중단된 지점부터 이어서 실행하도록 설계하면 Spot 중단이 잦은 대규모 코호트에서도 재계산 낭비를 크게 줄일 수 있다. Spot 중단에 대비해 작업을 나누고 재시도하는 방법은 8장에서 다룬다.

---

## 데이터 전송 경로와 로그 보관 관리

같은 240.4 TB CRAM 데이터를 읽더라도 네트워크 경로에 따라 전송 지연, 대역폭 병목, 경유 장비 부담이 크게 달라진다. S3 버킷과 같은 리전의 EC2가 S3 gateway endpoint로 연결하면 트래픽이 AWS 내부 백본을 거쳐 바로 오가므로 별도의 중간 게이트웨이 병목이 없다 ([AWS 2026, Gateway endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)). 데이터가 인터넷이나 다른 리전으로 나가거나 서로 다른 가용 영역(AZ)의 EC2 인스턴스 사이를 오가거나 NAT gateway를 경유하면 불필요한 외부 전송과 홉이 쌓인다. 표 23-2는 그림 23-1의 CRAM 240.4 TB를 옮길 때 나타나는 다섯 경로의 네트워크 특성과 권장 대안을 정리한 표이고 그림 23-2는 서울 리전에서의 각 경로 위치를 보인다. CRAM 240.4 TB 전체를 인터넷으로 연구실 서버까지 내려받으면 공용망 대역폭에 막혀 전송에만 며칠 이상 걸리고 기관 저장소에 같은 사본이 중복된다. 버지니아 리전(`us-east-1`)의 인스턴스에서 서울 버킷의 CRAM을 읽어도 태평양 횡단 왕복 지연이 더해져 정렬과 변이 조회 속도가 떨어지고 외부 리전 전송량이 그대로 누적된다. 같은 리전 안에서도 서로 다른 AZ에 흩어진 EC2 인스턴스들이 대용량 중간 파일을 주고받으면 AZ 간 네트워크 트래픽이 양쪽으로 불어난다 ([AWS 2026, Understanding data transfer charges](https://docs.aws.amazon.com/cur/latest/userguide/cur-data-transfers-charges.html)). 대규모 유전체 분석에서는 계산 인스턴스를 데이터가 있는 리전과 같은 구역에 두고 직접 내부 경로로 읽는 구성이 기본이다.

**표 23-2. 대규모 CRAM(240.4 TB) 이동 경로별 네트워크 특성과 권장 대안.**

| 경로 | 네트워크 경로와 특성 | 병목 및 낭비 위험 | 권장 대안 |
|---|---|---|---|
| S3에서 같은 리전의 EC2로, S3 gateway endpoint 사용 | VPC 라우팅 테이블에서 S3로 직접 연결되는 내부 경로 | 없음 (권장 기본 경로) | 프라이빗 서브넷 라우팅 테이블에 기본 연결 |
| EC2에서 다른 AZ의 EC2로 | 같은 리전 안이지만 물리적으로 분리된 두 AZ 사이 이동 | 양쪽 AZ 경계로 트래픽이 누적되고 분산 셔플 지연 증가 | 밀결합 작업과 공용 파일시스템을 같은 AZ에 배치 |
| S3에서 같은 리전의 EC2로, NAT gateway 경유 | 프라이빗 서브넷 트래픽이 퍼블릭 서브넷의 NAT gateway를 우회 | 240.4 TB 전체가 NAT 대역폭을 점유하고 경유 처리량 급증 | VPC에 S3 gateway endpoint를 추가해 직접 라우팅 |
| S3에서 버지니아 리전(`us-east-1`)으로 | 대륙 간 장거리 네트워크를 통한 외부 리전 복사 | 높은 왕복 지연, 긴 전송 시간, 리전 간 중복 사본 발생 | 데이터가 보관된 리전에서 계산 인스턴스를 실행 |
| S3에서 인터넷으로 | AWS 백본 밖 공용망을 통한 연구실 외부 다운로드 | 공용망 대역폭 병목, 재전송 위험, 기관 저장소 중복 점유 | AWS 내부에서 분석하고 VCF나 관심 구간만 추려 반출 |

프라이빗 서브넷의 인스턴스에 S3 gateway endpoint를 연결하지 않으면 같은 리전의 S3 요청도 기본 경로를 따라 퍼블릭 서브넷의 NAT gateway를 거친다. 이 상태에서는 240.4 TB에 이르는 CRAM 트래픽이 전부 NAT gateway를 통과해 게이트웨이 대역폭을 포화시키고 `NatGateway-Bytes` 처리량을 폭증시킨다. VPC에 S3 gateway endpoint를 만들고 프라이빗 서브넷의 라우팅 테이블에 추가하면 같은 S3 요청이 NAT gateway를 거치지 않고 내부망으로 곧장 전달된다 ([AWS 2026, Gateway endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)). 분석 인스턴스는 항상 원본 버킷과 같은 리전에 만든다. 공동 연구자가 AWS를 쓴다면 버킷 읽기 권한이나 임시 자격 증명을 주어 같은 리전에서 직접 읽게 한다(22장). 기관 서버로 내려받아야 하는 상황이라도 CRAM 전체를 옮기기 전에 최종 VCF나 관심 유전자 영역만 잘라낸 파일로 충분한지 먼저 확인한다. 공개 데이터를 서울 리전의 인스턴스에서 읽을 때도 데이터가 실제로 저장된 리전을 먼저 확인해 불필요한 장거리 전송을 피한다. 리전과 AZ의 구조는 2장에, 공개 데이터의 위치와 현장 읽기 방법은 11장과 12장에 있다. 그림 23-2처럼 버킷 안의 미완료 part와 중간 파일, VPC 우회 경로, 외부 전송, 무기한 로그를 한 지도에 올려 두고 설계 단계에서 미리 차단한다.

![서울 리전의 버킷, EC2, NAT gateway, CloudWatch Logs의 데이터 이동 경로와 비효율 경로 진단](../assets/figures/ch23_fig02_cost-leaks.png)

**그림 23-2. 서울 리전의 데이터 이동 경로와 비효율 경로 진단.** 초록 선은 S3 gateway endpoint를 통한 권장 내부 경로이고 붉은 선은 NAT gateway 불필요 경유, 타 AZ 왕복 트래픽, 타 리전 외부 복사, 인터넷 대용량 다운로드, CloudWatch Logs 과다 수집 경로다. 두 프라이빗 서브넷의 라우팅 테이블이 다른 경우이며 internet gateway와 로그 경로의 NAT gateway는 생략했다. 버킷 안에서는 끊긴 업로드의 part와 규칙 없이 둔 중간 파일이 실제 점유 저장량을 계속 늘린다.

### CloudWatch Logs의 수집량과 보관 기간 관리

CloudWatch Logs는 로그를 수집해 저장하고 Logs Insights로 질의하는 관리형 로그 서비스다. 대규모 WGS 파이프라인에서 수만 개 작업이 진행률을 줄마다 표준 출력으로 쏟아 내면 로그 수집량이 순식간에 수백 GB에서 1 TB 수준까지 불어난다. 로그가 과도하게 쌓이면 수집 대역폭과 저장 공간을 차지하고 장애 원인을 찾을 때도 오류 줄을 가려내기 어렵다. 그래서 처음부터 파이프라인 출력량을 줄이는 설정이 중요하다. 정렬 도구와 variant caller에서 진행 상황을 줄마다 찍는 verbose 옵션을 끄고 크기가 큰 상세 실행 로그는 파일로 S3에 저장한 뒤 표준 출력에는 시작, 종료, 오류 메시지만 적는다. 로그 그룹의 보관 기간도 유한한 일수로 정해 둔다. CloudWatch Logs의 로그 그룹은 기본 설정에서 로그를 만료 없이 무기한 보관하며 ([AWS 2026, Working with log groups and log streams](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html)) HealthOmics가 쓰는 `/aws/omics/WorkflowLog`도 기본값이 무기한 보관이다. 보관 기간은 1, 3, 5, 7, 14, 30, 60, 90일처럼 정해진 값 가운데서 운영 주기에 맞게 고른다. 장애 원인을 추적하는 실행 로그는 30일이나 90일로 제한하고 논문 재현에 필요한 파이프라인 버전과 manifest 같은 실행 기록은 S3의 결과 폴더에 따로 보관한다.

```bash
aws logs put-retention-policy \
  --log-group-name /aws/omics/WorkflowLog \
  --retention-in-days 90
```

---

## 1PB 환경의 저장소 계층 배치와 점검 순서

표 23-3은 그림 23-1의 1,046.8 TB WGS 프로젝트를 모두 S3 Standard에 둔 상태와 표 23-1의 생애주기 규칙을 적용해 계층별로 재배치한 상태를 비교한 결과다. 규칙을 적용하기 전에는 원본 FASTQ부터 임시 GenomicsDB까지 1,046.8 TB 전체가 활성 표준 계층인 S3 Standard를 점유한다. 표 23-1의 규칙을 적용하면 joint genotyping이 끝난 뒤 다시 쓰지 않는 GenomicsDB 186.8 TB(17.8%)가 삭제되어 버킷의 총 저장량이 860.0 TB로 줄어든다(그림 23-3a). 동시에 장기 보관 대상인 FASTQ 480.2 TB(45.9%)는 Glacier Deep Archive로, 드물게 재분석하는 CRAM 240.4 TB(23.0%)는 Glacier Instant Retrieval로, 주기적 재집계에 쓰는 gVCF 123.5 TB(11.8%)는 Standard-IA로 옮겨진다. 결과적으로 상시 조회가 필요한 활성 S3 Standard 점유량은 코호트 VCF와 TSV를 합친 15.9 TB(1.5%)로 줄어든다. 활성 표준 스토리지 점유 기준으로 보면 1,046.8 TB에서 15.9 TB로 98.5% 축소되는 셈이다. 계층을 나누면 전체 용량의 80% 이상을 차지하는 원본과 중간 산출물이 활성 표준 계층에서 빠져 운영 점검 대상이 최종 결과 파일로 좁혀진다. 이 표의 배치는 첫 30일의 초기 검증 기간이 지나 모든 객체가 대상 계층으로 전환된 뒤의 최종 상태다. 이러한 파일별 용량 구성에 대해 사용 시점과 리전에 맞는 최신 견적을 추정하려면 공식 AWS Pricing Calculator에서 직접 확인한다([AWS Pricing Calculator](https://calculator.aws/)).

**표 23-3. 1,046.8 TB WGS 프로젝트의 파일별 저장소 계층 배치.**

| 파일 | 용량(TB) | 비중(%) | 권장 스토리지 클래스 | 접근 지연 및 보관 규칙 |
|---|---|---|---|---|
| FASTQ | 480.2 | 45.9 | Glacier Deep Archive | 30일 뒤 전환, 최소 보관 180일, 복원 12~48시간 대기 |
| CRAM | 240.4 | 23.0 | Glacier Instant Retrieval | 30일 뒤 전환, 최소 보관 90일, 밀리초 즉시 읽기 |
| gVCF | 123.5 | 11.8 | Standard-IA | 30일 뒤 전환, 최소 보관 30일, 밀리초 즉시 읽기 |
| GenomicsDB | 186.8 | 17.8 | 삭제 (`intermediate/`) | 30일 뒤 만료 삭제, 필요 시 gVCF에서 재생성 |
| 코호트 VCF, TSV | 15.9 | 1.5 | S3 Standard | 상시 유지, 최소 보관 기간 없음, 밀리초 즉시 읽기 |
| 합계 | 1,046.8 | 100.0 | 활성 S3 Standard 15.9 TB (98.5% 축소) | 총 저장량 860.0 TB (186.8 TB 제거) |

아카이브나 저빈도 접근 클래스로 옮길 때는 한 해에 전체 파일을 몇 번이나 다시 읽는지와 복원 대기 시간을 감당할 수 있는지를 먼저 따진다(그림 23-3b). S3 Standard는 최소 보관 기간이 없고 매일 여러 번 읽는 분석 결과에 맞는다. Standard-IA는 최소 보관 기간이 30일이며 밀리초 단위로 즉시 읽을 수 있어 1년에 여러 차례 샘플을 추가해 joint genotyping을 다시 돌리는 gVCF에 알맞다. Glacier Instant Retrieval은 최소 보관 기간이 90일이지만 즉시 읽기를 지원하므로 새 variant caller를 시험하거나 드물게 재검증하는 CRAM 보관에 적합하다. 다만 전체 CRAM 240.4 TB를 매달 반복해 전면 스캔하는 워크로드라면 저빈도 계층의 읽기 부하가 커지므로 접근 주기에 맞추어 Standard-IA나 S3 Standard를 고른다. 특정 유전자 구간 몇 곳만 확인하는 작업은 CRAM과 BAM의 `.crai`, `.bai` 인덱스를 이용해 필요한 바이트 범위만 스트리밍하므로 전체 스캔보다 전송량과 읽기 횟수가 크게 줄어든다. FASTQ를 보관하는 Glacier Deep Archive는 최소 보관 기간이 180일이며 객체를 곧바로 읽을 수 없어 먼저 `RestoreObject` 요청으로 임시 사본을 복원해야 한다. 복원은 Standard 옵션이 보통 12시간, Bulk 옵션이 48시간 안에 끝나므로 대규모 재정렬을 계획할 때는 복원 대기 시간과 임시 사본의 유지 기간을 작업 일정에 포함해야 한다([AWS 2026, Understanding archive retrieval options](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects-retrieval-options.html)). 대규모 프로젝트의 저장소 점검은 미완료 multipart 삭제, 중간 파일 만료, 작은 객체 묶기, 접근 패턴별 계층 전환의 순서로 실행한다.

![1,046.8 TB WGS 계층화 전후의 스토리지 배치와 읽기 빈도 및 복원 지연에 따른 클래스 선택](../assets/figures/ch23_fig03_cram-read-cost.png)

**그림 23-3. 1,046.8 TB WGS 계층화 전후의 저장소 배치와 읽기 패턴별 클래스 선택.** (a) 표 23-3의 규칙을 적용하기 전과 후의 파일별 용량 배치다. 적용 전에는 1,046.8 TB 전체가 S3 Standard에 있지만 적용 후에는 GenomicsDB 186.8 TB가 삭제되고 FASTQ, CRAM, gVCF가 각 계층으로 옮겨져 활성 S3 Standard 점유가 15.9 TB로 98.5% 줄어든다. (b) 연간 전체 스캔 횟수와 접근 지연 허용 범위에 따른 4개 스토리지 클래스 선택 기준과 CRAM, BAM 부분 구간 스트리밍 조회의 예외 조건이다.

### 자원 이상 신호와 첫 조치

계정 전체에서 스토리지나 네트워크 사용량이 예상보다 가파르게 늘면 AWS Cost Explorer의 사용량(Usage) 보기나 사용 보고서에서 서비스별로 먼저 나누고 비중이 큰 서비스를 다시 사용 유형(usage type)별로 분해한다. 저장 점유량은 `TimedStorage`, API 호출량은 `Requests`, 아카이브와 저빈도 계층 읽기량은 `Retrieval`, NAT gateway 경유량은 `NatGateway-Bytes` 항목에 기록된다. 외부 전송 경로는 인터넷 반출이 `DataTransfer-Out-Bytes`, 다른 리전 전송이 `AWS-Out-Bytes`, 같은 리전 안의 AZ 간 전송이 `DataTransfer-Regional-Bytes`로 구분된다. 서울 리전(`ap-northeast-2`)의 사용 유형에는 앞에 `APN2-` 접두사가 붙어 리전별 이상치를 바로 가려낼 수 있다. 표 23-4는 운영 중에 자주 나타나는 일곱 가지 자원 이상 신호마다 먼저 확인할 원인과 첫 조치를 정리한 진단표다. 조치는 전체 점유량과 병목 영향이 큰 항목부터 적용한다. 1PB 규모에서는 FASTQ와 CRAM의 스토리지 클래스를 재배치하고 GenomicsDB를 삭제하는 조치가 작은 로그 보관 기간 조정보다 저장 공간 축소 폭이 더 크다. 반대로 수십 TB 규모의 소형 프로젝트에서는 켜 둔 채 잊은 EC2 인스턴스나 연결이 끊긴 EBS 볼륨이 가장 큰 유휴 자원이 될 수 있다. 자원에 `project_id` 태그를 달고 활성화해 두면 프로젝트별 사용량을 한눈에 나누어 볼 수 있으며([AWS 2026, Activating user-defined cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/activating-tags.html)) 계정 분리와 사용량 한도 알림 규칙은 20장의 운영 기준을 따른다.

**표 23-4. 자원 사용 이상 신호와 첫 조치.**

| 이상 신호 | 먼저 확인할 원인 | 첫 조치 |
|---|---|---|
| 버킷 실제 점유 저장량이 객체 목록 합계보다 크다 (`TimedStorage`) | 완료되지 않은 multipart upload, 버전 관리 버킷의 이전 버전 객체 | `AbortIncompleteMultipartUpload`와 `NoncurrentVersionExpiration` 규칙을 적용한다 |
| 분석이 끝났는데 표준 스토리지 점유가 줄지 않는다 (`TimedStorage`) | 만료 규칙이 없는 중간 파일, S3 Standard에 둔 FASTQ와 CRAM | `intermediate/` 삭제 규칙과 파일별 계층 전환 규칙을 설정한다 |
| API 호출 건수가 객체 용량에 비해 지나치게 많다 (`Requests`) | 100 KB 안팎의 작은 객체 다수, 반복되는 LIST와 GET 호출 | 작은 파일을 구간별 아카이브로 묶고 배열 chunk 크기를 키운다 |
| 컴퓨팅 점유 시간이 샘플 수에 비해 빠르게 늘어난다 | CPU나 메모리 사용률이 낮은 과대 인스턴스, 중단 후 처음부터 재실행한 작업 | 샘플 몇 개로 사용률을 재고 checkpoint 재개를 켠 작업은 Spot으로 옮긴다 |
| 저빈도 및 아카이브 읽기량이 급증한다 (`Retrieval`) | 자주 읽는 파일을 IA나 Glacier 계층으로 너무 일찍 옮긴 규칙 | 연간 전체 스캔 횟수를 확인해 적절한 스토리지 클래스로 되돌린다 |
| 네트워크 외부 및 경유 전송량이 급증한다 (`NatGateway-Bytes`, `DataTransfer-Out-Bytes`, `AWS-Out-Bytes`) | 인터넷 대용량 다운로드, 다른 리전의 인스턴스, NAT gateway 경유 | 계산 인스턴스를 버킷과 같은 리전에 두고 S3 gateway endpoint를 연결한다 |
| CloudWatch Logs 수집량과 저장량이 계속 늘어난다 | 줄마다 진행 상황을 출력하는 도구 로그, 무기한 보관 설정 | 도구 출력량을 줄이고 로그 그룹마다 30~90일 보관 기간을 정한다 |
