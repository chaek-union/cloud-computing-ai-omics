# 용어집

책에서 반복해서 쓰는 용어를 분야별로 모았다. AWS 인프라, 유전체 분석, 분산 분석과 데이터 모델, single-cell과 이미징, AI, 클라우드 운영과 자원 관리의 순서로 실었다.

---

## AWS 인프라

| 용어 | 정의 |
|---|---|
| Region | AWS가 데이터센터를 운영하는 지리적 영역. 데이터와 계산을 같은 리전에 두면 네트워크 이동량과 지연이 작다. |
| Availability Zone (AZ) | 한 리전 안에서 전력, 네트워크가 분리된 데이터센터 묶음. |
| S3 (Simple Storage Service) | 데이터를 객체(object)로 저장하고 키로 찾는 저장 서비스. 객체는 버킷에 담는다. |
| Multipart upload | 큰 파일을 여러 조각(part)으로 나누어 병렬로 S3에 올리는 방식. 업로드가 끝나지 않으면 올라간 조각이 버킷의 저장 공간을 계속 점유한다. |
| S3 Versioning | S3 버킷에서 같은 키의 객체를 덮어쓰거나 삭제해도 이전 버전을 보존하는 기능. 기본은 꺼져 있고 이전 버전도 버킷의 저장 공간을 차지한다. |
| S3 Block Public Access | 버킷 정책이나 설정 실수로 S3 버킷이 인터넷에 공개되는 것을 막는 계정, 버킷 단위 차단 설정. |
| EC2 (Elastic Compute Cloud) | 원하는 크기의 가상 서버를 필요할 때 켜는 계산 서비스. |
| Hypervisor | 물리 서버 한 대의 CPU, 메모리, 네트워크를 격리된 여러 가상 서버(인스턴스)로 나누어 실행하는 가상화 계층. AWS EC2는 Nitro 시스템을 쓴다. |
| AMI (Amazon Machine Image) | EC2 인스턴스를 시작할 때 쓰는 운영체제와 기본 소프트웨어 이미지. |
| vCPU | 인스턴스가 제공하는 가상 CPU. 인스턴스 크기와 계정 한도를 세는 단위다. |
| Security Group (보안 그룹) | EC2 인스턴스로 들어오는(인바운드) 트래픽과 나가는(아웃바운드) 트래픽을 포트와 IP 기준으로 제어하는 가상 방화벽. |
| EBS (Elastic Block Store) | EC2 인스턴스에 연결해 디스크처럼 쓰는 블록 스토리지. 운영체제와 작업 파일을 둔다. |
| EBS Snapshot | 특정 시점의 EBS 볼륨 상태를 S3에 증분 백업으로 저장한 사본. 다른 AZ나 리전으로 볼륨을 옮길 때도 쓴다. |
| IOPS | 저장 장치가 1초에 처리하는 읽기, 쓰기 입출력 횟수. 작은 파일을 많이 읽고 쓰는 작업의 속도를 좌우한다. |
| 처리량 (Throughput) | 저장 장치가 1초에 전송하는 데이터 크기(MiB/s). 대용량 FASTQ나 BAM을 순차로 읽고 쓰는 속도를 좌우한다. |
| Instance store | 인스턴스가 있는 서버에 달린 로컬 디스크. 인스턴스를 중지하거나 종료하면 데이터가 없어진다. |
| Amazon EFS (Elastic File System) | 여러 EC2 인스턴스가 여러 AZ에 걸쳐 함께 마운트해 쓰는 관리형 NFS 공유 파일시스템. |
| FSx for Lustre | 여러 서버가 함께 쓰는 고성능 공유 파일시스템. S3 버킷과 연결할 수 있다. |
| IAM User | 한 사람이나 프로그램을 나타내며 장기 자격 증명을 가질 수 있는 IAM의 주체. |
| IAM Group | 같은 권한이 필요한 IAM User를 묶어 정책을 한 번에 부여하는 묶음. |
| IAM Policy (권한 정책) | `Effect`, `Action`, `Resource`, `Condition`으로 허용하거나 거부할 AWS API 작업 범위를 적은 JSON 문서. |
| IAM Role | 사람, 인스턴스, 서비스가 필요할 때 맡아 임시 자격 증명을 받는 권한 묶음. 코드에 액세스 키를 적지 않아도 된다. |
| 신뢰 정책 / 권한 정책 | 신뢰 정책은 누가 Role을 맡을 수 있는지, 권한 정책은 Role로 무엇을 할 수 있는지 정한다. |
| IAM Identity Center | 연구실 구성원이 한 번 로그인해 세션 만료 시간이 있는 임시 자격 증명으로 여러 AWS 계정에 접근하게 하는 관리 서비스. |
| AWS STS (Security Token Service) | `AssumeRole` 요청을 받아 제한된 시간 동안만 유효한 임시 자격 증명(`ASIA...`, 세션 토큰)을 발급하는 서비스. |
| `iam:PassRole` | 사용자가 EC2나 Batch 같은 AWS 서비스를 생성할 때 특정 IAM Role을 그 서비스에 넘겨주도록 허용하는 IAM 권한. |
| IMDSv2 | EC2 인스턴스 내부에서 세션 토큰을 거쳐 메타데이터와 Role 임시 자격 증명을 읽는 보안 조회 방식. |
| ARN (Amazon Resource Name) | AWS 자원 하나를 가리키는 고유한 이름. |
| VPC | AWS 계정 안에 만드는 가상 네트워크. 서브넷과 라우팅을 직접 정한다. |
| VPC Endpoint | 인터넷을 거치지 않고 VPC에서 S3 같은 AWS 서비스에 접근하는 연결. |
| Spot Instance | AWS의 여유 용량을 활용해 실행하는 EC2 인스턴스. AWS가 용량이 필요하면 중단하며 보통 2분 전에 알린다. |
| On-Demand Instance | 장기 약정 없이 필요할 때 바로 켜서 실행하고 중단되지 않는 기본 EC2 실행 방식. |
| Quota | 계정과 리전마다 정해진 자원 사용 한도. 늘리려면 AWS에 신청한다. |
| Batch | 작업을 대기열에 넣으면 EC2나 Fargate에서 컨테이너로 실행하는 관리형 서비스. |
| 작업 정의 / 작업 대기열 / 컴퓨팅 환경 | AWS Batch의 구성 요소. 각각 실행할 이미지와 명령, 제출한 작업의 대기 순서, 작업을 실행할 인스턴스의 종류와 한도를 정한다. |
| Lambda | 이벤트가 생기면 짧은 함수를 실행하는 서비스. 서버를 관리하지 않는다. |
| EventBridge | AWS 서비스에서 생긴 이벤트를 받아 정한 대상으로 보내는 서비스. |
| SNS | 이메일 같은 경로로 알림을 보내는 서비스. |
| EMR | Spark와 Hadoop 같은 분산 처리 프레임워크를 실행하는 관리형 서비스. |
| HealthOmics | 오믹스 데이터의 저장과 워크플로 실행을 위한 AWS 서비스. 서울 리전에서는 워크플로만 쓸 수 있다. 분석용 variant store와 annotation store는 2025년 11월 7일부터 신규 고객을 받지 않는다. |
| Sequence store / read set | HealthOmics에서 시퀀싱 리드를 보관하는 저장소와, 한 번 등록한 리드 파일 묶음. |
| Run / task | HealthOmics가 워크플로를 한 번 실행한 단위와, 그 안에서 실행된 단계 하나. |
| SageMaker AI | 머신러닝 모델을 학습하고 배포하는 서비스. 2024년 12월에 SageMaker에서 이름이 바뀌었고 Amazon SageMaker는 데이터와 AI를 묶은 통합 플랫폼의 이름이 되었다. |
| Bedrock | Claude를 비롯한 foundation model을 AWS 계정에서 API로 호출하는 서비스. |
| AgentCore | AI 에이전트를 배포하고 도구 연결, 권한, 기록을 관리하는 Bedrock의 서비스. |
| Athena | S3에 있는 데이터를 SQL로 질의하는 서비스. 서버를 관리하지 않는다. |
| Glue (Data Catalog) | S3에 있는 데이터의 스키마와 테이블 정보를 등록하는 카탈로그. |
| DataSync | 온프레미스, 다른 클라우드, 시퀀싱 센터에서 AWS로 데이터를 옮기는 관리형 서비스. |
| ECR | 컨테이너 이미지를 저장, 배포하는 AWS 레지스트리. |
| ECS / Fargate | 컨테이너 실행 서비스. Fargate는 인스턴스를 직접 관리하지 않는 형태. |
| EKS | AWS에서 관리형으로 돌리는 Kubernetes. |
| ParallelCluster | Slurm 클러스터를 AWS에 만드는 오픈소스 도구. 만든 클러스터는 사용자가 관리한다. |
| AWS PCS (Parallel Computing Service) | AWS가 Slurm 제어 서버를 관리하는 클러스터 서비스. |
| Step Functions | 여러 서비스의 실행 순서와 조건을 정해 차례로 실행하는 서비스. |
| MWAA | AWS가 관리하는 Apache Airflow 환경. |
| CloudWatch | 로그와 지표를 모으고 조회하며 알림을 보내는 서비스. |
| CloudTrail | 누가 언제 어떤 AWS API를 호출했는지 기록하는 서비스. S3 객체를 읽고 쓴 기록은 따로 켜야 한다. |
| S3 Tables | Iceberg 테이블을 저장하고 관리하는 전용 S3 버킷. |
| AWS Quick | 데이터를 그래프로 보고 자연어로 질문하는 분석 서비스. Amazon QuickSight에서 이어졌고 대시보드 기능은 AWS Quick Sight다. |
| Mountpoint for Amazon S3 | S3 버킷을 폴더처럼 연결하는 AWS의 도구. 파일을 읽고 새 파일을 차례로 쓰는 데 맞는다. |
| FUSE | 사용자 프로그램이 파일시스템을 제공하게 하는 리눅스 기능. S3 마운트 도구가 사용한다. |
| 범용 버킷 / 디렉터리 버킷 | S3 버킷의 두 유형. 디렉터리 버킷은 S3 Express One Zone에서 쓰며 객체 이름 바꾸기를 지원한다. |
| Prefix | S3 객체 키의 앞부분. 폴더처럼 객체를 묶어 조회하거나 권한을 줄 때 쓴다. |
| S3 Intelligent-Tiering | 접근 빈도에 따라 객체를 알맞은 접근 계층으로 자동으로 옮기는 스토리지 클래스. |
| S3 Glacier | 오래 보관할 데이터를 위한 스토리지 클래스 묶음. Flexible Retrieval과 Deep Archive는 읽기 전에 복원해야 한다. |
| Lifecycle rule | S3 객체를 다른 스토리지 클래스로 옮기거나 지우는 시점을 정하는 규칙. |

