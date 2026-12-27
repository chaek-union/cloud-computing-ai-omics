# 5장. AWS IAM과 IAM Role의 권한 관리

연구실 구성원 다섯 명이 하나의 AWS 계정에서 전장 유전체 시퀀싱(whole-genome sequencing, WGS) 원본 FASTQ 파일과 정렬용 EC2 서버를 함께 쓴다고 가정하자. 인턴 연구원이 임시 폴더를 정리하려고 `aws s3 rm --recursive` 명령을 실행했는데 경로를 잘못 입력해 원본 FASTQ가 들어 있는 `s3://example-lab-wgs/raw/`를 가리켰다. 모든 구성원이 버킷 전체의 쓰기와 삭제 권한을 보유했다면 수개월 동안 시퀀싱한 원본 데이터가 몇 초 만에 지워진다. 같은 연구실의 다른 대학원생은 개인 액세스 키(`AKIA`로 시작하는 문자열)를 분석용 Jupyter 노트북 코드에 적어 둔 채 공개 GitHub 저장소에 올렸다. 공개 저장소를 상시 감시하는 자동화 프로그램이 몇 분 안에 그 키를 수집해 해외 리전에 대형 GPU EC2 인스턴스를 수십 대 띄우면 하루 만에 비인가 서버가 계정의 vCPU 한도를 가득 채우고 연구실 자원을 점유한다. 두 사고는 요청을 보낸 사람이 누구인지 확인하는 인증(authentication)과 그 주체가 어느 자원에 어떤 작업을 수행할 수 있는지 허용하는 인가(authorization)를 분리하지 않은 데서 생긴다. AWS IAM(Identity and Access Management)은 AWS 계정 안의 모든 사람과 서비스에 대해 인증과 인가를 통합 제어하는 권한 관리 서비스다 ([AWS 2026, What is IAM?](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)). 앞의 2장, 3장, 4장에서 다룬 S3 버킷, EC2 인스턴스, EBS 볼륨에 대한 모든 API 호출은 실행되기 직전에 IAM의 권한 심사를 거친다. 아래에서는 사람 사용자의 접근 주체를 구분하는 기준, JSON 정책으로 작업 범위와 자원 경로를 지정하는 방법, 컴퓨팅 서버가 장기 키 없이 임시 자격 증명을 받아 쓰는 IAM Role의 동작 원리, 연구실 역할별 최소 권한 설계와 권한 오류 진단 절차를 차례대로 다룬다. 실전 EC2 인스턴스에 Role을 연결하는 과정은 6장, htslib 도구에 임시 자격 증명을 전달하는 방법은 13장, 암호화 키 정책과 접근 감사는 19장, 여러 계정을 조직 단위로 통제하는 운영 기준은 20장에서 이어진다.

---

## 루트 사용자, IAM User, IAM Group, IAM Identity Center

AWS 계정을 처음 개설하면 가입에 쓴 이메일 주소와 비밀번호로 로그인하는 루트 사용자(root user)가 하나 생긴다. 루트 사용자는 계정의 결제 수단 변경, 지원 플랜 조정, 계정 해지를 포함해 모든 AWS 서비스와 자원에 대한 무제한 권한을 가진다. 계정 내부의 IAM 정책은 루트 사용자에 적용되지 않으므로 루트 로그인 정보가 유출되면 연구실 계정 전체와 연구비 결제 카드가 동시에 위험에 노출된다. AWS는 루트 사용자에 물리 보안 키나 인증 앱을 이용한 다중 인증(multi-factor authentication, MFA)을 반드시 등록하고 장기 액세스 키를 만들지 않으며 일상 분석이나 서버 관리에 루트 사용자를 쓰지 말라고 권한다 ([AWS 2026, Root user best practices for your AWS account](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html)). 계정 개설 직후에는 일상 작업을 수행할 개별 주체를 따로 만들어 쓴다. 개별 주체 가운데 가장 오래된 형태인 IAM User는 하나의 AWS 계정 안에 생성하는 개인 사용자나 장기 프로그램 단위다 ([AWS 2026, IAM users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html)). IAM User는 고유한 이름과 식별자를 가지며 웹 콘솔 로그인용 비밀번호나 터미널과 스크립트에서 쓰는 액세스 키 쌍(Access Key ID와 Secret Access Key)을 보유할 수 있다. IAM User의 액세스 키는 `AKIA`로 시작하며 관리자가 직접 비활성화하거나 삭제할 때까지 기한 없이 유효하다 ([AWS 2026, IAM identifiers](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_identifiers.html)). 장기 액세스 키가 노트북 설정 파일이나 코드 저장소에서 유출되면 사용자가 알아차리기 전까지 외부에서 계속 호출할 수 있으므로 공용 계정을 여럿이 나누어 쓰면 보안 위험이 커진다 ([AWS 2026, Manage access keys for IAM users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html)). 연구실 구성원마다 별도의 로그인 주체를 두고 콘솔 접근에 MFA를 적용하면 누가 언제 인스턴스를 실행하고 객체를 지웠는지 기록으로 정확히 구분할 수 있다.

