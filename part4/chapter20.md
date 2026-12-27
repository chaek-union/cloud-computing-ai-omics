# 20장. 한국 연구실을 위한 AWS 운영 기준

졸업한 학생이 만든 S3 버킷에 FASTQ 파일이 수백 개 있는데 어느 과제의 샘플인지 아는 사람이 없다. 같은 샘플이 한 표에는 `P012`로, 다른 표에는 `12_blood`로 적혀 있고 결과 폴더의 이름도 사람마다 다르다. 이런 연구실에서는 새 서비스를 들여와도 분석을 다시 실행하기 어렵다. PI와 운영 담당자는 데이터를 받는 방법, 분석을 실행하는 방법, 결과를 정리하는 규칙을 하나씩 먼저 정한다. 운영 담당자를 따로 둘 수 없는 연구실에서는 박사후 연구원이나 고년차 대학원생이 그 일을 맡는다. 세 가지를 정해 두면 사람이 바뀌어도 같은 위치에서 원본을 찾고 같은 명령으로 분석을 다시 실행할 수 있다. 한국의 대학 연구실은 여기에 기관생명윤리위원회(IRB)의 승인 범위, 개인정보를 보관하는 국가, 국가연구개발사업의 클라우드 활용 기준도 맞추어야 한다. 리전은 2장, IAM Role의 원리는 5장에서, 자원 관리와 보안과 실행 기록의 원리는 19장에서 설명한다.

---

## 최소 시작 구성

처음에는 AWS 계정 두 개, S3 버킷 하나, 파이프라인 실행 방법 하나로 시작한다(**그림20-1**). 관리 계정에는 여러 계정을 한 조직으로 묶는 AWS Organizations, 로그인을 맡는 IAM Identity Center, 사용량 한도를 감시하는 AWS Budgets를 두고 데이터와 계산 작업은 연구 계정에 둔다. AWS도 관리 계정에는 분석 작업을 배포하지 않도록 권한다([AWS 2026, Best practices for the management account](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_best-practices_mgmt-acct.html)). 리전은 서울(`ap-northeast-2`)을 기본으로 정하고 공개 데이터를 그 데이터가 있는 리전에서 읽을 때처럼 이유가 있을 때만 다른 리전을 쓴다. 파이프라인은 AWS HealthOmics와 AWS Batch에서 실행하는 Nextflow 가운데 하나를 고른다. 인스턴스 종류와 대기열을 직접 정하려면 Batch를, 서버와 워크플로 실행 관리를 맡기려면 HealthOmics를 고른다(7장, 10장). 구성을 정한 뒤에는 모든 구성원에게 원본이 들어오는 위치, 분석을 실행하는 서비스, 결과를 저장하는 위치를 물어 같은 답이 나오는지 확인한다. **표20-1**에 구성 요소마다 최소한으로 고를 것과 그 이유를 정리했다.

![그림 20-1. 작은 연구실의 최소 시작 구성과 prefix별 권한](../assets/figures/ch20_fig01_minimum_setup_v2.png)

**그림 20-1. 작은 연구실의 최소 시작 구성과 prefix별 권한.** (a) 시퀀싱 센터가 납품한 FASTQ 파일은 연구 계정의 S3 버킷에 있는 `incoming/`으로 들어온다. 운영 담당자가 검수한 파일을 `raw/`로 옮기면 파이프라인이 manifest(샘플 ID와 파일 경로를 적은 표)에 적힌 파일을 읽어 `processed/`에 결과를 쓰고 실행 기록을 만든다. Manifest와 사람이 확인한 결과는 `curated/`에, 공유할 보고서는 `reports/`에, 끝난 과제의 파일은 `archive/`에 둔다. AWS Organizations는 두 계정을 한 조직으로 묶고 연구실 구성원은 관리 계정의 IAM Identity Center로 로그인한다. AWS Budgets는 PI, 운영 담당자, 과제를 맡은 연구원에게 사용량 한도 알림을 보낸다. (b) 역할마다 각 prefix에 허용할 작업의 예. 진한 띠는 쓰기를 허용하고 옅은 띠는 읽기만 허용한다. 짧은 가로줄은 권한을 주지 않는다는 뜻이다. 연구실의 규칙에 맞게 바꾸어 쓴다.

**표 20-1. 작은 연구실을 위한 최소 시작 구성.**

| 구성 요소 | 최소 선택 | 이유 |
|---|---|---|
| 계정 | 관리 계정 1개와 연구 계정 1개 | 조직 관리와 사용자 인증을 데이터와 분리한다 |
| 공용 저장소 | S3 버킷 1개와 고정한 폴더 이름(prefix) 규칙. 과제별로 분리 관리하면 과제마다 버킷 1개 | 원본, 중간 결과, 최종 결과의 위치를 모두가 안다 |
| 파이프라인 실행 | AWS HealthOmics, 또는 AWS Batch에서 실행하는 Nextflow | 같은 분석을 같은 방법으로 다시 실행한다 |
| 사용자 접근 | IAM Identity Center의 그룹과 권한 집합 | 구성원이 바뀔 때 권한을 한 곳에서 바꾼다 |
| 한도 감시 | AWS Budgets의 사용량 한도와 이메일 알림 | 자원 사용이 급증할 때 한도를 넘기 전에 안다 |
| 데이터 전달 | 시퀀싱 센터의 S3 업로드 또는 AWS DataSync | 이메일 첨부와 수동 복사를 없앤다 |
| 운영 문서 | 온보딩 문서, 이름 규칙, 실패 대응 절차서 | 새 구성원이 같은 절차로 시작한다 |