---

## 유전체와 변이 분석

| 용어 | 정의 |
|---|---|
| WGS (Whole-Genome Sequencing) | 한 사람의 유전체 전체를 읽는 시퀀싱. 원본과 분석 파일을 합치면 한 명에 수백 GB가 되기도 한다. |
| WES (Whole-Exome Sequencing) | 단백질 코딩 영역을 집중해 읽는 시퀀싱. |
| FASTQ | 시퀀싱한 리드의 염기서열과 품질값을 담은 텍스트 형식. |
| BAM / CRAM | 정렬한 리드를 담는 이진 형식. CRAM은 참조 서열을 이용해 더 작게 압축한다. |
| VCF | 변이의 위치, allele, 샘플별 genotype을 적는 텍스트 형식. |
| gVCF | 변이가 없는 구간의 정보까지 담은 VCF. Joint genotyping의 입력으로 쓴다. |
| BGZF | 작은 블록으로 나눠 압축한 gzip 형식. BAM, BCF, `.vcf.gz`에 쓰이며 필요한 블록만 풀 수 있다. CRAM은 쓰지 않는다. |
| Virtual offset | BGZF 파일에서 블록의 위치와 블록 안의 위치를 합쳐 적은 64비트 값. |
| BAI / CSI / TBI / CRAI | 유전체 좌표를 파일 위치로 바꾸는 인덱스. BAI는 BAM, TBI는 `.vcf.gz`, CRAI는 CRAM에 쓰고 CSI는 BAM과 변이 파일에 쓴다. |
| 바이트 범위 요청 | 객체의 일부 바이트만 받는 요청. 인덱스와 함께 쓰면 필요한 구간만 읽을 수 있다. |
| Variant calling | 정렬한 리드에서 변이의 위치와 genotype을 정하는 분석. |
| Joint genotyping | 여러 샘플의 gVCF를 합쳐 코호트 전체에서 genotype을 정하는 분석. |
| VEP (Variant Effect Predictor) | 변이의 기능적 효과를 예측하는 Ensembl 도구. |
| ClinVar | 변이의 임상적 의미를 공유하는 NIH 공개 데이터베이스. |
| Pathogenic variant | 질병을 일으킨다고 판단할 근거가 충분한 변이. ACMG/AMP의 분류 용어다. |
| Allele frequency (AF) / Allele number (AN) | AN은 genotype을 확인한 allele의 전체 수이고 AF는 그 가운데 해당 allele의 비율이다. |
| Multiallelic site | 한 위치에서 alternate allele이 둘 이상 관찰된 경우. |
| Burden test | 한 유전자의 rare variant를 묶어 표현형과의 연관을 검정하는 방법. |
| gnomAD | 여러 연구의 엑솜과 유전체를 모아 allele frequency를 제공하는 공개 데이터베이스. |
| SRA (Sequence Read Archive) | NCBI가 관리하는 공개 시퀀싱 원시 데이터 저장소. |
| DRAGEN | Illumina의 FPGA 가속 유전체 분석 파이프라인. |
| Manifest | 분석할 파일의 경로와 샘플 정보를 한 줄씩 적은 목록. 여러 작업으로 나눌 때는 한 행이 작업 하나를 맡는다. Iceberg에서는 데이터 파일의 목록을 가리킨다. |

