# 23장. 비용이 새는 지점과 해결 전략 - 1PB WGS 운영에서 배우기

논문을 투고하고 EC2 인스턴스를 모두 종료했는데 AWS 청구액이 거의 줄지 않는 달이 있다. 버킷에는 joint genotyping에 쓴 중간 데이터베이스가 그대로 있고, 납품을 받다가 끊긴 업로드의 조각도 쌓여 있다. 객체 목록을 뽑아 용량을 더해도 청구된 저장량보다 작게 나온다. 계산 요금은 인스턴스를 끄면 멈추지만 저장 요금은 객체를 지울 때까지 매달 청구된다. 약 1PB를 S3 Standard에 그대로 두면 저장 요금만 한 달에 25,000달러가 넘는다. 이 금액을 줄이려면 저장 용량, 요청 수, 인스턴스 시간, 전송량, 로그 가운데 어디에서 요금이 나왔는지부터 나누어 보아야 한다. 11,238명의 WGS를 분석한 연구의 실제 파일 크기에 AWS 단가를 곱해 항목마다 얼마가 나오는지 계산했다. 본문의 가격은 모두 서울 리전(`ap-northeast-2`)의 세금 전 달러 가격이고 2026년 12월 25일에 [S3](https://aws.amazon.com/s3/pricing/), [EC2](https://aws.amazon.com/ec2/pricing/on-demand/), [EBS](https://aws.amazon.com/ebs/pricing/), [VPC](https://aws.amazon.com/vpc/pricing/), [CloudWatch](https://aws.amazon.com/cloudwatch/pricing/) 가격 페이지의 값으로 확인했다. 1 TB는 S3 요금 구간과 같이 1,024 GB로 계산했다.

---

## 1PB WGS 프로젝트의 파일 구성

일본의 한 연구에서 기관 서버, 대학 슈퍼컴퓨터, 학술 클라우드, AWS를 함께 써서 11,238명의 WGS를 정렬부터 변이 annotation까지 분석했을 때 단계별 입력과 결과 파일은 모두 1,046.8 TB였다 ([Nagasaki et al. 2023, Human Genome Variation](https://doi.org/10.1038/s41439-023-00231-2)). 그림 23-1은 이 용량을 파일 종류별로 나눈 것이다. FASTQ가 480.2 TB로 가장 크고 CRAM이 240.4 TB, 샘플별 gVCF가 123.5 TB다. gVCF를 모아 만든 GenomicsDB는 186.8 TB로 gVCF보다 크다. 최종 결과인 코호트 VCF는 변이 품질 점수를 계산하기 전과 후의 파일을 합쳐 15.8 TB이고, annotation을 단 TSV는 0.1 TB다. 최종 결과는 전체의 1.5%다. 한 사람당 FASTQ가 약 44 GB, CRAM이 약 22 GB이고 모든 단계를 더하면 약 95 GB다. 같은 구성이라면 1,000명은 약 93 TB이고, 1PB는 약 11,000명 규모다. 이 합계에는 정렬 도중에 생겼다가 지워진 BAM과 임시 파일이 없으므로 분석이 진행되는 동안의 최대 용량은 더 클 수 있다. 한 사람의 용량은 시퀀싱 깊이와 염기 품질값을 저장하는 방식에 따라 달라지므로 자기 프로젝트의 파일 몇 개를 재서 다시 계산한다.

![11,238명 WGS 분석의 파일 종류별 용량과 파일 수](../assets/figures/ch23_fig01_files-in-1pb.png)

**그림 23-1. 11,238명 WGS 분석의 파일 구성.** (a) 파일 종류별 용량. 사각형의 넓이가 용량에 비례한다. 회색은 원본, 연한 파란색은 다시 쓰는 처리 결과, 남색은 최종 결과이고, 붉은색은 joint genotyping이 끝나면 다시 쓰지 않는 중간 파일이다. 사각형 안에는 파일의 내용을 단순하게 그렸다. FASTQ의 회색 막대는 염기 품질값, CRAM의 짙은 막대는 리드를 정렬한 참조 유전체, 흰 막대는 리드다. (b) 파일 종류별 파일 수. 가로축은 로그 눈금이다. 자료: Nagasaki et al. 2023.

FASTQ는 정렬이 끝나면 정렬 방법이나 참조 유전체를 바꿀 때에야 다시 읽는다. CRAM은 새로운 variant caller를 시험하거나 특정 영역의 리드를 확인할 때 읽고, gVCF는 샘플을 더해 joint genotyping을 다시 할 때 읽는다. GenomicsDB는 GATK가 joint genotyping을 하려고 유전체 구간별로 gVCF를 모아 만든 데이터베이스이며, gVCF가 있으면 다시 만들 수 있다. 코호트 VCF와 TSV는 논문을 쓰는 동안 계속 읽는다. 그런데 버킷에 규칙을 정해 두지 않으면 다섯 종류가 모두 같은 단가로 매달 청구된다. 파일 수의 분포는 용량과 다르다. GenomicsDB의 용량은 전체의 17.8%이지만 파일 수는 28,269,278개로 전체의 98.9%를 차지한다. 용량은 저장 요금을, 파일 수는 요청 요금과 스토리지 클래스 전환 요금을 정한다.

---

## 완료되지 않은 multipart upload

객체 목록의 합계보다 청구된 저장량이 크면 완료되지 않은 multipart upload부터 찾는다. 큰 파일을 S3에 올리면 AWS CLI와 콘솔은 파일을 여러 part로 나누어 올리고, 모든 part가 도착하면 CompleteMultipartUpload 요청을 보내 객체 하나로 합친다. 이 요청이 오지 않으면 S3는 객체를 만들지 않고 이미 받은 part를 보관하며, 업로드를 완료하거나 중단할 때까지 part의 저장 요금을 청구한다 ([AWS 2026, Uploading and copying objects using multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)). `aws s3 cp`는 시간 초과로 실패하거나 사용자가 취소하면 part를 스스로 정리한다. 프로세스가 `kill`로 종료되거나 서버가 꺼지면 정리하지 못하고 part가 버킷에 그대로 있다. AWS CLI는 끊긴 업로드를 이어서 올리지 못하므로 같은 명령을 다시 실행하면 처음부터 새로 올린다 ([AWS 2026, Using high-level S3 commands](https://docs.aws.amazon.com/cli/latest/userguide/cli-services-s3-commands.html)). 두 번째 업로드가 성공하면 객체 목록에는 정상 파일 하나가 보이고, 첫 번째 업로드의 part는 목록에 나오지 않지만 저장 요금은 계속 청구된다(애니메이션 23-1). 40 GB FASTQ를 절반쯤 올리다 끊긴 업로드가 1,000번 쌓였다고 가정하면 part는 20,000 GB이고 S3 Standard에서 한 달에 500달러다.

<iframe src="../assets/animations/ch23-incomplete-multipart-upload.html" title="끊긴 multipart upload의 part가 쌓이고 lifecycle rule이 지우는 과정" loading="lazy" style="display:block;width:100%;height:527px;margin:1.5em 0 1em;border:0">

![끊긴 multipart upload의 part가 쌓이고 lifecycle rule이 지우는 과정](../assets/animations/ch23-incomplete-multipart-upload.png)

</iframe>

**애니메이션 23-1. 끊긴 업로드의 part와 lifecycle rule.** FASTQ 파일 하나를 올리다 서버가 꺼져 같은 날 다시 올린 경우다. 객체 목록에는 완성된 파일 하나만 있지만 첫 업로드의 part도 저장 요금에 들어간다. 업로드를 시작한 지 7일이 지나면 lifecycle rule이 part를 지운다. 파일 크기와 날짜는 가상의 예이고 part의 수는 줄여서 그렸다.

진행 중인 업로드는 `list-multipart-uploads`로 확인한다. 버킷이 여러 개이면 S3 Storage Lens의 무료 지표에서 `Incomplete multipart upload bytes`를 보고 용량이 큰 버킷부터 확인한다 ([AWS 2026, S3 Storage Lens metrics glossary](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage_lens_metrics_glossary.html)). 지울 때는 버킷에 `AbortIncompleteMultipartUpload` 규칙을 하나 만든다. 이 규칙은 업로드를 시작한 날부터 정한 일수가 지난 미완료 업로드를 중단하고 part를 지우며, 이미 쌓인 업로드에도 적용된다. 완성된 객체는 건드리지 않고, part에는 조기 삭제 요금도 없다 ([AWS 2026, Configuring a bucket lifecycle configuration to delete incomplete multipart uploads](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpu-abort-incomplete-mpu-lifecycle-config.html)). AWS 문서의 예시는 7일이다. 시퀀싱 센터의 납품처럼 업로드 하나가 며칠씩 걸리면 가장 오래 걸리는 업로드보다 긴 기간으로 정한다. 기간이 짧으면 진행 중인 업로드가 중단된다. 버킷에 lifecycle rule이 있는지는 AWS Config의 관리형 규칙 [`s3-lifecycle-policy-check`](https://docs.aws.amazon.com/config/latest/developerguide/s3-lifecycle-policy-check.html)로 계정 전체에서 검사할 수 있다.

```bash
# my-lab-wgs는 가상의 버킷 이름이다. 시작 시각, 객체 키, 업로드 ID를 출력한다
aws s3api list-multipart-uploads \
  --bucket my-lab-wgs \
  --query 'Uploads[].[Initiated,Key,UploadId]' \
  --output table
```

---

## 중간 파일의 보관 기간과 lifecycle rule

중간 파일은 분석을 시작할 때 저장 위치와 지울 날짜를 함께 정한다. S3 lifecycle rule은 객체 키의 앞부분(prefix), 태그, 크기로 대상을 고르므로 원본, 중간 파일, 결과를 서로 다른 prefix에 두면 규칙 몇 개로 버킷 전체를 관리할 수 있다. 표 23-1은 그림 23-1의 파일에 적용할 규칙의 예다. GenomicsDB와 정렬 중간 파일은 `intermediate/`에 쓰고 30일 뒤 지운다. FASTQ는 정렬 결과를 확인할 30일을 둔 뒤 S3 Glacier Deep Archive로 옮긴다. CRAM은 S3 Glacier Instant Retrieval로 옮기면 저장 단가가 낮아지고 필요할 때 바로 읽을 수 있다. 코호트 VCF와 보고서는 S3 Standard에 둔다. 보관 기간은 재분석 계획과 기관의 자료 보존 규정에 맞게 바꾼다. Nextflow의 작업 폴더를 `intermediate/`에 두었다면 폴더가 지워진 뒤에는 `-resume`으로 이어서 실행할 수 없다 ([Nextflow, Caching and resuming](https://www.nextflow.io/docs/latest/cache-and-resume.html)). 논문 심사 중에 다시 실행할 단계가 있으면 그 단계의 입력 파일을 다른 prefix에 복사하거나 심사가 끝날 때까지 삭제 기한을 늘린다.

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

위 내용을 `lifecycle.json`으로 저장하고 `put-bucket-lifecycle-configuration`으로 버킷에 적용한다. 이 명령은 버킷에 이미 있던 lifecycle 설정을 통째로 덮어쓰므로 먼저 `get-bucket-lifecycle-configuration`으로 현재 규칙을 받아 새 파일에 합친다 ([AWS CLI, put-bucket-lifecycle-configuration](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-bucket-lifecycle-configuration.html)). 규칙은 새 객체와 이미 있는 객체에 모두 적용된다. `intermediate/`로 시작하는 결과 파일이 있으면 30일이 지난 것부터 바로 삭제 대상이 되므로 적용하기 전에 그 prefix의 목록을 확인한다. 조건을 채운 객체가 실제로 지워지기까지 며칠에서 몇 주가 걸릴 수 있지만 만료된 객체의 저장 요금은 조건을 채운 때부터 청구되지 않는다 ([AWS 2026, Setting an S3 Lifecycle configuration on a bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/how-to-set-lifecycle-configuration-intro.html)). 버전 관리를 켠 버킷에서는 `Expiration`이 현재 버전에 delete marker만 더하고 이전 버전의 저장 요금은 계속 청구된다 ([AWS 2026, Expiring objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-expire-general-considerations.html)). 예시의 `NoncurrentVersionExpiration`이 7일 뒤 이전 버전까지 지운다. 스토리지 클래스마다 최소 보관 기간도 있다. Standard-IA는 30일, Glacier Instant Retrieval은 90일, Glacier Deep Archive는 180일이며 그 전에 지우거나 옮기면 모자란 기간의 요금을 낸다 ([AWS 2026, Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)). 며칠 뒤 지울 중간 파일은 S3 Standard에 두었다가 바로 삭제한다. 스토리지 클래스를 고르는 원리는 2장에서 설명했다.

```bash
aws s3api get-bucket-lifecycle-configuration --bucket my-lab-wgs
aws s3api put-bucket-lifecycle-configuration \
  --bucket my-lab-wgs \
  --lifecycle-configuration file://lifecycle.json
```

---

## 객체 수와 S3 요청 비용

S3는 저장 용량과 별도로 요청 횟수에 요금을 매긴다. 서울 리전의 S3 Standard에서 PUT, COPY, POST, LIST는 1,000건에 0.0045달러이고 GET은 10,000건에 0.0035달러다. 단가가 낮아서 큰 파일 몇만 개를 다룰 때는 금액이 작다. 그림 23-1의 GenomicsDB는 파일이 28,269,278개인데도 파일마다 객체 하나로 올리는 PUT이 127달러, 모두 한 번 읽는 GET이 10달러로 한 달 저장 요금 약 4,500달러의 3%다. 요청 요금이 저장 요금을 넘는 것은 객체가 작을 때다. 객체 하나가 약 190 KB보다 작으면 PUT 한 번의 요금이 S3 Standard의 한 달 저장 요금보다 크다. 1 TB를 100 KB 객체로 나누면 약 1,074만 개가 되어 쓰는 데 48달러가 들지만, 같은 1 TB의 한 달 저장 요금은 약 26달러다. 100 MB 객체로 나누면 약 1만 개이고, AWS CLI가 객체마다 8 MB part로 나누어 올려도 요청 요금은 약 0.7달러다 ([AWS CLI, S3 configuration](https://docs.aws.amazon.com/cli/latest/topic/s3-config.html)). 같은 객체를 분석할 때마다 다시 읽고 목록을 되풀이해 조회하면 요청 요금은 반복한 횟수만큼 늘어난다.

작은 객체가 많으면 스토리지 클래스를 옮기는 전환 요금도 늘어난다. Glacier Deep Archive로 옮기는 lifecycle 전환은 1,000건에 0.06달러다. GenomicsDB의 파일을 모두 그대로 옮긴다면 전환 요청만 약 1,696달러이고, 유전체 구간마다 압축 파일 하나로 묶어 3,169개로 만들면 0.19달러다. 앞의 연구에서도 AWS로 보내기 전에 구간별 데이터베이스를 `tgz` 파일 하나로 묶었다 ([Nagasaki et al. 2023](https://doi.org/10.1038/s41439-023-00231-2)). 많은 파일을 전송할 때 생기는 병목을 피하려고 묶었고, S3에 저장한다면 요청 수도 함께 줄어든다. 128 KB보다 작은 객체는 기본 설정에서 lifecycle rule이 다른 클래스로 옮기지 않는다 ([AWS 2026, Transitioning objects using Amazon S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html)). Standard-IA와 Glacier Instant Retrieval에 직접 넣으면 128 KB로 계산해 청구한다 ([AWS 2026, Understanding and managing Amazon S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)). 파이프라인이 만든 작은 로그와 중간 조각은 묶어서 보관하거나 규칙으로 지운다. 배열 데이터의 chunk 크기는 조회 방식에도 영향을 주므로 16장의 기준과 함께 정한다. 요청 요금이 실제로 큰지는 Cost Explorer에서 S3 비용을 사용 유형별로 나누어 `Requests-Tier1`과 `Requests-Tier2`를 보면 안다. S3 Standard의 `Requests-Tier1`은 PUT, COPY, POST, LIST이고 `Requests-Tier2`는 GET과 그 밖의 요청이다 ([AWS 2026, Understanding your AWS billing and usage reports for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/aws-usage-report-understand.html)).

---

## 인스턴스 크기와 재실행 비용

EC2 요금은 작업이 실제로 쓴 CPU와 메모리와 관계없이 인스턴스의 크기와 켜 둔 시간으로 정해진다. 서울 리전의 Linux On-Demand 가격은 메모리가 256 GiB인 `r7i.8xlarge`가 시간당 2.5536달러, 64 GiB인 `c7i.8xlarge`가 1.6128달러이고 vCPU는 둘 다 32개다. 메모리를 50 GiB만 쓰는 작업을 `r7i.8xlarge`에서 10,000시간 실행하면 25,536달러이고 `c7i.8xlarge`에서는 16,128달러로 37% 적다. 반대로 작업이 디스크를 기다리느라 느리다면 vCPU를 늘려도 시간은 줄지 않고 요금만 늘어난다. 그래서 전체 샘플을 실행하기 전에 샘플 몇 개로 CPU, 메모리, 디스크 사용량을 잰다. CPU 사용률은 CloudWatch의 기본 지표에 있고 메모리 사용률은 인스턴스에 CloudWatch agent를 설치해야 기록된다. AWS Compute Optimizer는 이 지표를 분석해 알맞은 인스턴스를 추천하며, 메모리 사용률은 agent를 설치하거나 외부 모니터링 도구의 지표를 연결한 인스턴스에서 분석한다 ([AWS 2026, EC2 instance metrics](https://docs.aws.amazon.com/compute-optimizer/latest/ug/ec2-metrics-analyzed.html)). 인스턴스 패밀리를 고르는 실례는 6장에 있다. 작업이 끝난 뒤에는 연결이 끊긴 EBS 볼륨도 확인한다. 서울 리전의 `gp3` 볼륨은 인스턴스가 없어도 1 GB에 한 달 0.0912달러로 S3 Standard의 약 3.6배다 ([AWS 2026, Amazon EBS pricing](https://aws.amazon.com/ebs/pricing/)).

실패한 작업을 처음부터 다시 실행하면 같은 계산에 요금을 두 번 낸다. 앞의 11,238명 연구에서는 joint genotyping 구간 3,169개 가운데 2,371개를 AWS의 Spot Instance에서 실행했다 ([Nagasaki et al. 2023](https://doi.org/10.1038/s41439-023-00231-2)). 논문의 표에 적힌 작업의 평균 실행 시간은 1,154.7분으로 약 19시간이다. 2,371개 구간 가운데 1,403개는 한 번에 끝났고 968개(40.8%)는 중간에 종료되어 한 번 이상 이어서 실행했다. 모두 3,637개의 작업이 필요했고 가장 많이 재개한 구간은 다섯 번이었다. 연구진의 스크립트는 이미 처리한 유전체 영역을 건너뛰고 다음 영역부터 시작했다. 이런 기능이 없으면 평균 19시간짜리 작업이 종료될 때마다 처음부터 다시 계산하고 그 시간의 요금을 또 낸다. 중단된 지점부터 다시 시작할 수 있는 작업에 Spot을 쓰면 다시 계산하는 시간이 짧아 할인 효과가 크다. Spot 종료에 대비해 작업을 나누고 재시도하는 방법은 8장에서 다룬다.

---

## 데이터 전송과 로그의 비용

같은 데이터를 옮겨도 경로에 따라 요금이 다르다. S3 버킷에서 같은 리전의 EC2나 다른 AWS 서비스로 보내는 데이터에는 전송 요금이 없고, 인터넷에서 AWS로 들어오는 데이터에도 없다 ([AWS 2026, Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)). 요금은 데이터가 인터넷이나 다른 리전으로 나갈 때, EC2 인스턴스끼리 가용 영역(AZ)을 넘어 주고받을 때, NAT gateway를 지날 때 생긴다. 표 23-2는 그림 23-1의 CRAM 240.4 TB를 한 번 옮길 때의 요금이고 그림 23-2는 각 경로의 위치다. 전체를 인터넷으로 내려받으면 28,255달러로, 같은 파일을 S3 Standard에 다섯 달 가까이 두는 요금이다. 그달의 무료 100 GB를 다 쓴 뒤 1 TB만 내려받으면 약 129달러다. 버지니아 리전(`us-east-1`)의 인스턴스에서 분석하려고 읽으면 19,694달러다. AZ 사이의 전송은 보내는 쪽과 받는 쪽에 1 GB당 0.01달러씩 청구되어 합치면 0.02달러다 ([AWS 2026, Understanding data transfer charges](https://docs.aws.amazon.com/cur/latest/userguide/cur-data-transfers-charges.html)).

**표 23-2. CRAM 240.4 TB를 한 번 옮기는 요금.** 서울 리전에서 보낼 때, 2026년 12월 25일 가격.

| 경로 | 1 GB당 요금 | 240.4 TB의 요금 |
|---|---|---|
| S3에서 같은 리전의 EC2로, S3 gateway endpoint 사용 | 0달러 | 0달러 |
| EC2에서 다른 AZ의 EC2로 | 0.02달러(양쪽 합계) | 4,923달러 |
| S3에서 같은 리전의 EC2로, NAT gateway 경유 | 0.059달러(처리 요금) | 14,524달러 |
| S3에서 버지니아 리전으로 | 0.08달러 | 19,694달러 |
| S3에서 인터넷으로 | 0.108~0.126달러(월 100 GB까지 무료) | 28,255달러 |

프라이빗 서브넷의 인스턴스가 NAT gateway를 거쳐 S3를 읽으면 같은 리전이어도 1 GB에 0.059달러의 처리 요금을 낸다. NAT gateway를 켜 둔 시간의 요금은 별도다. VPC에 S3 gateway endpoint를 만들고 라우팅 테이블에 연결하면 같은 요청이 NAT gateway를 지나지 않으며, gateway endpoint에는 추가 요금이 없다 ([AWS 2026, Gateway endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)). 분석 인스턴스는 버킷과 같은 리전에 만든다. 공동 연구자가 AWS를 쓴다면 버킷 읽기 권한을 주어 같은 리전에서 분석하게 한다. 다운로드가 꼭 필요하면 CRAM 전체를 보내기 전에 VCF나 관심 영역만 추린 파일로 충분한지 확인한다. 공개 데이터를 서울 리전의 인스턴스에서 읽을 때도 데이터가 있는 리전을 먼저 확인한다. 리전과 AZ의 개념은 2장에, 공개 데이터의 위치와 접근 방법은 11장과 12장에 있다.

![서울 리전의 버킷, EC2, NAT gateway, CloudWatch Logs에서 요금이 생기는 위치](../assets/figures/ch23_fig02_cost-leaks.png)

**그림 23-2. 요금이 생기는 위치와 단가.** 서울 리전에서 데이터가 이동하는 경로와 1 GB당 요금이다. 붉은 선은 전송, 처리, 수집 요금이 있는 경로, 초록 선은 전송 요금이 없는 경로다. 두 프라이빗 서브넷의 라우팅 테이블이 다른 경우이고, internet gateway와 로그 경로의 NAT gateway는 생략했다. 저장 단가는 S3 Standard의 처음 50 TB에 적용되는 값이다. 버킷 안에서는 끊긴 업로드의 part와 규칙 없이 둔 중간 파일의 저장 요금이 계속 청구된다. 가격은 2026년 12월 25일에 확인했다.

### CloudWatch Logs의 수집과 보관 비용

CloudWatch Logs의 요금은 수집할 때 가장 크다. 서울 리전의 Standard 로그 클래스는 수집에 1 GB당 0.76달러, 보관에 압축한 1 GB당 한 달 0.0314달러, Logs Insights 질의에 읽은 1 GB당 0.0076달러를 청구한다. AWS는 보관 용량을 원래 크기의 0.15배로 계산하므로 로그 1,000 GB의 요금은 수집이 760달러, 보관이 한 달에 약 4.7달러, 전체를 한 번 질의할 때 7.6달러다 ([AWS 2026, Amazon CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)). 수집 요금이 13년 넘게 보관하는 요금과 같으므로 처음부터 로그의 양을 줄이는 효과가 크다. 정렬 도구의 진행 상황을 줄마다 출력하는 옵션을 끄고, 크기가 큰 도구별 로그는 파일로 S3에 저장한 뒤 표준 출력에는 시작, 종료, 오류만 쓴다. 보관 기간도 정해 둔다. 로그 그룹은 기본 설정에서 로그를 무기한 보관하며 ([AWS 2026, Working with log groups and log streams](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html)), HealthOmics가 쓰는 `/aws/omics/WorkflowLog`도 마찬가지다. 보관 기간은 1, 3, 5, 7, 14, 30, 60, 90일처럼 정해진 값 가운데서 고른다. 실패 원인을 찾는 데 쓰는 실행 로그는 30일이나 90일로 두고, 논문의 재현에 필요한 실행 기록은 S3의 결과 폴더에 따로 저장한다.

```bash
aws logs put-retention-policy \
  --log-group-name /aws/omics/WorkflowLog \
  --retention-in-days 90
```

---

## 1PB 환경의 월 비용과 점검 순서

표 23-3은 그림 23-1의 1,046.8 TB를 모두 S3 Standard에 둔 경우와 표 23-1의 규칙을 적용한 경우의 월 저장 요금이다. S3 Standard는 처음 50 TB에 1 GB당 0.025달러, 다음 450 TB에 0.024달러, 500 TB를 넘는 용량에 0.023달러를 받는다. 모두 S3 Standard에 두면 한 달에 25,217달러, 1년에 302,609달러다. 규칙을 적용하면 한 달에 4,367달러로 83% 줄어든다(그림 23-3a). 줄어든 금액에서 FASTQ가 약 10,600달러로 가장 크고 CRAM이 약 4,600달러, GenomicsDB가 4,500달러다. 결과 파일의 요금은 거의 같다. 다른 파일을 모두 S3 Standard에 두고 GenomicsDB만 지워도 500 TB를 넘는 구간의 단가 0.023달러가 적용되어 1년에 약 53,000달러가 줄어든다. 규칙을 적용한 금액은 모든 객체가 옮겨진 뒤의 값이며 첫 30일의 S3 Standard 요금과 전환 요청 요금은 포함하지 않았다. 계산, 전송, 로그 요금은 분석 횟수와 읽는 위치에 따라 달라지므로 앞 절의 단가에 자기 프로젝트의 시간과 용량을 곱해 따로 더한다.

**표 23-3. 1,046.8 TB의 월 저장 요금.** 서울 리전, 2026년 12월 25일 가격. S3 Standard의 합계는 용량 비율로 나누었다. 반올림 때문에 항목의 합과 합계가 1달러 다를 수 있다.

| 파일 | 용량(TB) | 모두 S3 Standard | 규칙 적용 뒤 스토리지 클래스 | 1 GB당 월 단가 | 규칙 적용 뒤 |
|---|---|---|---|---|---|
| FASTQ | 480.2 | 11,568달러 | Glacier Deep Archive | 0.002달러 | 983달러 |
| CRAM | 240.4 | 5,791달러 | Glacier Instant Retrieval | 0.005달러 | 1,231달러 |
| gVCF | 123.5 | 2,975달러 | Standard-IA | 0.0138달러 | 1,745달러 |
| GenomicsDB | 186.8 | 4,500달러 | 삭제 | 없음 | 0달러 |
| 코호트 VCF, TSV | 15.9 | 383달러 | S3 Standard | 0.025달러 | 407달러 |
| 합계 | 1,046.8 | 25,217달러 | | | 4,367달러 |

저장 단가가 낮은 클래스는 읽을 때 요금을 더 받으므로 한 해에 몇 번 읽을지 정한 뒤 고른다. Glacier Instant Retrieval은 읽은 1 GB에 0.03달러, Standard-IA는 0.01달러를 청구하고 S3 Standard에는 이 요금이 없다. CRAM 240.4 TB를 전부 한 번 읽으면 Glacier Instant Retrieval에서는 7,385달러, Standard-IA에서는 2,462달러가 든다. 그림 23-3b는 CRAM만 둔 버킷을 1년 보관할 때 전체를 읽는 횟수에 따라 세 클래스의 합계가 어떻게 달라지는지 계산한 것이다. 1년에 다섯 번까지는 Glacier Instant Retrieval이 가장 싸고, 여섯 번부터 열두 번까지는 Standard-IA가 가장 싸다. 열세 번 이상, 곧 한 달에 한 번보다 자주 전체를 읽는다면 S3 Standard가 가장 싸다. 유전자 몇 개의 영역만 읽을 때는 읽은 범위의 용량만 청구되므로 횟수가 많아도 요금이 작다. FASTQ를 둔 Glacier Deep Archive는 객체를 바로 읽을 수 없고 먼저 복원 요청을 보내야 한다. 복원은 보통 Standard 방식이 12시간, Bulk 방식이 48시간 안에 끝난다 ([AWS 2026, Understanding archive retrieval options](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects-retrieval-options.html)). 복원 요금은 1 GB당 Standard 방식이 0.022달러, Bulk 방식이 0.005달러이므로 480.2 TB 전체를 다시 정렬한다면 각각 10,818달러와 2,459달러를 재분석 예산에 더한다. 복원한 임시 사본을 두는 동안의 S3 Standard 저장 요금은 별도다.

![규칙 적용 전후의 월 저장 요금과 CRAM을 읽는 횟수에 따른 스토리지 클래스별 1년 비용](../assets/figures/ch23_fig03_cram-read-cost.png)

**그림 23-3. 규칙 적용 전후의 월 저장 요금과 CRAM의 1년 비용.** (a) 표 23-3의 월 저장 요금. 왼쪽 막대는 모두 S3 Standard에 둔 경우, 오른쪽 막대는 규칙을 적용한 경우이며 GenomicsDB는 삭제해 요금이 없다. (b) CRAM 전체를 1년에 여러 번 읽을 때의 저장 요금과 읽기 요금의 합계. 바탕색과 위쪽의 이름은 그 횟수에서 가장 싼 클래스다. S3 Standard는 CRAM만 둔 버킷의 구간 단가(0.025달러와 0.024달러)로 계산했고 요청 요금은 포함하지 않았다. 가격은 서울 리전, 2026년 12월 25일 기준이다.

### 비용 신호와 첫 조치

청구액이 예상보다 크면 Cost Explorer에서 서비스별로 먼저 나누고, 가장 큰 서비스를 다시 사용 유형별로 나눈다. 저장 요금은 `TimedStorage`, 요청 요금은 `Requests`, 읽기 요금은 `Retrieval`, NAT gateway 처리 요금은 `NatGateway-Bytes`, 인터넷 전송은 `DataTransfer-Out-Bytes`, 다른 리전으로 보내는 전송은 `AWS-Out-Bytes`, AZ 사이의 전송은 `DataTransfer-Regional-Bytes`가 들어간 사용 유형에 나온다. 서울 리전의 사용 유형에는 앞에 `APN2-`가 붙는다. 표 23-4는 신호마다 먼저 확인할 원인과 첫 조치다. 조치는 줄일 수 있는 금액이 큰 항목부터 한다. 1PB 규모에서는 FASTQ와 CRAM의 스토리지 클래스를 바꾸고 GenomicsDB를 지우는 것이 요청 요금이나 로그 보관 요금을 줄이는 것보다 효과가 크다. 연구실이 수십 TB를 다룰 때는 저장 요금이 작아서 켜 둔 인스턴스나 연결이 끊긴 EBS 볼륨이 더 큰 항목일 수 있다. 프로젝트 태그를 달고 Billing and Cost Management 콘솔에서 비용 할당 태그로 활성화하면 Cost Explorer에서 비용을 프로젝트별로 나누어 볼 수 있다 ([AWS 2026, Activating user-defined cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/activating-tags.html)). 예산 알림과 태그 규칙은 20장의 운영 구성에 들어 있다.

**표 23-4. 비용 신호와 첫 조치.**

| 신호 | 먼저 확인할 원인 | 첫 조치 |
|---|---|---|
| 청구된 저장량이 객체 목록의 합계보다 크다 | 완료되지 않은 multipart upload, 이전 버전의 객체 | `AbortIncompleteMultipartUpload`와 `NoncurrentVersionExpiration` 규칙을 넣는다 |
| 분석이 끝났는데 저장 요금이 줄지 않는다 | 보관 기간이 없는 중간 파일, S3 Standard에 둔 FASTQ | `intermediate/` 삭제 규칙과 FASTQ 전환 규칙을 넣는다 |
| 요청 요금이 저장 요금에 가깝다 | 100 KB 안팎의 작은 객체, 되풀이하는 LIST와 GET | 작은 파일을 묶고 chunk 크기를 키운다 |
| EC2 요금이 샘플 수보다 빨리 늘어난다 | 메모리나 vCPU가 남는 인스턴스, 처음부터 다시 실행한 작업 | 샘플 몇 개로 사용률을 재고, 재개 기능을 켠 작업은 Spot으로 옮긴다 |
| 읽기(retrieval) 요금이 나타난다 | 자주 읽는 파일을 IA나 Glacier로 옮긴 규칙 | 한 해에 읽는 횟수를 세어 클래스를 다시 고른다 |
| 전송 요금이 갑자기 늘었다 | 인터넷 다운로드, 다른 리전의 인스턴스, NAT gateway 경유 | 인스턴스를 버킷과 같은 리전에 두고 S3 gateway endpoint를 만든다 |
| CloudWatch 요금이 늘어난다 | 줄마다 출력하는 도구 로그, 무기한 보관 | 출력량을 줄이고 로그 그룹마다 보관 기간을 정한다 |
