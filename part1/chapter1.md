# 1장. 오믹스 연구에서 AWS를 쓰는 이유

시퀀싱 센터에서 사람 전장유전체 시퀀싱(whole-genome sequencing, WGS) 자료 24명분이 한꺼번에 도착했다고 하자. 평균 깊이가 약 30배인 WGS는 원시 데이터, 리드와 품질 점수를 담은 FASTQ, 정렬 결과(BAM), variant calling의 중간 파일(gVCF)을 모두 합치면 시퀀싱 기술에 따라 한 명에 약 200~900 GB다 ([Al Ali et al. 2022, bioRxiv](https://doi.org/10.1101/2022.12.21.521516)). 24명이면 Illumina 숏리드로는 약 5 TB이고 원시 신호까지 보관하는 나노포어 롱리드로는 20 TB를 넘는다. 계산도 오래 걸린다. 교토대학 유전체의학센터가 11,238명의 WGS를 분석한 연구에서는 작업 하나에 20~56코어를 썼는데도 한 명의 리드를 정렬하는 작업은 계산 시스템에 따라 중앙값이 약 9~12시간이었고 variant calling 작업은 약 19시간이었다 ([Nagasaki et al. 2023, Human Genome Variation](https://doi.org/10.1038/s41439-023-00231-2)). 연구실에 서버가 4대 있고 한 대가 한 명씩 처리한다면 24명을 여섯 번에 나누어 실행해야 한다. 그동안 같은 서버를 쓰던 RNA-seq과 single-cell 분석은 순서를 기다린다. 디스크에는 지워도 되는지 확인하지 못한 중간 파일이 쌓이고 분석이 모두 끝난 뒤에는 서버가 몇 주씩 비기도 한다. AWS(Amazon Web Services)에서는 저장 공간과 서버를 필요한 만큼 빌리고 작업이 끝나면 서버를 반납한다. 대신 연구실은 데이터를 둘 위치와 접근 권한을 직접 정하고 작업이 끝난 자원을 제때 정리하며 실행 기록까지 관리한다.

---

## 데이터가 있는 곳에서 실행하는 계산

공개 데이터를 쓰는 연구에서도 용량이 문제가 된다. NCBI의 공개 시퀀싱 저장소인 SRA(Sequence Read Archive)에는 2019년에 이미 36 PB의 데이터가 있었다 ([Tanjo et al. 2020, Journal of Human Genetics](https://doi.org/10.1038/s10038-020-00862-1)). 이 가운데 10 TB만 골라 내려받아도 1 Gbps 회선을 전부 쓸 때 약 22시간이 걸리고 받은 파일을 저장할 디스크도 있어야 한다. 같은 데이터를 쓰는 연구실이 저마다 내려받으면 연구실 수만큼 사본이 생긴다. 공개 변이 데이터베이스인 gnomAD는 2020년 10월부터 데이터를 AWS, Microsoft Azure, Google Cloud에 공개 접근으로 제공하면서 연구자가 클라우드에 개인 사본을 따로 두지 않아도 된다고 안내했다 ([gnomAD 2020, Open access to gnomAD data on multiple cloud providers](https://gnomad.broadinstitute.org/news/2020-10-open-access-to-gnomad-data-on-multiple-cloud-providers/)). SRA도 공개 데이터와 승인을 받아야 쓸 수 있는 사람 유전체 데이터를 AWS와 Google Cloud에서 바로 읽고 계산할 수 있게 한다 ([NCBI 2022, SRA in the Cloud](https://www.ncbi.nlm.nih.gov/sra/docs/sra-cloud/)). 데이터가 저장된 클라우드에 서버를 켜고 그곳에서 계산하는 방식을 `bring compute to data`라고 부른다. 연구자는 먼저 샘플과 파일의 정보를 적은 메타데이터를 질의해 필요한 파일의 경로를 찾고 데이터와 같은 리전(region, AWS가 데이터센터를 운영하는 지역 단위)에 서버를 켠 뒤 파일을 읽어 계산하고 결과만 저장한다. AWS의 객체 저장 서비스인 Amazon S3(Simple Storage Service)와 같은 리전에 계산 서버를 두면 AWS 내부 고속 네트워크로 데이터를 직접 읽어 전송 지연과 대역폭 병목을 줄인다 ([AWS 2026, Regions and Zones](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)). 다른 리전이나 AWS 밖으로 대용량 유전체 파일을 옮기면 전송 시간이 길어지고 사본 관리도 복잡해지므로 서버를 켜기 전에 데이터가 어느 리전에 있는지 확인한다. S3에서 gnomAD를 직접 읽는 방법은 11장, SRA와 AWS Open Data의 공개 데이터를 찾고 가져오는 방법은 12장에서 설명한다.

---

## 고정된 서버와 필요할 때 켜는 서버

온프레미스(on-premises) 서버는 연구실이나 기관이 사서 직접 운영하는 계산 장비다. 서버를 살 때 용량이 정해지므로 샘플이 적은 달에는 서버가 비고 많은 달에는 샘플이 기다린다. **그림1-1**은 1년 동안 샘플 760개가 들어올 때 두 방식을 비교한 가상의 예이며 서버 한 대가 한 달에 20개를 처리한다고 가정했다. 서버가 4대인 연구실은 한 달에 80개까지 처리한다. 4월에 240개가 들어오자 160개가 다음 달로 밀렸고 그 뒤에 들어온 샘플도 차례로 밀려 7월에야 기다리는 샘플이 없어졌다. 9월에 200개가 들어온 뒤에도 샘플이 밀려 12월이 되어서야 모두 처리했다. 반대로 1월, 2월, 3월, 8월에는 서버 4대 가운데 2~3대를 쓰지 않았다. AWS에서는 Amazon EC2(Elastic Compute Cloud)로 가상 서버를 필요한 수만큼 켜며 이렇게 켠 가상 서버 하나를 인스턴스(instance)라고 부른다. 같은 샘플을 처리하려고 4월에는 12대, 9월에는 10대를 켜고 나머지 달에는 1~3대만 켜면 다음 달로 밀리는 샘플이 없다. 서버 한 대를 한 달 쓴 양을 1로 세면 1년 동안 샘플 처리에 쓴 양은 두 방식 모두 38이다.

![그림 1-1. 고정된 서버와 필요할 때 켜는 서버](../assets/figures/ch01_fig01_fixed-elastic-capacity_v2.png)

**그림 1-1. 고정된 서버와 필요할 때 켜는 서버.** 가상의 예이며 서버 한 대가 한 달에 샘플 20개를 처리한다고 가정했다. (a) 달마다 들어온 샘플 수. (b) 서버 4대를 갖춘 연구실의 가동 서버와 빈 서버, 월말까지 처리하지 못한 샘플 수. (c) AWS에서 달마다 켠 EC2 인스턴스 수. 파일 하나는 샘플 20개다. 회색 파일은 그달에 들어온 샘플, 주황색 파일은 다음 달로 밀린 샘플이다. 초록색은 샘플을 처리하는 서버, 흰색은 빈 서버다.

애니메이션 1-1은 샘플 24개가 같은 날 도착한 경우를 시간 순서로 보여 준다. 서버 한 대가 샘플 하나를 처리하는 데 1.5일이 걸린다고 가정했다. 서버가 4대면 샘플을 4개씩 여섯 번 처리하므로 9일이 걸리고 AWS에서 인스턴스 24대를 함께 켜면 1.5일에 끝난다. 샘플을 처리한 시간을 서버마다 더하면 두 경우 모두 864시간이다. EC2 온디맨드(On-Demand) 인스턴스는 필요한 시점에 바로 할당받아 실행 시간만큼 점유하며 Linux 환경에서는 초 단위로 가동 시간을 집계한다 ([AWS 2026, Purchasing On-Demand Instances for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-on-demand-instances.html)). 같은 종류의 인스턴스라면 4대로 9일 동안 실행할 때와 24대로 1.5일 동안 실행할 때의 총 인스턴스 가동 시간은 864시간으로 같다. 이 계산은 샘플을 서로 독립적으로 처리하는 단계에만 적용된다. 여러 사람의 변이를 함께 판정하는 joint genotyping은 데이터를 유전체 구간으로 나누어야 여러 서버에서 동시에 실행할 수 있다. 인스턴스를 실행 상태로 방치하면 계산을 하지 않아도 계정의 vCPU 한도와 자원을 계속 점유하므로 작업이 끝나면 곧바로 종료한다 ([AWS 2026, Amazon EC2 instance state changes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)).

<iframe src="../assets/animations/ch01-elastic-servers.html" title="샘플 24개를 연구실 서버 4대와 AWS 인스턴스 24대로 처리하는 과정" loading="lazy" style="display:block;width:100%;height:513px;margin:1.5em 0 1em;border:0">

![샘플 24개를 연구실 서버 4대와 AWS 인스턴스 24대로 처리하는 과정](../assets/animations/ch01-elastic-servers.png)

</iframe>

**애니메이션 1-1. 샘플 24개를 처리하는 데 걸리는 시간.** 연구실 서버 4대는 9일, AWS 인스턴스 24대는 1.5일이 걸린다. 샘플 하나의 처리 시간을 1.5일로 가정한 가상의 예이며 인스턴스를 켜고 데이터를 옮기는 시간은 넣지 않았다. 파일 하나는 샘플 하나이고 체크 표시는 처리가 끝난 샘플이다. 파란색은 연구실, 청록색은 AWS를 나타내며 점선 상자는 종료한 인스턴스다. 재생할 때 서버 안에서 늘어나는 노란색은 처리가 진행된 정도다.

AWS에서 켤 수 있는 서버 수에도 한도가 있다. AWS는 계정마다 리전별로 동시에 실행할 수 있는 vCPU(인스턴스에 할당된 가상 CPU) 수의 한도(quota)를 두고 이를 넘는 요청은 실패한다 ([AWS 2026, Amazon EC2 service quotas](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-resource-limits.html)). 일반 인스턴스의 기본 한도는 5 vCPU이므로 첫 분석 전에 계정의 한도를 확인하고 모자라면 증설을 신청한다 ([AWS 2026, Purchasing On-Demand Instances for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-on-demand-instances.html)). 한도를 관리하는 방법은 8장에서 설명한다. **표1-1**에 두 방식을 자원 할당, 용량 확장, 관리 책임의 차이로 비교했으며 관리의 구분은 AWS의 공동 책임 모델을 따랐다 ([AWS 2026, Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)). 매주 비슷한 수의 샘플을 처리해 서버가 거의 비지 않는 연구실에는 온프레미스 서버가 알맞을 수 있다. 대학이나 연구소가 운영하는 공용 클러스터를 쓸 수 있으면 기존 기관 설비를 바로 활용할 수 있지만 CPU 수와 저장량과 실행 시간이 제한되고 프로그램을 마음대로 설치하지 못할 수 있다 ([Data Carpentry 2026, Cloud Genomics](https://datacarpentry.github.io/cloud-genomics/aio.html)). 두 방식을 함께 쓰는 연구도 있다. 앞에서 든 교토대학의 11,238명 WGS 분석은 자체 서버, 슈퍼컴퓨터, 학술 클라우드, AWS에 작업을 나누었다. 기존 자체 시스템에 일상 작업을 먼저 배정했고 대규모 병렬 처리가 필요한 joint genotyping은 유전체를 나눈 3,169개 구간 가운데 2,371개를 AWS에서 처리했다. 이 센터는 대규모 장기 데이터 저장소는 자체 시설에 두고 계산이 몰리는 구간만 상용 클라우드로 확장하는 혼합 운영을 택했다 ([Nagasaki et al. 2023, Human Genome Variation](https://doi.org/10.1038/s41439-023-00231-2)).

**표 1-1. 온프레미스 서버와 AWS의 비교.**

| 항목 | 온프레미스 서버 | AWS |
|---|---|---|
| 자원 확보 방식 | 장비를 미리 구입해 설치하고 전력과 시설을 상시 유지한다 | 필요한 시점에 인스턴스와 저장 공간을 할당받아 사용한다 |
| 용량을 늘리는 방법 | 장비를 추가로 구입해 설치한다 | 한도 안에서 인스턴스를 더 켜고 한도를 넘으면 증설을 신청한다 |
| 계산이 없는 기간 | 빈 서버의 고정 설비와 유휴 자원이 그대로 유지된다 | 인스턴스를 종료하면 계산 점유가 해제되고 S3와 유지한 EBS 볼륨(인스턴스에 연결한 디스크)만 보관된다 |
| 공개 데이터 | 대개 내려받아 저장한 뒤 읽는다 | AWS에 공개된 데이터는 S3에서 바로 읽는다 |
| 관리 | 하드웨어, 운영체제, 데이터, 권한을 모두 맡는다 | 하드웨어는 AWS가 맡고 인스턴스의 운영체제와 데이터와 권한은 사용자가 맡는다 |
| 알맞은 작업 | 일 년 내내 양이 비슷한 분석, 기관 밖에 둘 수 없는 데이터 | 특정 시기에 몰리는 분석, 독립된 작업 수백 개의 동시 실행 |

---

## 저장과 계산의 분리, 데이터와 실행 기록의 공유

연구실 서버 한 대로 분석하면 입력 파일과 결과를 그 서버의 디스크에 함께 두기 쉽다. AWS에서는 인스턴스를 종료한 뒤에도 데이터를 써야 하므로 오래 보관할 데이터와 계산에 쓰는 디스크를 나눈다. FASTQ, CRAM(BAM을 참조 유전체에 맞추어 더 압축한 형식), 변이를 적은 VCF, 참조 유전체, 결과 표는 Amazon S3에 둔다. S3는 파일을 객체(object)로 저장하고 버킷(bucket) 이름과 키(key)로 찾으며 여러 인스턴스와 AWS 서비스가 같은 객체를 읽을 수 있다. 정렬 프로그램이 쓰는 임시 파일처럼 계산하는 동안에만 필요한 파일은 Amazon EBS(Elastic Block Store)에 둔다. EBS는 인스턴스에 디스크로 연결하는 저장소다. 미국 국립보건원(NIH)의 클라우드 안내서도 데이터를 S3에 보관하고 분석할 파일만 인스턴스로 복사하고 결과를 다시 S3로 보내라고 권한다 ([NIH Cloud Lab 2026, AWS Jumpstart](https://cloud.nih.gov/resources/cloudlab/aws-jumpstart/)). 데이터를 S3에 두면 단계마다 다른 인스턴스를 고를 수 있다. 정렬에는 CPU가 많은 인스턴스를 쓰고 메모리가 모자라 실패한 단계는 메모리가 더 큰 인스턴스에서 같은 입력으로 다시 실행한다. S3와 EBS의 차이는 2장과 4장, 인스턴스를 고르는 기준은 3장, EBS를 연결하고 관리하는 방법은 6장에서 설명한다.

공동 연구자에게 S3의 읽기 권한을 주면 파일을 복사해 보내지 않아도 같은 입력으로 분석할 수 있다. 인스턴스와 서비스의 접근 권한은 IAM(Identity and Access Management) Role로 관리한다. IAM Role은 허용할 동작을 정해 둔 역할이며 이 역할을 받은 인스턴스나 서비스는 일정 시간 동안만 유효한 자격 증명을 쓴다. 입력이 같아도 프로그램 버전이 다르면 결과가 달라질 수 있으므로 프로그램과 라이브러리를 컨테이너(container) 이미지 하나로 묶어 함께 쓴다. 이미지를 `latest` 같은 태그로 부르면 시간이 지나 다른 버전을 받을 수 있어서 버전 태그나 이미지 ID를 정확히 적어야 한다 ([Tanjo et al. 2020, Journal of Human Genetics](https://doi.org/10.1038/s10038-020-00862-1)). 분석 단계와 입력과 출력을 Nextflow, WDL, CWL 같은 워크플로(workflow) 언어를 써서 적으면 같은 분석을 다른 시스템에서 다시 실행하기 쉽다. AWS CloudTrail은 계정에서 누가 언제 어떤 자원을 만들거나 바꾸었는지 기록하며 최근 90일의 기록은 따로 설정하지 않아도 볼 수 있다. S3 객체를 누가 읽었는지는 기본으로 기록되지 않으므로 필요하면 데이터 이벤트(data event) 기록을 켜야 한다 ([AWS 2026, AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html); [AWS 2026, Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)). 분석에 쓴 입력 목록, 참조 유전체 버전, 매개변수, 컨테이너 버전은 연구실이 파일로 저장해야 한다. 이 기록을 만드는 방법은 10장과 19장에서 설명한다.

---

## 분석 단계별 AWS 서비스

**그림1-2**는 시퀀싱 센터에서 받은 WGS 파일을 변이 테이블로 만들고 해석할 때 쓰는 AWS 서비스를 나타낸다. AWS DataSync가 시퀀싱 센터나 병원의 저장소에서 S3로 FASTQ를 옮긴다. EC2 인스턴스는 FASTQ를 읽어 참조 유전체에 정렬하고 CRAM을 만든 뒤 variant calling으로 VCF를 만든다. 샘플이 많으면 AWS Batch에 샘플마다 작업을 하나씩 등록하고 Batch가 작업 수에 맞추어 인스턴스를 켜고 끈다 ([AWS 2026, What is AWS Batch](https://docs.aws.amazon.com/batch/latest/userguide/what-is-batch.html)). AWS HealthOmics는 Nextflow, WDL, CWL로 쓴 워크플로를 받아 필요한 서버를 준비해 실행한다 ([AWS 2026, What is AWS HealthOmics](https://docs.aws.amazon.com/omics/latest/dev/what-is-healthomics.html)). 여러 사람의 변이를 합쳐 분석하는 코호트(cohort, 함께 분석하는 사람들의 집단) 분석에는 Amazon EMR을 쓸 수 있으며 EMR은 Apache Spark로 계산을 여러 서버에 나눈다. 이때 변이가 없는 샘플과 읽힌 리드가 없는 샘플을 구분하려면 변이가 없는 구간의 정보까지 적은 gVCF로 joint genotyping을 한다 ([Google 2023, DeepVariant gVCF support](https://github.com/google/deepvariant/blob/r1.6/docs/deepvariant-gvcf-support.md)). 변이를 행과 열이 있는 테이블로 바꾸어 S3에 저장하면 Amazon Athena에서 SQL로 질의하고 AWS Quick(옛 Amazon QuickSight)에서 그래프로 그릴 수 있다. Amazon SageMaker AI로는 이 데이터를 써서 머신러닝 모델을 학습하고 Amazon Bedrock으로는 Claude처럼 많은 데이터로 미리 학습한 범용 모델(foundation model)을 호출해 변이를 해석할 때 참고할 답변을 받는다. 정렬, variant calling, 코호트 계산은 S3에서 입력을 읽고 S3에 결과를 쓰므로 한 단계의 서비스를 바꾸어도 다른 단계의 파일은 그대로 쓸 수 있다. 각 서비스가 S3의 어느 경로를 읽고 쓸 수 있는지는 IAM Role로 정한다.

![그림 1-2. WGS 분석 단계와 AWS 서비스](../assets/figures/ch01_fig02_services-by-step_v2.png)

**그림 1-2. WGS 분석 단계와 AWS 서비스.** 시퀀싱 센터의 FASTQ가 DataSync를 거쳐 S3에 들어온다. S3 상자의 네 칸은 왼쪽부터 FASTQ의 리드, 참조 유전체에 정렬한 리드(CRAM), 변이를 한 줄씩 적은 VCF, 여러 샘플의 변이를 합친 테이블이다. 겹친 카드는 샘플마다 하나씩 있는 VCF를 뜻한다. EC2, Batch, HealthOmics는 정렬과 variant calling을 실행하는 세 가지 방법이며 하나를 고른다. 어느 방법이든 FASTQ를 읽어 CRAM을 쓰고 CRAM을 읽어 VCF를 쓴다. 아래 상자의 서비스는 테이블의 데이터를 읽거나 요청에 담아 받는다. 그 옆의 막대그래프, 신경망, 문서는 각 서비스에서 얻는 결과의 예다. IAM Role의 점선은 접근 권한을 뜻하고 다른 서비스에도 Role이 필요하다. EC2와 EBS 사이의 선은 디스크 연결이다. FASTQ의 회색 막대는 염기마다의 품질 점수이며 높을수록 정확하다. CRAM 칸의 화살표 모양은 리드와 그 방향이다. 참조 유전체는 비교하려고 함께 그렸고 분홍색은 참조 유전체와 다른 염기다. VCF의 REF는 참조 염기, ALT는 변이 염기, GT는 genotype이다. 테이블은 이해를 돕기 위해 변이를 행, 샘플을 열로 나타낸 행렬이며 색은 샘플이 가진 변이 allele의 수(연한 파란색 1개, 남색 2개, 흰색은 없거나 기록되지 않음)다. 염기 서열과 genotype은 가상의 예다.

같은 일을 여러 서비스로 할 수 있을 때는 사용자가 어디까지 관리할지에 따라 고른다. FASTQ에서 VCF를 만드는 계산은 EC2, Batch, HealthOmics에서 모두 할 수 있다. EC2에서는 인스턴스를 켜고 프로그램을 설치하고 작업이 끝나면 종료하는 일을 모두 사용자가 한다. Batch에서는 컨테이너 이미지와 작업에 필요한 vCPU와 메모리를 적고 인스턴스를 켜고 끄는 일은 Batch에 맡긴다. HealthOmics에서는 컨테이너 이미지와 작업별 CPU와 메모리를 적은 워크플로 정의, 입력 파일의 경로를 준비하면 서버를 켜고 작업을 순서대로 실행하는 일을 서비스가 맡는다. HealthOmics는 오믹스 데이터를 위해 만든 서비스이고 **표1-2**의 나머지는 다른 분야에서도 쓰는 범용 서비스다. 기관 클러스터에서 쓰던 Slurm(작업의 순서와 자원을 관리하는 프로그램) 스크립트를 조금만 고쳐 쓰려면 AWS ParallelCluster로 Slurm 클러스터를 만든다. ParallelCluster의 공식 문서는 고성능 컴퓨팅(high-performance computing, HPC)과 AI 작업에 AWS가 Slurm을 관리해 주는 AWS Parallel Computing Service를 권한다 ([AWS 2026, What is AWS ParallelCluster](https://docs.aws.amazon.com/parallelcluster/latest/ug/what-is-aws-parallelcluster.html)). 컨테이너를 여러 서버에서 운영하는 도구인 Kubernetes를 이미 쓰는 기관은 Amazon EKS를 고를 수 있다. 처음에는 S3, EC2, EBS, IAM Role로 샘플 하나를 끝까지 분석하고 샘플이 늘면 Batch나 HealthOmics를 쓴다. **표1-2**에 각 서비스가 하는 일과 다루는 장을 적었다.

**표 1-2. 분석 단계별 AWS 서비스와 다루는 장.**

| 분석 단계 | 서비스 | 하는 일 | 다루는 장 |
|---|---|---|---|
| 데이터 반입 | AWS DataSync | 시퀀싱 센터, 병원, 다른 클라우드의 파일을 S3로 옮긴다 | 12장 |
| 저장 | Amazon S3 | 원본과 결과를 보관하고 거의 읽지 않는 파일은 장기 보관용 S3 Glacier 스토리지 클래스에 둔다 | 2장, 11장 |
| 작업 디스크 | Amazon EBS | 인스턴스의 운영체제와 임시 파일을 저장한다 | 4장, 6장 |
| 권한 | IAM Role | 인스턴스와 서비스가 읽고 쓸 수 있는 범위를 정한다 | 5장, 19장 |
| 서버 한 대의 계산 | Amazon EC2 | 원하는 사양의 가상 서버를 켠다 | 3장, 6장 |
| 많은 작업의 실행 | AWS Batch | 작업 수에 맞추어 서버를 늘리고 줄인다 | 7장, 8장 |
| 클러스터 운영 | AWS ParallelCluster, Amazon EKS | Slurm 클러스터와 Kubernetes 클러스터를 만든다 | 7장 |
| 워크플로 실행 | AWS HealthOmics | Nextflow, WDL, CWL로 쓴 오믹스 워크플로를 실행한다 | 10장 |
| 코호트 계산 | Amazon EMR | Spark로 계산을 여러 서버에 나눈다 | 9장 |
| 질의와 그래프 | Amazon Athena, AWS Quick | S3의 테이블을 SQL로 질의하고 결과를 그래프로 그린다 | 12장, 18장 |
| 머신러닝 | Amazon SageMaker AI | 모델을 학습하고 배포한다 | 15장 |
| 생성형 AI | Amazon Bedrock | foundation model을 호출한다 | 17장, 21장 |
| 코드 작성 | Kiro | AI 기능이 있는 개발 환경에서 분석 코드를 쓰고 고친다 | 17장 |

---

## 첫 분석의 구성과 자원 관리

클라우드에서 오믹스 분석을 운영할 때는 계산 인스턴스, 블록 디스크, 객체 스토리지, 네트워크 경로의 네 항목으로 자원 점유를 관리한다. EC2 인스턴스는 실행 상태인 동안 계정의 vCPU와 메모리 한도를 점유하며 작업을 마친 뒤 중지(stop)하면 계산 할당은 해제되지만 연결된 EBS 볼륨은 그대로 유지된다 ([AWS 2026, Amazon EC2 instance state changes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)). 인스턴스를 종료(terminate)하면 기본 설정으로 생성된 루트 EBS 볼륨은 함께 삭제되므로 분석 결과와 실행 로그는 종료 전에 반드시 S3로 복사해 둔다 ([AWS 2026, Preserve data when an instance is terminated](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/preserving-volumes-on-termination.html)). 따로 생성해 연결한 추가 EBS 볼륨은 인스턴스 종료 뒤에도 미연결 상태로 버려질 수 있어 작업이 끝나면 삭제하거나 스냅샷으로 정리한다. S3에 보관한 WGS 파일 5 TB를 연구실 서버로 전부 내려받으면 외부 네트워크 회선을 장시간 점유하고 로컬 디스크에도 중복 사본이 쌓인다. 대용량 FASTQ와 CRAM은 같은 리전의 AWS 안에서 바로 처리하고 변이 요약 표나 그래프처럼 용량이 작은 최종 결과만 연구실로 가져오는 원칙을 지킨다. 분석이 끝난 뒤 정리하지 않은 임시 중간 파일과 전송 중 끊긴 multipart upload 조각도 버킷의 실제 저장 공간을 계속 차지한다. 대규모 프로젝트에서 스토리지와 계산 자원이 새는 지점을 진단하고 lifecycle 규칙으로 정리하는 절차는 23장에서, 자원 한도와 권한 거버넌스는 19장과 20장에서 다룬다.

첫 분석을 시작할 때는 S3 버킷 하나, EBS 볼륨을 연결한 EC2 인스턴스 한 대, IAM Role 하나만 준비한다. 버킷에 작은 시험용 FASTQ 한 쌍을 올리고 그 버킷의 입력과 출력 prefix만 읽고 쓸 수 있는 최소 권한 IAM Role을 만든다. 버킷과 같은 리전에 EC2 인스턴스를 켜고 이 Role을 연결한 뒤 FASTQ를 작업 디스크로 복사해 품질 검사와 정렬을 실행한다. 결과 CRAM과 VCF를 S3에 복사해 체크섬과 파일 크기를 확인한 다음 인스턴스를 종료하고 따로 추가한 EBS 볼륨이 있으면 함께 지운다. 이때 입력과 출력의 크기, 단계별 소요 시간, 최대 메모리 사용량, CPU 활용률, 인스턴스 유형을 작업 노트에 기록한다. 이어서 실제 WGS 샘플 한 명을 같은 절차로 처음부터 끝까지 실행해 단일 샘플 기준의 시간, 메모리, 임시 디스크 용량을 실측한다. 실측한 단일 샘플 수치에 전체 코호트 샘플 수를 곱하면 필요한 vCPU 한도, 임시 스토리지 크기, 전체 완료 시간을 미리 가늠할 수 있다. 여러 사람의 변이를 함께 판정하는 joint genotyping 단계는 샘플 수에 따라 메모리와 디스크 사용량이 비선형으로 커지므로 소규모 시험 코호트에서 따로 측정한다. 샘플이 수십 개 이상으로 늘어나 인스턴스를 한 대씩 직접 켜고 끄기 어려워지면 7장과 8장의 AWS Batch나 10장의 AWS HealthOmics로 자동화하고 대규모 코호트 변이 집계에는 9장의 Amazon EMR을 쓴다.