연구실 인원이 늘고 학기마다 인턴 합류와 대학원생 졸업이 반복되면 IAM User 한 사람씩 권한 정책을 붙이고 떼는 방식은 곧 관리가 어긋난다. IAM Group은 같은 역할을 맡은 여러 IAM User를 묶어 권한을 일괄 부여하는 집합이다 ([AWS 2026, IAM user groups](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_groups.html)). 연구실에서는 관리자용 `lab-admins`, 전장 유전체 분석 담당자용 `wgs-analysts`, 결과 확인 전용 `intern-readonly`처럼 직무별 그룹을 만들고 정책을 그룹 단위로 부착한다. 새 대학원생이 분석팀에 들어오면 `wgs-analysts` 그룹에 추가하는 한 번의 조치로 필요한 S3와 EC2 권한이 부여되고 프로젝트에서 빠지거나 졸업하면 그룹에서 제외하거나 계정을 비활성화해 권한을 바로 제거한다. IAM Group을 설계할 때는 세 가지 구조 규칙을 확인한다. 그룹 안에 다른 그룹을 중첩하거나 S3 버킷 정책 같은 리소스 기반 정책의 `Principal` 항목에 IAM Group을 지정하는 기능은 제공되지 않으며 한 명의 IAM User가 여러 그룹에 동시에 속해 각 그룹이 허용한 권한을 합쳐 받는 방식으로 동작한다. 현대적인 AWS 운영에서는 사람 로그인에 AWS IAM Identity Center를 쓰는 방식을 권장한다 ([AWS 2026, Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)). IAM Identity Center는 연구실이나 대학 기관의 단일 로그인 포털로 구성원을 인증한 뒤 각자에게 배정된 권한 집합(permission set)을 통해 AWS 계정에 들어가게 한다 ([AWS 2026, What is IAM Identity Center?](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)). 이때 콘솔과 AWS CLI 모두 정해진 시간이 지나면 자동으로 만료되는 임시 자격 증명을 받으며 권한 집합의 세션 지속 시간은 기본 1시간에서 최대 12시간까지 조정할 수 있다 ([AWS 2026, Set session duration for AWS accounts](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtosessionduration.html)). 연구실이 공개 데이터 실습 계정과 민감한 임상 유전체 분석 계정을 분리해 운영할 때도 IAM Identity Center 포털 한 곳에서 계정별 권한을 관리할 수 있으며 다중 계정 조직 설정은 20장에서 자세히 다룬다. **표5-1**은 루트 사용자, IAM User, IAM Group, IAM Identity Center, IAM Role의 대상과 자격 증명 특성을 비교한다.

**표 5-1. AWS 접근 주체와 권한 묶음의 비교.**

| 구분 | 대상 | 자격 증명 종류 | 자동 만료 | 연구실 권장 용도 |
|---|---|---|---|---|
| 루트 사용자 | AWS 계정 소유자 | 이메일 비밀번호(MFA 필수, 액세스 키 미생성) | 콘솔 세션만 만료 | 계정 최초 설정, 결제 변경, 계정 해지 |
| IAM User | 단일 계정 내 개인 또는 외부 장기 프로그램 | 비밀번호, 장기 액세스 키(`AKIA...`) | 액세스 키는 수동 삭제 전까지 유지 | Identity Center를 쓸 수 없는 소규모 단독 계정의 예외적 사용 |
| IAM Group | 같은 직무의 IAM User 묶음 | 자체 자격 증명 없음 | 해당 없음 | `lab-admins`, `wgs-analysts`, `intern-readonly` 같은 역할별 권한 일괄 관리 |
| IAM Identity Center | 연구실과 기관의 모든 사람 구성원 | 포털 로그인 후 발급되는 임시 자격 증명 | 1~12시간(기본 1시간) 뒤 자동 만료 | 사람 사용자의 콘솔과 CLI 기본 로그인 방식 |
| IAM Role | EC2, Batch, Lambda, HealthOmics 등 컴퓨팅 서비스나 권한 위임 주체 | AWS STS 임시 자격 증명(`ASIA...`, SessionToken) | 설정 시간 만료 후 자동 무효화, EC2는 자동 교체 | 모든 분석 서버, 파이프라인, 교차 계정 위임 작업 |

---

## IAM 정책의 구조와 작업 범위

