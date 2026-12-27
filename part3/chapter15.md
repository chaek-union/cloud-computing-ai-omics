# 15장. Amazon SageMaker AI와 오믹스 머신러닝

환자 300명의 variant calling이 끝나 질환 아형을 예측하는 모델을 만들려 한다. 대학원생이 GPU 인스턴스에서 Jupyter 노트북을 열고 변이 표를 읽어 금요일 저녁에 학습 코드를 실행했다. 학습은 세 시간 만에 끝났지만 GPU 인스턴스는 월요일 아침까지 아무 계산도 하지 않은 채 켜져 있어 주말 내내 자원을 점유했다. 셀을 여러 번 고쳐 실행한 탓에 어떤 코드와 입력으로 그 모델을 얻었는지도 다시 확인할 수 없었다. Amazon SageMaker AI는 이 작업을 탐색, 학습, 추론으로 나누어 각각 다른 방식으로 실행하게 한다. 탐색은 노트북에서 하고 오래 걸리는 학습은 작업으로 제출한다. 제출한 작업은 필요한 동안만 인스턴스를 쓰고 모델 파일을 S3에 저장한 뒤 인스턴스를 반납한다. 학습에 쓴 입력과 설정은 작업 기록에 저장되므로 두 달 뒤에도 같은 모델을 다시 만들 수 있다. 정렬, variant calling, 발현 정량은 6장부터 10장까지 설명한 Batch, Nextflow, HealthOmics로 처리하고 그 결과로 얻은 변이 표, 발현 행렬, 서열을 Amazon SageMaker AI에서 분석한다. 여기서는 변이 표를 입력으로 삼는 분석을 예로 들지만 발현 행렬이나 단백질 정량값에도 같은 순서를 쓴다.

---

## Amazon SageMaker AI의 이름과 오믹스 분석 역할

