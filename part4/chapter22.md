# 22장. 산업계 사례와 데이터 브로커로 배우는 AWS 오믹스 운영

제약사 Takeda의 연구팀은 암 바이오마커를 찾으려고 RNA-seq 샘플 20,000개 이상을 분석해야 했다. 사내 클러스터로 끝내려면 계산 용량을 10배로 늘려야 했고 외부 업체에 맡기면 일정과 운영 부담이 컸다 ([AWS 2024, How Takeda Pharmaceuticals Accelerates Large-Scale Bioinformatics with AWS HealthOmics](https://aws.amazon.com/blogs/industries/how-takeda-pharmaceuticals-accelerates-large-scale-bioinformatics-with-aws-healthomics/)). 규모는 작아도 연구실 역시 같은 선택을 한다. 서버를 더 사거나 파이프라인을 AWS로 직접 옮기거나 다른 회사가 운영하는 플랫폼을 구독한다. 무엇을 고를지는 지금 분석을 늦추는 원인에 따라 달라진다. 샘플이 한꺼번에 들어와 대기열이 길어졌다면 계산 용량을 늘린다. 작업마다 큰 파일을 내려받느라 시간이 걸린다면 저장 방식을 바꾼다. 서버를 관리할 사람이 없다면 관리형 서비스나 외부 플랫폼을 검토한다. 기업 사례의 수치는 대부분 그 회사나 AWS가 발표한 값이므로 무엇과 비교했는지도 함께 확인한다.

---

## 다섯 가지 운영 방식

기업과 연구기관이 오믹스 분석에 AWS를 쓰는 방식은 크게 다섯 가지다(**표22-1**). 직접 구축은 AWS Batch, S3, FSx for Lustre를 골라 연결하고 워크플로 실행 도구까지 스스로 운영하는 방식이다. 구성을 원하는 대로 바꿀 수 있지만 장애도 연구팀이 고친다. 관리형 서비스를 쓰면 연구팀은 워크플로 정의와 입력 파일의 S3 경로를 지정하고 계산 자원과 실행 기록은 HealthOmics가 관리한다. 협업 플랫폼은 외부 회사가 웹 화면, 파이프라인 실행, 결과 공유 기능을 제공하는 방식이며 이 책은 이런 회사를 data broker(데이터 브로커)라고 부른다. Hybrid cloud는 기관 서버, 대학 슈퍼컴퓨터, AWS에 작업을 나누어 맡기는 방식이다. 마지막은 AWS Marketplace에서 완성된 소프트웨어를 구독하는 조달 방식이다. 여러 방식이 겹치기도 한다. 예를 들어 Basepair의 고객은 AWS Marketplace에서 제품을 구독하고 자기 계정의 HealthOmics에서 계산할 수 있다. AWS Batch는 7장과 8장에서, HealthOmics와 Nextflow 실행은 10장에서 자세히 설명한다.

**표 22-1. 사례별 운영 방식과 계산이 실행되는 곳.**

| 운영 방식 | 사례 | 해결하려던 문제 | 계산이 실행되는 곳 | 주로 쓰는 AWS 서비스 |
|---|---|---|---|---|
| 직접 구축 | ImmunoScape | 샘플이 들어올 때만 생기는 계산 수요 | 회사의 AWS 계정 | AWS Batch, S3 |
| 직접 구축 | Goldfinch Bio(2023년 폐업) | 작업마다 되풀이되는 파일 전송 | 회사의 AWS 계정 | AWS Batch, FSx for Lustre |
| 관리형 서비스 | Takeda | 하루에 처리하는 샘플 수 | AWS가 관리하는 HealthOmics | HealthOmics, ECR, S3 |
| 협업 플랫폼 | Basepair | 인프라를 관리할 인력과 데이터 이동 | 고객의 AWS 계정 | IAM, S3, HealthOmics |
| 협업 플랫폼 | Seven Bridges(2023년부터 Velsera의 제품) | 여러 환경에서 같은 파이프라인 실행 | Seven Bridges 플랫폼 | S3, IAM |
| 협업 플랫폼 | Relevance Lab Research Gateway | 과제별 자원 신청과 한도 관리 | 과제마다 따로 둔 AWS 계정 | Service Catalog, AWS Budgets, AWS Batch |
| Hybrid cloud | 교토대 유전체의학센터 | 많은 작업이 한 파일시스템에 동시에 접근 | 기관 서버, 학술 클라우드, AWS | EC2 Spot, EBS |
| 조달 | Helical | 유전체 foundation model을 쓰는 환경 | 판매자의 SaaS(계정과 리전은 판매자에게 확인) | AWS Marketplace |

---

## 세 회사의 파이프라인 운영 사례

Takeda는 사내 Slurm 클러스터에서 쓰던 Nextflow RNA-seq 파이프라인을 HealthOmics로 옮겼다. 컨테이너 이미지는 이미 Amazon ECR에 있었다. 워크플로 정의를 고치는 데 이틀이 걸렸고 이전 작업 전체는 2주 안에 끝났다. 하루에 처리하는 RNA-seq 샘플은 300개에서 10,000개로 늘었고 6주가 걸리던 20,000개의 분석은 이틀로 줄었다(**그림22-1a**). 실행 기록에서 작업별 CPU와 메모리 사용량을 확인해 작업 크기를 맞춘 뒤에는 유휴 자원 낭비도 크게 줄었다. HealthOmics는 실행마다 고유 번호를 만들고 입력값, 설정, 작업별 로그를 CloudWatch Logs에 저장하므로 어떤 조건으로 분석했는지 나중에도 확인할 수 있다 ([AWS 2024, How Takeda Pharmaceuticals Accelerates Large-Scale Bioinformatics with AWS HealthOmics](https://aws.amazon.com/blogs/industries/how-takeda-pharmaceuticals-accelerates-large-scale-bioinformatics-with-aws-healthomics/)). 연구자는 대기열이 비기를 기다리지 않고 직접 실행을 시작했고 결과에 붙인 태그로 여러 연구의 자료를 검색했다. 이 사례 발표에는 처리량과 실행 시간 개선이 중심이며 파이프라인을 옮기는 데 든 엔지니어링 인력 투입은 따로 적혀 있지 않다.

ImmunoScape는 싱가포르와 샌디에이고에서 TCR 세포치료제를 개발하는 회사다. 환자 샘플이 묶음으로 들어올 때만 계산 자원을 쓰고 다음 묶음이 올 때까지는 서버를 켜 두지 않는다. 이 회사는 Nextflow로 파이프라인을 작성하고 AWS Batch에서 실행했다. 엔지니어 한 명이 일주일 남짓 걸려 운영용 파이프라인을 배포했고 이후 T세포 100만 개 이상의 단일세포 자료를 만들었다 ([AWS 2022, Biotech startup builds agile drug discovery pipeline with scalable compute](https://aws.amazon.com/blogs/industries/biotech-startup-builds-agile-drug-discovery-pipeline-with-scalable-compute/)). 공개된 실행 기록 하나를 보면 처음 약 1시간 20분 동안은 FastQC와 Cell Ranger 작업이 최대 6개까지 동시에 돌고 그 뒤 다섯 시간 넘게 Cell Ranger 작업 두 개만 돈다(**그림22-1b**). 가장 바쁜 시간에 맞추어 서버를 사면 나머지 시간에는 쉬는 서버가 생긴다. AWS Batch는 대기열에 작업이 있을 때 인스턴스를 켜고 끝나면 줄이므로 작업을 처리하는 동안에만 계산 자원을 점유한다. 두 지역의 연구자는 웹 화면에서 같은 버전의 파이프라인을 실행하고 데이터는 정해진 리전에 저장한다.

Goldfinch Bio는 신장 질환 환자 수천 명의 전장 유전체에서 구조적 변이를 찾으려고 Broad Institute의 GATK-SV를 AWS로 옮겼다. 개발은 AWS 파트너사인 Loka와 함께 했다. GATK-SV는 Cromwell로 실행하는 워크플로이며 1000 Genomes 샘플 156개를 처리할 때 AWS Batch 작업이 약 12,500개 실행되고 파일이 수백만 개 생긴다. 처음에는 작업마다 S3에서 입력을 내려받고 결과를 다시 올렸으며 이 전송 때문에 실행이 크게 느려졌다. 모든 작업이 FSx for Lustre를 함께 마운트하도록 바꾸자 같은 조건의 실행 시간이 60시간 53분에서 30시간으로 줄었다(**그림22-1c**). 여기에는 CRAM을 BAM으로 바꾼 시간이 S3 실행에 8시간, FSx 실행에 4시간 들어 있다. 여러 샘플의 증거 파일을 모으는 GatherBatchEvidence 단계의 차이가 24시간 31분과 6시간 53분으로 가장 컸다. FSx 결과를 S3 결과와 비교한 precision은 0.95, recall은 0.96이었다 ([AWS 2022, Using Structural Variant Analysis on AWS with Amazon FSx for Lustre in Novel Therapeutic Discovery](https://aws.amazon.com/blogs/industries/using-structural-variant-analysis-on-aws-with-amazon-fsx-for-lustre-in-novel-therapeutic-discovery/)). 파일을 적게 만드는 파이프라인이라면 S3만으로 충분할 수 있으므로 작업 시간에서 파일 전송이 차지하는 비율부터 잰다. Goldfinch Bio는 자금을 더 구하지 못해 2023년 1월 폐업했다 ([BioSpace 2023, Karuna Plucks Goldfinch's TRPC4/5 Assets for Anxiety, Mood Disorders](https://www.biospace.com/karuna-plans-to-repurpose-goldfinch-s-trpc4-5-candidates-for-anxiety-mood-disorders)). 회사가 공개한 [코드 저장소](https://github.com/goldfinchbio/aws-gatk-sv)도 더 관리하지 않으며 Loka의 저장소를 쓰라고 안내한다.

![그림 22-1. 세 회사의 처리량과 실행 시간](../assets/figures/ch22_fig01_scale-out-cases_v2.png)

**그림 22-1. 세 회사의 처리량과 실행 시간.** (a) Takeda가 하루에 처리한 RNA-seq 샘플 수. 점 하나가 샘플 100개다. 아래 막대는 20,000개를 분석한 기간이며 모두 회사가 발표한 값이다. (b) ImmunoScape가 공개한 Nextflow 실행 기록 하나. 막대는 작업 하나이고 아래 그래프는 동시에 실행된 작업 수다. 시작 시각은 원문의 그림에서 읽은 근삿값이며 1분 안팎의 작업은 아래 그래프에서 뺐다. 분홍 영역은 가장 바쁠 때의 6개와 비교한 차이이며 작업마다 쓰는 메모리는 다르다. (c) Goldfinch Bio의 GATK-SV 실행. S3만 쓸 때는 작업마다 파일을 내려받고 올리며 FSx for Lustre를 쓸 때는 모든 작업이 같은 파일시스템을 마운트한다. 막대는 1000 Genomes 샘플 156개를 MELT 없이 처리한 단계별 시간이다.

---

## 데이터 브로커의 세 가지 연결 방식

Data broker를 쓰면 연구자는 웹 화면에서 파이프라인을 고르고 플랫폼이 계산 자원과 실행 기록을 관리한다. 같은 data broker라도 계산이 실행되는 계정과 권한을 주는 방법은 회사마다 다르다(**그림22-2**). Basepair는 고객의 AWS 계정에 있는 자원을 쓴다. 고객이 IAM Role을 만들어 허용할 동작을 정하면 Basepair는 그 Role의 임시 자격 증명을 받아 고객의 S3 버킷이나 HealthOmics 저장소를 읽고 쓴다. 저장과 계산 자원을 모두 고객 계정에 둘 수 있어 데이터를 다른 곳으로 옮기지 않아도 된다 ([AWS 2024, Democratize Omics Data Analysis with Basepair on AWS HealthOmics](https://aws.amazon.com/blogs/industries/democratize-omics-data-analysis-with-basepair-on-aws-healthomics/)). 저장과 계산이 모두 고객 계정 안에서 실행되므로 감사 기록과 접근 제어도 고객이 직접 관리한다. AWS의 사례 글에 따르면 NK세포 치료제를 개발하는 Nkarta는 Basepair가 작업에 알맞은 인스턴스를 자동으로 배정해 자원 낭비를 줄였고 정규직 엔지니어 3~5명 몫의 인프라 관리를 덜었다. Nkarta의 실험 연구자가 결과 화면을 읽는 법을 배우는 데는 1~2시간이 걸렸다 ([AWS 2026, Basepair's SaaS Platform Orchestrates Nkarta's Use of Its Own AWS Resources](https://aws.amazon.com/solutions/case-studies/basepair-case-study/)). 고객이 Role을 지우면 Basepair의 고객 계정 접근이 끊긴다. IAM Role의 원리는 5장에서 설명한다. 대형 코호트를 여러 기관이 함께 분석할 때도 데이터를 각자 내려받으면 사본 저장량이 기관 수만큼 불어나고 외부 전송 병목이 생기며 원본이 갱신될 때 버전이 어긋난다. 애니메이션 22-1은 세 기관이 50 TB 코호트를 각자 내려받는 방식과 데이터 브로커가 임시 토큰을 발급해 같은 리전의 단일 원본을 직접 읽게 하는 방식을 비교한다.

<iframe src="../assets/animations/ch22-data-broker-access.html" title="애니메이션 22-1. 각자 내려받는 방식과 데이터 브로커 접근 방식의 비교" loading="lazy" style="display:block;width:100%;height:521px;margin:1.5em 0 1em;border:0">

![애니메이션 22-1. 각자 내려받는 방식과 데이터 브로커 접근 방식의 비교](../assets/animations/ch22-data-broker-access.png)

</iframe>

**애니메이션 22-1. 각자 내려받는 방식과 데이터 브로커 접근 방식의 비교.** 왼쪽에서는 세 기관이 50 TB 코호트를 각자 내려받아 사본이 150 TB로 세 배가 되고 외부 전송이 기관마다 반복되며 원본이 v1.1로 갱신되면 사본의 v1.0과 버전이 어긋난다. 오른쪽에서는 데이터 브로커가 S3의 단일 50 TB 원본에 범위와 만료 시각이 있는 임시 토큰을 발급해 세 기관이 같은 리전에서 직접 읽는다. 외부 전송 없이 단일 원본 1벌을 유지하고 모든 접근이 감사 로그에 기록되며 토큰이 만료되면 접근이 끊긴다. 용량과 기관 수는 가상의 예다.

Seven Bridges는 자기 플랫폼에서 계산을 실행한다. 이 회사는 2023년 1월 Pierian, UgenTec과 함께 Velsera로 합쳐졌고 ([Seven Bridges 2023, New Company, Velsera](https://www.sevenbridges.com/press/releases/new-company-velsera-represents-summa-equitys-vision-to-improve-global-health-outcomes/)) Seven Bridges는 Velsera의 제품 이름으로 계속 쓰인다 ([Velsera 2026, Seven Bridges Platform](https://velsera.com/products/seven-bridges-platform/)). 연구자는 자기 S3 버킷을 volume으로 등록한 뒤 필요한 파일을 프로젝트로 가져온다. 가져오기는 버킷의 파일을 가리키는 alias를 프로젝트에 만드는 작업이며 원본 파일은 버킷에 그대로 있다. 계산할 때는 플랫폼이 alias를 통해 버킷의 파일을 읽는다. 버킷의 원본이 바뀌어도 플랫폼이 알아내지 못하므로 분석에 쓰는 동안에는 원본을 고치지 않는다 ([Seven Bridges 2026, Aliases](https://docs.sevenbridges.com/docs/aliases)). 결과는 volume으로 내보낸다. 내보내기는 웹 화면에서 할 수 없고 API나 명령줄 도구로 한다 ([Seven Bridges 2026, Volumes](https://docs.sevenbridges.com/docs/volumes)). 버킷을 연결할 때는 IAM user를 만들고 그 access key를 플랫폼에 등록한다 ([Seven Bridges 2026, AWS S3 Volumes](https://docs.sevenbridges.com/docs/amazon-web-services-simple-storage-service-aws-s3-volumes)). Access key는 지울 때까지 유효하므로 필요한 버킷에만 권한을 주고 프로젝트가 끝나고 결과를 내보낸 뒤 key를 지운다. 파이프라인을 CWL로 작성하면 노트북 컴퓨터에서 만든 것을 플랫폼에서 실행하거나 다른 환경으로 옮길 수 있다 ([Seven Bridges 2017, Seven Bridges on Amazon Web Services](https://www.sevenbridges.com/amazon/)). Nextflow 파이프라인도 지원팀에 기능을 신청하면 실행할 수 있다 ([Seven Bridges 2026, Bring Nextflow apps to the Platform](https://docs.sevenbridges.com/docs/bring-nextflow-apps-to-the-platform)). 미국 국립암연구소의 Cancer Genomics Cloud 시범 사업에서 Seven Bridges는 NIH Trusted Partner로서 TCGA 접근 권한을 확인하는 일도 맡았다 ([Seven Bridges 2017, Seven Bridges on Amazon Web Services](https://www.sevenbridges.com/amazon/)).

Relevance Lab의 Research Gateway는 기관의 전산팀이 여러 연구실에 AWS를 나누어 줄 때 쓴다. 과제마다 AWS 계정을 따로 두어 권한과 자원 사용을 나눈다. 연구자는 AWS Service Catalog로 만든 목록에서 S3 버킷, RStudio, Nextflow 환경을 골라 직접 만든다. 유전체 파이프라인은 nf-core와 GATK에서 고를 수 있고 계산은 AWS Batch나 AWS ParallelCluster로 만든 Slurm 클러스터에서 실행한다. 과제의 공용 파일은 S3에 두고 사용량 추적과 한도 관리는 AWS Budgets로 과제, 연구자, 파이프라인별로 집계한다. 설정한 한도에 이르면 과제의 자원을 멈추거나 종료할 수 있다 ([AWS 2022, Accelerating Genomics and High Performance Computing on AWS with Relevance Lab Research Gateway Solution](https://aws.amazon.com/blogs/apn/accelerating-genomics-and-high-performance-computing-on-aws-with-relevance-lab-research-gateway-solution/)). AWS Marketplace에서 구독해 도입할 수 있으며 기관 조건에 맞는 이용 방식은 제품 안내 페이지에서 확인한다. Relevance Lab이 운영하는 SaaS로 쓰거나 기관의 AWS 환경에 직접 설치할 수 있다 ([AWS Marketplace 2026, RLCatalyst Research Gateway](https://aws.amazon.com/marketplace/pp/prodview-m62pzs2sjsqpi)).

![그림 22-2. 데이터와 계산이 있는 계정](../assets/figures/ch22_fig02_data-brokers_v2.png)

**그림 22-2. 데이터와 계산이 있는 계정.** (a) Basepair는 고객이 만든 IAM Role의 임시 자격 증명으로 고객 계정의 S3와 HealthOmics를 쓴다. (b) Seven Bridges는 고객 버킷의 파일을 가리키는 alias를 프로젝트에 만들고 플랫폼에서 계산한 뒤 결과를 버킷으로 내보낸다. (c) Research Gateway는 과제마다 AWS 계정을 나누고 연구자가 목록에서 고른 자원을 그 계정에 만들며 사용량 한도를 확인한다. 과제 이름, 과제별 자원, 한도 막대의 길이는 가상의 예다.

---

## AWS Marketplace와 private offer

AWS Marketplace는 다른 회사의 소프트웨어, 데이터, 서비스를 찾아 구독하고 배포하는 온라인 카탈로그다. 구독 계약과 배포 관리를 AWS 계정 안에서 통합해 처리할 수 있다 ([AWS 2026, What is AWS Marketplace?](https://docs.aws.amazon.com/marketplace/latest/buyerguide/what-is-marketplace.html)). 제품에는 자기 계정에서 실행하는 Amazon Machine Image(AMI)와 컨테이너도 있고 판매자가 운영하는 SaaS도 있다. SaaS는 AWS Marketplace에서 구독한 뒤 판매자의 환경에 접속해 쓴다 ([AWS 2026, SaaS products through AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-saas-products.html)). 민감한 유전체 자료를 올릴 계획이라면 제품이 AMI인지 SaaS인지부터 확인한다. Private offer는 구매자와 판매자가 협상한 계약 조건과 사용 범위를 특정 AWS 계정에만 제시하는 맞춤형 제안이다. 구매자가 수락하면 계약이 발효되고 계약 기간이 끝나면 제품 조건에 따라 일반 구독으로 전환되거나 이용이 종료된다 ([AWS 2026, Private offers in AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-private-offers.html)). 연구 과제로 1년 계약을 맺는다면 과제가 끝난 뒤의 연장 조건과 데이터를 내려받을 수 있는 기간을 계약서에 적는다. 이미 AWS 계정을 운영하는 기관은 새 업체를 따로 등록하지 않고 Marketplace 구독으로 도입할 수 있는지 구매 부서에 확인한다.

Helical의 `Bio Foundation Model Platform for In-Silico Labs`는 유전체 foundation model을 SaaS로 제공하는 제품이다. 제품은 세 모듈로 되어 있다. Model Library는 Geneformer, scGPT 같은 single-cell 모델과 mRNA, DNA 모델을 제공한다. Model Personalization은 고객의 데이터에 맞게 모델을 조정하고 In-Silico Experiments는 유전자 교란이나 RNA 설계를 컴퓨터에서 모의 실험한다. 판매자가 적은 용도는 치료 표적 발굴, 바이오마커 탐색, 환자 분류, RNA 설계다. 연간 구독이나 기관 맞춤형 private offer로 계약하며 연결해 쓰는 AWS 인프라는 별도 계정 자원으로 운영한다 ([AWS Marketplace 2026, Bio Foundation Model Platform for In-Silico Labs](https://aws.amazon.com/marketplace/pp/prodview-5jyanvqdackqa)). 제품 페이지에는 데이터가 고객의 환경을 벗어나지 않는다고 적혀 있지만 제공 방식은 SaaS이므로 데이터가 저장되는 계정과 리전을 판매자에게 확인해야 한다. AWS는 판매자가 쓴 설명의 정확성을 보증하지 않으며 이 제품에는 아직 등록된 사용자 평가가 없다. 모델의 성능은 논문과 자기 데이터로 따로 평가한다. Helical은 일부 기능을 [오픈소스 코드](https://github.com/helicalAI/helical)로도 공개했으므로 연구실은 구독하기 전에 작은 데이터로 먼저 시험할 수 있다.

---

## 공개 데이터와 hybrid cloud

공개 데이터는 이미 AWS에서 바로 읽을 수 있는 것이 많다. NIH의 Sequence Read Archive(SRA)에 있는 공개 자료는 2020년 12월부터 AWS Open Data Sponsorship Program을 통해 S3에서 누구나 별도 신청 없이 읽을 수 있게 공개되었다 ([Amazon Science 2020, AWS democratizes access to the largest genomic sequences repository](https://www.amazon.science/latest-news/aws-democratizes-access-to-the-largest-genomic-sequences-repository-nihs-sequence-read-archive)). 이런 데이터는 버킷과 같은 리전에서 계산하면 내려받는 시간을 줄일 수 있다. 접근 방법은 11장과 12장에서 설명한다. 한편 기관 서버를 계속 쓰면서 일부 계산만 AWS로 보내는 연구기관도 있다. 교토대 유전체의학센터는 대규모 저장 시스템을 한꺼번에 AWS로 옮기기 어렵다고 판단해 저장은 기관 서버와 슈퍼컴퓨터에 두었다. 짧은 기간에 많은 계산이 필요한 작업과 계속 켜 두어야 하는 웹과 데이터베이스 서비스는 AWS에서 실행했다 ([Nagasaki et al. 2023, *Human Genome Variation*](https://doi.org/10.1038/s41439-023-00231-2)). **표22-1**의 hybrid cloud가 이런 구성이다.

교토대 센터는 기관 서버, 교토대와 도쿄대의 슈퍼컴퓨터, 학술 클라우드 mdx, AWS를 학술망 SINET으로 연결했다. 여기서 11,238명의 전장 유전체를 모아 변이를 함께 판정하는 joint genotyping을 실행했다. 유전체를 3,169개 구간으로 나누면 구간마다 따로 계산할 수 있지만 구간 하나의 데이터베이스가 파일 4,506~9,314개로 되어 있다. 모든 작업이 한 파일시스템을 쓰면 약 3,000만 개의 파일에 한꺼번에 접근하게 된다. 교토대 슈퍼컴퓨터에서는 초당 파일 접근이 200,000회를 초과해 관리자가 50,000회 미만으로 제한했고 그곳의 작업은 다른 시스템으로 옮겼다. 도쿄대 슈퍼컴퓨터는 작업 시간이 이틀로 제한되어 이 단계에 쓰지 못했다. AWS로 보낸 구간은 기관 서버에서 파일을 압축해 하나로 묶고 EC2 인스턴스마다 붙인 EBS에서 풀어 계산했다(**그림22-3a**). 인스턴스가 서로 다른 디스크를 쓰므로 동시에 실행하는 작업을 늘려도 파일 접근이 한곳에 몰리지 않는다. 센터는 AWS에서 `r5.large` Spot 인스턴스를 최대 320대까지 써서 3,169개 가운데 2,371개 구간을 처리했다(**그림22-3b**). 구간당 평균 시간은 기관 서버에서 307시간, mdx에서 95시간, AWS에서 19시간이었다. 기관 서버와 mdx에서는 파일 접근이 몰리지 않도록 동시에 실행하는 작업 수를 제한했는데도 구간 하나에 걸린 시간이 더 길었다. Spot 인스턴스가 중단되면 이미 계산한 부분을 건너뛰고 이어서 계산하도록 스크립트를 만들었고 2,371개 가운데 968개 구간이 한 번 이상 다시 시작했다 ([Nagasaki et al. 2023, *Human Genome Variation*](https://doi.org/10.1038/s41439-023-00231-2)). 같은 분석을 여러 시스템에서 실행하려고 프로그램은 Singularity 컨테이너로 고정했다. AWS에서도 기관 서버와 같은 Slurm을 써서 파이프라인을 거의 고치지 않고 옮겼다.

![그림 22-3. 교토대의 joint genotyping 작업 분배](../assets/figures/ch22_fig03_hybrid-cloud_v2.png)

**그림 22-3. 교토대의 joint genotyping 작업 분배.** (a) 구간별 데이터베이스를 기관 서버에서 파일 하나로 압축해 AWS로 보낸다. EC2 인스턴스는 맡은 구간의 파일을 자기 EBS에서 풀어 계산하고 결과를 기관 서버로 보낸다. 구간은 세 개만 그렸다. (b) 시스템마다 처리한 구간 수와 구간당 평균 시간. 세 시스템의 합은 3,169개다. 자료는 Nagasaki et al. 2023의 표 2에서 가져왔다.

---

## 연구실의 도입 기준

연구실은 가장 느린 단계부터 찾는다. 작업 로그에서 대기 시간, 파일 전송 시간, 계산 시간을 따로 재면 어느 사례를 참고할지 정할 수 있다. 대기 시간이 길고 Nextflow, WDL, CWL로 쓴 파이프라인이 있다면 AWS Batch나 HealthOmics에서 샘플 몇 개를 먼저 실행한다. 파일 전송이 오래 걸린다면 FSx for Lustre를 쓰거나 교토대처럼 파일을 묶어 인스턴스의 디스크로 옮기는 방법을 시험한다. 파이프라인을 관리할 사람이 없고 표준 분석을 되풀이한다면 data broker의 시험판을 같은 샘플로 써 본다. 이때 플랫폼 도입과 유지에 드는 운영 인력, 데이터 이동 방식, 파이프라인 이식성을 함께 비교한다. Takeda나 Nkarta처럼 기업이 발표한 수치는 각 회사의 사내 클러스터와 전담 인력 구조를 기준으로 한 값이라 환경이 다른 연구실에 그대로 적용하기 어렵다. 연구실의 대표 샘플로 처리 시간과 운영 난이도를 직접 재어 판단한다. 데이터가 기관 서버에 있고 옮기기 어렵다면 전체를 이전하지 않고 한 단계만 AWS에서 실행하는 구성도 있다.

플랫폼을 도입하기 전에는 계약서와 설정 화면에서 몇 가지를 확인한다. 데이터가 저장되는 계정과 리전, 계산이 실행되는 계정, 플랫폼이 받는 권한을 적는다. 권한은 임시 자격 증명을 쓰는 IAM Role인지 오래 유효한 access key인지 구분한다. 실행한 파이프라인의 버전, 입력값, 로그를 파일로 내려받을 수 있는지도 시험한다. 과제별 자원 한도를 정하는 기능과 공동 연구자마다 권한을 다르게 주는 기능도 본다. 플랫폼을 운영하는 회사가 바뀌거나 제품이 중단될 때도 대비한다. Seven Bridges는 다른 두 회사와 함께 Velsera로 합쳐졌고 지금은 Velsera의 제품 이름으로 쓰인다. AWS가 만든 연구용 웹 포털인 Research and Engineering Studio on AWS는 2026.09 버전을 끝으로 개발을 마치고 2027년 9월 30일까지만 지원된다 ([AWS 2026, Research and Engineering Studio on AWS](https://aws.amazon.com/hpc/res/)). 워크플로를 Nextflow, WDL, CWL로 작성하고 컨테이너 이미지와 원본 데이터를 연구실 계정에 두면 플랫폼을 바꾸어도 같은 분석을 다시 실행할 수 있다. 계약하기 전에 샘플 하나를 플랫폼 밖에서 다시 분석해 결과가 같은지 확인한다. 연구실에서 처음 갖출 AWS 구성은 20장에서, 대규모 스토리지 계층화와 자원 낭비 진단은 23장에서 설명한다.