---

## 분산 분석과 데이터 모델

| 용어 | 정의 |
|---|---|
| Spark | 분산 데이터 처리 프레임워크. EMR의 주된 실행 엔진. |
| Parquet | 값을 열 단위로 저장하고 압축하는 파일 형식. 필요한 열만 읽을 수 있다. |
| Row group / column chunk | Parquet 파일을 나눈 행 묶음과, 그 안에서 열 하나의 값을 모은 부분. |
| Iceberg | S3에 있는 데이터 파일들을 하나의 테이블로 관리하는 형식. 행을 고치고 이전 상태를 조회할 수 있다. |
| Snapshot | Iceberg 테이블의 한 시점 상태. 어떤 데이터 파일이 테이블에 속하는지 기록한다. |
| Data lake / data warehouse / lakehouse | Data lake는 여러 형식의 파일을 그대로 저장하고 data warehouse는 분석용으로 정리한 테이블을 저장한다. Lakehouse는 data lake의 파일을 테이블로 관리해 질의한다. |
| EMRFS | EMR에서 S3의 객체를 파일처럼 읽고 쓰게 하는 연결 기능. |
| Hail | Spark 위에서 유전체 데이터를 다루는 분산 분석 라이브러리. |
| MatrixTable | 행이 변이, 열이 샘플인 Hail의 자료구조. |
| VariantDataset (VDS) | 변이가 없는 구간과 변이를 나누어 저장하는 Hail의 자료구조. 큰 코호트를 작은 용량으로 저장한다. |
| Local alleles (LGT, LAD, LPL, LA) | multiallelic site에서 그 샘플에 나타난 allele만 번호를 매겨 적는 방식. |
| Nextflow / WDL / CWL | 분석 단계와 의존 관계를 적는 워크플로 언어. HealthOmics에서 실행할 수 있다. |

