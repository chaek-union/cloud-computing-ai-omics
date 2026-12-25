# 17장. AWS에서 Claude와 Kiro로 하는 바이브 코딩

원하는 일을 말로 적으면 AI가 코드를 쓰고 실행하고 고치는 작업 방식을 바이브 코딩이라고 부른다. 대학원생이 AI에게 VCF를 주고 샘플마다 rare variant가 몇 개인지 세는 스크립트를 맡겼다. 스크립트는 오류 없이 끝나고 샘플마다 숫자가 하나씩 나온다. 그런데 한 샘플의 수가 다른 샘플의 두 배다. 원인을 찾아보니 genotype을 읽지 못해 `./.`로 적힌 위치까지 변이로 세었고 그 샘플에는 읽지 못한 위치가 많았다. 바이브 코딩으로 proteomics 자료를 정규화하고 differential expression을 검정하고 volcano plot을 그리는 웹 애플리케이션을 요청 네 번으로 10분 안에 만들었고 모델 사용료가 2달러를 넘지 않았다는 사례가 있다 ([Meyer 2026, Journal of Proteome Research](https://doi.org/10.1021/acs.jproteome.5c00984)). 코드를 빨리 얻어도 결과가 맞는지 확인하는 일은 연구자가 맡는다. 스크립트의 출력은 논문의 표나 환자의 변이 해석에 그대로 들어간다. 그래서 요구사항을 먼저 적고 답을 아는 자료로 시험해 통과한 코드만 연구에 쓴다. AWS에서는 요구사항부터 문서로 만드는 개발 도구인 Kiro와 연구실의 AWS 계정에서 Claude를 호출하는 Amazon Bedrock을 이 작업에 쓸 수 있다.

---

## AI에게 맡길 일과 연구자가 정할 일

AI 코딩 도구는 입력과 출력이 분명하고 결과를 바로 확인할 수 있는 작업을 잘 처리한다. 샘플 시트에서 Nextflow의 입력 목록을 만드는 Python 스크립트, annotation을 마친 변이 테이블을 코호트 요약표로 바꾸는 SQL, Hail의 QC 결과를 그리는 notebook 셀, README와 실행 예시가 여기에 든다. 파일 파서와 명령줄 스크립트의 초안, 반복되는 코드의 정리, 시험 코드의 제안, 오류 메시지의 해석도 맡길 수 있다. 사람이 직접 하면 시간이 많이 들고 미루면 코드가 금방 읽기 어려워지는 작업들이다. 통계 모형의 선택, rare variant의 기준, phenotype의 코딩, confounder(노출과 결과에 함께 영향을 주는 변수)의 선택, 데이터 품질의 판단, 임상 해석은 연구자가 정한다. 같은 스크립트라도 allele frequency(AF)의 기준을 0.1%로 두는지 1%로 두는지에 따라 변이 목록이 달라지고 어느 기준이 맞는지는 연구 질문과 코호트에 달려 있다. 기준을 적지 않고 맡기면 AI가 값을 골라 코드에 숫자로 적는다. 연구자가 그 숫자를 찾아 읽지 않으면 자신이 정하지 않은 기준으로 분석한 결과를 받게 된다. AI가 쓴 생물정보학 코드와 분석을 채점한 연구도 있다. 생물정보학 코드에서 뽑은 함수 2,269개를 여러 모델에게 다시 쓰게 한 시험(BioCoder)에서는 무작위 입력에 대한 출력을 정답 코드의 출력과 비교했다 ([Tang et al. 2024, Bioinformatics](https://doi.org/10.1093/bioinformatics/btae230)). 작은 공개 모델까지 합친 시험 189,663건 가운데 91%는 구문 오류나 실행 오류로 멈췄다. 끝까지 실행되어 출력을 낸 것은 16,643건이고 이 가운데 8,661건(52%)은 정답 코드와 출력이 달랐다. 실제 분석 상황 61개에서 만든 질문 205개를 AI agent에게 풀게 한 시험(BixBench)에서는 보기 없이 답을 쓰게 했을 때 GPT-4o와 Claude 3.5 Sonnet 가운데 높은 쪽의 정답률이 21%였다 ([Mitchener et al. 2025, arXiv v3](https://arxiv.org/abs/2503.00096v3)). 두 연구가 시험한 모델은 지금 쓰는 모델보다 여러 세대 앞선 것이므로 이 숫자는 당시의 결과로 읽는다. 출력이 틀린 코드는 정답과 비교해야 찾을 수 있으므로 연구자가 정답을 준비한다.

---

## 요구사항, 코드, 검증의 반복

오믹스 분석 코드는 작은 작업 하나를 끝까지 해 보면서 만든다. `샘플 시트 -> FASTQ QC 스크립트 -> 요약표 -> README`나 `VCF -> 필터링 스크립트 -> 변이 요약 -> 그림`처럼 입력 파일에서 결과까지 하루 안에 확인할 수 있는 크기가 적당하다. 그림 17-1은 샘플마다 rare variant를 세는 작업을 예로 들어 그 순서를 보인다. 먼저 입력, 기준, 출력, 예외를 문장으로 적는다. AI는 이 문서를 읽고 작업을 나눈 뒤 코드의 초안을 쓴다. 코드는 답을 미리 세어 둔 작은 자료로 먼저 실행한다. 결과가 정답과 다르면 코드가 요구사항을 어겼는지, 요구사항에 그 경우가 빠졌는지 본다. 앞의 경우에는 코드를 고치고 뒤의 경우에는 연구자가 기준을 정해 문서에 더한 다음 코드를 다시 쓰게 한다. 시험을 통과한 코드로 실제 자료를 분석하고 요구사항, 코드, 시험 자료를 같은 저장소에 커밋한다.

![그림 17-1. 요구사항, 코드, 검증의 반복](../assets/figures/ch17_fig01_spec-code-check.png)

**그림 17-1. 요구사항, 코드, 검증의 반복.** 번호가 같은 요구사항, 코드, 시험 자료의 줄이 서로 대응한다. 붉은 칸은 사람이 센 값과 다른 수다. 시험 결과가 사람이 센 값과 다르면 코드를 고치거나 요구사항에 빠진 기준을 연구자가 정해 더한다. 통과한 코드만 실제 자료에 쓰고 커밋에는 실제 자료를 넣지 않는다. 변이와 genotype은 가상의 예다.

이 순서는 어느 AI 코딩 도구에서도 같다. Claude Code에서는 `claude --permission-mode plan`으로 시작하면 파일을 편집하기 전에 자료를 읽고 할 일을 먼저 제안한다 ([Anthropic 2026, Permission modes](https://code.claude.com/docs/en/permission-modes)). 프로젝트 폴더의 `CLAUDE.md`는 세션마다 읽는 안내 파일이므로 reference build, 폴더 구조, 시험을 실행하는 명령을 적어 둔다. 통과나 실패가 분명히 나오는 시험을 함께 주면 AI가 시험을 실행하고 코드를 고치는 일을 통과할 때까지 반복한다 ([Anthropic 2026, Best practices](https://code.claude.com/docs/en/best-practices)). 시험의 정답은 연구자가 정한다. AI에게 정답까지 만들게 하면 코드의 잘못된 가정이 정답에도 들어갈 수 있다. 작업이 끝났다고 하면 `모두 통과`라는 말 대신 실행한 명령과 출력을 보여 달라고 한다. 검토는 코드를 쓴 대화와 분리한다. 새 세션이나 하위 에이전트(대화를 따로 시작해 맡은 일만 하고 결과를 돌려주는 AI)에게 요구사항과 코드만 주고 구현되지 않은 요구사항과 시험하지 않은 예외를 찾게 한다.

---

## Kiro의 spec과 요구사항 문서

Kiro는 요구사항에서 코드까지의 중간 문서를 파일로 만드는 AWS의 AI 개발 도구다. IDE와 명령줄(Kiro CLI)로 쓸 수 있고 Amazon Q Developer CLI가 Kiro CLI로 이름을 바꾸어 이어졌다 ([Kiro 2026, Upgrading from Q CLI](https://kiro.dev/docs/upgrade-guides/migrating-from-q/)). Kiro에서 새 기능을 spec으로 시작하고 요구사항부터 쓰는 순서(Requirements-First)를 고르면 요구사항을 적은 `requirements.md`, 설계를 적은 `design.md`, 작업 목록인 `tasks.md`가 차례로 생긴다 ([Kiro 2026, Specs](https://kiro.dev/docs/specs/)). 버그를 고치는 spec은 `requirements.md` 대신 현재 동작, 기대하는 동작, 바뀌면 안 되는 동작을 적은 `bugfix.md`로 시작한다. 파일은 프로젝트의 `.kiro/specs/` 아래에 기능별 폴더로 저장되므로 코드와 함께 Git으로 관리할 수 있다 ([Kiro 2026, Best practices](https://kiro.dev/docs/specs/best-practices/)). 연구자는 단계마다 문서를 읽고 고친 다음 넘어간다. 세 문서를 한 번에 만드는 Quick Spec은 이 확인 단계를 건너뛰므로 분석 기준을 정할 때는 Requirements-First를 쓴다. VCF에서 rare variant를 거르고 샘플별 요약표를 만드는 작업이라면 이때 정할 것이 많다. 입력이 샘플 하나의 VCF인지 코호트 VCF인지, annotation이 끝난 파일인지, 출력이 텍스트 표(TSV)인지 열 단위로 저장하는 Parquet인지, genotype이 비어 있으면 어떻게 할지, 어떤 명령으로 다시 실행할지를 코드가 나오기 전에 적는다. Kiro의 요구사항은 `WHEN 조건 THE SYSTEM SHALL 동작`으로 쓰는 EARS(Easy Approach to Requirements Syntax) 표기법을 따른다 ([Kiro 2026, Feature specs](https://kiro.dev/docs/specs/feature-specs/)). Rare variant를 세는 작업은 아래처럼 적을 수 있다. VCF에서 ALT는 REF와 다른 allele이고 FILTER는 변이가 품질 기준을 통과했는지를, `gnomAD_AF`는 gnomAD 데이터베이스에서의 allele frequency를 적은 항목이다.

```markdown
- WHEN FILTER가 PASS가 아니면 THE SYSTEM SHALL 그 줄을 세지 않는다.
- WHEN ALT가 둘 이상이면 THE SYSTEM SHALL ALT마다 gnomAD_AF를 따로 비교한다.
- WHEN 샘플이 gnomAD_AF가 0.001보다 작은 ALT를 하나 이상 가지면
  THE SYSTEM SHALL 그 샘플의 수에 1을 더한다.
- WHEN genotype이 ./. 이면 THE SYSTEM SHALL 그 샘플의 수에 더하지 않는다.
- WHEN PASS인 줄의 gnomAD_AF가 비어 있으면 THE SYSTEM SHALL 변이의 위치를 알리고 멈춘다.
```

문장 하나가 시험 하나가 되므로 빠진 경우를 찾기 쉽다. 마지막 문장은 연구자가 정할 일을 표시한다. 데이터베이스인 gnomAD에 없는 변이를 rare variant로 셀지는 분석의 목적에 따라 다르므로 정하기 전에는 코드가 멈추게 한다. Kiro IDE는 이런 요구사항에서 늘 지켜야 할 성질을 뽑고 무작위 입력을 많이 만들어 시험하는 property-based testing을 지원한다 ([Kiro 2026, Correctness](https://kiro.dev/docs/specs/correctness/)). 샘플 열의 순서를 바꾸어도 샘플별 수가 같다는 것이 그런 성질이다. 이 시험을 통과해도 시험에 넣지 않은 예외에서는 오류가 생길 수 있다. 모든 작업에 적용할 규칙은 `.kiro/steering/`의 Markdown 파일에 적는다 ([Kiro 2026, Steering](https://kiro.dev/docs/steering/)). Reference build, annotation의 버전, 쓰지 않을 라이브러리를 여기에 적어 두면 작업마다 다시 설명하지 않아도 된다. Kiro와 Claude Code가 같은 규칙을 읽게 하려면 프로젝트 폴더의 `AGENTS.md`에 규칙을 적고 `CLAUDE.md`에 `@AGENTS.md`라고 적어 그 파일을 불러온다. Claude Code는 `CLAUDE.md`가 있으면 `AGENTS.md`를 자동으로 읽지 않는다.

Kiro는 AWS 계정의 Bedrock 설정과 따로 관리되는 서비스다. GitHub, Google, AWS Builder ID로 로그인하거나 기관의 계정으로 로그인한다. 기관의 계정은 AWS의 IAM Identity Center나 Okta, Microsoft Entra ID로 연결한다 ([Kiro 2026, Authentication](https://kiro.dev/docs/getting-started/authentication/)). 요금은 요금제마다 정해진 크레딧에서 빠지고 ([Kiro 2026, Pricing](https://kiro.dev/pricing/)) 모델은 Kiro가 제공하는 목록에서 고르거나 자동 선택에 맡긴다 ([Kiro 2026, Models](https://kiro.dev/docs/models/)). 무료 사용자와 개인 구독자의 질문, 입력, 생성된 코드는 서비스 개선에 쓰일 수 있고 미국 동부(버지니아 북부) 리전에 저장된다 ([Kiro 2026, Data protection](https://kiro.dev/docs/privacy-and-security/data-protection/)). 모델이 요청을 처리하는 리전은 저장하는 리전과 다를 수 있다. 서비스 개선에 쓰이는 것은 설정에서 끌 수 있다. 무료 사용자의 입력은 이 설정과 별도로 오용을 찾기 위해 최대 60일 보관될 수 있고 모델에 따라서는 유료 사용자의 내용도 같은 목적으로 보관된다. 기관이 관리하는 enterprise 사용자의 내용은 서비스 개선에 쓰이지 않는다. 연구실에서 여러 명이 쓰면 로그인 방식과 이 설정을 먼저 맞춘다. 권한과 기록을 연구실의 AWS 계정에서 관리하려면 다음 절처럼 Bedrock에 연결한 Claude Code를 쓴다. 어느 경우에도 환자의 genotype과 식별자가 든 파일은 AI 도구를 실행하는 컴퓨터에 두지 않는다.

---

## 연구실 계정에서 호출하는 Claude

Amazon Bedrock은 Claude처럼 많은 자료로 미리 학습한 모델(foundation model)을 AWS 계정의 권한과 청구 안에서 호출하는 서비스다. 연구실의 다른 AWS 자원처럼 IAM으로 누가 어떤 모델을 호출할지 정한다. 모델 대부분은 처음 호출할 때 접근이 자동으로 켜지며 일부 Claude 모델은 계정마다 한 번 사용 목적을 적은 양식을 내야 한다 ([AWS 2026, Model access](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html)). 그래서 쓰지 않을 모델은 IAM 정책이나 조직의 서비스 제어 정책(SCP)으로 막는다. 호출한 사람, 시각, 모델은 AWS CloudTrail에 기록된다 ([AWS 2026, CloudTrail logging](https://docs.aws.amazon.com/bedrock/latest/userguide/logging-using-cloudtrail.html)). 질문과 답변의 본문까지 저장하려면 model invocation logging을 따로 켜고 Amazon S3나 AWS의 로그 저장 서비스인 CloudWatch Logs를 저장할 곳으로 지정한다. 이 기능은 기본으로 꺼져 있다. Bedrock의 호출 주소(endpoint) 두 가지 가운데 `bedrock-runtime`으로 보낸 호출은 기록하고 `bedrock-mantle`로 보낸 호출은 기록하지 않는다 ([AWS 2026, Model invocation logging](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html)). 미리 설정해 두면 어느 IAM 사용자나 역할이 비용을 썼는지 나누어 볼 수 있다. 프로젝트별 비용은 프로젝트마다 application inference profile(같은 모델을 프로젝트별로 따로 호출하게 만든 설정)을 만들고 태그를 달아 본다 ([AWS 2026, Cost management](https://docs.aws.amazon.com/bedrock/latest/userguide/cost-management.html)). IAM Role의 원리는 5장에서, Bedrock으로 변이를 질의하는 방법은 21장에서 설명한다.

Bedrock에 보낸 입력과 출력은 모델을 만든 회사와 공유되지 않고 기본 모델을 개선하는 데 쓰이지 않는다 ([AWS 2026, Amazon Bedrock FAQs](https://aws.amazon.com/bedrock/faqs/)). 입력을 처리하는 리전은 호출할 때 적는 ID에 따라 달라진다. 호출한 리전에서 In-Region 처리를 지원하는 모델은 `anthropic.`으로 시작하는 모델 ID를 그대로 적으면 그 리전 안에서 처리한다. Inference profile은 모델과 요청을 처리할 수 있는 리전의 범위를 묶은 설정이다. ID 앞에 `apac.`(아시아 태평양)이나 `global.`(전 세계) 같은 접두사로 범위를 적는다. Global profile을 고르면 요청이 전 세계의 상용 리전 가운데 한 곳에서 처리될 수 있다 ([AWS 2026, Regional availability](https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html)). 2026년 12월 현재 서울 리전에서 호출할 수 있는 Claude 모델에는 Global profile만 지원하는 것이 많다. 일부 모델은 오용을 찾기 위해 입력과 출력을 AWS 안에 최대 30일 보관하며 자동 검사에서 표시된 내용은 AWS 담당자가 읽을 수 있다 ([AWS 2026, Abuse detection](https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html)). 이런 모델 가운데 일부는 계정의 데이터 보관 설정을 바꾸어 동의해야 호출된다 ([AWS 2026, Data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)). 지원하는 리전과 보관 조건은 모델마다 다르고 자주 바뀌므로 모델을 정할 때마다 이 문서들을 확인한다. 데이터를 국내에서만 처리하기로 연구 계획이나 데이터 이용 계약에 정했다면 Regional availability 문서에서 서울 리전의 In-Region 처리를 지원하는 모델만 고른다. 그림 17-2(a)는 연구실 계정에서 Claude를 호출한 요청이 지나는 곳을, 그림 17-2(b)는 Kiro에 보낸 요청이 가는 곳을 보인다.

![그림 17-2. AI 코딩 도구의 요청이 지나는 계정 경계](../assets/figures/ch17_fig02_bedrock-boundary.png)

**그림 17-2. AI 코딩 도구의 요청이 지나는 계정 경계.** (a) Claude Code를 Amazon Bedrock에 연결한 경우. 요청은 연구실 계정의 IAM Role로 권한을 확인받은 뒤 Bedrock에 도착한다. Global profile을 고르면 다른 리전에서 처리될 수 있고 그때도 호출 기록은 연구실 계정에 저장된다. 일부 모델의 입력과 출력은 오용을 찾기 위해 AWS에 최대 30일 보관된다. (b) Kiro를 개인으로 쓰는 경우. 요청은 연구실 계정을 지나지 않고 Kiro 서비스로 가며 질문과 답변은 미국 동부(버지니아 북부) 리전에 저장된다. 무료 사용자의 입력은 오용을 찾기 위해 따로 최대 60일 보관될 수 있다. 두 경우 모두 AI가 읽은 파일의 내용이 요청에 들어간다. 오용을 찾기 위한 보관은 그림에 그리지 않았다.

Bedrock과 함께 쓸 코딩 도구로는 터미널에서 실행하는 Claude Code가 있다. 연구실 계정에 로그인한 터미널에서 `CLAUDE_CODE_USE_BEDROCK`을 1로 두면 Claude Code가 Bedrock으로 요청을 보낸다 ([Anthropic 2026, Claude Code on Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock)). 아래 명령의 `lab`은 `aws configure sso`로 미리 등록한 프로필 이름의 예다. 세션에서 `/status`를 입력하면 연결된 서비스와 요청을 보내는 리전을 확인할 수 있다. 호출하는 사람의 역할에는 `bedrock:InvokeModel`, `bedrock:InvokeModelWithResponseStream`, `bedrock:ListInferenceProfiles`, `bedrock:GetInferenceProfile` 권한이 필요하다. 계정에서 그 모델을 처음 호출하는 사람에게는 `aws-marketplace:Subscribe`와 `aws-marketplace:ViewSubscriptions` 권한도 있어야 하고 한 번 켜진 뒤에는 더 필요하지 않다. 아래 명령에는 모델을 정하는 줄이 없다. 이때는 도구가 정한 기본 모델이 쓰이므로 서울 리전에서 호출해도 Global profile로 보내져 다른 리전에서 처리될 수 있다. 도구를 갱신할 때 기본 모델이 바뀌면 보관 조건도 달라질 수 있다.

```bash
aws sso login --profile lab
export AWS_PROFILE=lab
export AWS_REGION=ap-northeast-2
export CLAUDE_CODE_USE_BEDROCK=1
claude
```

여러 명이 함께 쓰면 `ANTHROPIC_DEFAULT_SONNET_MODEL` 같은 환경 변수에 모델 ID를 적어 버전을 고정한다. 서울 리전 안에서 처리해야 하면 `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, `ANTHROPIC_DEFAULT_HAIKU_MODEL`에 모두 Regional availability 문서에서 고른 모델의 ID를 `global.` 같은 접두사 없이 `anthropic.`부터 적는다. 서울 리전 안에서 처리하는 Haiku 모델이 없으면 Haiku 변수에도 고른 Sonnet 모델의 ID를 적는다. ID는 `aws bedrock list-foundation-models --region ap-northeast-2 --by-provider anthropic --by-inference-type ON_DEMAND`로 찾고 이 명령에는 `bedrock:ListFoundationModels` 권한이 더 필요하다. Inference profile의 ID는 `aws bedrock list-inference-profiles --region ap-northeast-2`로 찾는다. 환경 변수는 기본값만 정하므로 Global profile의 호출은 IAM 정책이나 SCP로 거부한다 ([AWS 2026, Global cross-Region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/global-cross-region-inference.html)). 연구실에서 함께 쓰기 전에 가상의 질문으로 호출해 보고 CloudTrail에서 `eventType`이 `AwsApiCall`인 기록의 `requestParameters.modelId`에 접두사가 없는지 확인한다. Claude Code는 작업하면서 읽은 파일의 내용과 명령의 출력을 모델에 보내는 입력에 넣는다 ([Anthropic 2026, How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)). 설정에 따라서는 작업 폴더 밖의 파일도 묻지 않고 읽는다 ([Anthropic 2026, Permission modes](https://code.claude.com/docs/en/permission-modes)). 그래서 코드를 만드는 컴퓨터에는 코드, 요구사항, 가상의 시험 자료만 두고 실제 코호트 자료는 접근이 허가된 S3 버킷에 둔다. AI가 실행하는 명령은 로그인한 IAM Role의 권한을 쓰므로 코딩에 쓰는 역할에는 코호트 버킷을 읽는 권한을 주지 않는다. 버킷은 분석 작업에만 쓰는 다른 역할로 읽고 그 역할의 프로필은 코딩하는 컴퓨터에 등록하지 않는다. Claude Code의 설정에서 `permissions.blockReadsOutsideWorkingDirectories`를 `true`로 두면 파일 도구가 작업 폴더 밖을 읽는 것도 막는다. 셸 명령은 같은 방식으로 막지 않으므로 이 설정만 믿고 환자 자료를 두지 않는다.

---

## 답을 아는 작은 시험 자료

시험 자료는 사람이 눈으로 셀 수 있을 만큼 작게 만들고 틀리기 쉬운 경우를 한 줄에 하나씩 넣는다. 표 17-1은 rare variant를 세는 스크립트를 시험하려고 만든 가상의 VCF다. 변이는 5개, 샘플은 3개다. VCF 사양에서 genotype의 0은 REF를, 1은 첫 ALT를, 2는 둘째 ALT를 가리키고 `./.`는 genotype을 읽지 못했다는 표시다. 두 allele이 각각 어느 쪽 염색체에 있는지를 phase라고 하며 구분자 `/`는 phase를 모르는 genotype에, `|`는 phase를 아는 genotype에 쓴다 ([VCF 4.4 사양](https://samtools.github.io/hts-specs/VCFv4.4.pdf)). `gnomAD_AF`처럼 ALT마다 값이 하나씩 있는 INFO 항목은 ALT와 같은 순서로 쉼표로 나누어 적는다. 기준을 AF 0.001 미만으로 두고 표를 직접 세면 S1은 2개, S2는 0개, S3는 1개다. 이 숫자를 코드를 부탁하기 전에 적어 둔다.

**표 17-1. 시험용 VCF의 변이 5개와 사람이 센 결과.** 가상의 예다. `q10`은 품질 값이 10보다 낮아 통과하지 못했다는 필터 이름이다. 마지막 열은 rare variant를 가진 것으로 세야 하는 샘플이다.

| 위치 | REF | ALT | FILTER | gnomAD_AF | S1 | S2 | S3 | 시험하는 경우 | 세는 샘플 |
|---|---|---|---|---|---|---|---|---|---|
| chr1:1000 | A | G | PASS | 0.0002 | 0/1 | 0/0 | ./. | 읽지 못한 genotype | S1 |
| chr1:2000 | C | T | PASS | 0.15 | 0/1 | 1/1 | 0/0 | Common variant | 없음 |
| chr1:3000 | G | A,T | PASS | 0.0004,0.12 | 0/0 | 0/2 | 0/1 | ALT가 둘인 줄 | S3 |
| chr1:4000 | T | C | q10 | 0.0001 | 0/1 | 0/0 | 0/0 | 필터를 통과하지 못한 변이 | 없음 |
| chr1:5000 | G | C | PASS | 0.0003 | 0\|1 | 0\|0 | 0\|0 | phase를 아는 genotype | S1 |

AI가 쓴 초안이 FILTER가 PASS인 줄만 고른 뒤 아래 두 줄로 셀지를 정했다고 가정한다. 이 초안은 오류 없이 실행되고 S1 2개, S2 2개, S3 3개라고 답한다. S1은 정답과 같으므로 샘플 하나만 확인했다면 통과로 보았을 것이다. 다른 두 샘플에서 줄을 따라가면 잘못 센 원인을 찾을 수 있다. `gt != "0/0"`은 `./.`와 `0|0`도 변이로 센다. 첫 줄은 `gnomAD_AF`의 첫 값만 읽으므로 chr1:3000에서 S2가 가진 둘째 ALT(AF 0.12)를 첫 ALT의 0.0004로 판단한다. 애니메이션 17-1은 초안이 다섯 줄을 읽으며 수를 더하는 과정과 사람이 센 값과 비교해 틀린 genotype을 찾는 과정을 보인다. 실제 VCF에는 이런 줄이 수백만 개 있고 정답도 없어서 출력만 보고는 틀린 줄을 찾을 수 없다.

```python
af = float(info["gnomAD_AF"].split(",")[0])
if af < max_af and gt != "0/0":
```

<iframe src="../assets/animations/ch17-known-answer.html" title="답을 아는 시험 자료로 초안의 오류를 찾는 과정" loading="lazy" style="display:block;width:100%;height:472px;margin:1.5em 0 1em;border:0">

![답을 아는 시험 자료로 초안의 오류를 찾는 과정](../assets/animations/ch17-known-answer.png)

</iframe>

**애니메이션 17-1. 답을 아는 시험 자료로 초안의 오류를 찾는 과정.** 초안이 시험용 VCF를 한 줄씩 읽으며 샘플마다 수를 더한다. 사람이 센 값과 다른 샘플에서 잘못 센 genotype(붉은 칸)을 찾고 고친 코드로 다시 세어 값이 같아졌는지 확인한다. 청록색 테두리는 사람이 센 genotype이고 기준(`max_af`)은 AF 0.001 미만이다. 결과표의 붉은 칸은 사람이 센 값과 다른 수, 옅은 청록색 칸은 같은 수다. 변이와 genotype은 표 17-1과 같다.

고친 코드인 `count_rare.py`는 ALT마다 AF를 비교해 희귀한 ALT의 번호를 모은 뒤 샘플의 genotype에 그 번호가 있는지 본다. Python 3만 있으면 실행되며 압축을 푼 VCF를 읽는다. 두 번째 블록은 표 17-1의 변이를 VCF 형식으로 적은 시험 자료다. 이 내용을 `test.vcf`로 저장하고 열은 탭으로 구분한다. 복사하면서 탭이 공백으로 바뀌면 코드가 `IndexError`로 멈춘다. 세 번째 블록인 `test_count_rare.py`에는 사람이 센 값을 적는다. 세 파일을 같은 폴더에 두고 `python3 test_count_rare.py`를 실행한다. 출력이 기대값과 같으면 `통과`가 출력되고 다르면 기대값과 실제 출력이 함께 표시된다.

```python
# count_rare.py
import re
import sys


def count_rare(path, max_af=0.001):
    counts = {}
    with open(path) as vcf:
        for line in vcf:
            if line.startswith("##"):
                continue
            f = line.rstrip("\n").split("\t")
            if line.startswith("#CHROM"):
                samples = f[9:]
                counts = {s: 0 for s in samples}
                continue
            if f[6] != "PASS":
                continue
            info = dict(x.split("=", 1) for x in f[7].split(";") if "=" in x)
            afs = info.get("gnomAD_AF", ".").split(",")
            if "." in afs:
                raise ValueError(f"gnomAD_AF가 비어 있다: {f[0]}:{f[1]}")
            # AF는 ALT와 같은 순서로 적힌다. genotype에서 첫 ALT의 번호는 1이다.
            rare = {str(i) for i, af in enumerate(afs, 1) if float(af) < max_af}
            for s, call in zip(samples, f[9:]):
                alleles = re.split(r"[/|]", call.split(":")[0])
                if rare & set(alleles):
                    counts[s] += 1
    return counts


if __name__ == "__main__":
    for sample, n in count_rare(sys.argv[1]).items():
        print(sample, n, sep="\t")
```

```text
##fileformat=VCFv4.4
##FILTER=<ID=q10,Description="Quality below 10">
##INFO=<ID=gnomAD_AF,Number=A,Type=Float,Description="gnomAD allele frequency of each ALT allele">
##FORMAT=<ID=GT,Number=1,Type=String,Description="Genotype">
##contig=<chr1>
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	S1	S2	S3
chr1	1000	.	A	G	.	PASS	gnomAD_AF=0.0002	GT	0/1	0/0	./.
chr1	2000	.	C	T	.	PASS	gnomAD_AF=0.15	GT	0/1	1/1	0/0
chr1	3000	.	G	A,T	.	PASS	gnomAD_AF=0.0004,0.12	GT	0/0	0/2	0/1
chr1	4000	.	T	C	.	q10	gnomAD_AF=0.0001	GT	0/1	0/0	0/0
chr1	5000	.	G	C	.	PASS	gnomAD_AF=0.0003	GT	0|1	0|0	0|0
```

```python
# test_count_rare.py
from count_rare import count_rare

expected = {"S1": 2, "S2": 0, "S3": 1}  # 사람이 test.vcf를 보고 센 값
observed = count_rare("test.vcf")
assert observed == expected, f"기대 {expected}, 실제 {observed}"
print("통과")
```

항목 `gnomAD_AF`가 비어 있을 때 멈추는지는 따로 시험한다. 파일 `test.vcf`를 복사해 마지막 줄의 값을 `.`으로 바꾼 `missing.vcf`를 만들고 `python3 count_rare.py missing.vcf`를 실행하면 변이의 위치를 알리는 `ValueError`가 나온다. 실제 자료를 분석하다 시험 자료에 없는 경우가 나오면 그 줄을 본떠 시험 자료에 더하고 정답을 다시 센다. 이때 환자의 genotype을 옮기지 않고 위치와 값을 바꾼 가상의 줄을 만든다. 이 코드에서 태그 이름 `gnomAD_AF`는 시험용으로 정한 것이므로 실제 파일에서는 헤더의 `##INFO` 줄에서 이름과 설명을 확인한다. Annotation 도구에 따라 AF가 다른 태그의 하위 항목으로 들어가기도 한다. 수백만 줄을 읽을 때는 VCF 처리 라이브러리인 htslib을 쓰는 bcftools나 pysam이 빠르다. 그 도구로 바꾼 코드도 같은 `test.vcf`와 같은 정답으로 시험한다. 시험이 코드와 따로 있으므로 AI에게 코드를 처음부터 다시 쓰게 해도 답이 달라졌는지 바로 알 수 있다.

---

## 연구에 쓰기 전의 확인

작은 시험을 통과한 코드도 실제 자료에서는 다른 이유로 틀릴 수 있다. AI는 존재하지 않는 함수나 이전 버전의 사용법을 그럴듯하게 쓰기도 한다. 이런 오류는 대개 실행할 때 멈추므로 사용할 버전의 패키지를 설치한 환경에서 실행하고 공식 문서에서 함수의 이름과 인자를 확인한다. 파일 형식의 가정이 틀리면 코드는 멈추지 않는다. 필터를 적용하지 않은 VCF는 FILTER가 모두 `.`이라 `PASS`만 고르는 코드의 결과가 0개가 된다. Phenotype 표에 같은 샘플이 두 번 있으면 genotype과 합칠 때 행이 늘고 샘플 이름의 표기가 다르면 오류 메시지 없이 샘플이 빠진다. 염색체 이름의 표기가 같으면 GRCh37의 좌표를 GRCh38의 annotation과 합쳐도 오류가 나지 않는다. 그래서 단계마다 샘플 수, 변이 수, 열 이름을 출력하고 앞 단계의 수와 비교한다.

표 17-2는 AI가 쓴 코드를 연구에 쓰기 전에 확인할 항목이다. 처음 세 항목은 코드를 실행하는 사람이 바로 확인할 수 있다. 라이브러리와 재실행은 다른 컴퓨터나 새 컨테이너에서 같은 명령을 실행해 확인한다. 해석 범위는 연구 책임자나 공동 연구자와 함께 읽는다. 확인한 결과는 실행한 명령, 출력된 수, 날짜와 함께 README나 실행 기록에 적는다. AI가 README를 썼다면 적힌 명령을 그대로 실행해 같은 결과가 나오는지 본다. 어떤 도구와 모델로 코드를 만들었는지도 함께 적어 두면 나중에 같은 오류가 다른 스크립트에도 있는지 찾을 때 도움이 된다. 컨테이너와 버전을 고정하는 방법은 19장에서 설명한다.

**표 17-2. AI가 쓴 코드를 연구에 쓰기 전에 확인할 항목.**

| 확인 항목 | 질문 | 통과 기준 |
|---|---|---|
| 입력 가정 | 파일 형식, reference build, annotation 버전이 적혀 있는가 | README나 매개변수 파일에 적혀 있고 실제 파일의 헤더와 같다 |
| 작은 실행 | 답을 아는 시험 자료로 끝까지 실행했는가 | 사람이 센 값과 결과가 같고 실행 기록이 있다 |
| 산출물 점검 | 행 수, 샘플 수, 헤더, key 열이 예상과 맞는가 | 단계마다 센 수가 기록되어 있고 줄어든 이유를 설명할 수 있다 |
| 라이브러리 | 존재하지 않는 함수나 이전 버전의 API를 쓰지 않는가 | 공식 문서와 실행 환경에서 확인했다 |
| 재실행 | 다른 사람이 같은 명령으로 다시 실행할 수 있는가 | 명령, 컨테이너, 버전, seed(난수의 시작값)가 기록되어 있다 |
| 해석 범위 | 코드의 결과와 과학적 결론을 구분했는가 | 분석 기준과 결론을 연구자가 검토하고 승인했다 |