AWS 문서에서 "SageMaker"라는 이름은 두 가지 대상을 가리킨다. 2024년 12월 3일 AWS는 기존 머신러닝 서비스의 이름을 Amazon SageMaker AI로 바꾸었다. 같은 날 데이터, 분석, AI 서비스를 묶은 통합 플랫폼을 발표하면서 이 플랫폼에 Amazon SageMaker라는 이름을 붙였다 ([AWS 2024, Introducing the next generation of Amazon SageMaker](https://aws.amazon.com/about-aws/whats-new/2024/12/next-generation-amazon-sagemaker/)). Amazon SageMaker AI는 모델을 만들고 학습하고 배포하는 서비스이며 통합 플랫폼의 구성 요소 가운데 하나다. 통합 플랫폼에는 S3와 Redshift의 데이터에 함께 접근하는 Lakehouse, 데이터와 모델을 찾고 권한을 관리하는 Catalog, 여러 도구를 한 화면에서 쓰는 Unified Studio도 들어 있다. 이름이 바뀐 뒤에도 AWS CLI 명령, API 이름, 서비스 endpoint, 관리형 정책은 `sagemaker`나 `AmazonSageMaker`로 시작하는 옛 이름을 그대로 쓴다 ([AWS 2026, What is Amazon SageMaker AI?](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html)). 그래서 2024년 12월 이전의 블로그와 예제 코드에 나오는 옛 서비스 이름은 지금의 Amazon SageMaker AI로 읽으면 된다. 노트북, 학습 작업, endpoint는 모두 Amazon SageMaker AI의 기능이다. 검색으로 찾은 문서가 어느 쪽을 설명하는지는 주소로 구별한다. `docs.aws.amazon.com/sagemaker`는 Amazon SageMaker AI의 문서이고 `docs.aws.amazon.com/sagemaker-unified-studio`는 통합 플랫폼의 문서다.

개발 화면의 이름도 바뀌었다. 2023년 11월 30일에 새 Amazon SageMaker Studio가 나오면서 이전 화면은 Amazon SageMaker Studio Classic이 되었다. Studio Classic은 2024년 12월 31일에 유지보수가 끝나 보안 수정을 받지 않으며 지금은 새 애플리케이션을 만들 수 없고 이미 만든 것을 멈추거나 지울 수만 있다 ([AWS 2026, Amazon SageMaker Studio Classic](https://docs.aws.amazon.com/sagemaker/latest/dg/studio.html)). 현재의 Amazon SageMaker Studio는 JupyterLab, Code Editor, RStudio를 제공하고 학습 작업과 endpoint의 상태를 함께 보여 주는 웹 화면이다 ([AWS 2026, Amazon SageMaker Studio](https://docs.aws.amazon.com/sagemaker/latest/dg/studio-updated.html)). Amazon SageMaker Unified Studio는 Amazon SageMaker AI, Athena, Redshift, EMR, Glue, Bedrock의 도구를 프로젝트 하나에서 쓰게 하는 별도의 화면이다. 2024년 12월 3일에 미리보기로 공개되었고 ([AWS 2024, Amazon SageMaker Unified Studio is now available in preview](https://aws.amazon.com/about-aws/whats-new/2024/12/preview-amazon-sagemaker-unified-studio/)) 2025년 3월 13일에 정식으로 출시되었다 ([AWS 2025, Amazon SageMaker Unified Studio is now generally available](https://aws.amazon.com/about-aws/whats-new/2025/03/amazon-sagemaker-unified-studio-generally-available/)). Unified Studio에서는 관리자가 domain을 만들어 사용자를 초대하고 사용자는 프로젝트 안에서 데이터와 계산 자원을 공유한다 ([AWS 2026, What is Amazon SageMaker Unified Studio?](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/userguide/what-is-sagemaker-unified-studio.html)). Unified Studio의 노트북에서는 셀마다 SQL과 Python을 골라 쓰므로 Athena 질의로 코호트를 좁힌 결과를 같은 노트북에서 바로 분석한다 ([AWS 2026, Notebooks in Amazon SageMaker Unified Studio](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/userguide/notebooks.html)). JupyterLab IDE는 60분 동안 쓰지 않으면 꺼진다 ([AWS 2026, JupyterLab in Amazon SageMaker Unified Studio](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/userguide/jupyterlab.html)). 예전부터 쓰던 notebook instance도 그대로 있지만 새로 시작하는 분석은 Studio의 JupyterLab space에서 한다. 어느 화면을 쓰든 관리자가 먼저 domain을 만들고 사용자마다 user profile을 둔다. 사용자가 여는 JupyterLab space는 EC2 인스턴스 한 대와 EBS 볼륨 하나를 쓴다 ([AWS 2026, JupyterLab in Amazon SageMaker Studio](https://docs.aws.amazon.com/sagemaker/latest/dg/studio-updated-jl.html)). 한 연구실이 노트북과 학습 작업만 쓴다면 Studio로 충분하고 여러 팀이 SQL 질의와 데이터 권한까지 함께 관리해야 하면 Unified Studio를 검토한다.

---

## 대화형 환경, 작업, 추론 endpoint의 구분

Amazon SageMaker AI에서 코드를 실행하는 방식은 인스턴스가 언제 켜지고 언제 꺼지는지에 따라 나뉜다. JupyterLab space는 사용자가 시작한 때부터 멈출 때까지 인스턴스를 쓰며 그 안에서 표를 열어 보고 그림을 그리고 코드를 고친다. Processing job과 training job은 스크립트와 입력 경로를 제출하면 인스턴스를 켜고 실행이 끝나면 결과를 S3에 저장한 뒤 인스턴스를 반납한다. Processing job은 전처리, feature 계산, 모델 평가에 쓰고 training job은 모델을 학습할 때 쓴다. Processing job의 입력은 S3 외에 Athena와 Redshift의 질의 결과도 쓴다 ([AWS 2026, Data transformation workloads with SageMaker Processing](https://docs.aws.amazon.com/sagemaker/latest/dg/processing-job.html)). 학습한 모델로 새 데이터를 예측하는 추론은 요청이 들어오는 방식에 따라 고른다. 사용자가 보낸 서열 하나에 바로 답해야 하면 실시간 endpoint를 쓰고 이미 모아 둔 샘플 전체를 한 번에 예측하면 batch transform을 쓴다. Batch transform은 추론이 끝나면 인스턴스를 바로 반납하는 대량 추론 기능이며 입력 파일마다 `.out`이 붙은 예측 파일 하나를 S3에 저장한다 ([AWS 2026, Batch transform for inference](https://docs.aws.amazon.com/sagemaker/latest/dg/batch-transform.html)). 요청 하나의 크기가 크거나 계산이 오래 걸리면 비동기 endpoint를 쓴다. 비동기 endpoint는 최대 1 GB의 입력과 최대 1시간의 처리 시간을 허용하고 요청이 없을 때 인스턴스를 0개까지 줄이도록 설정할 수 있다 ([AWS 2026, Asynchronous inference](https://docs.aws.amazon.com/sagemaker/latest/dg/async-inference.html)). 모델이 작고 요청이 뜸하면 인스턴스를 직접 고르지 않는 serverless inference를 쓰지만 메모리가 최대 6 GB이고 GPU를 지원하지 않는다 ([AWS 2026, Deploy models with Amazon SageMaker Serverless Inference](https://docs.aws.amazon.com/sagemaker/latest/dg/serverless-endpoints.html)). **표15-1**에 방식마다 인스턴스가 켜져 있는 기간과 오믹스 분석의 예를 정리했다.

**표 15-1. Amazon SageMaker AI의 실행 방식.**

| 실행 방식 | 인스턴스가 켜져 있는 기간 | 입력과 출력 | 오믹스 분석의 예 |
|---|---|---|---|
| JupyterLab space | 시작한 때부터 멈출 때까지 | 노트북 파일은 EBS에 저장하고 데이터는 S3에서 읽는다 | QC 그림, PCA, UMAP, feature 후보 비교 |
| Processing job | 작업을 실행하는 동안 | S3에서 읽어 S3에 저장 | VCF를 샘플과 변이의 행렬로 변환, embedding 계산 |
| Training job | 작업을 실행하는 동안 | S3에서 읽어 모델 파일을 S3에 저장 | Genotype 행렬로 분류 모델 학습, 서열 모델의 추가 학습 |
| Batch transform | 작업을 실행하는 동안 | S3의 파일마다 예측 파일 하나를 S3에 저장 | 코호트 전체의 위험 점수 계산 |
| 비동기 endpoint | 설정에 따라 요청이 없으면 0개까지 줄어든다 | 요청과 결과를 S3로 주고받는다 | 긴 서열의 변이 영향 점수 계산 |
| 실시간 endpoint | 만든 때부터 지울 때까지 | HTTPS 요청에 바로 응답 | 서열을 보내면 embedding을 돌려주는 API |

애니메이션 15-1은 연구실의 가상의 하루 동안 세 방식의 인스턴스가 켜져 있는 시간을 비교한다. JupyterLab은 오전에 두 시간 쓰고 멈추지 않았고 idle shutdown도 켜지 않아 밤까지 실행된다. 브라우저 창을 꺼도 JupyterLab 애플리케이션은 계속 실행되며 애플리케이션을 멈추어야 인스턴스가 삭제된다. 멈춘 뒤에도 space의 EBS 볼륨과 파일은 보존되므로 다음 날 같은 파일로 이어서 일할 수 있다 ([AWS 2026, Stop and delete your Studio running applications and spaces](https://docs.aws.amazon.com/sagemaker/latest/dg/studio-updated-running-stop.html)). Idle shutdown을 켜면 실행 중인 kernel과 terminal이 없는 상태가 정한 시간 동안 이어질 때 애플리케이션이 자동으로 멈춘다. 시간은 60분부터 정할 수 있고 값을 넣지 않으면 10,080분, 곧 7일이 적용되므로 직접 짧게 정한다 ([AWS 2026, Set up idle shutdown](https://docs.aws.amazon.com/sagemaker/latest/dg/studio-updated-idle-shutdown-setup.html)). 학습 작업은 제출한 뒤 세 시간만 인스턴스를 쓰고 모델 파일을 S3에 저장하고 끝난다. 실시간 endpoint는 요청이 하루에 몇 번뿐이어도 지울 때까지 켜져 있어 계산하지 않는 시간에도 인스턴스를 계속 점유한다. 코호트 전체의 예측을 하루 한 번 계산하는 분석이라면 endpoint를 지우고 batch transform으로 바꾼다. 요청이 드물게 들어오는 내부 도구라면 비동기 endpoint를 골라 요청이 없는 동안 인스턴스를 0대로 줄인다.

<iframe src="../assets/animations/ch15-instance-hours.html" title="실행 방식에 따라 인스턴스가 켜져 있는 시간" loading="lazy" style="display:block;width:100%;height:535px;margin:1.5em 0 1em;border:0">

![실행 방식에 따라 인스턴스가 켜져 있는 시간](../assets/animations/ch15-instance-hours.png)

</iframe>

**애니메이션 15-1. 실행 방식에 따라 인스턴스가 켜져 있는 시간.** 가상의 하루다. JupyterLab은 멈출 때까지, 학습 작업은 실행하는 동안만, 실시간 endpoint는 지울 때까지 인스턴스를 쓴다. 옅은 띠는 인스턴스가 켜져 있는 시간이고 짙은 부분은 실제로 계산한 시간이다.

---

## 학습 작업의 구성

학습 작업을 제출할 때는 네 가지를 지정한다. 실행 환경이 들어 있는 컨테이너 이미지, 학습 코드, 입력 데이터의 S3 경로, 인스턴스의 종류와 개수다. 작업이 시작되면 Amazon SageMaker AI가 인스턴스를 켜고 Amazon ECR에서 이미지를 가져와 컨테이너를 실행한다. **그림15-1a**처럼 입력 데이터는 컨테이너 안의 `/opt/ml/input/data/<channel>`에 놓인다. Channel은 `train`이나 `validation`처럼 입력마다 붙이는 이름이다. 학습 코드가 `/opt/ml/model`에 쓴 파일은 작업이 끝날 때 압축 파일 하나로 묶여 지정한 S3 경로에 저장된다 ([AWS 2026, How Amazon SageMaker AI Processes Training Output](https://docs.aws.amazon.com/sagemaker/latest/dg/your-algorithms-training-algo-output.html)). 코드가 화면에 출력한 내용은 CloudWatch Logs의 `/aws/sagemaker/TrainingJobs` 로그 그룹에 기록되므로 인스턴스가 사라진 뒤에도 loss 값과 오류 메시지를 볼 수 있다 ([AWS 2026, CloudWatch Logs for Amazon SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/logging-cloudwatch.html)). 중간 모델을 `/opt/ml/checkpoints`에 저장하면 Amazon SageMaker AI가 그 폴더를 S3와 주고받는다 ([AWS 2026, Use checkpoints in Amazon SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/model-checkpoints.html)). 학습이 실패하면 컨테이너는 `/opt/ml/output/failure`에 이유를 적고 그 앞부분이 작업 기록의 `FailureReason`에 들어간다 ([AWS 2026, Run a Training Job](https://docs.aws.amazon.com/sagemaker/latest/dg/your-algorithms-training-algo-running-container.html)). 작업이 S3와 ECR에 접근하는 권한은 작업에 지정한 IAM Role에서 받는다. IAM Role의 원리는 5장에서 설명했다.

입력 데이터를 읽는 방식은 데이터가 클수록 작업 시간에 큰 차이를 만든다. 기본값인 File 모드는 전체 데이터를 인스턴스의 디스크로 내려받은 뒤 학습을 시작한다. 디스크가 데이터 전체를 담을 만큼 커야 하고 내려받는 동안 GPU는 계산하지 않는다. FastFile 모드는 시작할 때 파일 목록만 확인하고 학습 코드가 읽는 부분을 S3에서 그때그때 가져온다(**그림15-1b**). 전체를 기다리지 않고 학습을 시작하며 데이터를 앞에서부터 차례로 읽을 때 가장 잘 동작한다 ([AWS 2026, Setting up training jobs to access datasets](https://docs.aws.amazon.com/sagemaker/latest/dg/model-access-training-data.html)). 수 GB의 genotype 행렬이면 File 모드로 충분하고 수 TB의 이미지 타일이나 서열 조각을 차례로 읽는 학습이면 FastFile 모드를 먼저 시험한다. 여러 작업이 같은 데이터를 되풀이해 읽으면 4장에서 설명한 FSx for Lustre를 연결할 수도 있다. 어느 방식이든 입력 데이터는 학습 작업과 같은 리전에 있어야 한다. 1000 Genomes 버킷은 `us-east-1`에 있으므로 서울 리전에서 학습하려면 필요한 부분을 먼저 서울 리전의 버킷으로 복사한다. 같은 자료로 하이퍼파라미터만 바꾸어 여러 번 학습할 때는 처음 한 번만 전처리해 feature 표로 저장하고 그 표를 입력으로 쓴다.

![그림 15-1. Amazon SageMaker AI 학습 작업의 구성과 입력 방식](../assets/figures/ch15_fig01_training-job_v2.png)

**그림 15-1. Amazon SageMaker AI 학습 작업의 구성과 입력 방식.** (a) 작업은 ECR의 이미지와 S3의 입력으로 컨테이너를 실행하고 모델은 S3에, 로그는 CloudWatch Logs에 저장한다. (b) File 모드는 데이터를 모두 내려받은 뒤 학습을 시작하고 FastFile 모드는 학습하면서 필요한 부분을 읽는다. 변이 행렬의 값, 로그의 loss, 막대의 길이는 가상의 예다.

아래는 Amazon SageMaker Python SDK 3으로 학습 작업을 제출하는 코드다. SDK 3은 `ModelTrainer` 클래스 하나로 학습을 설정하며 예전 예제에 나오는 `Estimator`와 `PyTorch` 클래스를 지원하지 않는다 ([AWS 2026, SageMaker Python SDK](https://github.com/aws/sagemaker-python-sdk)). 옛 예제를 그대로 실행하려면 `pip install "sagemaker==2.*"`로 이전 버전을 설치한다. 계정 번호 `111122223333`, Role 이름, 버킷 이름은 가상의 값이다. `source_dir`은 학습 스크립트가 들어 있는 내 컴퓨터나 노트북의 폴더이고 `entry_script`가 컨테이너 안에서 실행된다. 스크립트는 환경 변수 `SM_CHANNEL_TRAIN`에서 입력 폴더의 경로를 읽는다. `max_runtime_in_seconds`는 작업의 최대 실행 시간이다. 코드가 끝나지 않는 오류가 생겨도 이 시간이 지나면 작업이 멈추므로 예상 시간보다 조금 길게 정한다. API의 기본값은 1일이고 최대 28일까지 정할 수 있다 ([AWS 2026, StoppingCondition](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_StoppingCondition.html)). `wait=False`로 제출하면 작업이 끝나기를 기다리지 않으므로 노트북 창을 꺼도 학습은 그대로 진행된다.

```python
from sagemaker.train import ModelTrainer
from sagemaker.core.training.configs import (
    Compute, InputData, OutputDataConfig, SourceCode, StoppingCondition,
)

trainer = ModelTrainer(
    base_job_name="subtype-classifier",
    role="arn:aws:iam::111122223333:role/LabSageMakerTrainingRole",
    training_image="111122223333.dkr.ecr.us-east-1.amazonaws.com/subtype-train:2026-12-01",
    source_code=SourceCode(source_dir="src", entry_script="train.py"),
    compute=Compute(instance_type="ml.m5.2xlarge", instance_count=1, volume_size_in_gb=100),
    stopping_condition=StoppingCondition(max_runtime_in_seconds=4 * 3600),
    hyperparameters={"seed": 7, "max_depth": 4},
    output_data_config=OutputDataConfig(s3_output_path="s3://lab-example-ml/models/"),
)

trainer.train(
    input_data_config=[
        InputData(channel_name="train", data_source="s3://lab-example-ml/features/v3/train/"),
    ],
    wait=False,
)
```

---

## Variant calling 파이프라인과 Amazon SageMaker AI의 연결

오믹스 머신러닝은 대개 파이프라인이 만든 파일에서 시작한다. AWS HPC 블로그가 2022년에 공개한 예제는 SRA의 엑솜 데이터를 `nf-core/fetchngs`로 FASTQ로 바꾸고 `nf-core/sarek`으로 variant calling을 마친 뒤 결과 VCF를 Amazon SageMaker AI 노트북에서 읽었다. 노트북에서는 *BRCA2*처럼 관심 있는 유전자의 변이만 골라 여러 샘플을 표 하나로 합치고 샘플과 변이의 관계를 그림으로 그렸다 ([Nocaj et al. 2022, Analyzing Genomic Data using Amazon Genomics CLI and Amazon SageMaker](https://aws.amazon.com/blogs/hpc/analyzing-genomic-data-using-amazon-genomics-cli-and-amazon-sagemaker/)). 이 예제가 Nextflow를 실행할 때 쓴 Amazon Genomics CLI는 지원이 끝난 도구다. 저장소는 2024년 5월 31일에 보관 처리되어 오류 수정도 받지 않으며 AWS는 HealthOmics로 옮기도록 안내한다 ([AWS 2024, Amazon Genomics CLI end-of-life notice](https://github.com/aws/amazon-genomics-cli)). 지금 같은 분석을 하려면 두 파이프라인을 HealthOmics에 private workflow로 등록하거나 Nextflow의 AWS Batch 실행기로 돌린다. HealthOmics의 등록과 실행은 10장에서, Batch의 구성은 7장에서 설명한다. 두 파이프라인은 지금도 갱신되고 있으므로 실행할 때 `-r`로 버전을 고정하고 그 버전의 문서에서 출력 경로를 확인한다. 블로그 예제의 노트북 코드는 R로 VCF를 읽어 표로 만들었고 같은 작업을 Python의 `pysam`이나 `cyvcf2`로도 한다. 파이프라인을 바꾸어도 Amazon SageMaker AI 쪽 코드는 입력 경로와 열 이름만 맞추면 그대로 쓴다.

파이프라인과 Amazon SageMaker AI는 S3의 파일로 연결된다. HealthOmics는 실행을 시작할 때 지정한 S3 경로 아래에 run ID로 폴더를 만들어 결과를 저장한다 ([AWS 2026, HealthOmics run outputs](https://docs.aws.amazon.com/omics/latest/dev/workflows-run-outputs.html)). Batch에서 돌린 sarek은 `--outdir`로 지정한 경로의 `variant_calling/` 아래에 variant calling 도구별로 VCF를 저장한다 ([nf-core 2026, sarek output](https://nf-co.re/sarek/latest/docs/output/)). HealthOmics sequence store에 올린 리드는 S3 URI로 받아 학습 작업의 입력으로 바로 쓴다 ([AWS 2026, Accessing HealthOmics storage with S3 URIs](https://docs.aws.amazon.com/omics/latest/dev/s3-access.html)). 노트북과 학습 작업에는 이 경로를 읽는 권한만 가진 IAM Role을 붙인다. 계산이 분리되어 있으므로 정렬과 variant calling은 CPU와 메모리가 큰 인스턴스에서, 모델 학습은 GPU 인스턴스에서 따로 돌릴 수 있다. 모델을 고칠 때는 저장해 둔 VCF를 그대로 다시 쓰면 된다. 어떤 파이프라인 실행에서 나온 VCF인지 기록해 두어야 두 달 뒤에도 모델의 입력을 다시 찾는다. VCF에서 뽑은 feature 표의 S3 경로에 `features/v3/`처럼 버전을 넣고 그 폴더에 파이프라인 버전, run ID, 참조 유전체, 필터 기준을 적은 파일을 함께 저장한다. 학습 작업은 VCF를 직접 열지 않고 이 표를 입력으로 받는다.

---

## 1000 Genomes 변이의 PCA

1000 Genomes Project는 26개 집단 2,504명의 유전체에서 8,800만 개가 넘는 변이를 찾았다 ([1000 Genomes Project Consortium 2015](https://doi.org/10.1038/nature15393)). AWS는 이 가운데 22번 염색체의 VCF로 집단 사이의 유전적 차이를 보는 예제를 2025년에 공개했다 ([Tzouvanas 2025, Examine genomic variation across populations with AWS](https://aws.amazon.com/blogs/industries/examine-genomic-variation-across-populations-with-aws/)). 예제는 VCF를 질의할 수 있는 표로 옮기고 Athena로 필요한 변이를 골라 CSV로 저장한 뒤 Studio의 노트북에서 principal component analysis (PCA)를 수행했다. 결과 그림에서 샘플은 대륙 집단별로 모였고 아메리카 집단만 다른 집단들 사이에 넓게 퍼졌다. 아메리카 집단에는 유럽, 아프리카, 아메리카 원주민 계통이 섞인 사람이 많다는 1000 Genomes 논문의 분석과 맞는 결과다. 예제에서 VCF를 표로 바꾸는 데 쓴 HealthOmics variant store는 2025년 11월 7일부터 신규 고객을 받지 않는다. AWS는 그 대신 Glue 작업이나 EMR의 Hail로 VCF를 변환해 S3 Tables의 Iceberg 테이블에 저장하고 Athena로 질의하는 방법을 안내한다 ([AWS 2026, AWS HealthOmics variant store and annotation store availability change](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html)). Hail은 9장에서, 변이를 테이블로 저장하는 형식은 18장에서 설명한다. 자료는 `s3://1000genomes/release/20130502/`에 염색체마다 VCF 하나와 인덱스로 놓여 있고 22번 염색체의 genotype 파일은 약 214 MB다. 같은 폴더의 `integrated_call_samples_v3.20130502.ALL.panel`에는 샘플마다 집단과 대륙 집단이 적혀 있다. 이 버킷은 로그인 없이 읽을 수 있으며 공개 자료를 읽는 방법은 12장에서 설명한다.

PCA에 넣으려면 VCF의 genotype을 샘플과 변이의 행렬로 바꾸어야 한다(**그림15-2**). VCF의 `GT` 값 `0|0`, `0|1`, `1|1`은 각각 대체 allele이 0, 1, 2개라는 뜻이다. 변이 대부분에서 많은 사람이 `0|0`이므로 표에는 대체 allele을 하나라도 가진 genotype만 저장해 행의 수를 줄인다. 이 표를 샘플이 행이고 변이가 열인 행렬로 펼치면 저장하지 않은 칸이 비고 빈칸을 0으로 채우면 원래의 genotype 행렬이 된다. 이때 genotype을 읽지 못한 `./.`를 0으로 채우면 결측이 참조 동형접합으로 바뀐다. 리드 깊이가 낮은 연구실 코호트에는 이런 결측이 많으므로 따로 표시하고 처리한다. 행렬의 크기도 미리 계산한다. 2,504명과 변이 10만 개를 8바이트 실수로 저장하면 약 2 GB이고 변이가 100만 개이면 약 20 GB다. 그래서 Athena 질의에서 allele이 둘인 SNP만 고르고 빈도가 낮은 변이를 뺀 다음 노트북으로 가져온다.

![그림 15-2. VCF에서 PCA까지 genotype의 변환](../assets/figures/ch15_fig02_vcf-to-pca_v2.png)

**그림 15-2. VCF에서 PCA까지 genotype의 변환.** (a) 단계마다 쓰는 AWS 서비스와 genotype의 모양. VCF의 `GT`를 대체 allele의 수로 바꾸어 0보다 큰 값만 표에 저장하고 노트북에서 샘플과 변이의 행렬로 펼친다. 색은 대체 allele의 수이고 오른쪽 행렬의 흰 칸은 표에 없어 0으로 채운 값이다. (b) 가상의 집단 네 개로 만든 행렬과 그 행렬로 계산한 주성분. 점 하나가 샘플 하나다. 집단 D는 샘플마다 A와 B의 allele 빈도를 다른 비율로 섞어 만들었고 두 무리 사이에 퍼진다. 샘플, 변이, 집단은 모두 가상의 예다.

아래 코드는 Athena가 저장한 CSV를 행렬로 펼치고 PCA를 계산한다. 입력에는 `sample_name`, `variant_id`, `alt_count` 열이 있고 genotype이 `0|0`인 행은 없으며 결측이면 `alt_count`가 비어 있다고 가정한다. AWS 예제의 질의는 `./.`를 대체 allele 두 개로 세므로 결측이 빈칸으로 나오도록 질의에서 따로 처리한다. 결측을 먼저 -1로 표시해 두면 나중에 0으로 채운 칸과 구별할 수 있다. 결측이 많은 변이는 빼고 나머지 결측은 그 변이의 평균으로 채운다. 결측이 하나라도 있는 변이를 모두 빼면 샘플이 2,504명일 때 genotype당 결측률이 1%만 되어도 쓸 수 있는 변이가 거의 없다. 집단 정보는 같은 S3 폴더의 `integrated_call_samples_v3.20130502.ALL.panel` 파일에서 읽는다. AWS 예제는 PCA 결과와 집단 정보를 행의 순서대로 이어 붙였는데 두 표의 순서가 다르면 샘플과 집단이 어긋난다. 여기서는 샘플 이름으로 결합한다. 실제 분석에서는 PCA 전에 친족 관계인 샘플을 빼고 linkage disequilibrium (LD)이 강한 변이를 솎아 낸다. 이 과정을 거치지 않으면 일부 주성분이 집단 구조 대신 유전체의 한 구간을 나타낼 수 있다 ([Privé et al. 2020](https://doi.org/10.1093/bioinformatics/btaa520)). **표15-2**에는 PCA 뒤에 이어지는 모델 학습과 추론까지 단계별로 쓰는 서비스와 결과 파일을 정리했다. 암 코호트의 somatic variant, 단백질체의 정량값, single-cell의 유전자 발현도 표의 행과 열만 바꾸면 같은 단계로 처리하며 single-cell 행렬의 저장 형식은 16장에서 설명한다.

```python
import pandas as pd
from sklearn.decomposition import PCA

calls = pd.read_csv("chr22_alt_counts.csv")
calls["alt_count"] = calls["alt_count"].fillna(-1)          # 결측을 -1로 표시

matrix = calls.pivot(index="sample_name", columns="variant_id", values="alt_count")
matrix = matrix.fillna(0)                                   # 표에 없던 0|0

missing = (matrix == -1).mean()                             # 변이마다 결측 비율
matrix = matrix.loc[:, missing < 0.05]                      # 결측이 5%를 넘는 변이 제외
matrix = matrix.mask(matrix == -1)                          # 남은 결측을 NaN으로
matrix = matrix.fillna(matrix.mean())                       # 변이의 평균으로 채움

pcs = PCA(n_components=2).fit_transform(matrix)
result = pd.DataFrame(pcs, index=matrix.index, columns=["PC1", "PC2"])

panel = pd.read_csv(
    "integrated_call_samples_v3.20130502.ALL.panel",
    sep="\t", usecols=["sample", "pop", "super_pop"], index_col="sample",
)
result = result.join(panel)                                 # 샘플 이름으로 결합
```

**표 15-2. 변이 자료에서 모델까지의 단계와 서비스.**

| 단계 | 쓰는 서비스 | 결과 |
|---|---|---|
| VCF 저장 | S3 | 파이프라인이 만든 VCF와 인덱스 |
| VCF를 표로 변환 | Glue 또는 EMR의 Hail, S3 Tables | 샘플과 변이마다 한 행인 테이블 |
| 샘플과 변이 선택 | Athena | 분석할 행만 담은 CSV 또는 Parquet |
| 행렬 변환 | JupyterLab, 자료가 크면 processing job | 샘플이 행이고 변이가 열인 행렬 |
| 탐색 | JupyterLab | PCA 그림, 이상 샘플 목록 |
| 모델 학습 | Training job | S3의 모델 파일, 평가 지표 |
| 추론 | Batch transform 또는 endpoint | 샘플별 예측값 |

---

## 작은 예측 모델과 genomic foundation model

샘플 수백 명의 표로 시작하는 연구에서는 로지스틱 회귀나 random forest처럼 작은 모델을 먼저 학습한다. 환자의 질환 아형 분류, 발현 signature로 계산한 약물 반응 점수, 유전자별 rare variant 개수로 만든 질환 예측이 이런 문제다. 입력은 샘플이 행이고 유전자나 변이가 열인 표이며 대부분 CPU 인스턴스 한 대로 몇 분 안에 학습한다. 샘플보다 변이의 수가 많으므로 변이를 고르는 단계까지 학습 데이터 안에서만 해야 한다. 전체 샘플로 변이를 고른 뒤 데이터를 나누면 시험 샘플의 정보가 모델에 들어가 성능이 실제보다 높게 나온다. 가족이나 같은 환자의 반복 샘플도 학습과 시험에 나누어 넣지 않는다. 작은 모델의 성능은 큰 모델을 시험할 때 비교 기준이 된다. Single-cell 자료에서도 세포마다 계산한 embedding을 표로 저장하면 같은 방식으로 분류 모델을 학습할 수 있다.

Genomic foundation model은 많은 양의 DNA 서열로 미리 학습한 뒤 여러 예측 문제에 다시 쓰는 모델이다. HyenaDNA는 사람 참조 유전체에서 앞의 염기로 다음 염기를 맞히도록 학습했으며 한 번에 최대 100만 염기를 읽는다 ([Nguyen et al. 2023](https://arxiv.org/abs/2306.15794)). 서열 자체가 정답이 되므로 유전체 전체를 학습에 쓸 수 있다. HyenaDNA는 염기 하나를 토큰 하나로 다루고 매개변수가 40만 개에서 660만 개로, 서열 모델 가운데 작은 편이다. Nucleotide Transformer는 사람 유전체 3,202개와 여러 생물종의 유전체 850개로 학습했고 매개변수가 5천만 개에서 25억 개다. 매개변수의 0.1%만 고치는 방법으로 18개 예측 과제에 맞추었을 때, 과제마다 처음부터 학습한 BPNet보다 12개에서 성능이 높았고 6개에서 비슷했다 ([Dalla-Torre et al. 2025](https://doi.org/10.1038/s41592-024-02523-z)). Evo 2는 세균부터 사람까지 여러 생물의 유전체에서 얻은 9조 염기쌍으로 학습했고 매개변수가 최대 400억 개다 ([Brixi et al. 2026](https://doi.org/10.1038/s41586-026-10176-5)). HyenaDNA 논문은 최대 9장의 A100 GPU를 썼고 100만 염기를 읽는 모델은 4주 동안 학습했다고 적었다. 연구실에서 이런 모델을 처음부터 학습하는 일은 드물다. 공개된 가중치를 받아 연구하는 종의 서열로 이어서 학습하거나 서열을 embedding이라는 숫자 벡터로 바꾸어 작은 모델의 입력으로 쓴다(**그림15-3**).

![그림 15-3. 서열 모델의 사전학습과 재사용](../assets/figures/ch15_fig03_genomic-language-model_v2.png)

**그림 15-3. 서열 모델의 사전학습과 재사용.** (a) 사전학습. 모델은 앞의 염기를 읽고 다음 염기의 확률을 계산한다. (b) 이어서 학습. 사람 유전체로 학습한 가중치에서 시작해 생쥐 유전체로 학습한다. 막대는 염색체이고 높이는 실제 길이에 비례한다. 초록은 학습, 보라는 검증, 회색은 시험에 쓴 염색체이며 분할은 AWS 예제를 따랐다. 생쥐는 그 예제가 쓴 염색체만 그렸다. (c) Embedding의 사용. 서열마다 얻은 숫자 벡터를 표로 모아 작은 분류 모델을 학습한다. 여기서는 enhancer인지 아닌지를 맞히는 과제를 예로 들었다. 염기의 확률과 벡터의 값은 가상의 예다.

AWS가 2024년에 공개한 예제는 두 번째 방법인 이어서 학습을 Amazon SageMaker AI에서 실행했다 ([Ariyawansa and Handley 2024, Pre-training genomic language models using AWS HealthOmics and Amazon SageMaker](https://aws.amazon.com/blogs/machine-learning/pre-training-genomic-language-models-using-aws-healthomics-and-amazon-sagemaker/)). 사람 유전체로 학습한 HyenaDNA의 공개 가중치에서 시작해 생쥐 유전체로 학습을 이어 갔다. 32,000 염기를 읽는 작은 모델을 골랐고 염색체를 나누는 방식은 HyenaDNA 논문을 따랐다. 생쥐 서열은 HealthOmics sequence store에 저장하고 저장소의 S3 URI를 학습 작업의 입력으로 지정했다. 작업은 GPU 12장이 있는 `ml.g5.12xlarge` 한 대에서 실행되었고 학습한 모델은 S3에 저장되었다. 염색체 단위로 학습, 검증, 시험 데이터를 나누어 시험에 쓴 염색체의 서열은 학습에 들어가지 않았다. 마지막에는 모델을 실시간 endpoint로 배포해 DNA 서열을 보내면 embedding을 돌려주게 했다. 서열이 길어 요청과 응답의 크기 제한을 기본값인 약 6.5 MB에서 50 MB로 늘렸다. 이 예제의 코드는 Amazon SageMaker Python SDK 2의 `PyTorch` 클래스를 쓰므로 SDK 3에서 실행하려면 `ModelTrainer`로 바꾸어야 한다. 서열 수만 개의 embedding을 한 번만 계산할 때는 endpoint 대신 batch transform이나 GPU를 쓰는 processing job을 고르면 계산이 끝난 뒤 인스턴스가 바로 반납된다.

큰 모델을 쓴다고 모든 과제의 성능이 높아지지는 않는다. DNA 서열 모델 다섯 개를 추가 학습 없이 embedding만으로 비교한 연구에서는 과제마다 가장 좋은 모델이 달랐다 ([Feng et al. 2025](https://doi.org/10.1038/s41467-025-65823-8)). 병원성 변이를 common variant와 가려내는 과제에서는 Nucleotide Transformer v2의 평균 AUC가 0.73으로, 기능 트랙으로 학습한 Enformer의 0.69보다 높았다. 인과 QTL을 가려내는 과제에서는 거꾸로 AlphaGenome과 Enformer가 앞섰고 eQTL에서 Enformer의 AUC는 0.77인 반면 서열 모델 가운데 가장 높은 값은 0.65였다. 유전자 발현 예측에서는 모든 모델의 상관이 0.12 안팎이었다. 같은 연구에서 서열 전체의 embedding을 평균한 값은 다른 요약 방법보다 대체로 좋은 결과를 냈다. 그래서 새 과제에는 세 모델을 같은 시험 데이터로 비교한다. 첫째는 염기 조성이나 보존 점수 같은 간단한 feature로 학습한 작은 모델, 둘째는 공개 모델의 embedding에 작은 분류기를 더한 모델, 셋째는 이어서 학습한 모델이다. 앞의 두 모델은 한 대의 인스턴스에서 짧은 작업으로 끝낼 수 있으므로 먼저 돌린다. 셋째 모델에 대규모 GPU 계산 자원을 투입하는 일은 앞의 두 결과로 부족하다는 것을 확인한 뒤에 결정한다. 염색체나 유전자 계열을 기준으로 시험 데이터를 나누어, 비슷한 서열이 학습과 시험에 함께 들어가지 않게 한다.

---

## 컴퓨팅 자원 관리와 재현성

Amazon SageMaker AI의 계산 자원 사용량은 인스턴스의 종류, 개수, 켜져 있는 시간으로 정해진다. 학습 작업의 기록에는 실제 계산 자원을 점유한 시간이 `BillableTimeInSeconds`로 표시되며 이 값에 인스턴스 수를 곱하면 전체 인스턴스 가동 시간이 된다 ([AWS 2026, DescribeTrainingJob](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_DescribeTrainingJob.html)). 작업을 제출하기 전에는 작은 데이터로 한 번 실행해 실행 시간과 메모리 사용량을 재고 전체 데이터의 소요 시간과 필요한 인스턴스 규모를 어림한다. 중단되어도 다시 시작할 수 있는 학습에는 Managed Spot Training을 쓴다. 이 방식은 클라우드의 유휴 GPU와 CPU 용량을 활용하는 대신 실행 중에 인스턴스가 중단될 수 있다. 학습 코드가 중간 모델을 `/opt/ml/checkpoints`에 저장하면 Amazon SageMaker AI가 S3로 복사하고 다시 시작할 때 같은 폴더로 돌려준다 ([AWS 2026, Managed Spot Training in Amazon SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/model-managed-spot-training.html)). Spot 용량이 없으면 온디맨드로 바꾸지 않고 지정한 최대 대기 시간까지 기다리므로 마감이 가까운 학습에는 온디맨드를 쓴다. 최대 대기 시간은 최대 실행 시간과 같거나 길어야 하며 그 안에 끝나지 않으면 작업이 멈춘다. 실시간 endpoint는 시험이 끝난 날 지우고 JupyterLab에는 idle shutdown을 켜 유휴 GPU와 CPU 점유를 막는다. 같은 설정으로 작업을 잇달아 제출할 때는 warm pool을 켜 인스턴스를 최대 1시간 동안 유지하면 시작 시간이 줄지만 그 시간 동안에도 인스턴스 자원이 계속 점유된다 ([AWS 2026, Train Using SageMaker Managed Warm Pools](https://docs.aws.amazon.com/sagemaker/latest/dg/train-warm-pools.html)). 연구실 전체의 자원 사용 이상을 점검하고 쓰지 않는 자원을 찾는 방법은 23장에서 설명한다.

같은 모델을 다시 만들려면 입력, 코드, 실행 환경, 설정을 함께 기록해야 한다. 학습 작업의 기록에는 이미지 주소, 입력 S3 경로, hyperparameter, 인스턴스 종류, 시작과 종료 시각이 들어 있다. 그러나 입력 경로의 파일을 덮어쓰거나 이미지의 태그를 다시 쓰면 같은 기록으로도 다른 결과가 나온다. 입력 폴더는 `features/v3/`처럼 버전마다 새로 만들고 이미지는 태그 대신 digest로 지정한다. 학습 코드는 Git에 저장하고 commit 번호를 hyperparameter나 작업의 tag에 넣는다. 노트북에서 시도한 분석을 논문에 쓸 때는 셀을 스크립트로 옮겨 처음부터 끝까지 작업으로 한 번 실행한다. 노트북에서는 셀을 실행한 순서에 따라 변수의 값이 달라질 수 있기 때문이다. 난수 seed도 기록하되, GPU 계산에서는 seed가 같아도 값이 조금 달라질 수 있으므로 여러 seed의 평균과 범위를 함께 보고한다. 컨테이너를 고정하는 방법과 데이터의 버전 관리는 19장에서 자세히 설명한다.