---

## Single-cell, spatial omics, 이미징

| 용어 | 정의 |
|---|---|
| scRNA-seq | 세포 단위 RNA 발현 측정. 한 실험에서 수만~수백만 세포가 나온다. |
| Spatial transcriptomics | 조직 절편의 위치 정보와 함께 RNA 발현을 측정하는 기술. |
| AnnData | 세포와 유전자의 행렬과 `obs`, `var`, `obsm`, `layers`를 함께 다루는 데이터 모델. |
| h5ad | AnnData를 HDF5 파일 하나로 저장한 형식. |
| Zarr | N차원 배열을 chunk로 나눠 저장하는 형식. 객체 저장소에서 필요한 chunk만 읽을 수 있다. |
| Chunk | 배열을 나눠 저장하고 압축하는 단위. 크기에 따라 읽는 양과 요청 수가 달라진다. |
| Sharding (Zarr v3) | 여러 chunk를 객체 하나에 담아 객체 수를 줄이는 방법. |
| OME-Zarr | 생물학 이미지와 다중 해상도 피라미드를 위한 Zarr 기반 표준. |
| SpatialData | 이미지, 분할 결과, 점, 도형, 테이블을 공통 좌표계에서 다루는 Python 프레임워크. |
| TileDB-SOMA | 메모리보다 큰 single-cell 데이터를 조건으로 질의하는 저장 형식과 API. |
| Vitessce | 웹 기반 single-cell, spatial 시각화 컴포넌트 모음. |
| CELLxGENE Census | CZI가 공개한 single-cell 데이터를 한꺼번에 질의하는 서비스. TileDB-SOMA로 저장한다. |
| gimVI | scRNA-seq와 spatial transcriptomics 데이터를 함께 학습해 측정하지 않은 유전자의 발현을 추정하는 모델. |