누구인지 확인하는 인증을 마친 뒤 실제 작업 범위를 결정하는 문서는 JSON 형식의 IAM 정책(policy)이다 ([AWS 2026, Policies and permissions in AWS Identity and Access Management](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)). 정책 안의 각 규칙 묶음인 `Statement`는 `Effect`, `Action`, `Resource`, 그리고 선택 항목인 `Condition` 네 요소로 작업 범위를 정한다 ([AWS 2026, IAM JSON policy element reference](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html)). `Effect`에는 허용을 뜻하는 `Allow`와 차단을 뜻하는 `Deny` 두 값만 들어간다. `Action`은 `서비스:동작` 형식으로 구체적인 AWS API 호출을 열거한다. S3에서는 버킷 안 객체 목록을 읽는 `s3:ListBucket`, 파일 내용을 내려받는 `s3:GetObject`, 파일을 올리거나 같은 키를 덮어쓰는 `s3:PutObject`, 파일을 지우는 `s3:DeleteObject`가 서로 다른 동작으로 분리되어 있으며 EC2에서는 서버를 생성하는 `ec2:RunInstances`와 중지하는 `ec2:StopInstances`가 따로 나뉜다 ([AWS 2026, Actions, resources, and condition keys for Amazon S3](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazons3.html); [AWS 2026, Actions, resources, and condition keys for Amazon EC2](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonec2.html)). `Action`에 `s3:*`처럼 별표를 적으면 읽기와 객체 삭제, 버킷 삭제, 공개 정책 변경까지 모든 동작이 한꺼번에 열리므로 원본 유전체 버킷에서는 사용을 금지한다. `Resource`는 동작을 적용할 대상을 ARN(Amazon Resource Name)으로 지목하며 기본 형식은 `arn:aws:서비스:리전:계정ID:자원`이다 ([AWS 2026, Identify AWS resources with Amazon Resource Names (ARNs)](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference-arns.html)). S3 버킷 이름은 전 세계에서 유일하므로 S3 ARN에서는 리전과 계정 ID 칸을 비워 콜론 세 개를 연달아 적고(`arn:aws:s3:::example-lab-wgs`), EC2 인스턴스 ARN에는 서울 리전과 계정 번호를 모두 적는다(`arn:aws:ec2:ap-northeast-2:111122223333:instance/*`). 처음 S3 정책을 작성할 때 가장 자주 틀리는 부분은 버킷 자체 ARN과 버킷 안 객체 ARN의 구분이다 ([AWS 2026, Grant read and write access to Amazon S3 bucket objects](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_s3_rw-bucket.html)). `s3:ListBucket`은 버킷 자체에 수행하는 작업이므로 뒤에 슬래시와 별표가 없는 `arn:aws:s3:::example-lab-wgs`를 지정하고 `s3:GetObject`와 `s3:PutObject`는 버킷 안의 개별 파일에 수행하는 작업이므로 `arn:aws:s3:::example-lab-wgs/raw/*`처럼 경로와 `/*`를 붙인다. 반대로 `s3:GetObject`의 대상에 `/*`를 빠뜨리면 파일 내려받기가 모두 `AccessDenied`로 실패하고 `s3:ListBucket`에 `raw/*`를 넣으면 `aws s3 ls`와 `aws s3 sync`가 오류를 낸다. **그림5-1**에 연구실 계정의 사람 주체와 서버 주체, 그리고 정책의 네 요소가 S3 버킷의 두 prefix에 적용되는 범위를 그렸다.

![그림 5-1. 연구실 AWS 계정의 접근 주체와 IAM 정책의 작업 범위](../assets/figures/ch05_fig01_iam-entities-and-scope_v2.png)

**그림 5-1. 연구실 AWS 계정의 접근 주체와 IAM 정책의 작업 범위.** (a) AWS 계정 안에서 사람 구성원은 IAM Identity Center나 IAM Group(`wgs-analysts`)으로 접근하고 EC2 인스턴스는 instance profile을 통해 IAM Role(`role/wgs-aligner-01`)을 맡아 임시 자격 증명으로 S3에 접근한다. 유효 시간을 나타낸 막대의 길이는 실제 시간에 비례하지 않는다. (b) IAM 정책 JSON의 `Effect`, `Action`, `Resource` ARN, `Condition` 네 요소가 버킷 `lab01-wgs`의 `raw/S01_R1.fastq.gz`(읽기 허용, 삭제 차단)와 `results/S01.bam`(읽기와 쓰기 허용)에 적용되는 범위. 버킷 이름, Role 이름, 파일 이름은 가상의 예다.

