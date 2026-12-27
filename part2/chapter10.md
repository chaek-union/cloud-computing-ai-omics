# 10장. AWS HealthOmics와 Nextflow 파이프라인

전장유전체 40명분의 FASTQ가 시퀀싱 회사에서 도착했고 연구실에는 서버에서 쓰던 Nextflow 파이프라인이 있다. 이 파이프라인을 AWS에서 실행하려면 컨테이너 이미지와 참조 유전체를 작업이 읽을 수 있는 곳에 두어야 한다. 샘플마다 입력 파일의 목록도 만들어야 한다. 실패한 작업을 다시 실행하는 규칙과 로그와 결과를 저장할 경로도 정해야 한다. EC2(6장)와 Batch(7장)로 이 일을 모두 할 수 있지만 계산 환경과 대기열을 만들고 고치는 일도 연구실이 맡는다. AWS HealthOmics는 오믹스 분석에 맞춘 관리형 서비스다. 작업마다 계산 자원을 할당하고 실행하는 동안 쓸 임시 파일시스템을 만들며 로그를 모은다. 실행이 끝나면 임시 파일시스템은 지워지고 지정한 결과만 S3 버킷에 저장된다. 연구실의 파이프라인을 옮기는 경우 파이프라인 정의, 컨테이너 이미지, 권한, 입력 파일의 구성은 연구실이 정한다.

---

## HealthOmics의 구성과 이용 조건