HealthOmics를 고를 때는 리전마다 제공하는 기능부터 확인한다. 2026년 12월 현재 서울 리전에는 워크플로 엔드포인트(프로그램이 서비스에 접속하는 주소)만 있고 저장과 분석 기능의 엔드포인트는 없다([AWS 2026, Service quotas and endpoints for AWS HealthOmics](https://docs.aws.amazon.com/general/latest/gr/healthomics-quotas.html)). 그래서 서울에 데이터를 두는 연구실은 FASTQ와 BAM을 S3에 저장하고 HealthOmics에서는 워크플로만 실행한다. 샘플 단위로 접근을 나누는 sequence store를 쓰려면 싱가포르처럼 저장 기능이 있는 리전으로 데이터를 보내야 하는데 사람에게서 얻은 데이터라면 **표20-3**의 국외 이전부터 점검한다. Annotation은 변이마다 유전자 이름 같은 설명을 적은 데이터다. 변이와 annotation을 저장하는 HealthOmics의 variant store와 annotation store는 2025년 11월 7일부터 신규 고객을 받지 않는다([AWS 2025, AWS HealthOmics variant store and annotation store availability change](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html)). 변이는 S3의 테이블에 저장하고 Athena에서 SQL로 질의하도록 계획한다(18장). 원본을 받는 방법도 하나로 정한다. 시퀀싱 센터가 S3에 직접 올릴 수 있으면 `incoming/`으로 받고 납품 파일이 센터나 학교의 파일 서버에 있으면 DataSync로 옮긴다(12장). DataSync 작업은 한 시간 이상의 간격으로 예약할 수 있어 정기 납품에 맞추어 실행할 수 있다([AWS 2026, Scheduling when your AWS DataSync task runs](https://docs.aws.amazon.com/datasync/latest/userguide/task-scheduling.html)).

---

## 저장 규칙과 태그

S3 버킷에는 `incoming/`, `raw/`, `processed/`, `curated/`, `reports/`, `archive/`의 여섯 prefix를 둔다. 시퀀싱 센터가 납품한 파일은 `incoming/`에 들어오고 운영 담당자는 체크섬(파일이 전송 중에 바뀌었는지 확인하는 값)과 샘플 이름을 확인한 파일만 `raw/`로 옮긴다. 파이프라인은 `raw/`에서 읽고 `processed/`에 쓴다. `curated/`에는 manifest와 사람이 확인한 질의용 테이블을, `reports/`에는 공유할 보고서를, `archive/`에는 끝난 과제의 파일을 둔다. Prefix는 객체 키의 앞부분에 있는 문자열이므로([AWS 2026, Organizing objects using prefixes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-prefixes.html)), 이름을 나누는 것만으로는 분석 결과가 원본을 덮어쓰는 사고를 막지 못한다. `raw/`에 쓰는 권한은 운영 담당자에게만 주고 버킷의 S3 Versioning을 켠다. Versioning은 기본으로 꺼져 있으며 켜면 덮어쓰거나 지운 객체의 이전 버전을 되살릴 수 있다([AWS 2026, Retaining multiple versions of objects with S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)). 이전 버전에도 객체 전체 크기만큼 저장 공간이 쓰이므로 파일을 자주 옮기고 지우는 `incoming/`과 `processed/`에는 이전 버전을 일정 기간 뒤에 지우는 lifecycle 규칙을 함께 둔다.

파일 이름과 manifest에는 연구실이 정한 `subject_id`와 `sample_id`를 쓴다. `subject_id`는 사람을, `sample_id`는 그 사람에게서 얻은 시료를 가리킨다. 이름, 생년월일, 병원 등록번호는 ID, 파일 이름, 태그에 넣지 않는다. AWS 태그는 여러 관리 서비스에서 읽을 수 있어 AWS도 태그에 개인정보를 넣지 않도록 안내한다([AWS 2026, Best practices and strategies](https://docs.aws.amazon.com/tag-editor/latest/userguide/best-practices-and-strats.html)). 버킷과 계산 자원에는 `project_id`, `grant_id`, `owner`, `data_class`의 네 태그를 단다. 태그 키는 대소문자를 구별하므로 `grant_id`와 `Grant_ID`를 섞어 쓰면 자원 집계가 두 항목으로 나뉜다. 태그로 과제별 사용량을 나누려면 관리 계정의 Billing and Cost Management 콘솔에서 태그 키를 할당 태그로 활성화해야 하고 새 키가 활성화 화면에 나오기까지 최대 24시간이 걸린다([AWS 2026, Activating user-defined cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/activating-tags.html)). 활성화는 지난 12개월까지 소급할 수 있지만 태그를 달기 전에 쓴 자원 기록은 나눌 수 없으므로([AWS 2026, Backfill cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-allocation-backfill.html)) 버킷을 만드는 날 태그를 단다. S3에서 할당 태그는 버킷에만 달 수 있다([AWS 2026, Using cost allocation S3 bucket tags](https://docs.aws.amazon.com/AmazonS3/latest/userguide/CostAllocTagging.html)). 과제별로 저장 사용량을 나누어 추적해야 하면 과제마다 버킷을 따로 만든다. 저장 기능이 있는 리전에서 HealthOmics sequence store를 쓴다면 S3 URI로 읽는 파일에 `omics:subjectId`와 `omics:sampleId` 태그가 있어 IAM 정책에서 샘플 단위로 접근을 나눌 수 있다([AWS 2026, Accessing HealthOmics read sets with Amazon S3 URIs](https://docs.aws.amazon.com/omics/latest/dev/s3-access.html)).

---

## 계정, 자원 한도, 권한 분리

구성원은 IAM Identity Center로 로그인하고 자신이 속한 그룹에 배정된 권한 집합(permission set)으로 연구 계정에 들어간다. 이때 받는 자격 증명은 정해진 시간이 지나면 만료되며 권한 집합의 세션은 기본 1시간이고 12시간까지 늘릴 수 있다([AWS 2026, Set session duration for AWS accounts](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtosessionduration.html)). IAM user의 액세스 키는 누군가 지우거나 비활성화할 때까지 쓸 수 있으므로 새로 만들지 않고 이미 만든 키도 개인 노트북에 저장하지 않는다. 학생이 졸업하면 운영 담당자가 Identity Center에서 그 사용자를 비활성화해 AWS 계정에 새로 로그인하지 못하게 한다([AWS 2026, Disable user access to AWS accounts and applications](https://docs.aws.amazon.com/singlesignon/latest/userguide/disableuser.html)). Identity Center에는 조직 인스턴스와 계정 인스턴스가 있는데 AWS 계정에 접근할 권한을 주는 권한 집합은 조직 인스턴스에서만 쓸 수 있다([AWS 2026, Account instances of IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/account-instances-identity-center.html)). 단독 계정에서 조직 인스턴스를 켜면 AWS가 새 조직을 만들고 그 계정을 관리 계정으로 정한다([AWS 2026, Organization and account instances of IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/identity-center-instances.html)). 이미 데이터를 둔 계정이 있으면 새 계정에서 조직을 만들고 기존 계정을 연구 계정으로 초대한다([AWS 2026, Managing account invitations with AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_invites.html)). 대학 본부나 재판매 회사의 조직에 속한 계정을 받았다면 그 조직의 관리자에게 권한 집합의 배정과 할당 태그의 활성화를 요청한다. 루트 사용자는 일상 업무에 쓰지 않으며 다중 인증(MFA)을 등록하고 액세스 키를 만들지 않는다. 한 사람이 떠나도 계정을 복구할 수 있도록 여러 사람이 받는 그룹 메일 주소를 쓴다([AWS 2026, Root user best practices for your AWS account](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html)).

AWS Budgets에는 월간 한도와 과제 기간 한도를 만든다. 기간을 직접 정하는 한도는 연구 과제 수행 기간에 맞출 수 있고 종료일은 시작일부터 3년 안이어야 하며 종료일의 사용량은 집계에서 빠진다([AWS 2026, Best practices for AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-best-practices.html)). 활성화한 할당 태그로 한도를 거르면 `grant_id`나 `project_id`마다 따로 알림을 받을 수 있다([AWS 2026, Budget filters](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create-filters.html)). 알림 하나에 이메일 주소를 10개까지 넣을 수 있으므로 PI, 운영 담당자, 과제를 맡은 연구원을 함께 넣는다. 예를 들어 실제 사용량이 월 할당 한도의 50%, 80%, 100%에 이를 때 알림을 보내도록 정한다. Budgets의 정보는 하루에 최대 세 번, 보통 8~12시간 간격으로 갱신되기 때문에 알림을 받기 전에 사용량이 기준을 넘을 수 있다([AWS 2026, Managing your costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)). 예측 사용량으로 보내는 알림은 사용 기록이 약 5주 쌓여야 동작한다([AWS 2026, Best practices for AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-best-practices.html)). 알림만 설정한 한도는 실행 중인 작업을 멈추지 않는다. 기준을 넘었을 때 연구 계정에서 새 자원을 만들지 못하게 하려면 관리 계정의 AWS Budgets에 서비스 제어 정책(SCP)을 연구 계정에 적용하는 budget action을 추가한다([AWS 2026, Configuring budget actions](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-controls.html)). SCP는 조직에 속한 계정이 할 수 있는 작업을 제한하는 정책이며 Service Quotas와 함께 계정 단위의 자원 상한을 지킨다. 애니메이션 20-1은 `project_id` 태그를 단 세 과제의 사용량이 월 할당 한도의 50%, 80%, 100%를 차례로 넘을 때 알림 발송과 관리 계정의 SCP 적용이 어떻게 동작하고 실행 중인 작업은 유지되는지 보여 준다.

<iframe src="../assets/animations/ch20-budget-guardrails.html" title="애니메이션 20-1. 과제별 태그 사용량 한도 알림과 SCP 차단" loading="lazy" style="display:block;width:100%;height:513px;margin:1.5em 0 1em;border:0">

![애니메이션 20-1. 과제별 태그 사용량 한도 알림과 SCP 차단](../assets/animations/ch20-budget-guardrails.png)

</iframe>

**애니메이션 20-1. 과제별 태그 사용량 한도 알림과 SCP 차단.** `project_id` 태그를 단 세 과제의 누적 사용량이 월 할당 한도의 50%, 80%, 100%를 넘을 때 알림과 관리 계정의 SCP가 순서대로 동작하는 과정이다. 80% 경고에서 급증한 `proj-test` 태그를 찾아내고 100%에 이르면 관리 계정의 budget action이 연구 계정의 새 EC2 생성을 차단한다. 진행 중인 WGS와 RNA-seq 작업은 멈추지 않고 이어지며 담당자가 원인이 된 시험용 EC2를 중지한다. 비율과 작업은 가상의 예다.

**표20-2**에 네 역할의 책임을 정리했다. PI는 과제별 자원 한도, 외부 공유, 민감 데이터를 보관할 리전을 승인한다. 콘솔에서 분석을 직접 실행하지 않는 PI에게는 보고서를 읽는 권한과 사용량 화면을 보는 권한이면 충분하다. 운영 담당자는 버킷, 태그, 한도 알림, 권한 그룹을 관리하고 표준 파이프라인의 버전을 승인하며 휴가나 이직에 대비해 두 사람을 정한다. 학생과 박사후 연구원은 manifest를 쓰고 파이프라인을 실행하고 로그와 결과를 확인한다. 외부 협업자에게는 협업 목적에 필요한 결과만 읽게 한다. 계산 작업에는 전용 IAM Role을 주어 `raw/`의 원본과 `curated/`의 manifest를 읽고 `processed/`에서 중간 파일과 결과를 읽고 쓰게 한다(5장). **그림20-1b**는 역할마다 prefix별로 줄 권한의 예다. 권한을 바꾼 날짜와 이유는 운영 문서에 적고 학기마다 그룹에 속한 사람과 실제 구성원을 대조한다.

**표 20-2. 연구실 역할별 기본 책임.**

| 역할 | AWS에서 맡을 일 | 주의할 점 |
|---|---|---|
| PI | 자원 한도, 외부 공유, 민감 데이터의 보관 리전 승인 | 승인한 내용과 날짜를 운영 문서에 적고 루트 사용자를 혼자 관리하지 않는다 |
| 운영 담당자 | 버킷, 태그, 한도 알림, 권한 그룹 관리, 표준 파이프라인의 버전 승인 | 관리용 권한 집합으로 로그인하고 변경 이력을 적는다 |
| 학생과 박사후 연구원 | Manifest 작성, 파이프라인 실행, 로그 확인, 결과 해석 | 액세스 키를 노트북에 저장하지 않고 정해진 prefix만 쓴다 |
| 외부 협업자 | 허락받은 결과 읽기 | 동의서와 IRB 승인 범위를 확인한 뒤 기간과 prefix를 정해 권한을 준다 |

---

## 한국의 생명윤리, 개인정보, 연구 운영 규정

사람의 유전체 데이터를 AWS에 올리기 전에 PI는 IRB 승인 문서, 동의서, 소속 기관의 개인정보 규정을 확인한다. 유전자검사 등의 결과로 얻은 유전정보는 「개인정보 보호법」이 정한 민감정보에 들어가며([개인정보 보호법 시행령 제18조](https://www.law.go.kr/%EB%B2%95%EB%A0%B9/%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4%EB%B3%B4%ED%98%B8%EB%B2%95%EC%8B%9C%ED%96%89%EB%A0%B9/%EC%A0%9C18%EC%A1%B0)), 민감정보를 처리하려면 별도의 동의나 법령의 근거가 있어야 한다([개인정보 보호법 제23조](https://www.law.go.kr/%EB%B2%95%EB%A0%B9/%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4%EB%B3%B4%ED%98%B8%EB%B2%95/%EC%A0%9C23%EC%A1%B0)). 가명처리한 정보는 과학적 연구를 위해 정보주체의 동의 없이 처리할 수 있지만([개인정보 보호법 제28조의2](https://www.law.go.kr/%EB%B2%95%EB%A0%B9/%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4%EB%B3%B4%ED%98%B8%EB%B2%95/%EC%A0%9C28%EC%A1%B0%EC%9D%982)), 원래 상태로 복원하는 데 쓰는 추가 정보는 따로 분리해 보관해야 한다([같은 법 제28조의4](https://www.law.go.kr/%EB%B2%95%EB%A0%B9/%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4%EB%B3%B4%ED%98%B8%EB%B2%95/%EC%A0%9C28%EC%A1%B0%EC%9D%984)). 그래서 `subject_id`와 병원 등록번호를 잇는 연결표는 분석 버킷에 올리지 않고 기관이 정한 별도의 저장소에 둔다. 2026년 11월에 전부 개정된 「보건의료데이터 활용 가이드라인」은 유전체 데이터처럼 데이터 자체의 식별 위험을 낮추기 어려우면 접근 권한 관리와 폐쇄 환경 같은 조치를 강화하도록 권고한다([보건복지부 2026, 45쪽](https://mohw.go.kr/board.es?act=view&bid=0027&list_no=1492668&mid=a10503010100&nPage=1&tag=)). 진료 같은 업무에서 모은 유전체 데이터를 가명처리해 동의 없이 연구에 쓰려면, 가명처리가 충분한지는 기관보건의료정보심의위원회(DRB)에서, 연구계획은 IRB에서 심의나 심의면제 확인을 받는다. 연구 동의를 받아 모은, 개인식별정보가 든 데이터를 동의한 내용과 다르게 쓰려면 IRB 심의를 받아 동의를 다시 받거나 동의를 면제받는다([보건복지부 2026, 77~79쪽](https://mohw.go.kr/board.es?act=view&bid=0027&list_no=1492668&mid=a10503010100&nPage=1&tag=)). 희귀질환, 정신질환, 후천성면역결핍증처럼 가이드라인이 따로 정한 정보는 본인의 동의를 받아 쓰고 가명처리해 써야 할 때는 그 사유와 추가 보호조치의 계획을 보고한 뒤 DRB 심의를 받는다([보건복지부 2026, 48쪽](https://mohw.go.kr/board.es?act=view&bid=0027&list_no=1492668&mid=a10503010100&nPage=1&tag=)). 가명정보도 개인정보이며([개인정보 보호법 제2조](https://www.law.go.kr/%EB%B2%95%EB%A0%B9/%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4%EB%B3%B4%ED%98%B8%EB%B2%95/%EC%A0%9C2%EC%A1%B0)), 개인정보를 국외에 보관하거나 국외에서 조회하게 하려면 별도의 동의처럼 법이 정한 요건을 갖추어야 한다([같은 법 제28조의8](https://www.law.go.kr/%EB%B2%95%EB%A0%B9/%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4%EB%B3%B4%ED%98%B8%EB%B2%95/%EC%A0%9C28%EC%A1%B0%EC%9D%988)). AWS는 고객이 고른 리전 밖으로 고객의 동의 없이 콘텐츠를 옮기거나 복제하지 않는다고 밝힌다([AWS 2026, Data Privacy FAQs](https://aws.amazon.com/compliance/data-privacy-faq/)). 다른 리전의 버킷으로 복사하는 파이프라인과 해외 연구자에게 준 읽기 권한은 연구실이 직접 점검한다.

혈액, 조직, DNA처럼 사람에게서 얻은 시료와 그 성분을 「생명윤리 및 안전에 관한 법률」에서는 인체유래물이라고 부른다([생명윤리 및 안전에 관한 법률 제2조](https://www.law.go.kr/%EB%B2%95%EB%A0%B9/%EC%83%9D%EB%AA%85%EC%9C%A4%EB%A6%AC%EB%B0%8F%EC%95%88%EC%A0%84%EC%97%90%EA%B4%80%ED%95%9C%EB%B2%95%EB%A5%A0/%EC%A0%9C2%EC%A1%B0)). 인체유래물연구는 심의나 동의를 면제받는 경우가 아니면 IRB의 심의와 기증자의 서면동의를 받은 뒤 시작한다([같은 법 제36조](https://www.law.go.kr/%EB%B2%95%EB%A0%B9/%EC%83%9D%EB%AA%85%EC%9C%A4%EB%A6%AC%EB%B0%8F%EC%95%88%EC%A0%84%EC%97%90%EA%B4%80%ED%95%9C%EB%B2%95%EB%A5%A0/%EC%A0%9C36%EC%A1%B0), [제37조](https://www.law.go.kr/%EB%B2%95%EB%A0%B9/%EC%83%9D%EB%AA%85%EC%9C%A4%EB%A6%AC%EB%B0%8F%EC%95%88%EC%A0%84%EC%97%90%EA%B4%80%ED%95%9C%EB%B2%95%EB%A5%A0/%EC%A0%9C37%EC%A1%B0)). 인체유래물이나 그로부터 얻은 유전정보를 다른 연구자에게 제공하려면 제공에 대한 서면동의와 IRB 심의가 필요하고 기증자가 개인식별정보의 포함에 동의한 경우가 아니면 익명화해야 한다([같은 법 제38조](https://www.law.go.kr/%EB%B2%95%EB%A0%B9/%EC%83%9D%EB%AA%85%EC%9C%A4%EB%A6%AC%EB%B0%8F%EC%95%88%EC%A0%84%EC%97%90%EA%B4%80%ED%95%9C%EB%B2%95%EB%A5%A0/%EC%A0%9C38%EC%A1%B0)). 이 법의 익명화에는 개인식별정보를 영구히 지우는 것과 기관의 고유식별기호로 바꾸는 것이 모두 들어간다(같은 법 제2조). 「개인정보 보호법」의 가명처리와 뜻이 일부 겹치므로 IRB 서류와 데이터 제공 문서에는 어느 법의 용어인지 적는다. 협업자에게 S3 prefix의 읽기 권한을 주는 일이 여기에 해당하는지는 권한을 주기 전에 IRB에 묻는다. 동의서에 정한 기간이 지난 인체유래물과 유전정보는 폐기하고 그 사항을 기록해야 한다([같은 법 제39조](https://www.law.go.kr/%EB%B2%95%EB%A0%B9/%EC%83%9D%EB%AA%85%EC%9C%A4%EB%A6%AC%EB%B0%8F%EC%95%88%EC%A0%84%EC%97%90%EA%B4%80%ED%95%9C%EB%B2%95%EB%A5%A0/%EC%A0%9C39%EC%A1%B0)). Versioning을 켠 버킷에서는 버전을 지정하지 않고 객체를 지우면 이전 버전이 버킷에 그대로 저장되어 있으므로([AWS 2026, Deleting object versions from a versioning-enabled bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DeletingObjectVersions.html)) 폐기할 때는 모든 버전과 다른 버킷의 사본을 함께 지운다.

국가연구개발사업에서는 클라우드 서비스 이용을 연구활동비의 `클라우드컴퓨팅서비스 활용비` 항목으로 신청하고 활용할 수 있다([국가연구개발사업 연구개발비 사용 기준 제10조](https://www.law.go.kr/%ED%96%89%EC%A0%95%EA%B7%9C%EC%B9%99/%EA%B5%AD%EA%B0%80%EC%97%B0%EA%B5%AC%EA%B0%9C%EB%B0%9C%EC%82%AC%EC%97%85%EC%97%B0%EA%B5%AC%EA%B0%9C%EB%B0%9C%EB%B9%84%EC%82%AC%EC%9A%A9%EA%B8%B0%EC%A4%80)). 서비스를 선정할 때는 「클라우드컴퓨팅 발전 및 이용자 보호에 관한 법률 시행령」에 따라 운영되는 이용지원시스템을 확인한 뒤 기준에 맞는 서비스를 고른다(같은 기준 제25조 제12항). 연구개발기간 종료일 이전에 이용 계획을 집행하고 실제 사용 내역을 입증할 증빙 자료를 갖추어야 한다(같은 기준 제22조). 종료일 이전에 계약처럼 집행 원인이 확정된 항목은 사용실적 보고일까지 처리할 수 있고 연구 기간에 쓴 소프트웨어의 후불 이용 내역도 여기에 들어간다(같은 기준 제22조 제4항 제3호). 정액제 상품은 일부 예외를 빼면 과제(단계로 나뉜 과제는 해당 단계) 종료 2개월 전까지 계약해야 한다(같은 기준 제25조 제9항, 제11항). 사용량 기반 클라우드 서비스는 이용한 뒤에 내역이 확정되므로 마지막 달의 처리 절차와 필요한 증명자료를 산학협력단에 미리 확인한다. 여러 과제의 작업을 한 계정에서 실행한다면 과제마다 `grant_id`를 버킷과 계산 자원에 달고 한도 알림도 `grant_id`로 걸러 과제별 사용 내역을 구분한다. 과제가 끝난 뒤에도 보관할 데이터가 있으면 연구 종료 전에 데이터 이관과 장기 보관 책임을 정한다. **표20-3**에 연구실에서 자주 생기는 상황별로 확인할 규정과 정해 둘 일을 모았다. 조문은 2026년 12월에 시행 중인 내용이며 개별 과제에 어떻게 적용되는지는 소속 기관의 IRB, 개인정보 보호 담당 부서, 산학협력단이 판단한다.

**표 20-3. 한국 연구실의 규정 점검 항목.**

| 상황 | 확인할 규정 | 연구실이 정해 둘 일 |
|---|---|---|
| 환자나 연구 참여자의 유전체 데이터를 S3에 올린다 | 개인정보 보호법 제23조, 제28조의2, 제28조의4, 생명윤리 및 안전에 관한 법률 제15조, 제16조, 제36조, 제37조, 보건의료데이터 활용 가이드라인 | IRB 심의나 면제 확인, 동의 없이 가명정보로 쓸 때의 DRB 심의나 면제 확인, 가명 ID, 연결표를 보관할 별도의 저장소, 접근 권한 |
| 서울이 아닌 리전에 저장하거나 해외에서 조회한다 | 개인정보 보호법 제28조의8 | 허용할 리전, 국외 이전의 근거와 승인자 |
| 외부 협업자에게 데이터를 제공한다 | 생명윤리 및 안전에 관한 법률 제38조 | 동의서와 IRB 승인 확인, 익명화, 제공 기록 |
| 동의서의 보존 기간이 끝난다 | 생명윤리 및 안전에 관한 법률 제39조 | 이전 버전과 사본을 포함한 삭제 절차, 폐기 기록 |
| 의료데이터를 대규모 언어 모델(LLM)에 입력한다 | 보건의료데이터 활용 가이드라인 | 요청을 처리하는 서버의 위치, 네트워크 격리, 입력의 저장과 학습 여부 |
| 국가연구개발사업 과제에서 AWS를 활용한다 | 국가연구개발사업 연구개발비 사용 기준 제10조, 제22조, 제25조 | 이용지원시스템 확인, 과제별 버킷과 태그, 종료 전 이관 절차 |

---

## 역할별 교육과 운영 문서

클라우드를 처음 들여온 연구실에서는 한두 사람만 구조를 알고 나머지는 그 사람에게 묻기 쉽다. 그 사람이 학회에 가거나 졸업하면 실패한 작업을 다시 실행할 사람이 없다. 운영 담당자는 온보딩 문서, 이름 규칙, 실패 대응 절차서를 먼저 만든다. 한 쪽짜리 온보딩 문서에는 로그인 주소, 읽고 쓸 수 있는 prefix, 처음 실행할 파이프라인, 질문할 사람을 적는다. 이름 규칙에는 `subject_id`, `sample_id`, 과제 코드, 폴더 이름의 형식과 예를 적는다. 실패 대응 절차서(runbook)에는 로그의 위치, 자주 나는 오류와 해결 방법, 다시 실행하는 명령을 적는다. 규칙은 누가 읽어도 같은 뜻이 되도록 한 문장에 하나씩 쓴다. 예를 들어 `납품 파일은 incoming/에 들어온 지 7일 안에 검수한다`, `분석을 시작하기 전에 manifest에 reference genome 버전을 적는다`, `최종 결과는 reports/에 PDF와 TSV를 함께 저장한다`처럼 쓴다. 문서는 연구실에서 쓰는 한국어로 쓰고 콘솔 화면의 이름과 명령은 영어 그대로 적는다. 새 구성원이 온보딩 문서만 보고 첫 파이프라인을 실행하게 한 뒤, 설명이 부족한 부분을 고친다.

학생과 박사후 연구원에게는 manifest를 쓰는 방법, 실패한 작업의 로그를 찾는 방법, 원본과 결과의 prefix를 구분하는 규칙, 다시 실행할 때 확인할 manifest와 매개변수 파일을 먼저 가르친다. 다음 운영 담당자가 될 사람에게는 자원 한도, 태그, 접근 제어, 데이터 전달, 파이프라인 버전 관리를 더 가르친다. 교육을 마친 구성원은 샘플 두 개로 전체 과정을 한 번 실행한다. 운영 담당자가 FASTQ를 `raw/`에 올려 두면 구성원은 manifest를 써서 `curated/`에 저장하고 파이프라인을 실행하고 로그를 확인하고 결과 요약을 `reports/`에 저장한다. 입력이 작으면 실행 시간이 짧고 실수해도 금방 다시 할 수 있다. 실습에는 공개 데이터를 쓰면 개인정보 문제를 피할 수 있다(11장, 12장). 일부러 manifest의 파일 경로 하나를 틀리게 적어 실패한 로그를 찾고 다시 실행하는 연습도 넣는다. 아래 manifest는 두 사람에게서 시료를 하나씩 얻은 가상의 예이며 버킷 이름과 ID를 바꾸어 쓴다.

```text
sample_id,subject_id,project_id,reference,fastq_1,fastq_2
S0001,P001,demo01,GRCh38,s3://amzn-s3-demo-bucket/raw/S0001_R1.fastq.gz,s3://amzn-s3-demo-bucket/raw/S0001_R2.fastq.gz
S0002,P002,demo01,GRCh38,s3://amzn-s3-demo-bucket/raw/S0002_R1.fastq.gz,s3://amzn-s3-demo-bucket/raw/S0002_R2.fastq.gz
```

---

## 6개월 확장 일정

수백 명의 변이 질의, AI를 이용한 변이 해석, 과제마다 계정을 나누는 일을 한꺼번에 시작하면 이를 운영할 사람이 부족해진다. 단일 EC2 인스턴스와 임시 폴더를 오래 쓰면 사람이 늘 때마다 파일의 위치를 다시 물어야 한다. **그림20-2**와 **표20-4**에 한 단계씩 늘려 가는 6개월 일정의 예를 실었다. 날짜는 연구실의 인력과 과제 일정에 맞추어 조정하고 앞 단계의 완료 기준을 채운 뒤 다음 단계로 간다. 첫 30일에는 원본의 위치와 책임자를 정한다. 90일까지는 표준 파이프라인의 버전을 고정하고 같은 입력을 다시 실행해 결과를 비교한다. 6개월까지는 VCF와 보고서로만 보관하던 결과를 변이 테이블과 annotation 테이블로 바꾸어 Athena에서 SQL로 질의한다. 6개월 뒤에는 자주 받는 질문의 답을 AWS Quick 대시보드에 표시하고 AI 모델을 호출하는 서비스인 Bedrock으로 질의하는 기능과 보고서 초안을 더한다. AWS Quick은 Amazon QuickSight에서 이어진 서비스이고 대시보드 기능은 AWS Quick Sight라는 이름으로 그 안에 들어 있다([AWS 2026, What is AWS Quick?](https://docs.aws.amazon.com/quick/latest/userguide/what-is.html)). 단계마다 새 서비스를 더하더라도 S3 prefix, 샘플 ID, 태그 규칙은 그대로 쓴다.

![그림 20-2. 작은 연구실의 6개월 확장 일정](../assets/figures/ch20_fig02_expansion_schedule_v2.png)

**그림 20-2. 작은 연구실의 6개월 확장 일정.** 왼쪽 시간축은 도입한 날부터 센 날짜이고 오른쪽의 네 줄은 이어진 기간에 할 일이다. 첫 30일에는 흩어진 파일을 S3 prefix로 정리하고 90일까지는 같은 입력을 두 번 실행해 결과가 같은지 비교한다. 6개월까지는 VCF로 만든 변이 테이블에 annotation의 유전자 이름을 더해 유전자마다 변이가 있는 사람을 센다. 이 테이블에서 변이의 위치를 적은 열은 생략했다. 그 뒤에는 테이블에서 대시보드와 보고서 초안을 만들고 초안은 사람이 승인한다. 샘플 ID, 유전자, 변이는 가상의 예다.

**표 20-4. 단계별 할 일과 완료 기준.**

| 시점 | 단계 | 할 일과 산출물 | 완료 기준 |
|---|---|---|---|
| 첫 30일 | 파일 정리 | S3 prefix, 샘플 ID 규칙, 한도 알림, 권한 그룹 | 새 샘플을 올릴 위치와 볼 수 있는 사람을 모두가 말할 수 있다 |
| 90일 | 파이프라인 표준화 | 표준 manifest, 버전을 고정한 파이프라인, 실패 대응 절차서 | 다른 구성원이 문서만 보고 같은 결과를 얻는다 |
| 6개월 | 코호트 질의 | 변이 테이블과 annotation 테이블, Athena 쿼리, 공유용 요약표 | 회의에서 쓴 표마다 쿼리와 입력 데이터의 버전을 찾을 수 있다 |
| 6개월 이후 | 해석 보조 | AWS Quick 대시보드, Bedrock 질의, 보고서 초안 | 자동으로 만들 요약과 사람이 승인할 판단을 문서로 나누었다 |

환자 데이터를 Bedrock에 입력하기 전에는 요청을 처리하는 위치를 확인한다. 「보건의료데이터 활용 가이드라인」은 진단 보조와 연구에 쓰는 LLM의 서버가 국내에 있어야 하고 입력한 의료데이터가 저장되거나 학습에 쓰이지 않아야 한다고 정했다([보건복지부 2026, 84~85쪽](https://mohw.go.kr/board.es?act=view&bid=0027&list_no=1492668&mid=a10503010100&nPage=1&tag=)). 같은 가이드라인에 따르면 Bedrock 같은 클라우드 AI 서비스는 전용 가상 네트워크에 두고 외부망을 차단하며 서버가 국내에 있을 때 제한적으로 쓸 수 있고 공공기관은 국가 망 보안체계(N2SF) 규정도 확인해야 한다(85쪽). Bedrock의 cross-Region inference는 서울 리전에서 보낸 요청도 다른 리전에서 처리할 수 있으므로([AWS 2026, Route model inference requests across AWS Regions with cross-Region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html)) 쓰려는 모델이 서울 리전 안에서만 실행되는지 모델 문서에서 찾는다. 확인하기 전에는 공개 데이터로만 시험한다(21장). Bedrock을 켤 때는 조직에서 SCP를 켜고 관리 계정에서 Bedrock의 모든 모델을 대상으로 AI 사용량 한도(AWS Budgets의 Bedrock 차단 규칙)를 만들고 요청 차단을 켠다. 이 한도는 하루 최대 세 번 갱신되는 월간 한도와 달리 몇 분 안에 갱신되며([AWS 2026, Managing your costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)), 한도에 이르면 연구 계정의 새 Bedrock 요청을 막는다([AWS 2026, Blocking Amazon Bedrock usage with an AI cost budget](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-action-block-bedrock.html)). 이미 있는 연구실 서버는 이 일정 동안 계속 쓸 수 있다. 예를 들어 기관이 허용한 범위에서 민감한 원본의 1차 보관과 가벼운 전처리는 연구실 서버에서 하고 많은 샘플의 병렬 분석과 공개 데이터의 활용과 결과 공유는 AWS에서 한다. 두 곳을 함께 쓸 때는 데이터 종류마다 보관할 곳, 계산할 곳, 결과를 저장할 곳을 한 줄씩 표로 적는다. 6개월이 지나면 그 표와 **표20-4**의 완료 기준을 함께 보며 연구실 서버에서 옮길 작업을 다시 정한다.
