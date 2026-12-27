# 19장. 자원 관리, 보안, 재현성의 통합 설계

논문 심사 의견에 답하려고 2년 전에 만든 VCF를 다시 만들어야 한다고 하자. 분석을 맡았던 학생은 졸업했고 스크립트에는 컨테이너 이미지 이름이 `wgs-tools:latest`라고만 적혀 있다. 원본 FASTQ는 S3에 있지만 지금 담당자의 권한으로는 읽을 수 없다. 정렬한 BAM은 아무도 지우지 않아 2년 동안 표준 스토리지 공간을 계속 차지했다. 세 문제는 각각 재현성, 보안, 자원 관리에 속하며 분석을 시작할 때 함께 정했다면 막을 수 있었다. 원본을 저장할 경로와 읽을 사람을 정하면 그 내용을 권한 정책으로 옮길 수 있다. 이미지와 참조 자료의 버전을 기록하면 중간 파일을 지운 뒤에도 같은 조건으로 다시 계산할 수 있다. 다시 계산할 수 있는 파일에는 지울 날짜를 정해 불필요한 저장 점유를 줄인다. 여기서는 연구실이 분석 하나를 시작하기 전에 정할 자원 소모 구조, 접근 규칙, 버전과 실행 기록을 차례로 설명한다.

---

## 클라우드 자원을 소모하는 다섯 가지 구조

