# 21장. Bedrock으로 하는 유전체 질의와 변이 해석

연구실에서 자연어로 변이를 조회하는 도구를 만들고 참여자 6명의 BRCA1 변이만 담은 시험용 테이블에 연결했다고 하자. "BRCA1에 병원성 변이가 있는 사람은 몇 명인가"라고 묻자 도구가 8명이라고 답한다. 참여자가 6명이므로 틀린 답이다. 도구가 실행한 SQL을 열어 보면 테이블의 행을 세었는데 변이 하나가 전사체마다 한 행씩 들어 있어 한 사람을 두 번 셌다. 병원성 판정이 엇갈린 변이와 변이가 없는 사람의 행도 함께 세었다. 병원성으로 볼 ClinVar 판정값을 정하고 변이가 있는 genotype만 골라 사람을 한 번씩 세도록 SQL을 고치면 답은 2명이다. 참여자가 수천 명인 코호트에서는 숫자만 보고 이런 오류를 알아채기 어려우므로 자연어 질의 시스템은 답과 함께 실행한 SQL, 조회한 테이블, 주석 데이터베이스의 버전을 함께 보여 주고 연구자가 이를 확인하는 순서도 정해 둔다. Amazon Bedrock은 이런 시스템에서 AI 모델을 호출하는 데 쓰는 AWS 서비스다. AI로 분석 코드를 쓰고 시험하는 방법은 17장에 있고 여기서는 변이 테이블에 자연어로 질문하고 그 답을 검토하는 방법을 설명한다.

---

## Bedrock, AgentCore, Claude의 역할