HealthOmics는 저장(storage), 워크플로(workflows), 분석(analytics)의 세 구성 요소로 이루어지며 하나만 쓰거나 묶어서 쓸 수 있다([AWS 2026, What is AWS HealthOmics?](https://docs.aws.amazon.com/omics/latest/dev/what-is-healthomics.html)). 저장에는 시퀀싱 읽기를 담는 sequence store와 참조 유전체를 담는 reference store가 있고 FASTQ 한 쌍이나 BAM 하나처럼 함께 등록한 읽기 파일의 단위를 read set이라고 부른다. 워크플로는 Nextflow, WDL, CWL 같은 워크플로 언어를 써서 작성한 파이프라인을 받아 실행한다. 등록한 파이프라인 정의를 workflow, 그 정의를 한 번 실행한 것을 run이라고 부른다. Run은 정렬이나 변이 탐색 같은 task로 나뉘며 계산 자원은 task마다 할당된다. 분석에는 VCF를 변이 테이블로 바꾸는 variant store와 주석 파일을 테이블로 바꾸는 annotation store가 있다. 이 두 저장소는 2025년 11월 7일부터 신규 고객을 받지 않으며 기존 고객만 계속 쓴다([AWS 2026, Variant store and annotation store availability change](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html)). 같은 문서는 데이터 변환 서비스인 AWS Glue나 Amazon EMR의 Hail(9장)로 VCF를 변환해 S3 table bucket의 Iceberg 테이블에 저장하고 Amazon Athena로 질의하는 방법을 대안으로 안내한다. Iceberg는 S3에 저장한 파일을 SQL로 질의하게 해 주는 테이블 형식이다. 테이블 형식과 변환 과정은 18장에서 다룬다. 새로 시작하는 연구실이 쓸 수 있는 구성 요소는 저장과 워크플로다. **그림10-1a**에는 세 구성 요소가 담거나 만드는 데이터를 함께 그렸다.

![그림 10-1. HealthOmics의 구성 요소와 리전별 분석 경로](../assets/figures/ch10_fig01_healthomics-components_v2.png)

**그림 10-1. HealthOmics의 구성 요소와 리전별 분석 경로.** (a) 저장은 읽기와 참조 유전체를 보관한다. 여기서는 정렬된 BAM을 read set으로 등록한 예를 그렸고 붉은 칸은 참조 유전체와 다른 염기다. 염색체 이름은 테이블에서 생략했다. 워크플로는 파이프라인 정의를 task로 나누어 실행하며 초록색 사각형 하나는 vCPU 하나다. 분석은 변이와 주석을 테이블로 바꾸지만 2025년 11월 7일부터 신규 고객을 받지 않는다. 읽기 서열과 테이블의 값은 가상의 예다. (b) 서울 리전에서는 S3의 FASTQ를 run에 바로 지정한다. 버지니아 북부 리전에서는 S3에서 바로 지정하는 방법과 sequence store에 read set으로 등록한 뒤 지정하는 방법을 모두 쓸 수 있다. 두 리전 모두 run의 결과는 S3에 저장된다. FASTQ와 read set의 색 칸은 염기를 나타낸다. 참조 유전체 입력은 생략했다.

쓸 수 있는 구성 요소는 리전마다 다르다. 2026년 12월에 서울, 도쿄, 오하이오 리전은 워크플로만 제공하고 버지니아 북부, 오리건, 싱가포르, 프랑크푸르트, 아일랜드, 런던, 텔아비브 리전은 세 가지를 모두 제공한다([AWS 2026, AWS HealthOmics endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/healthomics-quotas.html)). 입력과 출력의 위치는 workflow와 같은 리전에 있어야 한다([AWS 2026, Workflow definition requirements](https://docs.aws.amazon.com/omics/latest/dev/workflow-defn-requirements.html)). 서울에서 실행하는 연구실은 FASTQ와 참조 유전체를 서울 리전의 S3 버킷에 두고 그 경로를 입력으로 지정한다. Sequence store를 쓰려면 저장과 워크플로를 모두 제공하는 리전으로 데이터를 옮겨야 한다. 그 전에 시퀀싱 데이터를 국외에 두는 것이 연구 참여자의 동의와 기관 규정에 맞는지 확인하고 리전 사이의 대규모 데이터 이동 경로와 병목(23장)도 검토한다. **그림10-1b**는 두 리전에서 FASTQ 한 쌍이 VCF가 되기까지 거치는 곳을 비교한다. 리전을 고르는 일반적인 기준은 2장에 있고 제공 리전은 바뀔 수 있으므로 시작하기 전에 위 문서의 표를 다시 본다.

파이프라인을 HealthOmics로 옮길지 정할 때는 연구실이 관리할 일이 얼마나 줄어드는지를 본다. **표10-1**은 EC2와 Batch를 직접 운영하는 방식과 HealthOmics의 두 방식을 비교한다. Private workflow는 연구실이 쓴 파이프라인을 등록해 실행하는 방식이고 Ready2Run은 외부 회사가 미리 만든 파이프라인을 그대로 실행하는 방식이다. 샘플이 들어올 때마다 같은 Nextflow 파이프라인을 실행하지만 서버를 관리할 사람이 없는 연구실에는 계산 환경과 파일시스템을 관리하지 않아도 되는 private workflow가 맞다. HealthOmics는 task가 요청한 vCPU와 메모리를 담을 수 있는 가장 작은 인스턴스를 고른다([AWS 2026, Compute and memory requirements](https://docs.aws.amazon.com/omics/latest/dev/memory-and-compute-tasks.html)). 컨테이너 이미지는 x86_64용만 실행한다([AWS 2026, Container images for private workflows](https://docs.aws.amazon.com/omics/latest/dev/workflows-ecr.html)). Arm 기반의 Graviton처럼 특정 인스턴스를 골라야 하거나 이미 운영하는 Batch 환경이 잘 돌아가는 연구실에는 직접 운영이 알맞다. 어느 방식이 연구실에 맞는지는 샘플 하나를 두 방식으로 실행해 걸린 시간과 운영 부담으로 비교한다.

**표 10-1. 파이프라인 실행 방식에 따른 연구실의 일.**

| 항목 | EC2와 Batch 직접 운영 | HealthOmics private workflow | HealthOmics Ready2Run |
|---|---|---|---|
| 파이프라인 정의 | 연구실이 작성 | 연구실이 작성 | 제공 회사가 작성하며 바꿀 수 없음 |
| 컨테이너 이미지 | 연구실이 관리 | 연구실이 관리 | 제공 회사가 관리 |
| vCPU와 메모리 | 연구실이 작업마다 지정 | 연구실이 task마다 지정 | 제공 회사가 지정 |
| 인스턴스의 종류와 수 | 연구실이 계산 환경에 설정 | HealthOmics가 task에 맞춰 할당 | HealthOmics가 할당 |
| 실행 중에 쓰는 파일시스템 | 연구실이 준비 | HealthOmics가 run마다 생성하고 삭제 | HealthOmics가 생성하고 삭제 |
| 입력 파일, 메타데이터, IAM Role | 연구실이 관리 | 연구실이 관리 | 연구실이 관리 |
| 계산 자원 할당 단위 | 인스턴스와 스토리지 가동 시간 | task별 인스턴스 실행 시간과 임시 run storage | run 단위 고정 실행 구성 |

---

## Read set과 reference store

Sequence store는 시퀀싱 파일을 read set이라는 단위로 저장한다. Read set 하나에는 FASTQ 파일 하나나 한 쌍, 또는 uBAM, BAM, CRAM 파일 하나가 들어가고 subject ID, sample ID, 이름, 파일을 만든 곳이 함께 기록된다. 일반 S3 버킷에서 파일 이름과 폴더로 구분하던 샘플 정보를 저장소의 항목으로 조회할 수 있다. 정렬된 BAM과 CRAM을 가져올 때는 어느 참조 유전체에 정렬했는지 지정해야 하고 정렬하지 않은 FASTQ와 uBAM에는 지정하지 않아도 된다([AWS 2026, Importing read sets](https://docs.aws.amazon.com/omics/latest/dev/import-sequence-store.html)). 참조 유전체는 FASTA 파일로 reference store에 저장하며 reference store는 계정의 리전마다 하나만 만들 수 있다([AWS 2026, Creating a reference store](https://docs.aws.amazon.com/omics/latest/dev/create-reference-store.html)). 가져올 파일이 있는 S3 버킷은 sequence store와 같은 리전에 있어야 한다. 가져오기 작업 하나는 read set을 100개까지 처리한다([AWS 2026, Fixed quotas](https://docs.aws.amazon.com/omics/latest/dev/fixed-quotas.html)). Read set을 가져오려면 먼저 `create-sequence-store`로 저장소를 만들고 돌려받은 ID를 `import.json`의 `sequenceStoreId`에 적는다([AWS 2026, Creating a sequence store](https://docs.aws.amazon.com/omics/latest/dev/create-sequence-store.html)). 서울 리전에는 저장 기능이 없으므로 아래 명령은 버지니아 북부 리전을 지정했다. 예의 계정 번호, 저장소 ID, 버킷 이름은 가상의 값이다.

```json
{
  "sequenceStoreId": "1234567890",
  "roleArn": "arn:aws:iam::111122223333:role/OmicsImportRole",
  "sources": [
    {
      "sourceFiles": {
        "source1": "s3://example-lab-delivery-virginia/run01/S01_R1.fastq.gz",
        "source2": "s3://example-lab-delivery-virginia/run01/S01_R2.fastq.gz"
      },
      "sourceFileType": "FASTQ",
      "subjectId": "P001",
      "sampleId": "S01",
      "name": "S01-run01",
      "generatedFrom": "example sequencing center"
    }
  ]
}
```

```bash
aws omics create-sequence-store --name example-lab-reads --region us-east-1

aws omics start-read-set-import-job \
  --cli-input-json file://import.json \
  --region us-east-1
```

30일 동안 접근하지 않은 read set은 보관 상태(ARCHIVED)로 바뀌며 다시 읽으려면 활성화해야 한다([AWS 2026, HealthOmics storage](https://docs.aws.amazon.com/omics/latest/dev/sequence-stores.html)). 보관 상태의 read set을 입력으로 지정한 run은 실패한다([AWS 2026, Workflow definition requirements](https://docs.aws.amazon.com/omics/latest/dev/workflow-defn-requirements.html)). 오래된 샘플을 다시 분석할 때는 활성화 작업이 끝난 뒤에 run을 시작한다. Sequence store는 파일을 압축해서 보관하기 때문에 내보낸 파일이 처음 올린 파일과 바이트 단위로 다를 수 있다. 헤더가 있는 uBAM, BAM, CRAM에는 store ID와 가져온 시각을 적은 `@CO` 줄이 추가된다([AWS 2026, HealthOmics ETags](https://docs.aws.amazon.com/omics/latest/dev/etags-and-provenance.html)). 서열 내용이 그대로인지는 파일의 내용으로 계산한 값인 HealthOmics ETag로 확인한다. 이 값은 FASTQ에서는 압축을 푼 전체 내용의 해시이고 BAM과 CRAM에서는 정렬 부분의 해시이며 read set이 저장되어 있는 동안 바뀌지 않는다. S3 URI로 읽을 때 함께 나오는 S3 ETag는 활성화할 때마다 달라질 수 있으므로 파일을 식별하는 값으로 쓰지 않는다. 시퀀싱 회사가 보낸 파일을 바이트까지 똑같이 보관해야 하는 연구실은 원본을 S3 버킷에도 저장한다.

활성 상태의 read set은 S3 URI로 읽을 수 있다([AWS 2026, Accessing read sets with S3 URIs](https://docs.aws.amazon.com/omics/latest/dev/s3-access.html)). Nextflow, WDL, CWL로 쓴 run의 입력 매개변수에 이 주소를 적으면 FASTQ를 S3 버킷에 따로 복사하지 않아도 된다. HTSlib과 samtools는 1.20부터 이 주소를 바로 읽는다. 컴퓨터에 설치한 IGV와 S3를 폴더처럼 연결하는 Mountpoint for Amazon S3(14장)도 이 주소를 지원한다. 이 주소는 웹 페이지가 다른 주소의 파일을 읽게 해 주는 CORS 설정을 지원하지 않으므로 공개 IGV 웹사이트에서는 열 수 없다. BAM과 CRAM은 가져올 때 색인이 만들어지므로 관심 있는 유전자 구간만 읽을 수 있으며 구간을 읽는 원리는 13장에서 설명한다. Sequence store를 만들 때 태그 키를 5개까지 지정하면 read set의 태그 가운데 키가 같은 것이 S3 객체에도 적용된다([AWS 2026, Creating a sequence store](https://docs.aws.amazon.com/omics/latest/dev/create-sequence-store.html)). 이 태그를 권한 정책의 조건으로 쓰면 과제나 코호트마다 읽을 수 있는 사람을 나눌 수 있다. Sequence store에는 30일의 최소 보관 기간 정책이 적용되며 30일 동안 읽지 않은 read set은 자동으로 보관 상태로 전환된다([AWS 2026, HealthOmics storage](https://docs.aws.amazon.com/omics/latest/dev/sequence-stores.html)). 여러 팀이 많은 샘플을 샘플 정보로 찾아 함께 읽는다면 sequence store가 편하다. 한 번 분석한 뒤 거의 읽지 않는 FASTQ라면 S3 버킷과 lifecycle 설정(23장)으로 관리할 수 있다.

---

## Nextflow run의 실행

Nextflow는 분석 단계를 process로 나누어 적고 앞 단계의 출력을 다음 단계의 입력으로 넘기는 워크플로 언어다. 단계마다 쓸 vCPU와 메모리, 재시도 규칙은 `nextflow.config`라는 설정 파일에 적는다. Process 하나가 입력 하나를 처리하는 실행이 HealthOmics의 task이며 task마다 인스턴스가 따로 할당된다([AWS 2026, Task lifecycle](https://docs.aws.amazon.com/omics/latest/dev/workflow-run-tasks.html)). HealthOmics가 지원하는 Nextflow는 22.04, 23.10, 24.10, 25.10, 26.04, 26.10이고 옛 구문인 DSL1은 22.04에서만 실행된다([AWS 2026, Workflow language versions](https://docs.aws.amazon.com/omics/latest/dev/workflows-lang-versions.html)). 버전을 지정하지 않으면 23.10이 쓰인다. 그런데 HealthOmics는 지원이 끝나기 12개월 전부터 그 버전으로 새 workflow를 만들지 못하게 한다([AWS 2026, Nextflow version retention policy](https://docs.aws.amazon.com/omics/latest/dev/nextflow-version-retention-policy.html)). 22.04는 2027년 4월, 23.10은 2027년 11월 30일에 지원이 끝날 예정이므로 두 버전 모두 2026년 12월에는 이미 이 기간에 들어 있다. 전에 만든 workflow는 지원이 끝난 뒤에도 2년 동안 연장 실행 기간이 주어지지만 보안 패치와 기능 지원에서 단계적으로 제외된다. 2년이 지나면 그 버전으로 시작한 run은 실패한다. 24.10의 지원은 2027년 11월까지만 보장되므로 새로 등록하는 파이프라인은 `nextflow.config`의 `manifest.nextflowVersion`에 25.10 이후의 버전 하나를 정확히 적고 시험한다. `>=23.10`처럼 범위로 적으면 HealthOmics는 그 안에서 23.10을 먼저 고른다. DSL1로 쓴 파이프라인은 DSL2로 고쳐야 새로 등록할 수 있다. 26.04부터는 엄격한 구문 검사가 기본이므로 서버에서 쓰던 오래된 코드는 고쳐야 할 수 있다. 플러그인은 HealthOmics가 미리 설치한 것만 쓸 수 있다([AWS 2026, Workflow definition specifics for Nextflow](https://docs.aws.amazon.com/omics/latest/dev/workflow-definition-nextflow.html)). 공개 Nextflow 파이프라인 모음인 nf-core에서 가져온 파이프라인이라면 필요한 플러그인이 있는지 먼저 확인한다.

Workflow를 등록할 때는 정의 파일과 `nextflow.config`를 ZIP으로 묶는다. ZIP에 정의 파일이 여럿이고 주 파일의 이름이 `main`이 아니면 `--main`으로 주 파일을 지정한다. 입력 매개변수의 목록인 parameter template은 HealthOmics가 정의 파일을 읽어 만들며 설명을 붙이려면 JSON 파일로 직접 낼 수도 있다([AWS 2026, Parameter templates](https://docs.aws.amazon.com/omics/latest/dev/parameter-templates.html)). 컨테이너 이미지는 AWS의 이미지 저장소인 Amazon ECR에 둔다. Docker Hub나 Quay 같은 외부 레지스트리의 이미지는 ECR에 자동으로 복사되도록 연결해서 쓸 수 있다([AWS 2026, Third-party registries supported by pull through cache](https://docs.aws.amazon.com/omics/latest/dev/containers-ptc-registries.html)). Run에 지정하는 IAM Role에는 입력과 출력 버킷, 컨테이너 이미지, 로그에 접근하는 권한이 필요하며 Role의 원리는 5장에 있다. HealthOmics가 이 Role을 쓸 수 있게 하려면 Role의 신뢰 정책에 `omics.amazonaws.com`을 적는다([AWS 2026, Service roles for AWS HealthOmics](https://docs.aws.amazon.com/omics/latest/dev/permissions-service.html)). ECR 저장소마다 HealthOmics 서비스가 이미지를 가져가도록 허용하는 정책도 따로 만들어야 한다([AWS 2026, Amazon ECR permissions](https://docs.aws.amazon.com/omics/latest/dev/permissions-ecr.html)).

샘플마다 달라지는 값은 JSON 파일에 적고 키는 파이프라인이 `params`로 읽는 이름과 같게 쓴다. 참조 유전체의 색인처럼 도구가 함께 읽는 파일도 workflow 정의에 입력으로 적어야 한다([AWS 2026, HealthOmics run inputs](https://docs.aws.amazon.com/omics/latest/dev/workflows-run-inputs.html)). `S01.json`은 FASTQ가 한 쌍인 샘플 S01의 입력을 적은 예이고 색인은 생략했다. 여러 lane에서 시퀀싱해 FASTQ가 여러 쌍인 샘플은 파일 목록을 적은 CSV인 sample sheet를 입력으로 주고 쌍마다 정렬한 결과를 샘플별로 합친 뒤 중복을 표시한다. `create-workflow`가 돌려준 ID를 다음 두 명령에 넣는다. 등록에는 시간이 걸리므로 `wait workflow-active`로 등록이 끝나기를 기다린 뒤 run을 시작한다. 이 예는 서울 리전에서 실행하며 버킷도 모두 서울에 있다고 가정했다. 이름과 번호는 가상의 값이다.

```json
{
  "sample_id": "S01",
  "fastq_1": "s3://example-lab-delivery/run01/S01_R1.fastq.gz",
  "fastq_2": "s3://example-lab-delivery/run01/S01_R2.fastq.gz",
  "reference": "s3://example-lab-reference/GRCh38/GRCh38.fa"
}
```

```bash
aws omics create-workflow \
  --name germline-wgs \
  --engine NEXTFLOW \
  --definition-zip fileb://germline-wgs.zip \
  --region ap-northeast-2

aws omics wait workflow-active --id 1234567 --region ap-northeast-2 && \
aws omics start-run \
  --workflow-id 1234567 \
  --role-arn arn:aws:iam::111122223333:role/OmicsRunRole \
  --name S01-germline \
  --parameters file://S01.json \
  --output-uri s3://example-lab-results/germline/ \
  --storage-type DYNAMIC \
  --request-id S01-germline-v1 \
  --region ap-northeast-2
```

`wait` 명령은 약 30초 동안만 확인하고 등록에 실패했을 때도 오류로 끝난다. 오류가 나면 `aws omics get-workflow --id 1234567 --region ap-northeast-2`로 상태를 확인한다. `CREATING`이면 둘째 묶음을 다시 실행하고 `FAILED`이면 `statusMessage`에 나온 원인을 고쳐 다시 등록한다. 등록한 정의는 바꿀 수 없으므로 나중에 코드나 `nextflow.config`를 고쳤다면 `create-workflow-version`으로 새 버전을 등록하고 `start-run`의 `--workflow-version-name`에 그 버전을 적는다.

Run이 시작되면 HealthOmics는 run storage라는 임시 파일시스템을 만들고 run이 끝나면 지운다. Task들은 이 파일시스템에서 입력을 읽고 중간 파일을 주고받는다. 용량이 사용량에 맞춰 바뀌는 dynamic과 1,200 GiB부터 미리 정하는 static 가운데 하나를 고른다([AWS 2026, Run storage types](https://docs.aws.amazon.com/omics/latest/dev/workflows-run-types.html)). 사용 안내서는 dynamic을, AWS CLI의 `start-run` 도움말은 static을 기본값으로 적고 있으므로 `--storage-type`을 직접 지정한다. Task의 결과를 S3로 내보내려면 `publishDir`을 `/mnt/workflow/pubdir`로 지정해 그 폴더에 넣는다. 25.10부터는 workflow의 `output` 블록으로도 지정할 수 있다. 실행 보고서처럼 task 밖에서 만든 파일은 25.10 이후 버전에서 `/mnt/workflow/output/`에 쓰면 내보내진다. 이 파일은 출력 위치의 `output/` 아래에 저장된다. `outdir` 매개변수를 쓰는 nf-core 파이프라인은 25.10 이후 버전에서 `outdir`의 값을 `/mnt/workflow/output/`으로 준다([AWS 2026, Workflow definition specifics for Nextflow](https://docs.aws.amazon.com/omics/latest/dev/workflow-definition-nextflow.html)). 서버에서 쓰던 `publishDir "results"`를 그대로 옮기면 결과가 S3에 저장되지 않으므로 첫 시험 run에서 출력 파일의 목록을 확인한다. 결과는 기본으로 `--output-uri` 아래의 run ID 폴더에 저장된다([AWS 2026, Run outputs](https://docs.aws.amazon.com/omics/latest/dev/workflows-run-outputs.html)). 폴더 이름만으로는 어느 샘플인지 알 수 없으므로 샘플 ID와 run ID를 짝지은 표를 따로 저장한다. Task의 로그는 AWS의 로그 저장 서비스인 Amazon CloudWatch Logs에서 보며 S3에는 `logs` 폴더에 Nextflow 실행 로그만 저장된다([AWS 2026, Logs in CloudWatch](https://docs.aws.amazon.com/omics/latest/dev/monitoring-cloudwatch-logs.html)). 애니메이션 10-1은 시퀀싱 센터의 FASTQ가 read set으로 등록된 뒤 task마다 필요한 vCPU만 할당하고 반납하며 최종 VCF와 Nextflow 실행 로그를 S3에 저장하는 과정을 시간 순서로 그린다.

<iframe src="../assets/animations/ch10-healthomics-run.html" title="HealthOmics 워크플로 run의 task별 자원 할당과 반납" loading="lazy" style="display:block;width:100%;height:550px;margin:1.5em 0 1em;border:0">

![HealthOmics 워크플로 run의 task별 자원 할당과 반납](../assets/animations/ch10-healthomics-run.png)

</iframe>

**애니메이션 10-1. HealthOmics 워크플로 run의 task별 자원 할당과 반납.** 시퀀싱 센터가 전달한 FASTQ 쌍이 sequence store에 활성 read set으로 등록된 뒤 Nextflow run이 시작된다. HealthOmics는 QC(4 vCPU), 정렬(16 vCPU), variant calling(8 vCPU) task마다 알맞은 크기의 계산 자원을 할당하고 각 task가 끝나면 바로 반납한다. 임시 run storage는 run이 끝나면 지워지고 최종 VCF와 Nextflow 실행 로그가 S3에 저장된다. Sequence store를 함께 쓰는 예는 버지니아 북부 같은 저장 지원 리전 기준이며 서울 리전에서는 S3의 FASTQ를 run에 바로 지정한다. Task 수, vCPU 수, 실행 시간은 가상의 예다.

Task 하나가 오류로 끝나면 HealthOmics는 기본 설정에서 run 전체를 종료한다. Nextflow의 `errorStrategy`를 `retry`로 지정하면 실패한 task를 한 번 더 실행하고 횟수는 `maxRetries`로 늘린다([AWS 2026, Workflow definition specifics for Nextflow](https://docs.aws.amazon.com/omics/latest/dev/workflow-definition-nextflow.html)). HealthOmics 쪽에서 생긴 서비스 오류(HTTP 상태 코드 5XX)를 다시 실행하는 기본 횟수는 문서마다 다르다. 위의 Nextflow 문서는 23 이후 버전에서 두 번까지라고 적고 run 상태를 설명하는 문서는 Nextflow에서는 다시 실행하지 않는다고 적는다([AWS 2026, Monitoring runs](https://docs.aws.amazon.com/omics/latest/dev/monitoring-runs.html)). 그래서 `errorStrategy`와 `maxRetries`를 직접 지정한다. 서비스 오류의 재시도를 끄려면 `omicsRetryOn5xx = false`를 적는다. 일시적인 오류는 다시 실행하면 해결될 수 있지만 손상된 FASTQ나 잘못된 참조 유전체로 생긴 오류는 다시 실행해도 되풀이된다. 메모리가 부족해 실패한 task는 메모리를 늘려야 끝난다([AWS 2026, Run failure reasons](https://docs.aws.amazon.com/omics/latest/dev/workflows-run-errors.html)). Nextflow에서는 메모리를 `{ 32.GB * task.attempt }`로 적어 시도할 때마다 늘릴 수 있다([Nextflow 2026, Dynamic task resources](https://docs.seqera.io/nextflow/process#dynamic-task-resources)). 실패 원인에 따라 재시도할지 정하는 원리는 AWS Batch를 예로 8장에서 다룬다.

Task 하나의 최대 실행 시간은 `time`으로 정한다. 이 시간을 넘긴 task는 실패로 처리되고 `retry`를 지정했으면 다시 실행된다. Private workflow는 task가 실제로 실행된 인스턴스 시간과 run storage를 점유하며 실패하거나 취소한 run이라도 그때까지 수행한 계산 자원은 그대로 소모된다([AWS 2026, Task lifecycle](https://docs.aws.amazon.com/omics/latest/dev/workflow-run-tasks.html)). 그래서 40명분을 한꺼번에 시작하기 전에 샘플 하나로 시험하고 `time`과 `maxRetries`에 상한을 둔다. 아래 `nextflow.config`는 모든 task를 한 번까지, 정렬은 두 번까지 다시 실행한다. 정렬의 메모리는 첫 시도에 32 GB, 둘째에 64 GB, 셋째에 96 GB를 요청하고 시도마다 8시간을 넘기면 멈춘다. 이 설정은 원인을 가리지 않으므로 손상된 FASTQ로 실패한 task도 정한 횟수만큼 다시 실행된다. 입력 파일의 검사는 run을 시작하기 전에 끝낸다.

```groovy
manifest {
  nextflowVersion = '25.10.0'
}

process {
  errorStrategy = 'retry'
  maxRetries = 1

  withName: 'ALIGN' {
    cpus = 16
    memory = { 32.GB * task.attempt }
    time = '8h'
    maxRetries = 2
  }
}
```

파이프라인의 마지막 단계에서 실패한 run을 처음부터 다시 실행하면 몇 시간 걸린 정렬도 다시 계산한다. Call caching은 끝난 task의 출력을 S3에 저장해 두었다가 다음 run에서 같은 계산이 나오면 그 출력을 쓰는 기능이다([AWS 2026, How call caching works](https://docs.aws.amazon.com/omics/latest/dev/how-run-cache.html)). 기본으로 꺼져 있으며 S3 위치를 지정해 run cache를 만들고 `start-run`의 `--cache-id`로 지정해야 쓸 수 있다. HealthOmics는 Nextflow가 쓰는 비교 방식에 S3 객체의 ETag와 컨테이너 이미지의 내용으로 계산한 고유 값(digest)을 더해 앞 run과 같은 계산인지 판단한다. 실패한 run의 결과만 저장하는 방식(`CACHE_ON_FAILURE`)과 모든 run의 결과를 저장하는 방식(`CACHE_ALWAYS`)이 있다. 많은 샘플을 한꺼번에 실행할 때 뒤의 방식을 쓰면 저장량과 내보내는 시간이 늘어난다. Nextflow에서는 23.10 이후 버전에서 쓸 수 있고 컨테이너와 출력이 정의된 task만 저장된다. 실행할 때마다 바뀌는 값을 매개변수로 넘긴 task와 재시도한 task의 출력은 저장 대상에서 빠진다. 정렬이 둘째 시도에서 성공했다면 다음 run에서 정렬을 다시 계산한다. 난수나 현재 시각을 쓰는 task는 같은 입력에서도 출력이 달라질 수 있으므로 process에 `cache false`를 적어 저장 대상에서 뺀다([AWS 2026, Engine-specific caching features](https://docs.aws.amazon.com/omics/latest/dev/workflow-cache-per-engine.html)). Run 전체의 최대 실행 시간을 넘겼거나 파일시스템의 용량 부족으로 실패하면 출력이 저장되지 않는다. Run의 IAM Role에는 cache를 두는 S3 위치에 접근하는 권한도 필요하다([AWS 2026, Using the run cache](https://docs.aws.amazon.com/omics/latest/dev/workflow-cache-startrun.html)). **그림10-2**에 run 하나의 구조와 변이 탐색에서 실패한 run을 고쳐 다시 시작했을 때 계산하는 task를 그렸다.

![그림 10-2. Nextflow run의 구조와 call caching](../assets/figures/ch10_fig02_run-tasks-cache_v2.png)

**그림 10-2. Nextflow run의 구조와 call caching.** (a) Run 하나에서 정렬, 중복 표시, 변이 탐색 task가 차례로 실행된다. Task 사이의 화살표는 실행 순서이고 task와 run storage 사이의 화살표는 파일을 읽고 쓰는 방향이다. 나머지 화살표는 입력과 결과의 이동이다. BAM의 흰 막대는 중복으로 표시한 읽기이며 참조 유전체 입력은 생략했다. 이 예에서는 `publishDir`로 VCF만 지정해 S3 결과 버킷에 저장했으며 run storage는 run이 끝나면 지워진다. (b) 첫 run은 변이 탐색에서 메모리가 부족해 실패했고 run을 끝내는 내보내기 단계에서 정렬과 중복 표시의 출력이 run cache에 저장되었다. 메모리를 늘린 둘째 run은 저장된 두 출력을 가져와 변이 탐색부터 계산하고 VCF를 S3로 내보낸다. 두 run의 시작 시점을 왼쪽에 맞추어 그렸다. 파이프라인의 단계, vCPU 수, 막대의 길이는 가상의 예다.

---

## Ready2Run과 private workflow의 선택

Ready2Run은 외부 회사가 HealthOmics에 올려 둔 파이프라인을 입력 파일만 지정해 실행하는 방식이다. 어떤 파이프라인을 쓸 수 있는지는 시기에 따라 달라진다. 2026년 12월 15일에 AlphaFold, ESMFold, GATK-BP, NVIDIA Parabricks, scRNAseq, Ultima Genomics의 Ready2Run이 제공 목록에서 빠졌다([AWS 2026, Document history](https://docs.aws.amazon.com/omics/latest/dev/doc-history.html)). 2026년 12월 말에 쓸 수 있는 것은 Element Biosciences의 Bases2Fastq와 Sentieon의 생식세포 변이, somatic variant, 롱리드 분석이다([AWS 2026, Available Ready2Run workflows](https://docs.aws.amazon.com/omics/latest/dev/workflows-r2r-table.html)). Sentieon 파이프라인은 구독이 필요하며 처음 실행하면 2주 동안 쓸 수 있는 평가 라이선스가 나온다([AWS 2026, Ready2Run workflows](https://docs.aws.amazon.com/omics/latest/dev/Ready2Run-workflows.html)). 파이프라인마다 입력 파일의 최대 크기가 정해져 있고 이 값은 늘릴 수 없다. 예를 들어 Sentieon의 32x 전장유전체 FASTQ 분석은 입력을 51 GiB까지 받는다. Ready2Run은 run 단위로 실행 자원이 일괄 할당되며 실행 중 개별 단계의 인스턴스 크기나 구성을 바꿀 수 없다. Sentieon 파이프라인은 AWS Marketplace에서 별도 소프트웨어 구독을 활성화해야 계속 실행할 수 있다([AWS 2026, Ready2Run workflows](https://docs.aws.amazon.com/omics/latest/dev/Ready2Run-workflows.html)). Sentieon은 파이프라인의 정의를 GitHub에 공개하므로 이를 고쳐 private workflow로 등록할 수도 있다. 이 경우에도 Sentieon 라이선스는 필요하다. 오래된 안내서나 블로그에 나오는 GATK, Parabricks, AlphaFold의 Ready2Run 예제는 이제 따라 할 수 없다. 그 도구가 필요하면 정의와 컨테이너를 준비해 private workflow로 실행한다. Ready2Run을 쓰기로 했다면 연구실이 쓰는 리전의 HealthOmics 콘솔에 그 파이프라인이 나오는지 먼저 확인한다.

연구실이 고칠 부분이 있으면 private workflow를 쓴다. 참조 유전체의 버전, 변이 필터, 추가할 품질 검사가 정해져 있는 코호트 연구가 여기에 해당한다. Ready2Run에서는 vCPU와 메모리를 바꾸거나 run group으로 동시 실행 수를 제한할 수 없다([AWS 2026, Available Ready2Run workflows](https://docs.aws.amazon.com/omics/latest/dev/workflows-r2r-table.html)). 끝난 단계의 결과를 call caching으로 다시 쓰는 일도 private workflow에서만 할 수 있다([AWS 2026, How call caching works](https://docs.aws.amazon.com/omics/latest/dev/how-run-cache.html)). 그 대신 연구실이 파이프라인의 버전, 컨테이너 이미지, 시험 자료를 관리해야 한다. Ready2Run은 제공 회사가 정한 분석을 그대로 써도 되고 입력 크기가 한도 안에 드는 경우에 맞는다. 짧은 기간에 적은 수의 샘플을 분석하거나 연구실 파이프라인의 결과를 다른 도구의 결과와 비교할 때 쓸 수 있다. 어느 쪽을 고르든 논문에는 workflow의 이름과 버전, 실행한 날짜, 참조 유전체를 적는다. Ready2Run은 제공이 끝나면 같은 분석을 다시 실행할 수 없으므로 결과 파일과 CloudWatch Logs에서 내보낸 로그를 연구실 버킷에 저장해 둔다.

---

## 여러 샘플의 run 자동화

40명분을 분석하려면 샘플마다 run을 하나씩 시작하고 모두 끝난 뒤 코호트 전체의 품질 검사를 실행한다. 한 run에 모든 샘플을 넣을 수도 있지만 샘플마다 run을 나누면 실패한 샘플만 골라 다시 시작할 수 있다. AWS가 공개한 참조 구성에서는 샘플 목록이 담긴 JSON 파일을 S3 버킷에 올리면 Lambda 함수가 이를 읽고 AWS Step Functions를 시작한다([AWS Industries Blog 2024](https://aws.amazon.com/blogs/industries/orchestrating-multiple-aws-healthomics-workflows-at-scale/)). Step Functions는 정해 둔 순서대로 작업을 실행하고 상태를 기록하는 서비스다. JSON에는 샘플 ID, FASTQ의 위치, 실행할 workflow ID가 들어 있다. Step Functions는 샘플마다 run을 동시에 시작하고 일정한 간격으로 상태를 확인하며 샘플별 run이 끝나면 품질 검사 workflow를 시작하고 담당자에게 알린다. 이 예제 코드는 시연용이라고 명시되어 있으므로 실제로 쓰려면 권한, 오류 처리, 동시 실행 수를 연구실에 맞게 고쳐야 한다. 이벤트로 Lambda를 실행하는 방법은 7장에 있다.

같은 workflow를 샘플만 바꾸어 실행한다면 batch run이 더 간단하다. 요청 하나로 run을 최대 100,000개까지 시작할 수 있으며 공통 설정은 한 번만 적고 샘플마다 달라지는 매개변수만 목록으로 준다. 목록은 100개까지 요청에 직접 적고 그보다 많으면 S3에 올린 JSON 파일로 준다([AWS 2026, Batch runs](https://docs.aws.amazon.com/omics/latest/dev/workflows-batch.html)). 각 항목의 `runSettingId`에 샘플 ID를 적어 두면 어느 샘플이 어느 run이 되었는지 조회할 수 있다. 이름이 비슷한 AWS Batch와는 별개의 기능이고 Ready2Run에는 쓸 수 없다. 한꺼번에 시작한 run은 계정의 동시 실행 한도를 넘으면 대기한다([AWS 2026, Monitoring runs](https://docs.aws.amazon.com/omics/latest/dev/monitoring-runs.html)). 급한 분석이 있으면 run group으로 vCPU와 동시 run 수의 상한을 정하고 우선순위를 지정한다([AWS 2026, Run groups](https://docs.aws.amazon.com/omics/latest/dev/creating-run-groups.html)). HealthOmics는 run과 task의 상태가 바뀔 때 AWS 서비스의 이벤트를 받아 다른 서비스에 전달하는 Amazon EventBridge로 이벤트를 보낸다. 이 이벤트를 쓰면 실패한 run만 알림으로 받을 수 있다. 다만 이 이벤트는 빠질 수도 있으므로 모두 끝났는지는 run 목록에서 한 번 더 확인한다([AWS 2026, Using EventBridge](https://docs.aws.amazon.com/omics/latest/dev/eventbridge.html)). S3 이벤트 알림은 같은 이벤트가 두 번 이상 전달될 수 있다([AWS 2026, S3 event notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html)). 샘플 ID와 분석 버전으로 만든 `--request-id`를 `start-run`에 주면 같은 요청이 다시 와도 run을 한 번만 시작한다([AWS 2026, Starting a run](https://docs.aws.amazon.com/omics/latest/dev/starting-a-run.html)). 실패한 샘플을 다시 실행할 때는 `S01-germline-v1-retry1`처럼 새 ID를 쓴다.

---

## 시퀀싱 회사 데이터의 납품과 전처리

시퀀싱 회사가 연구실의 S3 버킷에 파일을 올리면 전처리가 자동으로 시작되게 할 수 있다. 그러려면 파일의 위치와 이름, 메타데이터의 형식, 납품이 끝났음을 알리는 방법을 회사와 미리 정해야 한다. 버킷은 연구실 계정에 만들고 버킷 정책으로 회사 계정이 납품 경로에만 쓸 수 있게 허용한다. 새로 만든 버킷은 기본 설정에서 다른 계정이 올린 객체도 버킷 소유자가 소유한다([AWS 2026, Controlling ownership of objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html)). 납품 폴더의 이름에는 시퀀싱 실행 ID를 넣어 추가로 시퀀싱한 데이터가 앞의 파일을 덮어쓰지 않게 한다. 메타데이터 파일에는 샘플 ID, FASTQ의 경로, 라이브러리 종류, 시퀀싱에 쓴 flow cell과 그 안의 lane 번호, 파일마다의 체크섬을 적는다. 체크섬은 파일 내용 전체로 계산한 짧은 값이며 MD5가 널리 쓰인다. 전송하다가 파일이 한 바이트라도 바뀌면 값이 달라지므로 보낸 쪽과 받은 쪽의 값을 비교해 손상을 찾는다. 회사가 정렬까지 마친 BAM이나 CRAM을 납품한다면 정렬에 쓴 참조 유전체의 버전과 그 파일의 체크섬도 받는다. 큰 파일을 여러 부분으로 나누어 올리면 S3의 ETag는 파일 전체의 MD5와 다르다([AWS 2026, Checking object integrity for uploads](https://docs.aws.amazon.com/AmazonS3/latest/userguide/checking-object-integrity-upload.html)). 그래서 회사가 준 체크섬은 파일을 읽어 다시 계산한 값과 비교한다. S3 Batch Operations의 체크섬 계산 기능을 쓰면 파일을 내려받지 않고 S3에 저장된 객체의 MD5를 계산할 수 있으며 종류는 full object를 고른다([AWS 2026, Checking object integrity for data at rest](https://docs.aws.amazon.com/AmazonS3/latest/userguide/checking-object-integrity-at-rest.html)). 회사가 데이터를 자기 버킷에 두고 연구실이 가져와야 한다면 12장의 DataSync를 쓴다.

FASTQ가 올라올 때마다 run을 시작하면 한 쌍의 FASTQ 가운데 첫 파일(R1)만 도착한 샘플도 분석하게 된다. 회사가 모든 파일을 올린 뒤 마지막에 메타데이터 파일을 올리기로 정하고 자동화는 이 파일이 생겼을 때만 시작한다. 첫 단계에서 목록에 적힌 파일이 모두 있는지, 체크섬이 맞는지, 샘플 ID가 연구실이 보낸 의뢰 목록과 같은지를 검사한다. 통과한 샘플은 run의 입력이 되고 sequence store를 쓰는 연구실은 이때 read set으로 등록한다. 검사에서 걸린 샘플은 분석하지 않고 담당자에게 알린다. 파일이 손상되었으면 회사에 재전송을 요청하고 회사는 그 샘플만 적은 새 메타데이터 파일을 마지막에 올린다. 샘플 ID가 다르면 담당자가 의뢰 기록을 보고 바로잡는다. 분석이 끝나면 정렬률, 평균 깊이, 중복률을 연구실의 기준과 비교해 품질을 확인한다. 샘플이 뒤바뀌었는지는 유전체 데이터로 추정한 성별을 의뢰 정보와 비교해 확인한다. 성별이 같은 샘플끼리 바뀐 경우는 이 방법으로 찾을 수 없으므로 SNP array 같은 기존 genotype 자료나 가족 관계가 있으면 함께 비교한다. 기준에 못 미친 샘플을 다시 시퀀싱할지, 분석에서 뺄지는 담당자가 정하고 이유를 기록한다. AWS는 HealthOmics의 사용자에게 결과를 사람이 검토하는 절차를 두라고 요구하며 진단이나 치료 판단에 참고할 결과도 여기에 든다([AWS 2026, What is AWS HealthOmics?](https://docs.aws.amazon.com/omics/latest/dev/what-is-healthomics.html)). **그림10-3**에 샘플 세 개 가운데 하나의 체크섬이 맞지 않는 납품의 처리 과정을 그렸다.

![그림 10-3. 시퀀싱 회사의 납품에서 샘플별 결과까지](../assets/figures/ch10_fig03_delivery-to-results_v2.png)

**그림 10-3. 시퀀싱 회사의 납품에서 샘플별 결과까지.** 시퀀싱 회사는 FASTQ를 먼저 올리고 메타데이터 파일을 마지막에 올린다. 메타데이터 파일이 도착하면 FASTQ를 읽어 계산한 체크섬을 회사가 준 값과 비교한다. 파일의 유무와 샘플 ID 검사는 그림에서 생략했다. 통과한 S01과 S02는 샘플마다 run이 하나씩 시작되고 각 run이 VCF와 QC 지표를 결과 버킷에 저장한다. 두 run이 끝나면 지표를 모아 코호트 QC를 실행하고 보고서를 저장한다. 코호트 QC 막대그래프의 점선은 연구실이 정한 최소 평균 깊이다. S03은 R2의 체크섬이 달라 run이 시작되지 않는다. 담당자의 요청을 받은 회사가 S03의 FASTQ와 새 메타데이터 파일을 다시 올리면 같은 검사를 거쳐 분석하고 코호트 QC는 S03을 넣어 다시 실행한다. 체크섬은 앞의 네 글자만 적었다. 샘플 ID, 체크섬, 평균 깊이는 가상의 예다.

납품 규칙과 함께 run이 실패했을 때 할 일도 정해 둔다. 입력 파일이 잘못되었으면 회사에 재전송을 요청한다. 메모리가 부족했던 task는 `memory`를 늘린 새 workflow 버전을 등록해 다시 실행한다. 서비스 오류는 task를 다시 실행하게 설정해 두고 그래도 실패한 run만 새로 시작한다. 누가 알림을 받고 며칠 안에 답할지, 원본과 중간 파일을 언제 지울지도 문서에 적는다. 원본 FASTQ는 납품을 확인했다는 기록과 함께 보관하고 분석에 쓴 workflow 버전, 매개변수, 컨테이너 digest는 결과와 같은 곳에 저장한다. 암호화와 접근 기록을 비롯한 보안 설정은 19장에서 다룬다. 처음에는 샘플 두세 개로 납품부터 결과 확인까지 손으로 한 번 해 보고 정한 규칙대로 처리되는지 확인한 뒤 자동으로 시작하게 한다.