FASTQ, BAM, CRAM, VCF는 파일 하나가 크고 정렬, base quality recalibration, joint calling, annotation을 거치는 동안 같은 샘플이 여러 형식으로 저장된다. 계산 자원은 인스턴스를 끄면 점유가 끝나지만 저장 공간은 파일을 지울 때까지 계속 차지한다. **표19-1**에 유전체 분석에서 자원을 소모하는 다섯 항목과 설계 기준을 정리했다. API 요청 부하는 GET, PUT, LIST 같은 요청의 종류와 횟수에 따라 커지며 콘솔에서 버킷을 둘러볼 때의 요청도 포함한다 ([AWS 2026, Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)). 데이터 이동 부하는 경로에 따라 다르다. S3에서 같은 리전의 AWS 서비스로 읽으면 내부망으로 빠르게 전달되고 인터넷이나 다른 리전으로 보내면 외부 대역폭과 전송 지연이 커진다. 같은 리전에서도 서로 다른 가용 영역의 EC2 인스턴스끼리 데이터를 주고받으면 영역 간 네트워크 홉과 대역폭 소모가 양쪽에서 발생한다 ([AWS 2026, Understanding data transfer charges](https://docs.aws.amazon.com/cur/latest/userguide/cur-data-transfers-charges.html)). 실패한 작업을 처음부터 다시 돌리면 계산, API 요청, 임시 저장 자원 소모가 한꺼번에 늘어난다.

**표 19-1. 유전체 분석의 주요 자원 소모 항목과 설계 기준.**

| 항목 | 자원 소모가 늘어나는 원인 | 미리 정할 기준 |
|---|---|---|
| 계산 | 작업에 비해 큰 인스턴스, 병목과 맞지 않는 인스턴스 패밀리 | 작은 샘플로 잰 CPU, 메모리, 디스크 사용량 |
| 저장 | 원본의 장기 보관, 지우지 않은 중간 파일, 보관 기간을 정하지 않은 로그 | 파일 종류별 보관 기간과 스토리지 클래스 |
| API 요청 | 작은 파일 수십만 개, 반복되는 LIST와 GET | 파일 하나의 크기와 읽는 방식 |
| 데이터 이동 | 다른 리전이나 인터넷으로 보내는 전송, 가용 영역 사이의 통신 | 버킷과 인스턴스를 만들 리전, 외부 공유 방법 |
| 재실행 | 중간 상태(checkpoint)를 저장하지 않는 긴 작업, 실행 환경의 불일치 | 재시도 횟수, 중간 결과를 재사용할 단계 |

보관 기간은 파일을 다시 만들 수 있는지에 따라 정한다. 시퀀싱 센터에서 받은 FASTQ는 다시 만들려면 시퀀싱부터 해야 하므로 오래 보관한다. 정렬한 BAM은 FASTQ, 참조 유전체, 도구의 버전과 옵션을 알면 다시 계산할 수 있으므로 정한 기간이 지나면 지울 수 있다. 실행 기록이 없으면 지워도 되는 파일을 구별하지 못해 중간 파일까지 모두 표준 스토리지에 쌓아 두게 된다. 자주 읽지 않는 원본은 장기 보관용 스토리지 클래스로 옮긴다. 이때 최소 보관 기간과 복원 지연 시간을 함께 확인한다. S3 Standard-IA는 30일, S3 Glacier Flexible Retrieval은 90일, S3 Glacier Deep Archive는 180일의 최소 보관 기간 제약이 적용된다 ([AWS 2026, Amazon S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)). 스토리지 클래스를 고르는 방법은 2장에서, 대규모 스토리지 계층화와 자원 낭비를 진단하고 lifecycle rule을 설정하는 방법은 23장에서 설명한다.

---

## 데이터 등급별 접근 규칙

유전체 연구에서는 누구나 내려받는 참조 데이터와 환자에게서 얻은 데이터를 한 프로젝트에서 함께 쓴다. 공개 데이터인 gnomAD의 빈도 파일은 S3 경로에서 바로 읽어도 되지만 환자의 FASTQ와 임상 정보는 허가받은 사람만 읽어야 한다. 분석을 시작하기 전에 데이터를 등급으로 나누고 등급마다 읽을 사람, 저장할 위치, 외부 공유 조건을 문서에 적는다. **표19-2**는 세 등급의 예다. 공개 데이터는 원래 위치에서 읽어 복사와 중복 저장을 줄인다. 내부 연구 데이터는 프로젝트 단위로 권한을 나눈다. 민감 임상 데이터에는 권한, 암호화 키, 접근 기록, 공유 승인을 모두 적용한다. 등급은 파일 형식이 같아도 다를 수 있다. SRA에는 공개 데이터와 허가가 필요한 통제 접근 데이터가 함께 있으므로 받은 경로와 이용 조건으로 등급을 정한다.

**표 19-2. 데이터 등급별 접근 원칙의 예.**

| 등급 | 예 | 접근 원칙 |
|---|---|---|
| 공개 참조 데이터 | gnomAD, SRA의 공개 데이터, 공개 annotation | 원래 위치에서 읽고 복사본을 줄인다 |
| 내부 연구 데이터 | 비식별 코호트 표, QC 결과 | 프로젝트별 Role과 경로로 읽을 사람을 제한한다 |
| 민감 임상 데이터 | 환자의 FASTQ와 BAM, 임상 정보, 식별 가능한 메타데이터 | 최소 권한, 별도 암호화 키, 접근 기록, 공유 승인 절차를 적용한다 |

민감 데이터의 등급과 보관 위치를 정하기 전에 기관 IRB의 승인 범위, 연구 참여자의 동의서, 데이터 제공 기관과의 계약, 한국의 생명윤리법과 개인정보 보호법처럼 나라마다 다른 규정을 확인한다. NIH의 dbGaP에서 통제 접근 유전체 데이터를 받는 연구자는 2025년 1월 25일부터 새로 신청하거나 갱신할 때 데이터를 저장하고 분석하는 시스템이 미국 정부의 정보 보안 표준인 NIST SP 800-171을 충족한다고 서약해야 한다 ([Stanford ORA 2026, NIH Security Best Practices for Users of Controlled-Access Data](https://ora.stanford.edu/data-use-agreements/nih-security-best-practices-users-controlled-access-data)). 서약 대상에는 기관의 서버와 함께 외부 업체와 클라우드 사업자의 시스템도 들어간다. NIH는 기관이 시스템을 점검하고 미달한 항목의 보완 계획을 세우는 것을 충족의 최소 조건으로 든다. 이 표준으로 서약할 수 없는 미국 밖의 이용자는 ISO/IEC 27001/27002로 대신할 수 있다 ([COGR 2025, Summary of Recent Updates to the NIH Genomic Data Sharing Policy](https://www.cogr.edu/sites/default/files/Summary%20of%20Recent%20Updates%20to%20the%20NIH%20Genomic%20Data%20Sharing%20Policy%20Update%20Jan%203%202025_1.pdf)). NIDDK Central Repository는 2026년 4월 1일부터 이 표준이나 동등한 ISO 표준을 충족한다고 서약한 이용자에게만 접근 자격을 유지한다 ([NIDDK Central Repository 2026, News](https://repository.niddk.nih.gov/news/971)). AWS는 데이터센터와 서비스의 기반을 보호하고 버킷 정책, 계정 권한, 로그 설정은 이용자가 책임진다 ([AWS 2026, Data protection in AWS HealthOmics](https://docs.aws.amazon.com/omics/latest/dev/data-protection.html)). 규정이나 계약 때문에 외부로 옮길 수 없는 데이터는 기관 서버에 두고 공개 데이터 분석과 옮겨도 되는 계산을 AWS에서 실행할 수도 있다.

---

## 최소 권한 정책과 암호화 키

등급을 정한 다음에는 사람과 워크플로에 필요한 권한만 준다. AWS는 사람에게는 IAM Identity Center 같은 로그인 체계를, 워크플로에는 IAM Role을 써서 둘 다 임시 자격 증명으로 접근하게 하라고 권한다 ([AWS 2026, Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)). 임시 자격 증명은 정한 시간이 지나면 만료되므로 노트북이나 스크립트에 장기 액세스 키를 두지 않고 접근한다. Role의 원리는 5장에서 설명한다. 아래 정책은 변이 분석 워크플로의 Role에 주는 권한의 예다. 이 Role은 `raw/`의 원본을 읽고 `results/`에 결과를 쓴다. 실제 워크플로 Role에는 컨테이너 이미지를 받는 ECR 권한과 로그를 쓰는 CloudWatch Logs 권한도 더한다. HealthOmics에서 실행할 Role에는 `omics:AuthorizeRunProcessing`도 필요하다 ([AWS 2026, Service roles for AWS HealthOmics](https://docs.aws.amazon.com/omics/latest/dev/permissions-service.html)). 버전 ID를 지정해 원본을 읽으려면 `s3:GetObjectVersion`도 필요하다. `raw/`에 대한 `s3:PutObject`를 허용하지 않았으므로 스크립트가 출력 경로를 잘못 적어도 원본을 덮어쓰지 못한다. 버킷 이름, 계정 번호, 키 ID는 가상의 값이므로 자기 값으로 바꾼다. 다른 Role이나 버킷 정책이 같은 경로에 쓰기를 허용하는지, KMS 키의 키 정책이 IAM 정책의 사용을 허용하는지도 따로 확인한다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListProjectPrefixes",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::amzn-s3-demo-bucket",
      "Condition": {
        "StringLike": { "s3:prefix": ["raw/*", "results/*"] }
      }
    },
    {
      "Sid": "ReadRaw",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::amzn-s3-demo-bucket/raw/*"
    },
    {
      "Sid": "ReadWriteResults",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::amzn-s3-demo-bucket/results/*"
    },
    {
      "Sid": "UseProjectKey",
      "Effect": "Allow",
      "Action": ["kms:Decrypt", "kms:GenerateDataKey"],
      "Resource": "arn:aws:kms:ap-northeast-2:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab"
    }
  ]
}
```

2023년 1월 5일부터 S3에 새로 올리는 객체는 모두 자동으로 암호화된다. S3는 객체를 저장할 때 암호화하고 읽을 때 풀며 이를 서버 측 암호화라고 한다. 기본 방식인 SSE-S3는 S3가 관리하는 키를 별도 설정 없이 바로 쓴다 ([AWS 2026, Default encryption FAQ](https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-encryption-faq.html)). SSE-S3로 암호화한 객체는 읽기 권한이 있는 요청에 S3가 자동으로 풀어서 준다. 민감 데이터에는 암호화 키를 관리하는 서비스인 AWS KMS의 키를 쓰는 SSE-KMS를 고른다. 키를 지정하지 않으면 S3는 AWS 관리형 키인 `aws/s3`을 쓰는데 이 키로는 같은 계정에서 S3 권한이 있는 다른 프로젝트의 읽기를 막지 못한다 ([AWS 2026, Troubleshoot access denied (403 Forbidden) errors in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshoot-403-errors.html)). 프로젝트별로 읽기를 나누려면 키 정책을 직접 정하는 고객 관리형 키를 만들어 버킷의 기본 암호화 키로 지정한다. 기본 암호화 키는 지정한 뒤에 올린 객체에만 적용된다 ([AWS 2026, Configuring default encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-bucket-encryption.html)). 버킷에 이미 있는 SSE-S3 객체는 S3의 `UpdateObjectEncryption`으로 새 키를 지정하면 파일을 복사하지 않고 SSE-KMS로 바꿀 수 있다 ([AWS 2026, Updating server-side encryption for existing data](https://docs.aws.amazon.com/AmazonS3/latest/userguide/update-sse-encryption.html)).

고객 관리형 키를 쓰는 SSE-KMS로 암호화한 객체를 읽을 때 S3의 `s3:GetObject`와 키의 `kms:Decrypt`가 모두 필요하다. 객체를 쓸 때는 `kms:GenerateDataKey`가 필요하다. 큰 파일을 나누어 올릴 때는 `kms:Decrypt`도 필요하다. SSE-KMS는 S3 버킷 권한 외에 KMS 키 정책과 키 호출 한도를 함께 관리한다 ([AWS 2026, Using server-side encryption with AWS KMS keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)). **그림19-1a**는 같은 FASTQ를 요청한 세 주체의 결과를 비교한다. 다른 프로젝트의 Role이 실수로 버킷 읽기 권한을 받아도 키를 쓸 권한이 없으면 S3가 요청을 거부한다. 프로젝트마다 고객 관리형 키를 따로 만들면 프로젝트가 끝났을 때 그 키의 사용 권한을 거두어 데이터 읽기를 막을 수 있다. 키를 삭제하면 그 키로 암호화한 데이터를 다시는 풀 수 없으므로 보관할 원본이 있는 동안에는 키를 삭제하지 않는다 ([AWS 2026, Delete an AWS KMS key](https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html)).

![그림 19-1. 원본 데이터 요청이 지나는 권한 검사와 접근 기록](../assets/figures/ch19_fig01_access-boundary_v2.png)

**그림 19-1. 원본 데이터 요청이 지나는 권한 검사와 접근 기록.** (a) 고객 관리형 키를 쓰는 SSE-KMS로 암호화한 FASTQ를 세 주체가 요청한 결과. S3 읽기 권한(`s3:GetObject`)과 KMS 키 권한(`kms:Decrypt`)을 모두 가진 Role만 염기서열을 읽는다. (b) 분석 작업은 인터넷을 거치지 않고 S3에 접근하는 S3 gateway endpoint를 통해 `raw/`를 읽고 `results/`에 쓴다. `raw/`에 쓰려는 요청은 거부된다. CloudTrail에서 data event를 켜면 허용한 요청과 거부한 요청이 함께 기록된다. 버킷 구성, 파일 이름, 기록은 가상의 예다.

전송 중 암호화, 네트워크 경로, 접근 기록은 버킷과 VPC에서 따로 설정한다. 버킷 정책에 `aws:SecureTransport`가 `false`인 요청을 거부하는 조건을 넣으면 HTTPS를 쓰지 않은 요청을 막는다 ([AWS 2026, Security best practices for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)). S3 gateway endpoint를 만들면 VPC 안의 인스턴스가 인터넷으로 나가는 장치인 인터넷 게이트웨이나 NAT 없이 내부망으로 S3에 바로 접근한다 ([AWS 2026, Gateway endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)). 새 버킷은 기본으로 공개 접근을 막지만 권한이 있는 사용자가 정책을 바꿀 수 있으므로 S3 Block Public Access를 켜 둔 상태로 유지한다 ([AWS 2026, Blocking public access to your Amazon S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)). 누가 어떤 객체를 읽었는지 알려면 객체를 읽고 쓴 요청의 기록인 CloudTrail의 data event를 켠다. CloudTrail은 기본 설정에서 data event를 기록하지 않으며 모든 버킷에 켜면 로그 양이 급격히 늘어난다 ([AWS 2026, Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)). 그래서 민감 데이터가 있는 버킷이나 경로를 골라 기록하면 로그 관리 부담을 줄일 수 있다. **그림19-1b**에서는 원본을 읽은 요청과 원본에 쓰려다 거부된 요청이 같은 기록에 나온다. 10장에서 설명한 HealthOmics의 sequence store를 쓰면 샘플 단위로도 권한을 나눌 수 있다. S3 URI로 접근하는 파일에 `omics:subjectId`와 `omics:sampleId` 태그가 붙어 있어 IAM 정책에서 `s3:ExistingObjectTag/omics:subjectId` 같은 조건 키로 쓸 수 있다 ([AWS 2026, Accessing HealthOmics read sets with Amazon S3 URIs](https://docs.aws.amazon.com/omics/latest/dev/s3-access.html)). 2026년 12월에 확인한 엔드포인트 표에서 서울 리전은 HealthOmics의 워크플로만 제공하고 sequence store가 있는 스토리지 서비스는 제공하지 않는다. 분석할 리전을 정하기 전에 이 표를 확인한다 ([AWS 2026, Service quotas and endpoints for AWS HealthOmics](https://docs.aws.amazon.com/general/latest/gr/healthomics-quotas.html)).

---

## 워크플로와 컨테이너 이미지의 버전 고정

스크립트 파일만 보관하면 어떤 버전의 도구가 어떤 참조 자료로 실행되었는지 알 수 없다. 같은 조건으로 다시 실행하려면 워크플로 정의, 컨테이너 이미지, 입력 매개변수, 참조 유전체, annotation 자료의 버전을 함께 고정한다. WDL, CWL, Nextflow 같은 워크플로 언어는 단계마다 입력과 출력을 정의 파일에 적게 하며 실행할 컨테이너도 지정할 수 있다. 같은 분석을 여러 워크플로 시스템으로 작성하고 Docker 같은 컨테이너와 묶어 다른 컴퓨터에서 실행하는 방법은 공개된 예제로 따라 할 수 있다 ([Strozzi et al. 2019, Methods in Molecular Biology](https://doi.org/10.1007/978-1-4939-9074-0_24)). 컨테이너 이미지는 이름 뒤의 태그로 버전을 구별하는데 태그는 나중에 다른 이미지로 옮겨질 수 있다. `latest`가 특히 자주 바뀐다. 이미지의 digest는 내용으로 계산한 SHA-256 값이어서 내용이 바뀌면 값도 바뀐다. **그림19-2a**처럼 태그로 부르면 실행한 날에 따라 다른 도구를 받을 수 있고 digest로 부르면 그 이미지가 저장소에 있는 동안 항상 같은 이미지를 받는다 ([Docker 2026, docker image pull](https://docs.docker.com/reference/cli/docker/image/pull/)).

Amazon ECR에서는 저장소를 만들 때나 만든 뒤에 태그를 덮어쓰지 못하게 설정할 수 있다 ([AWS 2026, Preventing image tags from being overwritten](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html)). 아래 첫 명령이 이 설정을 켠다. 설정을 켠 저장소에 이미 있는 태그로 다른 이미지를 올리면 오류가 나므로 도구를 갱신할 때마다 `1.1`처럼 새 태그를 만든다. 둘째 명령은 태그 `1.0`이 가리키는 이미지의 digest를 조회해 변수 `DIGEST`에 저장한다. 셋째 명령은 이미지를 받으려고 Docker를 ECR에 로그인하고 넷째 명령은 그 이미지를 받는다. 조회한 digest는 결과를 저장할 때 실행 기록에도 적는다. 워크플로 정의의 컨테이너 항목이나 이미지 매개변수에도 태그 대신 digest가 들어간 주소를 적으면 실행할 때마다 같은 이미지를 쓴다. ECR의 lifecycle policy로 오래된 이미지를 지우는 연구실은 논문에 쓴 이미지가 삭제 대상에 들어가지 않게 규칙을 정한다 ([AWS 2026, Automate the cleanup of images by using lifecycle policies in Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html)). 저장소 이름과 계정 번호는 가상의 값이다.

```bash
aws ecr put-image-tag-mutability --region ap-northeast-2 \
  --repository-name wgs-tools \
  --image-tag-mutability IMMUTABLE

DIGEST=$(aws ecr describe-images --region ap-northeast-2 \
  --repository-name wgs-tools \
  --image-ids imageTag=1.0 \
  --query 'imageDetails[0].imageDigest' --output text)

REGISTRY=111122223333.dkr.ecr.ap-northeast-2.amazonaws.com
aws ecr get-login-password --region ap-northeast-2 |
  docker login --username AWS --password-stdin "$REGISTRY"

docker pull "$REGISTRY/wgs-tools@$DIGEST"
```

![그림 19-2. 컨테이너 태그와 digest, 실행 기록의 구성](../assets/figures/ch19_fig02_pinned-run_v2.png)

**그림 19-2. 컨테이너 태그와 digest, 실행 기록의 구성.** (a) 새 이미지에 `latest` 태그를 붙여 올리면 태그는 새 이미지로 옮겨 가지만 digest는 처음 이미지를 계속 가리킨다. (b) 실행 기록 한 장이 입력 FASTQ, 참조 유전체, 워크플로, 이미지, 매개변수를 각각 가리킨다. 이 다섯 가지로 다시 실행해 VCF를 만든다. 실행 날짜, 이미지의 구성, digest, 파일 이름과 내용은 가상의 예다.

HealthOmics의 private workflow는 WDL, CWL, Nextflow로 쓴 정의를 받아 실행하며 만들고 실행하는 방법은 10장에서 설명한다 ([AWS 2026, Private workflows in HealthOmics](https://docs.aws.amazon.com/omics/latest/dev/private-workflows.html)). 한번 만든 워크플로 버전은 실행 논리를 바꿀 수 없고 버전마다 AWS 자원의 고유 주소인 ARN이 생기므로 어느 결과가 어느 버전에서 나왔는지 구별할 수 있다 ([AWS 2026, Workflow versioning in HealthOmics](https://docs.aws.amazon.com/omics/latest/dev/workflow-versions.html)). Call caching을 켜면 끝난 태스크의 출력을 S3에 저장했다가 다음 실행에서 재사용한다. HealthOmics는 태스크의 내용으로 계산한 짧은 값(hash)에 S3 ETag(S3가 객체마다 붙이는 식별값)와 컨테이너 digest를 더해 같은 태스크인지 판단한다. 난수나 실행 시각에 따라 출력이 달라지는 태스크는 캐시를 쓴 결과와 새로 계산한 결과가 다를 수 있으므로 캐시 대상에서 뺀다 ([AWS 2026, How call caching works](https://docs.aws.amazon.com/omics/latest/dev/how-run-cache.html)). 참조 자료의 버전도 결과를 바꾼다. *APOE*의 rs429358은 GRCh37에서 19번 염색체 45,411,941번, GRCh38에서 44,908,684번 위치에 있어 좌표만 적은 변이 목록은 참조 유전체의 판(build)을 모르면 해석할 수 없다 ([Ensembl 2026, rs429358, GRCh37](https://grch37.ensembl.org/Homo_sapiens/Variation/Explore?v=rs429358); [Ensembl 2026, rs429358, GRCh38](https://www.ensembl.org/Homo_sapiens/Variation/Explore?v=rs429358)). VEP는 프로그램과 같은 버전의 cache를 쓰도록 권하므로 두 버전을 함께 적는다 ([Ensembl 2026, VEP cache](https://www.ensembl.org/info/docs/tools/vep/script/vep_cache.html)). 2012년부터 2025년까지 ClinVar에 실린 변이 약 368만 개 가운데 9.3%는 분류가 한 번 이상 바뀌었다. 0.68%는 pathogenic이나 likely pathogenic에서 임상적 의미를 모르는 변이(VUS), likely benign, benign으로 바뀌거나 그 반대로 바뀐 적이 있다 ([Liang et al. 2026, Genome Medicine](https://doi.org/10.1186/s13073-026-01805-9)). 같은 VCF라도 annotation한 날짜가 다르면 보고할 변이 목록이 달라질 수 있어 ClinVar 파일의 배포 날짜를 기록한다.

---

## 실행 기록과 동등성 검증

버전을 고정한 뒤에는 실행할 때마다 실제로 쓴 값을 결과와 함께 저장한다. **그림19-2b**는 실행 하나의 기록이 가리키는 파일을 보여 준다. **표19-3**에 기록할 항목을 정리했다. HealthOmics에서 실행하면 일부가 자동으로 기록된다. `aws omics get-run --id <run ID>`는 실행한 워크플로와 버전 이름, 매개변수, 입력 자원의 digest, Nextflow의 버전을 돌려준다 ([AWS 2026, GetRun](https://docs.aws.amazon.com/omics/latest/api/API_GetRun.html)). 컨테이너 이미지와 S3 객체를 워크플로의 매개변수로 지정하면 이미지의 SHA-256 digest와 객체의 ETag도 함께 저장된다 ([AWS 2023, Secure your genomic workflows and data with AWS HealthOmics](https://aws.amazon.com/blogs/industries/secure-your-genomic-workflows-and-data-with-aws-healthomics/)). 실행 보존 방식을 `REMOVE`로 정하면 실행 수가 한도에 이르렀을 때 오래된 실행부터 `get-run`으로 조회할 수 없게 되고 CloudWatch로 보낸 기록은 지워지지 않는다 ([AWS 2026, Run retention mode](https://docs.aws.amazon.com/omics/latest/dev/run-retention.html)). 논문에 쓴 실행은 `get-run`의 출력을 JSON 파일로 받아 결과 폴더에 저장한다. 매개변수를 파일의 URI로 넘겨 시작한 실행은 `get-run`이 매개변수 대신 파일의 주소를 돌려주므로 매개변수 파일도 함께 저장한다. 이 주소는 보통 일정 시간 동안 누구나 파일을 받을 수 있는 presigned URL이므로 결과 폴더를 공유하기 전에 JSON에서 지운다. 샘플의 대응 관계와 annotation 배포 날짜처럼 서비스가 알 수 없는 항목은 연구자가 직접 적는다.

**표 19-3. 결과를 다시 만드는 데 필요한 실행 기록.**

| 항목 | 예 | 쓰는 곳 |
|---|---|---|
| 입력 데이터 | S3 URI와 버전 ID, sequence store의 read set ID | 분석한 원본 파일을 찾는다 |
| 샘플 정보 | Subject ID, sample ID, library ID | 샘플이 바뀌지 않았는지 확인한다 |
| 워크플로 | 이름, 버전, git commit | 실행한 코드를 찾는다 |
| 컨테이너 이미지 | 이미지 주소와 digest | 같은 도구 환경을 받는다 |
| 실행 환경 | 인스턴스 유형, 워크플로 실행 도구의 버전 | 계산 환경이 바뀌었는지 확인한다 |
| 매개변수 | JSON이나 YAML 파일 | 같은 옵션으로 실행한다 |
| 참조 자료 | GRCh38 FASTA 파일 이름, VEP 버전, ClinVar 배포 날짜 | 좌표와 해석이 달라진 원인을 찾는다 |
| 비교 결과 | QC 지표의 차이, 일치한 변이와 genotype의 수 | 환경을 바꾼 뒤 결과가 같은지 확인한다 |

실행 환경을 바꿀 때는 새 결과를 옛 결과와 비교한다. 인스턴스 세대가 바뀌거나 워크플로를 새 버전으로 옮길 때, CPU에서 GPU나 FPGA로 옮길 때가 여기에 든다. AstraZeneca, Illumina, AWS는 회로를 분석에 맞게 바꿔 쓰는 칩인 FPGA가 달린 인스턴스를 F1에서 F2로 바꾸면서 같은 샘플 5개를 양쪽에서 처리해 Illumina의 변이 분석 소프트웨어인 DRAGEN의 출력을 비교했다. VCF header에 적힌 실행 명령, DRAGEN이 계산한 QC 지표, 변이 목록의 세 가지를 차례로 대조했다. 명령과 옵션은 정확히 같았고 QC 지표는 날짜와 파일 이름처럼 달라질 수밖에 없는 값만 달랐다. 변이 목록은 `bcftools isec`로 비교했다. 이 명령은 두 VCF를 한쪽에만 있는 변이와 양쪽에 모두 있는 변이로 나눈다. 공개된 예에서는 한쪽에만 있는 변이가 0개, 양쪽에 있는 변이가 299,131개였고 나머지 샘플에서도 차이가 없었다(**그림19-3a**) ([AWS HPC Blog 2026, Evaluating next-generation cloud compute for large-scale genomic processing](https://aws.amazon.com/blogs/hpc/evaluating-next-generation-cloud-compute-for-large-scale-genomic-processing/)).

`bcftools isec`는 기본 설정에서 위치와 allele이 같은 변이를 짝지으므로 genotype이 달라도 양쪽에 있는 변이로 센다. 자기 VCF를 비교하려면 위치순으로 정렬한 두 VCF를 압축하고 인덱스를 만드는 명령부터 차례로 실행한다. 파일 이름이 이미 `.vcf.gz`로 끝나고 bgzip으로 압축되어 있으면 `bgzip` 명령 두 줄은 건너뛴다. 일반 gzip으로 압축한 파일은 인덱스를 만들 때 오류가 나므로 `gunzip`으로 풀고 `bgzip`부터 실행한다. 다른 variant caller의 결과를 비교할 때는 같은 deletion이나 insertion이 다르게 적힐 수 있으므로 `bcftools norm -f GRCh38.fa -m -any -Oz -o old.norm.vcf.gz old.vcf.gz`로 표기를 맞춘 파일을 각각 만들고 새 파일의 인덱스를 만든 뒤 `isec`의 입력으로 쓴다. `grep` 명령은 old에만 있는 변이(`0000.vcf`), new에만 있는 변이(`0001.vcf`), 양쪽에 있는 변이(`0002.vcf`)의 수를 파일 이름과 함께 출력한다. `0003.vcf`에는 양쪽에 있는 변이가 new의 줄로 `0002.vcf`와 같은 순서로 들어 있다. 마지막 `diff` 명령은 두 파일을 줄 단위로 비교해 genotype의 표기가 다른 변이의 수를 출력한다. `0/1`과 `0|1`처럼 표기만 다르거나 ALT의 순서가 다른 줄도 세며 QUAL과 FILTER의 차이는 세지 않는다.

```bash
bgzip old.vcf
bgzip new.vcf
bcftools index old.vcf.gz
bcftools index new.vcf.gz

bcftools isec -p isec_out old.vcf.gz new.vcf.gz
grep -vc '^#' isec_out/0000.vcf isec_out/0001.vcf isec_out/0002.vcf

GT='%CHROM %POS %REF %ALT [%GT ]\n'
diff <(bcftools query -f "$GT" isec_out/0002.vcf) \
     <(bcftools query -f "$GT" isec_out/0003.vcf) |
  grep -c '^<'
```

![그림 19-3. 변이 목록의 비교와 파일 내용의 비교](../assets/figures/ch19_fig03_equivalence_v2.png)

**그림 19-3. 변이 목록의 비교와 파일 내용의 비교.** (a) 같은 샘플을 EC2의 F1 인스턴스와 F2 인스턴스에서 처리해 얻은 두 VCF를 `bcftools isec`로 나눈 결과. `0003.vcf`에는 양쪽에 있는 변이가 F2의 줄로 들어가며 그림에서는 생략했다. 변이 수는 AWS HPC Blog에 실린 샘플 하나의 값이고 변이 행은 가상의 예다. (b) 같은 리드를 다른 압축 수준으로 저장한 두 FASTQ. 파일의 MD5는 다르고 압축을 푼 내용의 MD5는 같다. 리드와 MD5 값은 가상의 리드 2,000개를 파일 이름과 시각을 넣지 않는 `gzip -n` 옵션으로 압축해 계산한 예이며 압축 파일의 크기와 MD5는 gzip 프로그램에 따라 달라질 수 있다.

파일이 같은지 비교할 때는 바이트와 내용을 구분한다. 같은 FASTQ를 `gzip -1`과 `gzip -9`로 압축하면 압축 파일의 바이트가 달라져 MD5도 다르다. 압축을 푼 내용으로 MD5를 계산하면 두 값이 같다(**그림19-3b**). HealthOmics의 sequence store는 저장한 리드 묶음(read set)의 보관 상태를 바꾸면서 파일을 압축하고 풀기 때문에 넣은 파일과 내보낸 파일의 바이트가 같다고 볼 수 없다. HealthOmics ETag는 내용으로 계산한 값이어서 read set을 보관하는 동안 바뀌지 않는다. FASTQ는 압축을 푼 파일 전체로, BAM과 CRAM은 정렬 부분으로 이 값을 계산한다. 같은 파일을 S3 URI로 읽을 때 나오는 S3 ETag는 바이트를 나타내므로 read set을 다시 활성화하면 달라질 수 있다 ([AWS 2026, HealthOmics ETags and data provenance](https://docs.aws.amazon.com/omics/latest/dev/etags-and-provenance.html)). SSE-KMS로 암호화하거나 나누어 올린 객체의 S3 ETag는 파일의 MD5와도 다르다 ([AWS 2026, Object](https://docs.aws.amazon.com/AmazonS3/latest/API/API_Object.html)). 실행 기록에 ETag를 적을 때는 어느 ETag인지도 함께 적는다.

---

## 연구실의 기본 운영 규칙

앞에서 정한 자원 관리, 접근, 기록의 기준을 새 구성원이 바로 따를 수 있는 짧은 규칙으로 적는다. **표19-4**는 일곱 규칙과 그 규칙을 지키는 설정이다. Manifest는 샘플마다 한 줄에 ID, 입력 파일의 경로, 참조 유전체, annotation 버전을 적은 파일이며 실행 기록의 일부가 된다. 원본과 결과는 경로를 나누고 워크플로 Role에는 `raw/`의 쓰기 권한을 주지 않는다. S3 Versioning을 켜면 덮어쓰거나 지운 원본을 이전 버전으로 되돌릴 수 있다. 이 기능은 기본으로 꺼져 있고 저장한 모든 버전이 버킷 저장 공간을 차지한다 ([AWS 2026, S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)). 이전 버전을 며칠 뒤 지울지도 lifecycle rule로 정한다. `data_class` 태그에는 **표19-2**의 등급을 적어 민감 데이터가 있는 버킷을 찾는다. 태그는 만들기만 해서는 사용량 보고서에 나오지 않으며 할당 태그로 활성화해야 프로젝트별 자원 사용 내역을 나누어 볼 수 있다 ([AWS 2026, Cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)).

**표 19-4. 연구실 운영 규칙의 예.**

| 규칙 | 막으려는 문제 | 설정 |
|---|---|---|
| 실행 전에 manifest와 매개변수 파일을 저장한다 | 샘플이 바뀌거나 조건을 알 수 없는 결과 | 입력 URI, sample ID, 참조 유전체, annotation 버전을 적는 공통 양식 |
| 이미지를 digest로 지정하고 실행 기록을 결과와 함께 저장한다 | 도구의 버전을 알 수 없는 결과 | ECR의 태그 불변 설정, 워크플로 버전, `get-run`의 JSON |
| 프로젝트마다 읽을 사람과 Role을 정한다 | 담당자가 바뀐 뒤 읽지 못하는 원본, 다른 프로젝트의 읽기 | 프로젝트 Role, 프로젝트별 고객 관리형 KMS 키, 민감 데이터 경로의 CloudTrail data event |
| 원본과 결과의 경로를 나눈다 | 원본 덮어쓰기 | `raw/`, `results/` 경로와 경로별 쓰기 권한, S3 Versioning |
| 버킷과 인스턴스에 태그를 붙인다 | 어느 프로젝트의 자원인지 모르는 사용량, 데이터 등급을 알 수 없는 버킷 | `project_id`, `owner`, `data_class` 태그 |
| 긴 작업에 재시도와 checkpoint를 넣는다 | 처음부터 다시 하는 계산 | 끝난 태스크를 건너뛰는 Nextflow의 resume, HealthOmics의 call caching, 태스크의 재시도 횟수 |
| 로그와 중간 파일의 보관 기간을 정한다 | 계속 늘어나는 저장 공간 점유 | Log group의 retention, S3 lifecycle rule |

Spot 인스턴스에서 도는 작업은 중간에 멈출 수 있다. AWS는 Spot에서 한 시간 이상 걸리는 작업을 피하고 작업을 30분 이하 단위로 나누거나 checkpoint를 저장하라고 권한다 ([AWS 2026, Use Amazon EC2 Spot best practices for AWS Batch](https://docs.aws.amazon.com/batch/latest/userguide/bestpractice6.html)). 재시도를 설정하는 방법은 8장에서 설명한다. CloudWatch Logs는 보관 기간을 정하지 않으면 로그를 계속 저장하므로 로그를 묶는 단위인 log group을 만들 때 retention을 함께 정한다 ([AWS 2026, Working with log groups and log streams](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html)). HealthOmics는 실행 로그를 CloudWatch의 `/aws/omics/WorkflowLog`라는 log group에 저장하고 log group이 없으면 첫 실행 때 만든다 ([AWS 2026, Service roles for AWS HealthOmics](https://docs.aws.amazon.com/omics/latest/dev/permissions-service.html)). 이 log group의 보관 기간은 논문 심사와 재분석에 걸리는 시간을 고려해 길게 잡는다. 중간 파일을 정한 날짜에 지우려면 **표19-3**의 실행 기록으로 다시 계산할 수 있어야 한다. 프로젝트별로 권한과 자원을 나누려면 경로와 태그가 일정해야 한다. 이 규칙을 지킨 연구실이 이 장 첫머리와 같은 심사 의견을 받으면 담당자는 실행 기록에서 워크플로 버전, 이미지 digest, 참조 유전체, 매개변수를 찾고 프로젝트 Role로 FASTQ를 읽어 VCF를 만든다. 새 VCF는 논문에 쓴 VCF와 `bcftools isec`로 비교하고 genotype도 대조한다. 애니메이션 19-1은 AWS KMS 봉투 암호화의 복호화 검사와 컨테이너 digest, manifest 고정의 재현성 검증을 이어 보여 준다. 작은 연구실이 처음에 갖출 계정, 자원 한도, 교육 일정은 20장에서 설명한다.

<iframe src="../assets/animations/ch19-envelope-repro.html" title="AWS KMS 봉투 암호화와 컨테이너 digest 고정의 재현성 검증" loading="lazy" style="display:block;width:100%;height:603px;margin:1.5em 0 1em;border:0">

![AWS KMS 봉투 암호화로 S3의 임상 BAM을 보호하고 컨테이너 digest와 manifest를 고정해 2년 뒤에도 같은 VCF 체크섬을 얻는 과정](../assets/animations/ch19-envelope-repro.png)

</iframe>

**애니메이션 19-1. AWS KMS 봉투 암호화와 컨테이너 digest 고정의 재현성 검증.** 상단은 AWS KMS가 `GenerateDataKey`로 만든 평문 데이터 키로 임상 BAM을 암호화한 뒤 평문 키를 폐기하고 암호화 데이터 키를 S3에 함께 저장하는 과정과 Role별 `kms:Decrypt` 권한 검사를 보여 준다. 하단은 2년 뒤 새 도구가 ECR에 올라왔을 때 `:latest` 태그로 재실행하면 VCF 체크섬이 원본과 어긋나고 `@sha256` digest와 입력 `manifest`를 함께 고정하면 같은 체크섬을 얻는 차이를 비교한다. 파일 이름, digest, 변이 줄과 체크섬은 가상의 예다.