---

## AI와 자동화

| 용어 | 정의 |
|---|---|
| Foundation model | 많은 데이터로 미리 학습해 여러 과제에 쓰는 모델. 언어 모델 Claude와 DNA 서열 모델이 여기에 든다. |
| Claude | Anthropic이 만든 언어 모델. Bedrock에서 호출할 수 있다. |
| Kiro | 요구사항, 설계, 작업을 파일로 저장하며 코드를 만드는 AI 개발 도구. IDE와 명령줄 도구가 있고 연구실의 AWS 계정과 따로 관리된다. |
| 바이브 코딩 | 만들 프로그램을 자연어로 설명하고 AI가 쓴 코드를 실행하며 고치는 개발 방식. |
| RAG (Retrieval-Augmented Generation) | 관련 문서를 먼저 검색해 모델에 함께 넣고 답을 만들게 하는 방식. |
| Human-in-the-loop | AI의 출력을 사람이 검토하고 승인하는 단계를 넣은 작업 방식. |
| Provenance | 데이터의 출처와 처리 과정을 적은 기록. |
| Reproducibility | 같은 입력, 코드, 환경에서 같은 결과를 다시 얻을 수 있는 성질. |
| Digest | 컨테이너 이미지의 내용으로 계산한 고유한 값(`sha256:...`). 태그와 달리 다른 이미지로 바뀌지 않는다. |

---

## 클라우드 운영과 자원 관리

| 용어 | 정의 |
|---|---|
| Bring compute to data | 데이터를 옮기는 대신 데이터가 있는 리전에서 계산을 실행하는 방식. |
| Egress | AWS 밖이나 다른 리전으로 데이터가 나가는 외부 전송. 외부 네트워크 경로를 지나므로 대역폭 병목과 중복 사본을 만들 수 있다. |
| Cross-AZ / cross-region | 가용 영역이나 리전 사이의 데이터 전송. 네트워크 홉이 늘어나 지연과 트래픽이 커진다. |
| Array job | 같은 작업 정의를 번호만 바꿔 여러 번 실행하는 AWS Batch 작업. 번호마다 하위 작업이 하나씩 생긴다. |
| Shard | 큰 계산을 따로 실행할 수 있게 나눈 묶음 하나. |
| Retry / timeout | 실패한 작업을 다시 실행하는 횟수와, 작업을 강제로 끝내는 시간의 설정. |
| Incomplete multipart upload | 큰 파일을 part로 나눠 올리다가 끝내지 못한 업로드. 이미 올린 part는 지울 때까지 실제 버킷 저장 공간을 점유한다. |
| Right-sizing | 측정한 사용량에 맞춰 인스턴스의 종류와 크기를 고르는 일. |
| 프로젝트 할당 태그 | 자원 사용량을 과제나 연구실별로 나누어 추적하려고 활성화한 태그. |
| Presigned URL | 제한된 시간 동안 유효한 서명 URL. 외부 공유에 쓴다. |
| Requester pays | 데이터를 요청한 계정이 접근 자격 증명과 전송 책임을 함께 지도록 정한 S3 버킷 설정. |