`Condition` 블록은 요청에 자동으로 붙는 문맥 정보를 검사해 허용 조건을 한 단계 더 좁힌다 ([AWS 2026, AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)). `s3:ListBucket`은 버킷 전체 ARN에 부여하되 `Condition`에 `StringLike` 연산자와 `s3:prefix` 키로 `["raw", "raw/*", "results", "results/*"]`를 지정하면 다른 과제의 폴더 목록은 조회에서 제외된다 ([AWS 2026, Identity-based policy examples for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-policies-s3.html)). `aws:RequestedRegion`을 `ap-northeast-2`로 제한하면 실수로 해외 리전에 EC2 인스턴스를 띄우거나 데이터를 복사하는 비인가 자원 생성 사고를 막을 수 있다. `Deny` 규칙에 `Bool` 조건 `aws:SecureTransport: false`를 걸면 암호화하지 않은 HTTP 요청을 차단해 모든 S3 전송이 HTTPS를 거치도록 강제한다. EC2 실행 권한에서는 `ec2:InstanceType` 조건 키를 써서 승인된 정렬용 유형(`m6i.2xlarge`, `c8g.8xlarge`) 외의 대형 GPU 인스턴스 생성을 막을 수 있다. 아래 JSON은 버킷 목록 조회 범위 제한, `raw/` 읽기, `results/` 쓰기, 원본 삭제 차단, 암호화하지 않은 HTTP 전송 차단, 승인 외 EC2 유형 차단을 하나의 정책 예시로 묶은 것이다. 요청이 AWS에 도착하면 IAM은 정해진 판정 순서에 따라 허용 여부를 결정한다 ([AWS 2026, Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)). 모든 요청은 아무 규칙도 없을 때 차단되는 기본 거부(implicit deny) 상태에서 출발한다. 이어서 요청에 적용되는 모든 정책을 훑어 하나라도 일치하는 명시적 거부(`Effect: Deny`, explicit deny)가 있으면 다른 정책에 `Allow`가 몇 개 있든 즉시 요청을 거부한다. 명시적 거부가 하나도 없을 때만 일치하는 명시적 허용(`Effect: Allow`, explicit allow)이 있는지 확인해 있으면 통과시키고 없으면 기본 거부로 차단한다. **그림5-2a**처럼 `raw/`에 대한 `s3:DeleteObject`를 명시적 거부로 막아 두면 분석가가 속한 다른 그룹에 넓은 S3 권한이 들어 있더라도 원본 FASTQ 삭제 명령은 항상 거부된다. 애니메이션 5-1에 원본 읽기, 원본 삭제, 결과 쓰기, 미승인 리전 EC2 생성 요청 네 건이 명시적 거부, 명시적 허용, 기본 거부 3단계를 차례대로 지나며 판정되는 과정을 그렸다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListAssignedPrefixes",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::example-lab-wgs",
      "Condition": {
        "StringLike": {
          "s3:prefix": ["raw", "raw/*", "results", "results/*"]
        }
      }
    },
    {
      "Sid": "ReadRawFastq",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-lab-wgs/raw/*"
    },
    {
      "Sid": "WriteResults",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::example-lab-wgs/results/*"
    },
    {
      "Sid": "DenyDeleteRaw",
      "Effect": "Deny",
      "Action": ["s3:DeleteObject", "s3:DeleteObjectVersion"],
      "Resource": "arn:aws:s3:::example-lab-wgs/raw/*"
    },
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::example-lab-wgs",
        "arn:aws:s3:::example-lab-wgs/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    },
    {
      "Sid": "DenyUnapprovedInstanceTypes",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:ap-northeast-2:111122223333:instance/*",
      "Condition": {
        "StringNotEquals": {
          "ec2:InstanceType": ["m6i.2xlarge", "c8g.8xlarge"]
        }
      }
    }
  ]
}
```

<iframe src="../assets/animations/ch05-policy-evaluation.html" title="IAM 3단계 정책 판정과 작업 범위 검사 과정" loading="lazy" style="display:block;width:100%;height:577px;margin:1.5em 0 1em;border:0">

![IAM 3단계 정책 판정과 작업 범위 검사 과정](../assets/animations/ch05-policy-evaluation.png)

</iframe>

**애니메이션 5-1. IAM 3단계 정책 판정과 작업 범위.** 연구실 API 요청 네 건이 IAM 정책 규칙(Effect, Action, Resource, Condition)과 대조되며 명시적 거부, 명시적 허용, 기본 거부 순서를 지난다. 원본 FASTQ 삭제 요청은 1단계 명시적 거부에서 다른 허용 규칙을 무시하고 차단되며 서울 리전 조건에 맞지 않는 EC2 생성 요청은 3단계 기본 거부로 차단된다. 버킷 이름과 파일 이름은 가상의 예다.

IAM 정책은 관리 주체와 부착 대상에 따라 몇 가지 유형으로 나뉘며 **표5-2**에 그 차이를 비교했다 ([AWS 2026, Managed policies and inline policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html); [AWS 2026, Identity-based policies and resource-based policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_identity-vs-resource.html)). 관리 주체 기준에서 AWS 관리형 정책(AWS managed policy)은 `AmazonS3ReadOnlyAccess`나 `AmazonSSMManagedInstanceCore`처럼 AWS가 미리 작성해 유지하는 독립 문서로 초기 설정이 빠르지만 계정 내 모든 버킷을 한꺼번에 여는 등 범위가 넓을 때가 많다. 고객 관리형 정책(customer managed policy)은 연구실이 직접 JSON을 작성해 고유 ARN과 변경 버전을 관리하는 독립 문서이며 여러 IAM Group과 IAM Role에 재사용하면서 버킷과 리전을 정밀하게 제한할 수 있다. 인라인 정책(inline policy)은 특정 IAM User, Group, Role 하나에 직접 내장되어 그 주체를 삭제하면 함께 사라지므로 다른 주체에 재사용하지 않을 단발성 예외에만 쓴다. 부착 대상 기준에서 위 세 가지는 모두 주체에 붙는 자격 증명 기반 정책(identity-based policy)이며 이미 부착 대상이 주체이므로 JSON 안에 `Principal` 항목을 생략한다. S3 버킷 정책(S3 bucket policy)처럼 S3 버킷이나 KMS 키 같은 자원 자체에 직접 붙이는 문서를 리소스 기반 정책(resource-based policy)이라고 하며 누가 접근할 수 있는지 밝히는 `Principal` 항목을 반드시 적는다 ([AWS 2026, Bucket policies for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html)). 외부 시퀀싱 센터가 다른 AWS 계정에서 연구실 버킷의 `incoming/` 폴더로 FASTQ 파일을 직접 납품할 때는 연구실 계정에 외부용 IAM User를 새로 만들지 않고 S3 버킷 정책의 `Principal`에 시퀀싱 센터 계정이나 Role ARN을 지정해 `incoming/*`에 대한 `s3:PutObject`만 허용한다. 같은 AWS 계정 안에서는 자격 증명 기반 정책과 리소스 기반 정책 중 한쪽에만 `Allow`가 있어도 명시적 `Deny`가 없으면 요청이 통과된다. 서로 다른 AWS 계정 사이의 교차 계정 요청에서는 외부 계정의 자격 증명 기반 정책과 연구실 버킷의 리소스 기반 정책 두 곳 모두에 `Allow`가 있어야 접근이 허용된다.

**표 5-2. IAM 정책의 관리 방식과 부착 대상 비교.**

| 정책 유형 | 부착 대상 | `Principal` 항목 | 재사용과 버전 관리 | 연구실 활용 예 |
|---|---|---|---|---|
| AWS 관리형 정책 | IAM User, Group, Role | 적지 않음 | AWS가 작성하고 갱신, 다수 주체에 부착 가능 | Session Manager 접속용 `AmazonSSMManagedInstanceCore` |
| 고객 관리형 정책 | IAM User, Group, Role | 적지 않음 | 연구실이 버전 관리하며 여러 그룹과 Role에 재사용 | 특정 버킷 `raw/` 읽기와 `results/` 쓰기 정책 |
| 인라인 정책 | 단일 IAM User, Group, Role | 적지 않음 | 한 주체에 1:1 종속, 주체 삭제 시 함께 삭제 | 특정 Role 하나에만 적용할 예외적 제한 규칙 |
| 리소스 기반 정책(S3 버킷 정책) | S3 버킷 같은 AWS 자원 | 필수 기재 | 버킷당 하나의 JSON 정책으로 관리 | 외부 시퀀싱 센터 계정의 `incoming/*` 업로드 허용, HTTPS 강제 |

---

## IAM Role과 임시 자격 증명의 원리

사람은 IAM Identity Center나 IAM Group을 통해 로그인하고 EC2 인스턴스, AWS Batch 작업, Lambda 함수, AWS HealthOmics 실행처럼 몇 시간씩 자동으로 도는 컴퓨팅 서비스는 사람 로그인과 분리된 전용 인증 방식을 쓴다. 분석 스크립트나 Docker 이미지, 서버의 `~/.aws/credentials` 파일에 `AKIA` 장기 액세스 키를 넣어 두면 이미지나 스냅샷을 공유하는 순간 키가 그대로 외부에 복사된다. IAM Role은 비밀번호나 장기 액세스 키 없이 권한 묶음에 이름을 붙여 두고 신뢰하는 서비스나 허가된 주체가 필요할 때 잠시 맡아(assume) 쓰는 접근 주체다 ([AWS 2026, IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)). 모든 IAM Role은 두 가지 JSON 정책으로 구성된다. 첫째인 신뢰 정책(trust policy)은 Role 자체에 붙는 리소스 기반 정책으로 어떤 서비스나 계정(`Principal`)이 `sts:AssumeRole`을 호출해 이 Role을 맡을 수 있는지 정한다. 둘째인 권한 정책(permissions policy)은 Role을 맡은 뒤 S3나 CloudWatch 같은 AWS 자원에 어떤 작업을 수행할 수 있는지 정한다. 허가된 주체가 Role을 맡으면 AWS STS(Security Token Service)가 신뢰 정책을 확인한 뒤 `ASIA`로 시작하는 `AccessKeyId`, `SecretAccessKey`, `SessionToken`, 그리고 만료 시각으로 이루어진 임시 자격 증명을 발급한다 ([AWS 2026, Temporary security credentials in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html); [AWS 2026, AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)). STS `AssumeRole`이 발급하는 임시 자격 증명은 Role 설정에 따라 15분에서 최대 12시간 동안만 유효하며 만료 시각이 지나면 AWS가 해당 자격 증명으로 서명된 모든 요청을 거부한다. 사용자가 EC2 인스턴스를 띄우면서 특정 IAM Role을 붙이려면 그 사용자에게 해당 Role ARN을 서비스로 넘길 수 있는 `iam:PassRole` 권한이 별도로 있어야 한다 ([AWS 2026, Grant a user permissions to pass a role to an AWS service](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)). `iam:PassRole`의 `Resource`를 `*`로 열어 두면 일반 분석 권한만 가진 사용자가 관리자 Role을 붙인 EC2 서버를 새로 만든 뒤 그 서버에 접속해 관리자 권한을 얻는 권한 상승 사고가 생기므로 반드시 지정된 워커 Role ARN과 `iam:PassedToService: ec2.amazonaws.com` 조건으로 좁혀 둔다. 아래 두 JSON은 EC2 서비스만 맡을 수 있는 신뢰 정책과 `example-lab-wgs` 버킷의 `raw/` 읽기 및 `results/` 쓰기만 허용하는 권한 정책이며 **그림5-2b**에 신뢰 정책, STS 발급, 권한 정책, `iam:PassRole` 검사의 연결 구조를 그렸다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListInputAndOutput",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::example-lab-wgs",
      "Condition": {
        "StringLike": {
          "s3:prefix": ["raw", "raw/*", "results", "results/*"]
        }
      }
    },
    {
      "Sid": "ReadRawFastq",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-lab-wgs/raw/*"
    },
    {
      "Sid": "WriteResults",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::example-lab-wgs/results/*"
    }
  ]
}
```

![그림 5-2. IAM 정책 판정 순서와 IAM Role의 신뢰 정책, 권한 정책, iam:PassRole](../assets/figures/ch05_fig02_policy-eval-and-role_v2.png)

**그림 5-2. IAM 정책 판정 순서와 IAM Role의 신뢰 정책, 권한 정책, `iam:PassRole`.** (a) 요청이 도착하면 명시적 거부(Explicit Deny), 명시적 허용(Explicit Allow), 기본 거부(Implicit Deny) 순서로 판정하며 `raw/S01.fastq.gz` 삭제 요청은 차단되고 `results/S01.bam` 쓰기 요청은 통과된다. (b) 분석가가 `iam:PassRole` 검사를 통과해 EC2에 `role/wgs-aligner-01`을 전달하면 EC2 서비스가 신뢰 정책을 거쳐 AWS STS로부터 임시 자격 증명을 받고 권한 정책 범위 안에서 S3(`s3://lab01-wgs`)에 접근한다. 버킷 이름, Role 이름, 파일 이름은 가상의 예다.

EC2는 IAM Role 하나를 감싸는 instance profile이라는 컨테이너를 만들어 인스턴스에 연결한다 ([AWS 2026, Use instance profiles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2_instance-profiles.html)). IAM 콘솔에서 EC2용 Role을 생성하면 같은 이름의 instance profile이 자동으로 만들어지고 AWS CLI로 구성할 때는 instance profile을 따로 생성해 Role을 넣은 뒤 인스턴스에 연결한다(실습 절차는 6장). 인스턴스가 실행 중일 때 임시 자격 증명은 서버 내부에서만 접속할 수 있는 링크 로컬 주소 `169.254.169.254`의 인스턴스 메타데이터 서비스(IMDSv2)를 통해 제공된다 ([AWS 2026, Use the Instance Metadata Service to access instance metadata](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)). IMDSv2는 단순 `GET` 요청을 거부하고 `PUT` 요청으로 세션 토큰을 먼저 받아 헤더에 담아야 메타데이터를 돌려주므로 웹 응용 프로그램의 취약점을 악용해 자격 증명을 빼내는 공격을 막는다. 서버 안에서 실행하는 AWS CLI와 boto3 같은 AWS SDK는 IMDSv2에서 임시 자격 증명을 자동으로 읽어 매 S3 요청에 서명한다. AWS는 기존 자격 증명이 만료되기 최소 5분 전에 새 임시 자격 증명을 메타데이터에 올려 두고 CLI와 SDK가 이를 자동으로 교체하므로 수십 시간 걸리는 전장 유전체 정렬 도중에도 인증이 끊기지 않는다 ([AWS 2026, Retrieve security credentials from instance metadata](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-metadata-security-credentials.html)). 애니메이션 5-2처럼 EC2 인스턴스는 만료 전에 새 자격 증명을 받아 `S01_R1.fastq.gz`를 끝까지 읽고 이전 자격 증명이 다른 컴퓨터로 유출되더라도 만료 시각이 지난 뒤 보낸 요청은 S3가 거부한다. `s3:PutObject` 권한이 있으면 같은 키의 객체를 덮어쓸 수 있으므로 결과 파일의 키에는 실행 번호나 날짜를 넣어 이전 결과를 보존한다. AWS HealthOmics의 워크플로 실행도 전용 IAM Role을 맡아 동작하며 필요한 입력 버킷과 출력 버킷만 허용하도록 설정한다 ([AWS 2023, Secure your genomic workflows and data with AWS HealthOmics](https://aws.amazon.com/blogs/industries/secure-your-genomic-workflows-and-data-with-aws-healthomics/)). AWS SDK를 직접 쓰지 않는 `htslib`(`samtools`, `bcftools`)은 IMDSv2에서 Role 자격 증명을 스스로 받아 오지 못하므로 13장에서 설명하는 자격 증명 내보내기 절차가 필요하다.

<iframe src="../assets/animations/ch05-role-credentials.html" title="EC2가 IAM Role의 임시 자격 증명을 받아 쓰고 교체하는 과정" loading="lazy" style="display:block;width:100%;height:505px;margin:1.5em 0 1em;border:0">

![EC2가 IAM Role의 임시 자격 증명을 받아 쓰고 교체하는 과정](../assets/animations/ch05-role-credentials.png)

</iframe>

**애니메이션 5-2. IAM Role의 임시 자격 증명.** EC2 인스턴스가 메타데이터에서 얻은 자격 증명으로 S3의 FASTQ를 읽는다. 만료되기 전에 새 자격 증명을 받아 읽기를 이어 가며 만료된 자격 증명으로 보낸 요청은 거부된다. 막대의 길이는 유효 시간의 비율이고 실제 시간을 나타내지 않는다. 버킷과 파일 이름은 가상의 예다.

---

## 최소 권한 원칙과 연구실 권한 설계

최소 권한 원칙(principle of least privilege)은 사람과 컴퓨팅 주체 모두에게 맡은 작업을 끝내는 데 꼭 필요한 API 동작, 자원 ARN, 실행 조건만 허용하는 설계 기준이다 ([AWS 2026, Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)). 전장 유전체 연구실에 이 기준을 적용하면 **표5-3**처럼 WGS 정렬용 EC2 워커 Role, 대학원생 분석가 그룹, 연구 책임자(PI), 외부 협업자 네 주체의 권한 범위가 서로 다르다. 정렬용 EC2 워커 Role은 `raw/`의 FASTQ를 읽고 `results/`에 정렬 BAM과 VCF를 기록하며 `aws s3 sync`에 필요한 두 prefix의 `s3:ListBucket`만 허용받고 삭제 권한은 제외한다. 대학원생 분석가 그룹은 서울 리전(`ap-northeast-2`)에서 승인된 유형의 EC2 인스턴스를 실행하거나 중지하고 지정된 정렬 워커 Role(`lab-wgs-aligner-role`)만 `iam:PassRole`로 넘기며 CloudWatch 로그를 조회하고 `results/`를 관리한다. 분석가 그룹의 정책에는 `raw/` 객체 삭제 금지와 해외 리전 인스턴스 생성 금지를 명시적 `Deny`로 넣어 두어 실수 명령이 들어와도 원본 데이터와 승인된 리전 자원 범위를 보호한다. PI는 `reports/` 폴더의 요약 보고서와 자원 사용량 및 한도 알림 화면만 읽기 전용으로 확인하도록 범위를 제한한다. 외부 협업자에게는 승인된 공동 연구 기간 동안 `shared/cohort1/` prefix만 읽을 수 있는 S3 버킷 정책이나 별도의 제한된 권한 집합을 부여한다. 넓은 관리자 권한으로 시작한 뒤 나중에 줄이려고 하면 쓰지 않는 권한이 그대로 방치되므로 아래 대학원생 분석가용 고객 관리형 정책 JSON처럼 좁은 규칙으로 시작해 실제 작업에 필요한 동작만 추가한다. 민감한 임상 유전체 데이터의 SSE-KMS 고객 관리형 키 권한(`kms:Decrypt`, `kms:GenerateDataKey`)과 CloudTrail 데이터 이벤트 기록, NIH 통제 접근 데이터 규정은 19장에서, AWS Organizations 다중 계정과 서비스 제어 정책(SCP)을 통한 리전과 자원 한도 통제 기준은 20장에서 자세히 다룬다.

**표 5-3. 유전체 연구실 주체별 최소 권한 설계.**

| 주체 | 접근 방식 | 허용 작업과 자원 범위 | 차단할 위험 작업 |
|---|---|---|---|
| WGS 정렬 EC2 워커 Role | EC2 instance profile과 IMDSv2 임시 자격 증명 | `raw/*`의 `s3:GetObject`, `results/*`의 `s3:GetObject`와 `s3:PutObject`, 두 prefix의 `s3:ListBucket` | 모든 S3 삭제(`s3:DeleteObject`), `raw/*` 쓰기, IAM 변경 |
| 대학원생 분석가 그룹 | IAM Identity Center 권한 집합 또는 `wgs-analysts` IAM Group | 서울 리전의 승인 EC2 실행과 중지, 지정 워커 Role 1개에 대한 `iam:PassRole`, CloudWatch Logs 조회, `raw/*` 읽기와 `results/*` 쓰기 | `raw/*` 삭제, 해외 리전 EC2 생성, 미승인 대형 GPU 인스턴스 실행, 관리자 Role 전달 |
| PI | IAM Identity Center 읽기 전용 권한 집합 | `reports/*`의 `s3:GetObject`, AWS Budgets 한도 알림과 사용량 조회 | EC2 생성과 종료, 원본 FASTQ 수정과 삭제, IAM 정책 변경 |
| 외부 협업자 | 교차 계정 S3 버킷 정책 또는 기한 제한 권한 집합 | `shared/cohort1/*`의 `s3:ListBucket`과 `s3:GetObject` | 다른 과제 prefix 접근, 모든 쓰기와 삭제, 컴퓨팅 자원 생성 |

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListLabPrefixes",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::example-lab-wgs",
      "Condition": {
        "StringLike": {
          "s3:prefix": ["raw", "raw/*", "results", "results/*"]
        }
      }
    },
    {
      "Sid": "ReadRawAndManageResults",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-lab-wgs/raw/*"
    },
    {
      "Sid": "WriteResultsPrefix",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::example-lab-wgs/results/*"
    },
    {
      "Sid": "PassOnlyAlignerRole",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::111122223333:role/lab-wgs-aligner-role",
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "ec2.amazonaws.com"
        }
      }
    },
    {
      "Sid": "DenyDeleteRaw",
      "Effect": "Deny",
      "Action": ["s3:DeleteObject", "s3:DeleteObjectVersion"],
      "Resource": "arn:aws:s3:::example-lab-wgs/raw/*"
    },
    {
      "Sid": "DenyNonSeoulEC2",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": "ap-northeast-2"
        }
      }
    }
  ]
}
```

최소 권한 정책을 적용한 환경에서는 새 파이프라인 단계나 명령을 처음 실행할 때 `AccessDenied`나 `UnauthorizedOperation` 오류를 자주 만난다. 오류를 없애려고 정책에 `*`를 넣기 전에 두 단계의 진단으로 빠진 권한을 정확히 찾아낸다 ([AWS 2026, Troubleshoot access denied error messages](https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot_access-denied.html)). 첫째로 오류가 발생한 터미널이나 EC2 셸에서 `aws sts get-caller-identity`를 실행해 지금 요청에 서명하고 있는 주체가 누구인지 확인한다. `sts:GetCallerIdentity`는 별도의 IAM 권한이 없어도 항상 호출할 수 있고 심지어 해당 동작을 명시적으로 거부하는 정책이 붙어 있어도 정상 응답을 돌려준다 ([AWS 2026, GetCallerIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_GetCallerIdentity.html)). 출력된 `Account` 번호와 `Arn`을 보면 의도한 EC2 Role이나 Identity Center 권한 집합이 적용되었는지, 예전에 설정한 다른 CLI 프로필이 적용되었는지 바로 판별된다. 둘째로 `AccessDenied` 오류 문장 안에서 요청 주체 ARN, 실패한 API `Action` 이름(예: `s3:ListBucket`이나 `iam:PassRole`), 대상 `Resource` ARN, 그리고 거부 사유가 명시적 거부(explicit deny)인지 허용 정책 부재(no identity-based policy allows)인지 네 항목을 읽는다. 13장에서도 다루듯 버킷의 `s3:ListBucket` 권한이 없는 상태에서는 존재하지 않는 파일 이름을 요청해도 S3가 403 `AccessDenied`를 반환하므로 파일 경로 오타도 함께 점검한다. 거부 사유가 명시적 거부라면 새 `Allow`를 덧붙여도 차단이 유지되므로 그룹 정책, S3 버킷 정책, 또는 조직의 SCP(20장) 가운데 일치하는 `Deny` 규칙을 찾아 원인을 확인한다. 허용 정책 부재라면 실패한 `Action`에 맞는 ARN 형식(버킷 ARN과 `/*` 객체 ARN의 구분)과 요청 리전(`ap-northeast-2`)이 정책과 일치하는지 대조한 뒤 꼭 필요한 동작 한 줄만 고객 관리형 정책에 추가해 다시 실행한다. 아래 명령과 출력 예시는 현재 EC2 Role의 신원을 확인하고 `raw/` 삭제가 명시적 거부로 차단된 메시지를 읽는 모습이다.

```bash
aws sts get-caller-identity
# {
#   "UserId": "AROAEXAMPLE1234567890:i-0123456789abcdef0",
#   "Account": "111122223333",
#   "Arn": "arn:aws:sts::111122223333:assumed-role/lab-wgs-aligner-role/i-0123456789abcdef0"
# }

aws s3 rm s3://example-lab-wgs/raw/S01_R1.fastq.gz
# delete failed: s3://example-lab-wgs/raw/S01_R1.fastq.gz
# An error occurred (AccessDenied) when calling the DeleteObject operation:
# User: arn:aws:sts::111122223333:assumed-role/lab-wgs-aligner-role/i-0123456789abcdef0
# is not authorized to perform: s3:DeleteObject on resource:
# "arn:aws:s3:::example-lab-wgs/raw/S01_R1.fastq.gz"
# with an explicit deny in an identity-based policy
```