Amazon Bedrock은 여러 회사의 foundation model을 AWS API로 호출하는 완전관리형 서비스다([AWS 2026, What is Amazon Bedrock?](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)). Claude는 Anthropic이 만든 모델이며 Bedrock에서 호출할 수 있는 모델 가운데 하나다([Anthropic 2026, Claude in Amazon Bedrock](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock)). Bedrock에 보낸 프롬프트와 모델이 만든 답은 모델 제공사와 공유되지 않으며 기본 모델의 학습에도 쓰이지 않는다([AWS 2026, Amazon Bedrock FAQs](https://aws.amazon.com/bedrock/faqs/)). 요청을 처리하는 리전은 호출 방식에 따라 다르다. In-Region 방식은 호출한 리전 안에서만 처리하고 Geographic 방식은 정해진 지역의 여러 리전으로, Global 방식은 전 세계의 상용 리전으로 요청을 보낼 수 있다([AWS 2026, Regional availability by models](https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html)). 데이터를 국내에서만 처리해야 하는 연구라면 서울 리전의 In-Region 호출을 지원하는 모델을 고르고 다른 방식을 쓸 때는 요청이 갈 수 있는 리전을 연구 계획과 대조한다. 일부 모델은 AWS가 입력과 출력을 보관하고 필요하면 사람이 검토하는 데 동의해야 호출할 수 있다([AWS 2026, Data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)). Claude의 사용 권한과 데이터 보관 조건을 연구실 계정에서 정하는 방법은 17장에서 설명했다. 모델은 질문을 SQL로 바꾸고 결과 표를 문장으로 요약한다. SQL을 실행해 연구실의 테이블을 읽고 그 결과를 모델에 다시 보내는 일은 에이전트라는 프로그램이 맡는다.

Amazon Bedrock AgentCore는 에이전트를 만들고 배포하고 운영하는 데 필요한 서비스를 모은 플랫폼이다([AWS 2026, What is Amazon Bedrock AgentCore?](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)). AgentCore Runtime은 에이전트 코드를 실행한다. 작은 가상 서버인 microVM 방식을 고르면 사용자 세션마다 전용 microVM이 배정되어 두 연구원의 세션이 CPU, 메모리, 파일시스템을 공유하지 않는다([AWS 2026, AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html)). AgentCore Gateway는 Lambda 함수와 API를 에이전트가 호출할 수 있는 도구로 바꾼다([AWS 2026, AgentCore Gateway](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)). Policy in AgentCore는 Gateway를 지나는 도구 호출을 실행 전에 규칙과 대조하여 허용하거나 막는다([AWS 2026, Policy in AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html)). 에이전트가 Gateway를 거치지 않고 Athena를 직접 호출하면 이 규칙은 적용되지 않는다. AgentCore Observability는 에이전트가 거친 단계와 도구 호출을 CloudWatch에서 보여 주며 단계별 기록을 보려면 CloudWatch Transaction Search를 먼저 켜야 한다([AWS 2026, Add observability to AgentCore resources](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-configure.html)). 네 서비스는 2026년 12월 현재 서울 리전에서도 쓸 수 있다([AWS 2026, Supported AWS Regions](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-regions.html)). 유전체 질의에서는 Bedrock의 모델이 질문을 SQL로 바꾸고 Runtime에서 실행되는 에이전트가 SQL을 Amazon Athena에 보내고 Athena가 테이블을 읽어 숫자를 계산한다. 답에 나온 숫자가 맞는지는 Athena에 보낸 SQL과 그 SQL이 읽은 테이블에서 확인한다.

---

## 질의할 수 있는 변이 테이블

한 사람의 유전체는 참조 유전체와 410만~500만 곳에서 다르다([1000 Genomes Project Consortium 2015, Nature](https://doi.org/10.1038/nature15393)). 여러 사람의 VCF를 모델의 입력에 통째로 넣을 수는 없으므로 먼저 변이를 테이블로 만들고 필요한 행만 SQL로 조회한다. AWS가 공개한 변이 해석 에이전트도 이 순서를 따른다([AWS 2025, Accelerating genomics variant interpretation](https://aws.amazon.com/blogs/machine-learning/accelerating-genomics-variant-interpretation-with-aws-healthomics-and-amazon-bedrock-agentcore/)). VCF를 Amazon S3에 올리면 AWS HealthOmics의 워크플로가 Ensembl VEP로 주석을 단다. ClinVar의 판정은 이때 VEP의 custom annotation으로 함께 넣거나 별도의 테이블로 만든다. AWS Batch 작업이 주석이 달린 VCF를 Apache Iceberg 테이블로 바꾸어 Amazon S3 Tables에 저장하고 AWS Glue Data Catalog에 등록된 테이블을 Athena가 SQL로 조회한다. 에이전트는 이 테이블이 준비된 뒤에 연결된다. **표21-1**에 단계마다 만들어지는 것과 확인할 것을 정리했고 **그림21-1**에 변이 한 줄이 답에 쓰이기까지의 구성을 그렸다. HealthOmics의 워크플로는 10장에서, 테이블 형식과 전체 경로는 18장에서 설명했다. HealthOmics에는 변이를 테이블로 바꾸어 주는 variant store와 annotation store도 있지만 2025년 11월 7일부터 기존 고객만 쓸 수 있으며 AWS는 S3 Tables로 옮기는 방법을 안내한다([AWS 2025, Variant store availability change](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html)). 질의 시스템을 새로 만드는 연구실은 처음부터 S3 Tables나 S3에 둔 Parquet 파일을 쓴다.

**표 21-1. 자연어 질의에 쓰는 데이터와 AWS 서비스.**

| 단계 | 만들어지는 것 | 쓰는 서비스와 도구 | 답을 검토할 때 확인할 것 |
|---|---|---|---|
| 원본 저장 | VCF, 샘플 정보 | Amazon S3 | 참조 유전체, 샘플 ID |
| 주석 | 유전자, 전사체, 변이의 영향, ClinVar 판정 | HealthOmics workflow, VEP | VEP와 ClinVar의 버전 |
| 테이블 | 변이 테이블, 주석 테이블 | AWS Batch, S3 Tables, Glue Data Catalog | 한 행의 단위, snapshot ID |
| 질의 | SQL의 결과 표 | Athena | SQL, query execution ID |
| 자연어 답변 | SQL 후보, 요약 문장 | Bedrock, AgentCore Runtime | 모델 ID, 답변의 숫자와 결과 표의 일치 |

![그림 21-1. 자연어 유전체 질의의 구성](../assets/figures/ch21_fig01_query-stack_v2.png)

**그림 21-1. 자연어 유전체 질의의 구성.** (a) VCF의 변이 한 줄이 변이 테이블과 주석 테이블의 행으로 바뀌는 과정. 변이 하나와 참여자 두 명만 그렸고 VCF의 일부 열은 생략했다. 하늘색 상자는 S3 Tables에 저장한 두 테이블이고 연두색은 P01의 변이가 차지하는 행이다. 두 테이블의 오른쪽을 잇는 선은 결합을 가리키며 P05의 행도 같은 방식으로 결합된다. (b) 연구자의 질문이 SQL로 바뀌고 결과 표와 답변으로 돌아오는 과정. 번호는 처리하는 순서다. 모델은 2에서 질문을 SQL로 바꾸고 6에서 결과 표를 문장으로 요약한다. 변이의 위치(GRCh38)와 ClinVar 판정은 2026년 12월 21일 판의 값이고 참여자와 genotype은 가상의 예다.

변이 테이블과 주석 테이블은 따로 둔다. 변이 테이블은 참여자와 변이의 조합마다 한 행을 두고 genotype과 filter 값을 적는다. 주석 테이블은 변이의 염색체, 위치, REF, ALT마다 유전자, 전사체, ClinVar 판정을 적는다. ClinVar가 갱신되면 주석 테이블만 새로 만들면 된다. ClinVar는 VCF를 거의 매주 갱신하고 지난 판을 연도별 폴더에 둔다([NCBI, ClinVar VCF 2026년 보관 폴더](https://ftp.ncbi.nlm.nih.gov/pub/clinvar/vcf_GRCh38/archive_2.0/2026/)). 다만 정식 보관 대상은 월간판이므로([NCBI, ClinVar VCF README](https://ftp.ncbi.nlm.nih.gov/pub/clinvar/README_VCF.txt)) 분석에 쓴 파일은 날짜와 함께 연구실의 S3에도 저장한다. 테이블을 설계할 때는 한 행이 무엇을 가리키는지 먼저 적는다. VEP는 기본 설정에서 변이가 겹치는 모든 전사체의 주석을 낸다([Ensembl, VEP other information](https://www.ensembl.org/info/docs/tools/vep/script/vep_other.html)). VCF로 출력하면 이 주석이 INFO 열에 쉼표로 이어지고 이를 전사체마다 한 행으로 풀어 테이블을 만들면 변이 하나가 여러 행이 된다. 이 테이블을 변이 테이블과 결합하면 한 사람의 변이 하나도 여러 행으로 늘어난다. 테이블의 열 이름과 값의 뜻, 한 행의 단위를 설명한 문서를 에이전트에게도 주어야 모델이 행의 수와 사람의 수를 구별해 SQL을 쓸 수 있다.

---

## 자연어 질문의 SQL 변환과 검산

"BRCA1에 병원성 변이가 있는 사람은 몇 명인가"라는 질문을 SQL로 바꾸려면 어느 판정까지 병원성으로 볼지, 사람과 행 가운데 무엇을 셀지, 어떤 genotype을 변이 보유로 볼지, 품질 기준을 통과하지 못한 변이를 뺄지 먼저 정한다. 질문에는 이 기준이 적혀 있지 않으므로 모델이 임의로 정하게 된다. ClinVar VCF에서 판정은 `CLNSIG`에 적히는데 판정이 엇갈린 변이의 값은 `Conflicting_classifications_of_pathogenicity`다. 이 값에도 `pathogenic`이라는 글자가 들어 있어서 `lower(clnsig) LIKE '%pathogenic%'`로 찾으면 함께 선택된다. 판정이 엇갈린 예로 GRCh38 좌표의 chr17:43057053 T>C가 있다. 2026년 12월 21일 판의 ClinVar VCF에는 판정 기준을 제출한 기록으로 uncertain significance 2건과 likely benign 3건이 적혀 있고 병원성으로 판정한 기록은 없다. Athena의 `LIKE`는 대소문자를 구별하므로 `lower`를 빼면 `Pathogenic`을 찾지 못하는 다른 오류가 생긴다([Trino, Comparison functions and operators](https://trino.io/docs/current/functions/comparison.html)). 다음 SQL에 네 기준을 모두 적었다.

```sql
SELECT COUNT(DISTINCT v.sample_name) AS n_people
FROM cohort_variants v
JOIN variant_annotation a
  ON v.chrom = a.chrom AND v.pos = a.pos
 AND v.ref = a.ref AND v.alt = a.alt
WHERE a.gene = 'BRCA1'
  AND a.clnsig IN ('Pathogenic', 'Likely_pathogenic',
                   'Pathogenic/Likely_pathogenic')
  AND v.genotype LIKE '%1%'
  AND v.filter = 'PASS';
```

이 SQL은 18장처럼 `bcftools norm -m -any -f`에 참조 서열을 주어 ALT마다 한 행으로 나누고 insertion과 deletion의 표기를 맞춘 테이블에 쓴다. 이때 genotype의 `1`은 그 행의 ALT를 가리킨다. 참조 서열을 주지 않으면 같은 deletion이 ClinVar와 다른 REF와 ALT로 적혀 결합에서 빠질 수 있다([bcftools norm](https://samtools.github.io/bcftools/bcftools.html#norm)). 염색체 이름도 두 테이블에서 같아야 한다. ClinVar VCF는 염색체를 `17`로 적으므로 `chr17`로 맞추지 않으면 결합되는 행이 없어 답이 0명이 된다. 필터를 적용하지 않아 FILTER가 `.`인 VCF에서도 `PASS` 조건 때문에 0명이 나온다. 주석 테이블에는 ClinVar 한 판만 들어 있다고 본다. 18장처럼 여러 판을 함께 저장한 테이블에서는 `clinvar_release` 조건으로 한 판을 고르고 열 이름도 그 테이블에 맞춘다. 이 SQL은 한 사람에게 샘플이 하나씩 있다고 보고 `sample_name`으로 사람을 센다. 한 사람의 샘플이 여러 개면 18장처럼 샘플 정보 테이블을 결합해 연구 대상자 ID로 센다. 다른 유전자에는 `Pathogenic|drug_response`처럼 값이 더 붙은 판정도 있으므로 `SELECT DISTINCT clnsig`로 값을 먼저 확인하고 목록을 정한다.

애니메이션 21-1에서는 참여자 6명의 시험용 테이블에 처음 SQL과 고친 SQL을 차례로 실행한다. 변이 테이블에는 참여자마다 한 행씩 6행을 넣었고 전사체가 두 개씩 있는 주석 테이블과 결합하면 12행이 된다. 처음 SQL은 `LIKE` 조건에 맞는 8행을 세어 8이라고 답한다. 고친 SQL은 병원성 판정의 값을 하나씩 지정해 엇갈린 판정의 2행을 빼고 genotype이 `0/0`인 참여자의 2행을 뺀다. 끝까지 선택된 4행은 두 사람의 것이므로 `COUNT(DISTINCT v.sample_name)`의 답은 2다. 답을 미리 아는 작은 테이블에 질문을 입력하면 모델이 만든 SQL의 오류를 찾기 쉽다. 시험용 테이블에는 한 사람이 변이를 두 개 가진 경우, 판정이 엇갈린 변이, genotype을 결정하지 못한 `./.`, ALT가 둘 이상인 위치를 넣는다. 같은 질문을 표현만 바꾸어 여러 번 묻고 SQL의 조건이 달라지는지도 본다.

<iframe src="../assets/animations/ch21-question-to-sql.html" title="애니메이션 21-1. 자연어 질문이 SQL과 답으로 바뀌는 과정" loading="lazy" style="display:block;width:100%;height:495px;margin:1.5em 0 1em;border:0">

![애니메이션 21-1. 자연어 질문이 SQL과 답으로 바뀌는 과정](../assets/animations/ch21-question-to-sql.png)

</iframe>

**애니메이션 21-1. 자연어 질문이 SQL과 답으로 바뀌는 과정.** 처음 SQL은 결합된 행 8개를 세고 고친 SQL은 조건에 맞는 참여자 2명을 센다. 화면의 SQL은 줄여 적었고 모든 행의 filter는 PASS다. 좁은 화면에서는 변이의 위치를 생략한다. 변이의 위치(GRCh38)와 판정은 ClinVar의 값이고 참여자와 genotype은 가상의 예다.

질문과 SQL을 연결하는 방법은 자유롭게 SQL을 만들게 하는 방식과 미리 만든 질의를 고르게 하는 방식으로 나눌 수 있다. AWS의 변이 해석 에이전트는 둘을 함께 쓴다. 유전자별 변이 조회와 샘플 비교처럼 자주 쓰는 질문에는 정해진 도구를 쓰고 나머지 질문에는 모델이 SQL을 만드는 도구를 쓴다([AWS 2025, Accelerating genomics variant interpretation](https://aws.amazon.com/blogs/machine-learning/accelerating-genomics-variant-interpretation-with-aws-healthomics-and-amazon-bedrock-agentcore/)). 정해진 질의는 연구자가 한 번 검토하면 다음에도 같은 조건으로 실행되므로 반복해서 묻는 질문부터 도구로 만들어 둔다. 모델이 만든 SQL은 변이 테이블을 읽기만 하고 결과 버킷에만 쓸 수 있는 Role로 실행하고 조회할 수 있는 데이터베이스도 제한한다. AWS는 모델이 만든 SQL을 그대로 실행하면 보안 위험이 생길 수 있으므로 제한된 Role, 읽기 전용 데이터베이스, 격리된 실행 환경을 쓰라고 권한다([AWS 2026, Structured data store prerequisites](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-prereq-structured.html)). AWS가 공개한 S3 Tables용 예제 코드는 `SELECT`로 시작하는 문장만 실행하고 `LIMIT`이 없는 SQL에는 `LIMIT 20`을 더한다([AWS Samples, Variant interpreter agent](https://github.com/aws-samples/amazon-bedrock-agents-healthcare-lifesciences/tree/main/agents_catalog/17-variant-interpreter-agent/advanced-v2-s3tables)). 이런 도구로 사람의 목록을 받아 수를 세면 20명이 넘는 결과를 놓치므로 수는 SQL의 `COUNT`로 구한다. 에이전트를 직접 만들지 않고 SQL만 받아 보려면 Amazon Bedrock Knowledge Bases의 `GenerateQuery`를 쓸 수 있다. 이 API는 영어로 입력한 질문을 SQL로 바꾸어 돌려준다. 질문을 처리할 때 같은 지역의 다른 리전으로 요청을 보낼 수 있으므로 국내에서만 처리해야 하는 연구에는 쓰지 않는다([AWS 2026, Generate a query for structured data](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-generate-query.html)). SQL을 실행하는 서비스는 Amazon Redshift이므로 Athena를 쓰는 구성과는 따로 준비한다([AWS 2026, Structured data store prerequisites](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-prereq-structured.html)).

---

## 질문별로 필요한 테이블과 기준

연구실에서 물을 만한 질문 네 가지에 필요한 테이블과 기준을 **표21-2**에 정리했다. 코호트에서 변이의 빈도를 물을 때는 무엇을 무엇으로 나눌지 먼저 정한다. 변이를 가진 사람의 비율(carrier frequency)은 보유자의 수를 genotype이 결정된 사람의 수로 나누어 구한다. 집단 빈도 데이터베이스인 gnomAD의 값과 비교하려면 allele frequency가 필요하므로 변이 allele의 수를 genotype이 결정된 전체 allele의 수로 나눈다. 변이가 있는 행만 테이블에 넣었다면 genotype이 `0/0`인 사람과 리드 수가 부족해 결정하지 못한 사람을 구별할 수 없으므로 분모를 계산할 자료를 따로 둔다. 변이 하나를 물으면 여러 웹사이트를 오가며 찾던 ClinVar 판정, 검토 상태, 집단 빈도, 예측 점수를 한 번에 볼 수 있다. 검토 상태는 판정 기준을 제출했는지, 여러 기관의 판정이 일치하는지, 전문가 패널이 검토했는지를 나타내는 값이며 ClinVar VCF에는 `CLNREVSTAT`으로 적힌다([NCBI, ClinVar VCF README](https://ftp.ncbi.nlm.nih.gov/pub/clinvar/README_VCF.txt)). 이때도 답에는 각 값을 가져온 데이터베이스와 버전을 함께 적게 한다. 테이블에 없는 열을 물으면 모델이 학습한 내용으로 답할 수 있으므로 조회할 열이나 결과가 없으면 `테이블에서 찾지 못했다`고 답하도록 지시하고 시험용 질문으로 확인한다.

**표 21-2. 질문에 따라 필요한 테이블과 미리 정할 기준.**

| 질문 | 필요한 테이블 | 미리 정할 기준 |
|---|---|---|
| BRCA1에 병원성 변이가 있는 사람의 수 | 변이, 주석 | 병원성으로 볼 `CLNSIG` 값, 세는 단위, genotype과 품질 기준 |
| 표현형 집단별 병원성 변이 보유자의 비율 | 변이, 주석, 참여자의 표현형과 ancestry, genotype 결정 여부 | 병원성으로 볼 `CLNSIG` 값, 집단의 정의, 분모로 쓸 사람의 수, 친족 관계의 처리 |
| 변이 하나의 판정과 근거 | 주석, 집단 빈도 | 전사체, 데이터베이스의 버전, ClinVar의 검토 상태 |
| CYP2C19 대사형별 사람의 수 | 참여자별 diplotype과 대사형 | 검사한 star allele의 목록, 사용한 diplotype-대사형 표의 버전 |

약물유전체 질문에는 변이 테이블만으로 답할 수 없는 경우가 많다. CYP2C19는 항혈소판제 clopidogrel을 활성형으로 바꾸는 효소의 유전자다. 약물유전체 지침을 만드는 국제 컨소시엄 CPIC은 이 유전자의 변이 조합에 `*1`, `*2` 같은 이름(star allele)을 쓰고 두 염색체의 star allele 조합인 diplotype으로 약을 대사하는 능력(대사형)을 정한다. `*1/*2`는 효소 활성이 줄어든 intermediate metabolizer이고 `*2/*2`는 활성이 거의 없는 poor metabolizer다([Lee et al. 2022, Clin Pharmacol Ther](https://doi.org/10.1002/cpt.2526)). 그래서 star allele을 판정하는 도구로 참여자별 diplotype을 먼저 구하고 그 결과를 테이블로 만들어 질의한다. 검사가 찾지 못한 rare variant는 `*1`로 분류될 수 있으므로 검사한 allele의 목록도 함께 적는다. Clopidogrel에 대한 권고의 강도는 대사형과 적응증에 따라 달라서 genotype 테이블에 적응증이 없으면 환자에게 맞는 권고를 고를 수 없다. 질의 결과는 연구 대상자 가운데 대사형별 인원을 세는 데 쓰고 약을 바꿀지는 의료진이 지침과 환자의 상태를 함께 보고 결정한다. 언어 모델은 single-cell RNA-seq 분석에서 cluster에 세포 유형의 이름을 붙이는 데도 쓰인다. Sonrai는 Bedrock의 언어 모델로 cluster 주석과 보고서 작성을 도왔고 주석에 드는 시간이 최대 50% 줄었다고 밝혔다([AWS, Sonrai case study](https://aws.amazon.com/solutions/case-studies/sonrai-bedrock-case-study)). 이 작업에서도 cluster별 marker gene을 계산하는 전처리는 모델을 호출하기 전에 끝나 있어야 하고 모델이 제안한 세포 유형은 marker의 발현과 대조한다.

---

## 변이 분류와 AI 답변의 범위

테이블에서 ClinVar 판정을 조회하는 일과 변이의 병원성을 새로 판정하는 일은 다르다. 멘델 유전 질환의 변이는 ACMG/AMP 지침에 따라 pathogenic, likely pathogenic, uncertain significance, likely benign, benign의 다섯 단계로 분류한다([Richards et al. 2015, Genet Med](https://doi.org/10.1038/gim.2015.30)). 집단 빈도, 예측 점수, 기능 실험, 가족 내 분리 같은 근거를 정해진 기준과 강도로 나누어 결합하고 근거가 부족하거나 서로 충돌하면 uncertain significance로 둔다. 아홉 검사실이 변이 99개를 나누어 맡아 변이마다 세 곳 이상이 같은 지침으로 분류했을 때, 맡은 검사실의 분류가 모두 같은 변이는 34%였다. 기준을 논의한 뒤에는 71%로 늘었다([Amendola et al. 2016, AJHG](https://doi.org/10.1016/j.ajhg.2016.03.024)). 범용 언어 모델 네 가지에 웹 검색을 허용하고 변이 475개의 분류를 맡긴 연구에서는 pathogenic과 likely pathogenic, uncertain significance, likely benign과 benign의 세 묶음으로 나누어 전문가의 분류와 비교했다. 자세한 프롬프트를 썼을 때의 평균 일치율은 69.0%였고 같은 변이를 분류한 상용 변이 해석 도구는 81.1%였다. 모델이 pathogenic이나 likely pathogenic으로 분류한 변이의 34.3%는 전문가가 uncertain significance로 분류한 것이었다([Marek-Yagel et al. 2026, BMC Bioinform](https://doi.org/10.1186/s12859-026-06720-9)). 한 기관의 자료를 특정 시점의 모델로 평가한 값이므로 새 모델의 성능은 다를 수 있다. 연구진은 프롬프트로 변이의 분류를 묻는 방식이 사람의 검토 없는 임상 사용에는 충분하지 않다고 결론지었다.

연구실의 질의 시스템에서는 모델에게 맡길 일을 근거의 조회와 정리로 정한다. 모델은 테이블에서 조회한 ClinVar의 판정, 검토 상태, 집단 빈도를 표로 정리하고 연구자는 그 표를 보고 ACMG/AMP 기준을 적용한다. 제출 기록과 논문까지 모으려면 ClinVar와 PubMed를 조회하는 도구를 에이전트에 연결하고 항목마다 accession이나 PMID를 적게 하여 연구자가 원문을 확인한다. 답변에는 "ClinVar 2026-12-21판에서 Pathogenic으로 분류됨"처럼 판정한 곳과 날짜를 적게 한다. "이 변이는 병원성이다"라고만 적으면 ClinVar의 기록인지 모델의 판단인지 알 수 없다. ACMG/AMP의 다섯 단계는 멘델 유전 질환의 변이에 적용하는 기준이므로 약물유전체 변이나 somatic variant에는 해당 분야의 지침과 용어를 쓴다. 변이의 병원성은 질환과 유전 양식을 함께 적어야 뜻이 분명하다. 병원성 변이가 그 환자가 앓는 질환의 원인인지는 증상과 가족력을 함께 보고 따로 판단한다. HealthOmics의 문서도 이 서비스가 전문가의 의학적 진단을 대신하지 않으며 사람의 검토 절차는 사용자가 마련해야 한다고 적고 있다([AWS 2026, What is AWS HealthOmics?](https://docs.aws.amazon.com/omics/latest/dev/what-is-healthomics.html)).

---

## 근거 기록과 사람의 승인

자연어 답변을 연구에 쓰려면 나중에 다른 사람이 같은 결과를 다시 얻을 수 있어야 한다. 답변마다 질문의 원문, 실행한 SQL, Athena의 query execution ID(`QueryExecutionId`), 테이블의 snapshot ID, ClinVar와 VEP의 버전, 모델 ID, 확인한 사람과 날짜를 함께 저장한다. Athena의 결과를 연구실의 S3 버킷에 저장하도록 설정하면 답변의 숫자를 결과 파일과 비교할 수 있다([AWS 2026, Work with query results](https://docs.aws.amazon.com/athena/latest/ug/querying.html)). Athena는 질의 이력을 45일만 보관하므로 SQL과 결과 파일을 따로 저장한다([AWS 2026, View recent queries](https://docs.aws.amazon.com/athena/latest/ug/queries-viewing-history.html)). Iceberg 테이블은 snapshot ID를 지정해 과거의 상태를 조회할 수 있다([AWS 2026, Time travel and version travel queries](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg-time-travel-and-version-travel-queries.html)). 그러나 S3 Tables는 기본 설정에서 120시간이 지난 snapshot을 만료시키며 최신 snapshot 하나만 보존을 보장한다([AWS 2026, S3 Tables maintenance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-maintenance.html)). 논문이나 보고서에 쓴 결과는 snapshot의 보존 기간을 늘리거나 결과 표와 그때 쓴 주석 파일을 따로 저장한다. 모델에 보낸 프롬프트와 답을 저장하려면 Bedrock의 model invocation logging을 켠다. 이 기능은 기본으로 꺼져 있고 켜면 호출 주소(endpoint)가 `bedrock-runtime`인 호출의 입력과 출력을 S3나 CloudWatch Logs에 저장한다. 100 KB보다 큰 본문은 S3에만 저장되므로 전문이 필요하면 S3를 지정한다. 다른 endpoint를 쓰는 에이전트는 프롬프트와 답을 직접 저장한다([AWS 2026, Model invocation logging](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html)). 질문이나 결과에 샘플 ID와 표현형이 들어 있으면 이 로그도 유전체 자료와 같은 수준으로 접근을 제한한다. 접근 제어와 실행 기록을 설계하는 방법은 19장에서 설명했다.

사람이 확인할 일은 단계마다 다르며 **표21-3**에 나누어 적었다. **그림21-2**는 앞의 BRCA1 질문에서 네 사람이 차례로 확인하는 과정이다. 분석한 연구원은 SQL의 조건이 질문의 뜻과 맞는지 보고, 다른 연구원은 같은 조건으로 참여자의 목록을 조회해 답변의 숫자와 비교한다. 해당 분야의 전문가는 변이의 판정과 해석을 확인하고 연구 책임자는 공유할 내용에 개인을 알아볼 수 있는 정보가 있는지 확인한다. 틀린 것이 나오면 질문이나 SQL을 고쳐 다시 실행한다. 연구원이 자료를 둘러보려고 입력한 질문은 SQL과 결과 표만 확인하고 논문의 표에 들어갈 숫자는 다른 연구원이 SQL을 따로 작성해 비교한다. 환자에게 전달할 판정, 유전상담, 약물에 관한 권고는 자격을 갖춘 의료진이 승인해야 하며 모델의 답변을 그대로 전달하지 않는다. 보고서에 실린 변이와 ClinVar의 버전을 승인 기록과 함께 저장하면 나중에 판정이 바뀐 변이가 든 보고서를 찾아 다시 검토할 수 있다.

**표 21-3. 변이 질의에서 사람이 확인하고 승인할 일.**

| 단계 | 자동으로 할 수 있는 일 | 사람이 확인할 일 |
|---|---|---|
| 질문의 해석 | 질문을 SQL 후보나 도구 호출로 변환 | 질문의 뜻, 코호트의 범위, 세는 단위 |
| 테이블 질의 | 승인된 Role로 Athena SQL 실행 | 조회한 테이블, 주석의 버전, 품질 기준 |
| 결과 요약 | 샘플 수, 변이 목록, 근거 링크의 정리 | 답변의 숫자와 결과 표의 일치 |
| 보고서 초안 | 설명 문장의 초안 작성 | 병원성 해석, 유전상담, 환자별 권고의 승인 |
| 공유 | 승인된 내용을 문서나 dashboard에 반영 | 공유 범위, 개인을 알아볼 수 있는 정보의 포함 여부 |

![그림 21-2. 자연어 답변의 근거와 사람의 확인](../assets/figures/ch21_fig02_human-review_v2.png)

**그림 21-2. 자연어 답변의 근거와 사람의 확인.** (a) 네 사람이 SQL, 결과 표, 보고서 초안, 공유본을 차례로 확인하는 과정. 노란 바탕은 사람이 확인할 곳이고 붉은 점선은 틀린 곳을 찾았을 때 돌아가는 경로다. 검산용 목록은 같은 조건으로 참여자를 따로 조회한 결과다. P/LP는 pathogenic 또는 likely pathogenic을 줄인 말이다. (b) 답변과 함께 저장하는 실행 기록. 참여자, genotype, 식별자는 가상의 예다.
