# 18장. 시퀀싱 데이터에서 변이 해석까지 - 통합 예제

시퀀싱 센터에서 샘플 P001의 FASTQ 파일 두 개가 도착했다. 몇 주 뒤 연구 회의에서 누군가 이 샘플에 BRCA1의 pathogenic variant가 있는지, 있다면 코호트에서 같은 변이를 가진 사람이 몇 명인지 묻는다. 대답하려면 FASTQ의 리드를 정렬해 변이를 찾고, 찾은 변이에 유전자와 임상 분류를 더하고, 다른 샘플의 결과와 한 테이블에 모아 두어야 한다. 그동안 데이터는 FASTQ에서 CRAM, VCF, Parquet로 형식이 바뀌고 S3, HealthOmics, Athena를 거친다. 보고서에는 결과를 한두 문장으로 적는다. 연구자가 그 숫자를 믿고 쓰려면 어느 테이블과 어느 파일에서 나왔는지 확인할 수 있어야 한다. 여기서는 FASTQ에서 변이 하나를 찾아 보고서에 쓰기까지의 과정을 순서대로 설명한다. 변이는 ClinVar에 실제로 등록된 BRCA1 c.181T>G(p.Cys61Gly)이고, 샘플 P001과 코호트, 리드 수와 실행 번호는 설명하려고 만든 가상의 예다.

---

## 납품에서 보고까지의 경로

그림 18-1은 샘플 하나가 지나는 경로다. 시퀀싱 센터가 FASTQ를 S3 버킷에 올리면 연구실은 파일을 샘플 정보와 함께 등록한다. 워크플로가 리드를 참조 유전체에 정렬하고 변이를 호출해 VCF를 만든다. 변환 작업은 VCF와 annotation을 테이블의 행으로 바꾸어 저장한다. 연구자는 Athena에서 SQL로 테이블을 질의하고, 결과를 표와 그래프로 정리해 보고서를 쓴다. AWS가 공개한 변이 해석 예제는 이 가운데 VCF 이후의 순서를 보인다. S3에 올라온 VCF가 HealthOmics의 VEP 워크플로를 시작하고, annotation을 더한 VCF를 S3 Tables의 테이블로 바꾼 뒤 Athena와 AI 에이전트가 질의한다 ([AWS 2025, Accelerating genomics variant interpretation](https://aws.amazon.com/blogs/machine-learning/accelerating-genomics-variant-interpretation-with-aws-healthomics-and-amazon-bedrock-agentcore/)). 단계를 옮길 때마다 앞 단계의 식별자를 함께 넘긴다. 파일에는 HealthOmics가 등록할 때 주는 read set ID, 변이 호출 결과에는 워크플로를 한 번 실행할 때마다 생기는 run ID, 질의 결과에는 그 시점의 테이블을 가리키는 snapshot ID를 쓴다.

![그림 18-1. 한 샘플이 납품에서 보고까지 지나는 경로](../assets/figures/ch18_fig01_sample-path.png)

**그림 18-1. 한 샘플이 납품에서 보고까지 지나는 경로.** 위에서부터 단계마다 다루는 데이터, 데이터를 저장하거나 처리하는 AWS 서비스, 다음 단계로 넘기는 식별자와 기록을 보인다. CRAM의 검은 막대는 참조 서열이고 회색 막대는 리드이며, 리드의 초록색 칸은 염기 A, 파란색 칸은 염기 C다. 노란색은 예로 든 변이를 가리킨다. 왼쪽 칸은 AWS 밖의 기관, 오른쪽 칸은 사람의 검토다. FASTQ를 둘 곳과 워크플로를 실행할 서비스는 위아래 둘 가운데 하나를 고른다. FASTQ를 S3에만 두면 객체의 경로와 checksum이 read set ID를 대신한다. 변이는 실제 기록이고 샘플과 리드는 가상의 예다.

표 18-1에는 단계마다 확인할 질문과 보관할 산출물을 정리했다. 단계마다 나오는 기록은 그때 보관하지 않으면 나중에 다시 만들 수 없는 것이 많다. 센터가 보낸 checksum을 보관하지 않으면 파일이 전송 중에 손상되었는지 나중에 확인할 수 없고, 워크플로의 버전과 매개변수는 실행할 때 적지 않으면 나중에 추측하게 된다. 분석이 끝난 뒤 한꺼번에 정리하려고 하면 담당자가 바뀌었거나 로그가 지워진 경우가 생긴다. CRAM과 VCF를 빼면 표의 산출물은 작은 텍스트 파일이어서 저장 비용이 거의 들지 않는다. 연구실은 샘플마다 폴더를 하나씩 만들어 이 파일들을 함께 두거나, 샘플 ID를 key로 하는 관리 테이블에 위치를 적는다. 어느 방법을 쓰든 샘플 ID는 모든 단계에서 같은 표기로 쓴다. 암호화와 접근 권한은 19장에서, 원본과 중간 파일을 얼마나 보관할지는 23장에서 설명한다.

**표 18-1. 단계별로 확인할 질문과 보관할 산출물.**

| 단계 | 확인할 질문 | 보관할 산출물 |
|---|---|---|
| 납품 | 어떤 샘플이 어떤 조건으로 도착했는가 | 납품 목록, checksum, 샘플 정보 |
| 등록 | 이 샘플은 어느 프로젝트의 어느 연구 대상자인가 | 연구 대상자 ID, 샘플 ID, read set ID |
| 워크플로 실행 | 어떤 파이프라인을 어떤 매개변수로 실행했는가 | 입력 목록, 매개변수 파일, 워크플로 버전, run ID, 로그 |
| 결과 정리 | 어떤 결과를 반복해서 질의할 것인가 | CRAM, VCF, QC 결과, annotation 버전 |
| 코호트 질의 | 어떤 SQL로 어느 시점의 테이블을 읽었는가 | SQL 파일, 결과 TSV, snapshot ID |
| 보고와 검토 | 누가 어떤 근거로 결론을 승인했는가 | 보고서, 근거 행, 승인 기록 |

---

## 시퀀싱 데이터의 납품과 샘플 등록

시퀀싱 센터는 FASTQ나 CRAM과 함께 납품 목록과 checksum 파일을 보낸다. 연구실은 checksum을 다시 계산해 전송 중에 파일이 손상되지 않았는지 확인하고, 납품 목록의 샘플 수와 도착한 파일 수를 맞추어 본다. 그다음 센터가 붙인 이름을 연구실의 샘플 ID와 연결한다. 센터는 `S12_L001`처럼 시퀀싱 실행에 맞춘 이름을 쓰고 연구실은 `P001`처럼 연구 대상자에 맞춘 이름을 쓰기 때문에, 두 이름의 대응표가 없으면 결과가 다른 사람의 것으로 기록될 수 있다. 한 사람에게서 혈액과 종양을 함께 채취했거나 같은 라이브러리를 두 번 시퀀싱했으면 연구 대상자 ID와 샘플 ID도 나누어 적는다. 라이브러리 제작 방법, 시퀀싱 장비, 참조 유전체 버전, 표현형 그룹, 연구 승인 번호도 이때 함께 적는다. 등록 정보를 JSON이나 CSV 파일 하나로 만들면 뒤의 워크플로에 넘길 입력을 이 파일에서 만들 수 있다. 10장에서 설명한 자동 실행도 샘플 정보를 담은 파일이 S3에 올라오면서 시작된다.

파일은 S3 버킷에 두어도 되고 HealthOmics의 sequence store에 read set으로 등록해도 된다. 2026년 12월 기준으로 서울 리전에는 HealthOmics의 워크플로 기능만 있고 sequence store가 없으므로, 서울 리전에서는 FASTQ를 S3에 두고 run의 입력으로 쓴다 ([AWS 2026, HealthOmics endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/healthomics-quotas.html)). Read set의 구조와 저장 방식은 10장에서 설명했다. 등록할 때는 가져오기 작업의 manifest에 원본 파일의 위치, 파일 형식, `subjectId`, `sampleId`, 이름을 적고, BAM과 CRAM처럼 정렬된 파일에는 참조 유전체의 ARN(AWS 자원의 고유 이름)도 적는다 ([AWS 2026, Importing read sets](https://docs.aws.amazon.com/omics/latest/dev/import-sequence-store.html)). 등록이 끝나면 S3 URI로 읽는 파일에 `omics:subjectId`와 `omics:sampleId` 태그가 붙으므로 특정 연구 대상자의 파일만 읽게 하는 IAM 정책을 만들 수 있다 ([AWS 2026, Accessing read sets with Amazon S3 URIs](https://docs.aws.amazon.com/omics/latest/dev/s3-access.html)). HealthOmics는 파일 내용으로 계산한 ETag도 read set에 기록한다. FASTQ의 ETag는 압축을 푼 내용으로 계산하므로 압축 방식이 바뀌어도 내용이 같으면 변하지 않는다. 그래서 보고서의 결과가 처음 받은 데이터에서 나왔는지 나중에 대조할 때 이 ETag를 쓴다 ([AWS 2026, HealthOmics ETags](https://docs.aws.amazon.com/omics/latest/dev/etags-and-provenance.html)). S3 버킷에 두는 연구실은 받은 checksum과 S3 객체의 경로를 등록 파일에 적어 두고, 나중에 받은 파일과 같은지 확인한다. P001의 경우 등록이 끝나면 `subjectId`, `sampleId`, read set ID와 두 FASTQ 파일의 위치가 한 줄로 정리된다. 이 줄이 다음 단계인 워크플로의 입력이 된다.

---

## 워크플로 실행과 변이 호출

WGS와 유전자 패널의 전처리는 품질 확인, 정렬, 중복 리드 표시, 변이 호출의 순서로 진행한다. P001의 리드를 GRCh38에 정렬하면 17번 염색체 43,106,487번 위치에 여러 리드가 겹친다. 참조 염기는 A이고, 겹친 리드의 절반가량에서 C가 보인다. 변이 호출 프로그램은 리드 수와 염기 품질, 정렬 품질을 계산해 이 위치의 genotype을 이형접합(`0/1`)으로 정하고 VCF에 한 줄을 쓴다. 겹친 리드들의 염기가 `A`, `C`, `0/1`과 리드 수 몇 개로 줄어드는 단계다. 어떤 리드가 C였는지는 VCF에 없으므로 결과가 의심스러우면 CRAM을 다시 열어 확인한다. 그래서 VCF를 만든 뒤에도 CRAM과 인덱스를 함께 보관한다. 사람 한 명의 유전체는 참조 서열과 410만~500만 곳에서 다르므로 WGS의 VCF 하나에도 수백만 줄이 들어간다 ([1000 Genomes Project Consortium 2015, Nature](https://doi.org/10.1038/nature15393)).

워크플로를 실행하는 방법은 두 가지다. HealthOmics는 WDL, Nextflow, CWL로 쓴 워크플로를 받아 계산 자원과 실행 엔진을 대신 관리한다. Batch를 쓰면 Nextflow의 `awsbatch` executor가 단계마다 Batch 작업을 제출하고, 연구실이 인스턴스 종류와 대기열, 재시도 규칙을 직접 정한다 ([Nextflow, AWS Batch](https://docs.seqera.io/nextflow/reference/executor/aws-batch)). 두 방법의 선택 기준은 7장과 10장에서 설명했다. 어느 쪽을 쓰든 결과를 다시 만들 수 있도록 실행 기록을 보관한다. HealthOmics에서 run을 조회하면 워크플로 ID와 버전 이름, 입력 매개변수, Nextflow 엔진의 버전, 실행한 사람이 나온다 ([AWS 2026, GetRun](https://docs.aws.amazon.com/omics/latest/api/API_GetRun.html)). HealthOmics가 보관하는 run의 수에는 한도가 있으므로 조회한 결과를 파일로 저장한다 ([AWS 2026, Run retention mode](https://docs.aws.amazon.com/omics/latest/dev/run-retention.html)). 출력 파일은 기본 설정에서 지정한 S3 위치 아래 run ID로 된 prefix에 저장되므로 다른 run의 결과를 덮어쓰지 않는다 ([AWS 2026, Run outputs](https://docs.aws.amazon.com/omics/latest/dev/workflows-run-outputs.html)). Batch를 쓰는 연구실은 Git 커밋, 컨테이너 이미지의 digest(이미지 내용으로 계산한 고유값), 매개변수 파일, 참조 유전체의 경로를 실행할 때마다 파일로 저장한다. Run이 끝나거나 실패하면 HealthOmics가 EventBridge(AWS 서비스의 이벤트를 받아 다른 작업을 시작하는 서비스)로 이벤트를 보내므로, 성공한 run만 골라 다음의 변환 작업을 시작하게 할 수 있다 ([AWS 2026, Using EventBridge with AWS HealthOmics](https://docs.aws.amazon.com/omics/latest/dev/eventbridge.html)). 이벤트의 전달은 보장되지 않으므로 변환하지 않은 run이 있는지 run 목록에서 정기적으로 확인한다. 다음 단계로 넘어가기 전에 평균 depth(한 위치에 겹친 리드의 수), 정렬된 리드의 비율, 변이 수, 추정한 성별이 등록 정보와 맞는지도 확인한다. 성별이 맞지 않으면 샘플이 바뀌었을 가능성을 먼저 조사한다.

---

## VCF에서 변이 테이블로의 변환

VCF는 한 줄에 한 위치의 변이를 쓰는 텍스트 형식이다. 여러 샘플을 한 run에서 함께 genotyping하면 VCF 하나에 샘플마다 열이 하나씩 생긴다. 파일을 주고받거나 한 샘플의 변이를 훑어보기에는 편하지만 코호트 전체에 질문하기에는 불편하다. BRCA1의 변이를 가진 사람을 찾으려면 줄마다 `INFO` 열의 긴 문자열을 나누어 유전자 이름을 찾고, 수백 개의 샘플 열을 하나씩 검사해야 한다. 샘플이 새로 들어올 때마다 VCF를 다시 합쳐야 하는 문제도 있다. 그림 18-2(a)처럼 샘플과 변이의 조합마다 행 하나를 만들면 두 문제가 모두 풀린다. VCF 한 줄에 샘플이 셋 있고 그중 P001과 P003만 변이를 가졌으면 테이블에는 두 행이 생긴다. 새 샘플은 기존 행을 고치지 않고 아래에 행을 더하면 된다. 샘플 ID, run ID, 염색체, 위치, `REF`, `ALT`, genotype, 리드 수는 저마다 열이 되어 SQL의 조건으로 바로 쓸 수 있다. `INFO`에 있던 유전자 이름과 아미노산 변화는 샘플이 달라도 같은 값이므로 annotation 테이블에 따로 저장한다.

![그림 18-2. VCF 한 줄이 테이블의 행으로 바뀌는 과정](../assets/figures/ch18_fig02_vcf-to-rows.png)

**그림 18-2. VCF 한 줄이 테이블의 행으로 바뀌는 과정.** (a) VCF 한 줄에서 변이를 가진 P001과 P003만 `variants` 테이블의 행이 된다. 같은 바탕색은 VCF에서 테이블로 옮긴 같은 값이다. `run_id`는 변환 작업이 더하는 값이다. VCF의 `ID`, `QUAL`, `FILTER` 열과 `CSQ`의 일부, 테이블의 일부 열은 생략했다. (b) P001과 P004를 함께 호출한 VCF의 예다. `ALT`가 둘인 줄은 먼저 두 줄로 나눈다. 위치가 같아도 `ALT`가 다르면 ClinVar의 다른 기록과 결합한다. ClinVar VCF의 `17`은 `chr17`로 바꾼 뒤 결합하며, 코돈과 아미노산 변화는 설명하려고 더했다. (b)에서 염기 칸의 색은 염기의 종류다. BRCA1은 참조 서열의 반대 가닥에 있어서 `A`가 `C`로 바뀌면 코돈은 TGT에서 GGT로, `G`로 바뀌면 CGT로 바뀐다. 같은 위치의 A>T 기록은 생략했다. 변이의 위치와 분류는 ClinVar의 실제 기록이고 샘플과 genotype은 가상의 예다.

변환하기 전에 VCF의 표기를 통일한다. 한 위치에 `ALT`가 둘 이상 있으면 `bcftools norm -m -any`로 줄을 나누고, 참조 서열을 함께 주어 insertion과 deletion의 위치를 왼쪽 끝으로 맞춘다 ([bcftools norm](https://samtools.github.io/bcftools/bcftools.html#norm)). 표기를 맞추지 않으면 같은 deletion이 샘플마다 다른 위치로 기록되어 다른 변이로 집계된다. 유전자 이름과 아미노산 변화는 VEP가 계산해 `INFO`의 `CSQ` 필드에 적는다. VEP는 transcript마다 예측을 따로 내고 쉼표로 이어 적으므로 변이 하나에 여러 예측이 있을 수 있다 ([Ensembl, VEP data formats](https://www.ensembl.org/info/docs/tools/vep/vep_formats.html)). MANE Select처럼 기준이 되는 transcript를 정하지 않고 모두 행으로 만들면 한 변이가 여러 번 세어진다. 예의 변이는 MANE Select transcript인 NM_007294.4에서 61번째 cysteine을 glycine으로 바꾸는 missense variant이고, VEP가 매기는 영향 등급은 `MODERATE`다. 같은 변이를 ClinVar의 전문가 패널은 Pathogenic으로 분류했다 ([ClinVar VCV000017661](https://www.ncbi.nlm.nih.gov/clinvar/variation/17661/)). 영향 등급이 `HIGH`인 변이만 골랐다면 이 변이를 놓친다.

ClinVar의 분류는 변이 테이블과 따로 두고 질의할 때 결합한다. ClinVar의 VCF는 거의 매주 새로 나오므로 분류를 변이 행에 직접 적으면 판이 바뀔 때마다 모든 샘플의 행을 고쳐야 한다. 지난 판은 연도별 폴더에서 다시 받을 수 있다 ([ClinVar VCF 2026년 보관 폴더](https://ftp.ncbi.nlm.nih.gov/pub/clinvar/vcf_GRCh38/archive_2.0/2026/)). Annotation 테이블은 변이와 ClinVar 판의 조합마다 한 행으로 만들고, 배포일을 열로 넣어 어느 판의 분류인지 알 수 있게 한다. 결합할 때는 염색체, 위치, `REF`, `ALT`를 모두 맞춘다. 그림 18-2(b)의 위치에는 A가 C로 바뀐 p.Cys61Gly와 A가 G로 바뀐 p.Cys61Arg가 ClinVar에 따로 등록되어 있어서, 위치만으로 결합하면 서로 다른 기록이 섞인다. 염색체 이름도 확인한다. GRCh38로 만든 VCF는 `chr17`을 흔히 쓰지만 ClinVar의 VCF는 `17`을 쓴다. 이름이 다르면 오류 없이 0행이 나오고, 연구자는 pathogenic variant가 없다고 잘못 읽을 수 있다. 변환 작업에서 이름을 통일하고, 이미 답을 아는 변이 하나를 넣어 결합이 되는지 시험한다.

HealthOmics에는 VCF를 받아 테이블로 바꾸어 주는 variant store와 annotation store가 있었다. AWS는 2025년 11월 7일부터 신규 고객에게 두 기능을 제공하지 않으며, 이미 쓰던 고객만 계속 쓸 수 있다. AWS가 대신 권하는 방법은 변환 작업을 직접 실행하고 결과를 S3 table bucket에 저장하는 것이다 ([AWS 2025, Variant store and annotation store availability change](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html)). Variant store가 쓰던 변환 코드가 참고용으로 GitHub에 공개되어 있어 Glue(데이터 변환 작업을 서버 없이 실행하는 서비스)에서 실행할 수 있고, EMR에서 Hail이나 Glow(Spark용 유전체 분석 라이브러리)로 변환 코드를 작성해도 된다. 샘플이 적으면 Python의 PyIceberg로 VCF를 읽어 테이블에 쓰는 작업을 Batch에서 실행한다. 앞에서 소개한 AWS의 변이 해석 예제가 PyIceberg를 쓴다. 일반 Lambda 함수는 한 번에 최대 30분까지 실행되므로 ([AWS 2026, Configure Lambda function timeout](https://docs.aws.amazon.com/lambda/latest/dg/configuration-timeout.html)) 큰 VCF나, 변이가 없는 구간의 정보까지 적는 gVCF를 변환하기에는 부족할 수 있다. 이 예제의 작성자들도 큰 파일은 HealthOmics 워크플로, Batch, ECS, EC2에서 변환하라고 권한다. 수천 명 이상의 genotype을 함께 다루는 QC와 연관 분석에는 9장의 Hail이 더 맞다. 변이 테이블은 QC가 끝난 결과를 여러 사람이 반복해서 질의할 때 쓴다.

---

## 테이블 형식과 데이터 계층

변환한 테이블은 Parquet 파일로 저장한다. Parquet는 행을 row group으로 나누고 row group 안에서는 같은 열의 값을 column chunk로 모아 쓴다 ([Apache Parquet](https://github.com/apache/parquet-format)). 그래서 질의에 필요한 열만 읽을 수 있다. 파일에는 값의 최솟값과 최댓값도 들어 있어서 조건에 맞지 않는 부분을 건너뛸 수 있다 ([AWS 2026, Use columnar storage formats](https://docs.aws.amazon.com/athena/latest/ug/columnar-storage.html)). 테이블이 커지면 Parquet 파일은 수백 개로 늘어난다. 이때 어느 파일이 지금의 테이블에 속하는지 적어 두는 형식이 Apache Iceberg다. Iceberg는 파일 목록을 manifest라는 파일에 적고(read set을 가져올 때 쓰는 manifest와는 다른 파일이다), 테이블을 고칠 때마다 그 시점의 목록을 가리키는 snapshot을 만든다. 그림 18-3(a)에서 P004의 행을 더하면 Parquet 파일 하나와 새 snapshot이 생기고 이전 파일은 그대로 있다. 이전 snapshot을 지정하면 P004를 더하기 전의 테이블을 다시 질의할 수 있다. 행을 고치거나 지우는 일, 열을 더하는 일도 기존 질의를 다시 쓰지 않고 할 수 있다 ([AWS 2026, Query Apache Iceberg tables](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html)).

![그림 18-3. Iceberg 테이블의 파일과 질의가 읽는 부분](../assets/figures/ch18_fig03_iceberg-files.png)

**그림 18-3. Iceberg 테이블의 파일과 질의가 읽는 부분.** (a) Glue Data Catalog는 테이블의 현재 metadata 파일을 가리키고, 그 파일에 snapshot의 목록이 있다. Snapshot은 manifest를 거쳐 Parquet 파일을 가리킨다. 둘 사이의 manifest list와 이전 metadata 파일은 생략했다. P004를 더하면 Parquet 파일 하나와 manifest 2, snapshot 2가 새로 생긴다. Manifest 1은 바뀌지 않으며 두 snapshot이 함께 가리킨다. 17번 염색체의 파티션만 그렸고 행은 파일마다 하나만 적었다. (b) 17번 염색체의 BRCA1 구간에서 샘플 ID를 찾는 질의가 읽는 부분을 노란색으로 표시했다. 파티션은 폴더로 나타냈지만 실제로는 manifest에 적힌 파티션 값으로 파일을 고른다. 17번 염색체의 세 파일 가운데 `file_1`의 일부 열만 확대했다. Row group 옆의 숫자는 그 안에 든 `pos`의 최솟값과 최댓값이다. 샘플, 날짜, 파일과 row group의 수는 가상의 예다.

Glue Data Catalog에는 테이블의 이름과 열, S3에서의 위치를 등록한다. Athena, EMR, Redshift가 이 목록을 함께 읽으므로 같은 테이블을 여러 도구에서 쓸 수 있다. Iceberg 테이블을 두는 곳은 일반 S3 버킷과 S3 Tables의 table bucket 가운데 고른다. S3 Tables는 작은 파일을 합치고 오래된 snapshot을 지우는 작업을 기본으로 실행한다 ([AWS 2026, Working with Amazon S3 Tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables.html)). 일반 버킷에서는 연구실이 Glue Data Catalog의 table optimizer를 켜거나 정리 작업을 직접 실행한다 ([AWS 2026, Optimizing Iceberg tables](https://docs.aws.amazon.com/glue/latest/dg/table-optimizers.html)). S3 Tables의 기본 설정은 최신 snapshot 하나를 빼고 120시간이 지난 snapshot을 만료시킨다 ([AWS 2026, S3 Tables maintenance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-maintenance.html)). 논문에 쓴 결과를 몇 달 뒤 같은 테이블로 다시 확인하려면 보관 기간을 늘리거나, 그 시점의 테이블을 별도 테이블로 복사해 둔다. 파티션도 처음에 정한다. 염색체로 나누면 17번 염색체의 변이를 찾을 때 다른 염색체의 파일을 읽지 않는다. 샘플마다 파티션을 하나씩 만들면 작은 파일이 많아져 코호트 전체를 읽는 질의가 느려진다. AWS의 예제 테이블은 염색체로 나누고, 샘플 이름은 해시해 128개 묶음으로 나눈다 ([AWS 2025, Variant store and annotation store availability change](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html)).

한 샘플의 데이터는 세 계층에 나누어 저장된다. FASTQ와 CRAM은 원래 형식 그대로 S3나 sequence store에 두는데, 여러 형식의 원본을 한곳에 모은 저장소를 data lake라고 부른다. 변이 테이블과 annotation 테이블은 S3에 파일로 있으면서도 스키마가 있고, 여러 파일을 고치는 작업을 한꺼번에 반영하거나 취소하는 트랜잭션을 지원해 데이터베이스처럼 질의할 수 있다. Data lake의 저장 방식에 data warehouse의 테이블 관리 기능을 더한 구조라서 lakehouse라고 한다 ([AWS 2026, What is the lakehouse architecture](https://docs.aws.amazon.com/sagemaker-lakehouse-architecture/latest/userguide/what-is-smlh.html)). Data warehouse에는 스키마를 미리 정하고 가공을 마친 데이터를 넣는다 ([AWS, Data warehouse, data lake, and data mart](https://aws.amazon.com/compare/the-difference-between-a-data-warehouse-data-lake-and-data-mart/)). 연구실에서는 그룹별 샘플 수, 유전자별 변이 수, QC 지표처럼 회의마다 보는 요약 테이블이 여기에 해당한다. AWS의 data warehouse 서비스는 Redshift지만, 연구실 규모의 요약 테이블은 Athena로 만들어 S3에 저장해도 충분한 경우가 많다. FASTQ는 리드 하나를 네 줄에 나누어 쓰는 형식이라 SQL로 바로 질의하기 어렵고, 요약 테이블만 보관하면 새로운 기준으로 다시 분석할 수 없으므로 세 계층을 모두 둔다. 표 18-2에 계층마다 두는 데이터와 AWS 서비스를 정리했다. 대시보드는 요약 테이블을 읽고, 요약 테이블은 변이 테이블과 QC 테이블로 만든다.

**표 18-2. 데이터 계층별 데이터와 AWS 서비스.**

| 계층 | 두는 데이터 | AWS 서비스 | 바뀌는 때 |
|---|---|---|---|
| Data lake | FASTQ, CRAM, VCF, 현미경 이미지 | S3, HealthOmics sequence store | 새 샘플이 도착할 때 |
| Lakehouse | 변이 테이블, annotation 테이블, 샘플별 QC 테이블, 유전자 발현 요약 테이블 | S3 Tables나 S3의 Iceberg 테이블, Glue Data Catalog, Athena | run이 끝날 때, annotation 판이 바뀔 때 |
| Data warehouse | 그룹별 요약, 대시보드용 테이블 | Athena로 만든 요약 테이블, Redshift | 정기적으로 갱신하거나 보고할 때 |

---

## Athena를 이용한 코호트 질의

회의에서 나온 질문은 이제 SQL 한 문장으로 쓸 수 있다. 아래 질의는 BRCA1과 BRCA2에서 ClinVar가 pathogenic이나 likely pathogenic으로 분류한 변이를 찾고, 변이마다 몇 명이 가졌는지 센다. `variants`에는 변이를 가진 샘플만 변이마다 한 행씩 있고, `annotations`는 변이와 ClinVar 판의 조합마다 한 행인 테이블이다. `samples`는 등록 정보를 옮긴 테이블이며 샘플마다 연구 대상자 ID가 있다. `genomics`는 가상의 데이터베이스 이름이고, S3 Tables에 만든 테이블이면 Athena의 Catalog에서 `s3tablescatalog/버킷 이름`을 고른다 ([AWS 2026, Querying Amazon S3 tables with Athena](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-integrating-athena.html)). `COUNT(DISTINCT s.subject_id)`를 쓰면 한 사람에게서 샘플을 여러 개 얻었거나 같은 샘플을 두 번 시퀀싱한 경우에도 한 명으로 센다. `filter`가 `PASS`인 행은 변이 호출의 품질 기준을 통과한 것이고, `hgvsp`는 아미노산 변화, `clnsig`는 ClinVar의 분류다. `clinvar_release` 조건을 빼면 지난 판의 분류까지 결합되어, 분류가 바뀐 변이가 분류마다 다른 행으로 나올 수 있다. `chrom` 조건은 두 유전자가 있는 17번과 13번 염색체의 파티션만 읽게 한다. 샘플이 늘어도 질의문은 그대로 쓴다.

```sql
SELECT a.gene, v.chrom, v.pos, v.ref, v.alt, a.hgvsp, a.clnsig,
       COUNT(DISTINCT s.subject_id) AS n_subjects,
       BOOL_OR(v.sample_id = 'P001') AS in_p001
FROM genomics.variants v
JOIN genomics.samples s
  ON v.sample_id = s.sample_id
JOIN genomics.annotations a
  ON v.chrom = a.chrom AND v.pos = a.pos
 AND v.ref = a.ref AND v.alt = a.alt
WHERE v.chrom IN ('chr13', 'chr17')
  AND v.filter = 'PASS'
  AND a.gene IN ('BRCA1', 'BRCA2')
  AND a.clinvar_release = DATE '2026-12-21'
  AND a.clnsig IN ('Pathogenic', 'Likely_pathogenic',
                   'Pathogenic/Likely_pathogenic')
GROUP BY a.gene, v.chrom, v.pos, v.ref, v.alt, a.hgvsp, a.clnsig
ORDER BY n_subjects DESC;
```

가상의 코호트에서는 `BRCA1, chr17, 43106487, A, C, p.Cys61Gly, Pathogenic, 2, true`라는 행이 나온다. P001이 이 변이를 가졌고 코호트 전체에서는 두 명이라는 뜻이다. P004가 가진 A>G(p.Cys61Arg)는 `ALT`가 달라 다른 행에 한 명으로 나온다. Athena engine version 3의 기본 요금은 질의가 읽은 데이터의 양으로 매기고 질의마다 최소 10MB로 계산하므로 ([Athena 요금](https://aws.amazon.com/athena/pricing/)), 필요한 열과 파티션만 읽으면 비용도 줄어든다. 서버는 AWS가 관리한다 ([AWS 2026, What is Amazon Athena?](https://docs.aws.amazon.com/athena/latest/ug/what-is.html)). 같은 테이블에 표현형 테이블을 결합하면 환자군과 대조군의 rare damaging variant 수를 비교하고, ancestry별 allele frequency를 계산할 수 있다. 이때 변이 테이블에 행이 없는 샘플을 어떻게 읽을지 먼저 정한다. 그 샘플은 참조 염기만 가졌을 수도 있고, 리드가 부족해 genotype을 정하지 못했을 수도 있다. 변이가 있는 행만 저장한 테이블에서는 두 경우를 구분할 수 없다. 그래서 allele frequency의 분모에는 전체 샘플 수 대신 그 위치에서 genotype이 정해진 샘플의 allele 수를 쓴다. 분모를 계산하려면 gVCF의 reference block(변이가 없는 연속한 구간을 묶은 기록)을 테이블에 함께 넣거나, 위치별 depth를 다른 테이블에 저장한다. AWS가 제시한 예제 테이블에도 reference block인지 표시하는 `is_reference_block` 열이 있다 ([AWS 2025, Variant store and annotation store availability change](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html)). Rare variant의 기준 빈도, damaging의 정의, 비교할 그룹은 SQL을 쓰기 전에 연구자가 정하고 파일에 적는다. 먼저 샘플 몇 개를 골라 두 사람이 VCF에서 변이를 직접 세고, SQL의 결과와 같은지 확인한 다음 코호트 전체에 질의한다.

질의를 다시 실행했을 때 같은 숫자가 나오게 하려면 SQL 문장과 함께 질의가 읽은 테이블마다 snapshot ID를 기록한다. 새 샘플이 들어오면 같은 SQL도 다른 숫자를 내기 때문이다. Athena에서 `SELECT * FROM "genomics"."variants$snapshots"`를 실행하면 테이블의 snapshot 목록이 나온다 ([AWS 2026, Query Iceberg table data](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg-table-data.html)). 테이블 이름 뒤에 `FOR VERSION AS OF`와 snapshot ID를 쓰면 그 시점의 테이블을 질의한다 ([AWS 2026, Time travel queries](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg-time-travel-and-version-travel-queries.html)). 만료된 snapshot은 쓸 수 없으므로 앞 절에서 말한 보관 기간을 먼저 확인한다. 결과를 저장할 S3 위치를 지정했으면 결과 파일은 그곳에 저장되지만 질의 기록은 45일 동안만 보관된다 ([AWS 2026, View recent queries](https://docs.aws.amazon.com/athena/latest/ug/queries-viewing-history.html)). 보고서나 논문에 쓸 질의는 SQL 파일을 Git에 넣고, 결과 TSV의 이름에 실행 날짜와 snapshot ID를 적는다. 반복해서 묻는 질문은 이름을 붙인 SQL 파일로 만들어 연구실이 함께 쓴다.

---

## 결과 보고와 사람의 검토

질의 결과를 여러 사람이 함께 볼 때는 AWS Quick의 대시보드를 쓸 수 있다. 예전 이름은 Amazon QuickSight이고, 대시보드 기능은 AWS Quick 안의 AWS Quick Sight가 맡는다 ([AWS 2026, What is AWS Quick?](https://docs.aws.amazon.com/quick/latest/userguide/what-is.html)). Quick Sight는 Athena를 데이터 원본으로 연결해 테이블이나 SQL의 결과를 표와 그래프로 보여 준다 ([AWS 2026, Creating a dataset using Amazon Athena data](https://docs.aws.amazon.com/quick/latest/userguide/create-a-data-set-athena.html)). 도착한 샘플 수, run의 성공과 실패, 평균 depth, 유전자별 변이 수처럼 매주 확인하는 값을 대시보드에 둔다. 개인을 알아볼 수 있는 변이 목록은 대시보드에 올리지 않고 권한이 있는 사람만 테이블에서 조회한다. Bedrock의 모델은 자연어 질문을 SQL로 바꾸거나 결과표를 보고서의 문장으로 옮기는 일을 돕는다. 모델이 정확한 숫자를 내려면 앞에서 만든 테이블과 annotation이 있어야 한다. 질의를 만들고 답을 검증하는 방법은 21장에서 설명한다.

보고서에 `BRCA1 p.Cys61Gly, ClinVar Pathogenic, 코호트에서 2명`이라고 적었다면 검토하는 사람은 이 문장을 거꾸로 따라간다. 애니메이션 18-1은 변이 하나가 보고서의 문장이 되는 과정과 되돌아가는 과정을 보인다. 문장 옆의 snapshot ID로 그때의 테이블을 다시 질의하고, 행에 적힌 run ID로 VCF와 CRAM, 워크플로 버전을 찾고, run의 입력에 적힌 read set ID로 처음 받은 FASTQ를 찾는다. 정렬과 합동 genotyping을 다른 run으로 나누었으면 합동 run의 입력에서 샘플별 run을 먼저 찾는다. S3 버킷에 둔 파일이면 객체의 경로와 checksum이 read set ID를 대신한다. CRAM을 IGV(정렬된 리드를 그려 주는 프로그램)로 열어 C를 가진 리드가 한쪽 방향에만 몰려 있거나 리드의 끝에만 있지 않은지 본다. ClinVar의 분류가 질의한 판 이후에 바뀌지 않았는지도 확인한다. 식별자 하나가 빠지면 그 앞 단계는 확인할 수 없다. 환자에게 알릴 결과라면 임상 검사 기준에 맞는 방법으로 변이를 다시 확인하고, 분류와 권고는 자격이 있는 전문가가 정한다. AWS도 HealthOmics가 의학적 판단을 대신하지 않으며, 임상 결정을 돕는 제품과 함께 쓸 때를 포함해 어떤 용도로 쓰든 사람이 검토하는 절차를 사용자가 마련해야 한다고 밝힌다 ([AWS 2026, What is AWS HealthOmics?](https://docs.aws.amazon.com/omics/latest/dev/what-is-healthomics.html)). 검토한 사람의 이름, 날짜, 확인한 근거 행, 결론을 승인 기록에 적고 보고서와 함께 보관한다. 이 기록을 갖춘 뒤 회의에서 P001의 결과를 보고한다.

<iframe src="../assets/animations/ch18-variant-trace.html" title="변이 하나가 보고서의 문장이 되고 다시 리드까지 확인되는 과정" loading="lazy" style="display:block;width:100%;height:529px;margin:1.5em 0 1em;border:0">

![변이 하나가 리드에서 VCF, 테이블, 보고서로 옮겨지고 식별자를 따라 리드와 FASTQ까지 되돌아가는 과정](../assets/animations/ch18-variant-trace.png)

</iframe>

**애니메이션 18-1. 변이 하나의 변환과 역추적.** 여러 리드의 염기를 세어 VCF 한 줄로 적고, 이를 테이블의 행과 보고서의 문장으로 옮긴다. 이어서 보고서의 snapshot ID와 행의 run ID를 따라 CRAM의 리드를 확인하고, read set ID로 처음 받은 FASTQ를 찾는다. 변이는 ClinVar의 실제 기록이고 리드, 샘플, 식별자는 가상의 예이며 샘플마다 사람이 다르다.
