# 2장. EC2, S3, EBS, IAM Role 이해하기

연구실이 전장유전체 30명의 FASTQ를 받아 AWS에서 정렬(alignment)과 변이 호출을 하려 한다. 파일은 Amazon S3에 저장 공간인 버킷(bucket)을 만들어 올리는데 버킷을 만들 리전부터 정해야 한다. 분석을 시작할 때는 CPU, 메모리, 디스크가 저마다 다른 EC2 서버 가운데 하나를 고른다. BAM을 좌표순으로 정렬(sort)할 때 생기는 임시 파일은 서버에 연결된 디스크에 쓰고 완성된 CRAM과 VCF는 서버를 없앤 뒤에도 읽을 수 있게 S3에 저장한다. 서버가 S3 버킷의 파일을 읽으려면 권한도 필요하다. 분석이 끝난 원본 FASTQ는 더 싼 스토리지 클래스로 옮길 수 있다. 버킷과 서버의 리전이 다르면 파일을 읽을 때마다 전송 요금이 생기고 메모리가 부족한 서버에서는 작업이 중간에 멈춘다. 액세스 키를 스크립트에 적어 두면 그 파일을 얻은 사람이 같은 권한으로 데이터를 읽을 수 있다.

---

## 리전, 가용 영역, 계정

리전(region)은 AWS가 데이터센터를 운영하는 지리적 영역이다. 서울 리전의 코드는 `ap-northeast-2`이고 미국 버지니아 북부 리전의 코드는 `us-east-1`이다. 리전은 서로 격리되어 있으며 한 리전의 자원을 다른 리전으로 자동 복제하지 않는다 ([AWS 2026, Regions and Zones](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)). 가용 영역(Availability Zone, AZ)은 한 리전 안에서 전력과 네트워크를 따로 쓰는 데이터센터 묶음이고 `us-east-1a`처럼 리전 코드 뒤에 글자를 더해 부른다. EC2 서버는 한 가용 영역 안에 만든다. 서버에 연결하는 디스크인 EBS 볼륨도 기본 설정에서는 한 가용 영역에 저장되며 같은 가용 영역의 서버에 연결한다 ([AWS 2026, Amazon EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html)). S3 버킷은 리전을 골라 만들고 `S3 Standard`는 객체를 세 개 이상의 가용 영역에 저장한다 ([AWS 2026, Understanding and managing Amazon S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)). 계정(account)은 이런 자원을 담는 단위다. 자원의 접근 경계와 비용도 계정별로 나뉜다 ([AWS 2026, What is an AWS account?](https://docs.aws.amazon.com/accounts/latest/reference/accounts-welcome.html)).

유전체 파일은 용량이 커서 리전을 잘못 고르면 전송 요금과 시간이 함께 늘어난다. 같은 리전의 S3에서 EC2로 파일을 읽을 때는 데이터 전송 요금이 없다 ([AWS 2026, Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)). 2026년 12월 가격으로 서울 리전의 파일을 `us-east-1`로 보내면 GB당 0.08달러가 들고 인터넷으로 내려받으면 월 100 GB의 무료 사용량을 넘은 뒤 첫 10 TB 구간에서 GB당 0.126달러가 든다 ([AWS 2026, Amazon EC2 On-Demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/)). 샘플 하나의 FASTQ가 100 GB이고 샘플이 30개라면 전체는 3,000 GB이다. 이 파일을 서울에서 `us-east-1`로 한 번 보내는 요금은 240달러이고 분석할 때마다 서울에서 다시 읽으면 매번 240달러가 든다. 버킷을 만들기 전에 입력 데이터가 있는 리전과 계산할 리전을 확인하고 둘을 맞춘다. 공개 데이터를 많이 읽는 분석이라면 그 데이터가 있는 리전에 서버와 결과 버킷을 둔다. 공개 데이터의 리전과 경로는 3장과 4장에서 다룬다.

---

## EC2 인스턴스 이름의 구성

Amazon EC2는 가상 서버를 필요한 크기로 빌려 쓰는 서비스다. 빌린 서버 한 대를 인스턴스(instance)라 하고 인스턴스 유형(instance type)이 프로세서, vCPU 수, 메모리, 디스크, 네트워크의 조합을 정한다. vCPU는 운영체제에 CPU 하나로 보이는 단위이며 표 2-1의 Intel 유형은 물리 코어 하나가 vCPU 두 개이고 Graviton 유형은 코어 하나가 vCPU 하나다. AMD는 유형마다 달라서 `c6a`는 두 개, `m7a`는 하나다. 오믹스 분석에서는 정렬, 변이 호출, QC, 노트북처럼 소프트웨어를 직접 설치해 실행하는 계산에 EC2를 쓴다. 유형의 이름은 시리즈, 세대, 옵션, 크기를 차례로 적은 것이다 ([AWS 2026, Amazon EC2 instance type naming conventions](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-type-names.html)). 그림 2-1a의 `c8gd.8xlarge`에서 `c`는 계산에 맞춘 compute optimized 시리즈이고 `8`은 8세대다. 옵션 `g`는 AWS가 설계한 Graviton 프로세서를, `d`는 서버에 들어 있는 고속 디스크인 NVMe SSD를 가리킨다. 점 뒤의 `8xlarge`는 크기이며 32 vCPU를 뜻하고 `c` 시리즈에서 이 크기의 메모리는 64 GiB다. 시리즈 글자 가운데 `m`은 범용, `r`은 메모리, `i`는 로컬 저장 장치, `f`는 회로를 계산에 맞게 바꿔 쓰는 가속기인 FPGA, `hpc`는 노드 사이 통신이 많은 고성능 계산에 맞춘 유형이다. 시리즈와 세대, 옵션을 합친 `c8gd` 같은 묶음을 인스턴스 패밀리(instance family)라 부른다.

![그림 2-1. EC2 인스턴스 이름과 크기](../assets/figures/ch02_fig01_instance-name.png)

**그림 2-1. EC2 인스턴스 이름과 크기.** (a) `c8gd.8xlarge`의 각 글자가 가리키는 서버의 구성. 시리즈는 vCPU 하나당 메모리를 정하고 크기는 vCPU, 메모리, 로컬 SSD의 양을 정한다. 메모리 막대 하나는 8 GiB이다. (b) 32 vCPU인 `c8g`, `m8g`, `r8g`의 메모리와 시간당 요금. 요금은 2026년 12월 `us-east-1`의 Linux On-Demand 가격이며 On-Demand는 약정 없이 쓴 시간만큼 내는 요금이다.

옵션 글자 `i`는 Intel, `a`는 AMD, `g`는 Graviton 프로세서를 뜻한다. 같은 6세대라도 `c6i`는 Intel Ice Lake, `c6a`는 AMD EPYC, `c6g`는 Graviton2를 쓴다. `c7g`는 Graviton3, `c8g`는 Graviton4, `c9g`는 Graviton5를 쓴다. Graviton은 Arm 구조이므로 Intel과 AMD의 x86 구조에 맞춰 빌드된 프로그램은 그대로 실행할 수 없다. `samtools`, `bcftools`, `bwa`는 Bioconda가 Arm용 `linux-aarch64` 패키지를 배포한다 ([Bioconda 2026, samtools](https://bioconda.github.io/recipes/samtools/README.html); [bcftools](https://bioconda.github.io/recipes/bcftools/README.html); [bwa](https://bioconda.github.io/recipes/bwa/README.html)). 옵션 `n`은 네트워크와 EBS 성능을 높인 유형이고 `z`는 CPU 주파수를 높인 유형이다. 옵션 `e`의 뜻은 시리즈마다 달라서 storage optimized에서는 추가 저장 용량, memory optimized에서는 추가 메모리를 가리킨다. 이름의 첫 글자로 쓰는 `d`는 저장 밀도가 높은 별도의 시리즈이고 옵션의 `d`는 로컬 SSD가 있다는 표시다.

크기에서는 `large`가 2 vCPU, `xlarge`가 4 vCPU이고 `xlarge` 앞에 숫자가 있으면 4에 그 숫자를 곱한 값이 vCPU 수다. `c7g.large`는 2 vCPU와 4 GiB, `c7g.8xlarge`는 32 vCPU와 64 GiB, `c7g.16xlarge`는 64 vCPU와 128 GiB다. vCPU 하나당 메모리는 `c` 2 GiB, `m` 4 GiB, `r` 8 GiB이므로 vCPU 수가 같아도 메모리는 네 배까지 차이가 난다. 그림 2-1b의 세 유형은 모두 32 vCPU이며 메모리는 `c8g.8xlarge` 64 GiB, `m8g.8xlarge` 128 GiB, `r8g.8xlarge` 256 GiB다. 2026년 12월 `us-east-1`의 On-Demand 요금은 시간당 각각 1.28달러, 1.44달러, 1.89달러다. 표 2-1은 여러 세대의 이름을 같은 방법으로 읽은 예다. `metal`이 들어간 크기는 가상화 계층 없이 물리 서버를 그대로 쓰는 유형이다. 새 유형이 계속 추가되므로 인스턴스를 고를 때 공식 목록에서 사양과 제공 리전을 다시 확인한다 ([AWS 2026, Amazon EC2 instance types](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-types.html)).

**표 2-1. 인스턴스 이름과 사양의 예.**

| 이름 | 프로세서 | vCPU / 메모리 | 로컬 NVMe SSD | 특징 |
|---|---|---|---|---|
| `c5.9xlarge` | Intel Xeon Platinum 8124M | 36 / 72 GiB | 없음 | 5세대, 옵션 글자가 없는 Intel 유형 |
| `c6i.8xlarge` | Intel Ice Lake | 32 / 64 GiB | 없음 | 6세대 Intel |
| `c6a.16xlarge` | AMD EPYC 7R13 | 64 / 128 GiB | 없음 | 6세대 AMD |
| `c7gd.8xlarge` | Graviton3 | 32 / 64 GiB | 1 × 1,900 GB | 7세대 Arm, 로컬 SSD |
| `c8g.24xlarge` | Graviton4 | 96 / 192 GiB | 없음 | 8세대 Arm |
| `c8gd.16xlarge` | Graviton4 | 64 / 128 GiB | 2 × 1,900 GB | 8세대 Arm, 로컬 SSD |
| `c9g.8xlarge` | Graviton5 | 32 / 64 GiB | 없음 | 9세대 Arm |
| `m7a.xlarge` | AMD EPYC 9R14 | 4 / 16 GiB | 없음 | 범용 AMD |
| `r7iz.32xlarge` | Intel Sapphire Rapids | 128 / 1,024 GiB | 없음 | 메모리형, 높은 CPU 주파수 |
| `i7ie.6xlarge` | Intel Emerald Rapids | 24 / 192 GiB | 2 × 7,500 GB | 로컬 저장 용량을 늘린 유형 |

---

## 병목에 따른 인스턴스 시리즈

작업을 느리게 하거나 멈추게 하는 자원을 병목이라 한다. 인스턴스는 그 자원을 많이 갖춘 유형으로 고른다. 리드를 기준 유전체에 맞추는 정렬(alignment)과 샘플 단위 변이 호출은 여러 스레드로 나눌 수 있고 CPU를 많이 쓰므로 `c` 시리즈를 먼저 시험한다. 여러 샘플을 합치는 joint genotyping, 큰 annotation 표의 결합, 대규모 유전형 분석 도구인 Hail의 집계처럼 메모리가 먼저 부족해지는 단계에는 `r` 시리즈를 쓴다. BAM의 리드를 좌표순으로 정렬(sort)하는 `samtools sort`는 데이터를 메모리에 모두 담지 못하면 부분별로 정렬한 임시 BAM을 디스크에 쓴다. 메모리 사용량은 스레드마다 `-m`으로 정하며 기본값은 768 MiB다 ([Samtools 2026, samtools-sort](https://www.htslib.org/doc/samtools-sort.html)). 이런 임시 파일을 많이 읽고 쓰는 단계에는 `i` 시리즈나 `c8gd`처럼 로컬 SSD가 있는 유형이 맞는다. `f` 시리즈는 FPGA를 쓰도록 만든 소프트웨어가 있을 때 고르며 DRAGEN은 `f2` 인스턴스에서 실행할 수 있다 ([AWS 2025, Enabling Rapid Genomic and Multiomic Data Analysis with Illumina DRAGEN v4.4 on Amazon EC2 F2 Instances](https://aws.amazon.com/blogs/hpc/enabling-rapid-genomic-and-multiomic-data-analysis-with-illumina-dragen-v4-4-on-amazon-ec2-f2-instances/)). `hpc` 시리즈는 노드끼리 계산 중에 계속 통신하는 작업에 쓰며 샘플마다 따로 실행하는 정렬에는 이런 통신이 필요하지 않다. 표 2-2에 시리즈별로 먼저 시험할 작업을 정리했다.

병목을 모르면 `m8g.xlarge` 같은 작은 범용 인스턴스에서 샘플 하나나 염색체 하나를 먼저 실행한다. 실행하는 동안 `top`으로 CPU와 메모리 사용량을 보고 `iostat`으로 디스크 대기 시간을 본다. CPU 사용률이 계속 100%에 가깝고 메모리가 충분하면 `c` 시리즈에서 vCPU를 늘려 본다. 메모리 부족으로 프로세스가 종료되면 `r` 시리즈로 바꾸거나 한 번에 처리하는 구간을 줄인다. CPU 사용률이 낮고 디스크 대기가 길면 로컬 SSD가 있는 유형을 시험한다. 이때 vCPU만 늘린 큰 인스턴스로 옮기면 디스크 대기는 그대로인데 시간당 요금만 오른다. 2026년 12월 `us-east-1`에서 `c8g.8xlarge`는 시간당 1.28달러, 로컬 SSD가 있는 `c8gd.8xlarge`는 1.57달러로 약 23% 비싸다. 1.28을 1.57로 나누면 약 0.81이므로 실행 시간이 19% 넘게 줄면 `c8gd.8xlarge`의 작업당 요금이 더 낮아진다. 인스턴스를 직접 만들고 끄는 방법은 5장에서, 요금이 더 낮은 Spot Instance는 7장에서 다룬다.

**표 2-2. 인스턴스 시리즈와 먼저 시험할 오믹스 작업.**

| 시리즈 | 특징 | 먼저 시험할 작업 |
|---|---|---|
| `m` | CPU와 메모리가 균형을 이룬다 | 노트북 서버, 소규모 시험 실행 |
| `c` | 메모리에 비해 vCPU가 많다 | 정렬(alignment), 샘플 단위 변이 호출 |
| `r` | vCPU당 메모리가 많다 | joint genotyping, 큰 annotation 표의 결합, Hail 집계 |
| `i`, 옵션 `d` | 로컬 SSD가 있다 | BAM 좌표순 정렬(sort)의 임시 파일, 나누어 처리한 구간별 중간 파일 |
| `f` | FPGA가 있다 | DRAGEN처럼 FPGA를 지원하는 소프트웨어 |
| `hpc` | 노드 사이의 통신이 빠르다 | 여러 노드가 계속 통신하는 병렬 계산 |

---

## S3, EBS, FSx for Lustre의 용도

Amazon EBS는 인스턴스에 연결해 디스크처럼 쓰는 블록 스토리지(block storage)다. 운영체제와 분석 도구를 설치하고 파일시스템을 만들어 작업 파일을 읽고 쓴다 ([AWS 2026, What is Amazon EBS?](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)). 범용 SSD인 `gp3` 볼륨은 저장한 파일의 크기와 관계없이 할당한 용량만큼 요금을 낸다. 옵션에 `d`가 있는 유형과 `i` 시리즈는 물리 서버에 달린 SSD도 쓸 수 있으며 이 저장 공간을 instance store라 한다. Instance store에는 추가 요금이 없지만 ([AWS 2026, Instance store temporary block storage](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html)) 인스턴스를 중지하거나 종료하면 데이터가 지워진다 ([AWS 2026, Data persistence for Amazon EC2 instance store volumes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-store-lifetime.html)). 좌표순 정렬(sort) 중에 생기는 임시 BAM은 다시 만들 수 있으므로 instance store나 EBS에 쓴다. 완성된 BAM과 VCF는 인스턴스를 끄기 전에 S3로 복사한다. 그림 2-2a는 한 서버가 이 저장소들을 함께 쓰는 방식이다. EBS와 instance store의 크기를 정하고 연결하는 방법은 5장에서 다룬다.

Amazon S3는 파일을 객체(object)로 저장하고 키(key)로 찾는 객체 스토리지다. 버킷 이름이 `lab-wgs-raw`이고 키가 `run01/S01_R1.fastq.gz`이면 이 객체의 주소는 `s3://lab-wgs-raw/run01/S01_R1.fastq.gz`이다. 콘솔에 보이는 폴더는 키 앞부분이 같은 객체를 묶어 표시한 것이다 ([AWS 2026, Organizing objects using folders](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-folders.html)). S3의 객체는 특정 서버에 연결되어 있지 않아서 인스턴스를 없앤 뒤에도 유지되고 EC2, Batch, HealthOmics가 같은 객체를 읽을 수 있다. FASTQ, 완성된 CRAM과 VCF, reference, 공유 데이터처럼 오래 보관하거나 여러 작업이 함께 읽는 파일을 S3에 둔다. 파일을 고친 뒤에는 같은 키로 전체 파일을 다시 올리며 버전 관리를 켜지 않은 버킷에서는 새 객체가 이전 객체를 대신한다. `samtools sort`처럼 로컬 파일을 반복해서 읽고 쓰는 프로그램에는 EBS나 instance store의 경로를 준다. S3 버킷을 폴더처럼 연결하는 도구와 그 제약은 11장에서 다룬다.

![그림 2-2. EC2에서 S3, EBS, FSx for Lustre를 쓰는 방식](../assets/figures/ch02_fig02_storage-paths.png)

**그림 2-2. EC2에서 S3, EBS, FSx for Lustre를 쓰는 방식.** (a) 서버 한 대가 S3의 FASTQ를 읽어 기준 유전체에 정렬(alignment)하고 좌표순 정렬(sort)의 임시 BAM은 로컬 SSD인 instance store에 쓴 뒤 완성된 BAM을 S3에 복사한다. 임시 BAM은 부분별로 정렬된 파일이며 마지막에 하나로 합쳐진다. 운영체제와 도구는 EBS에 있다. (b) 여러 서버가 FSx for Lustre의 같은 폴더를 읽고 쓰며 파일시스템은 연결된 S3 버킷에서 입력을 가져오고 결과를 내보낸다. 버킷과 파일 이름은 가상의 예다.

FSx for Lustre는 여러 서버가 같은 폴더를 동시에 빠르게 읽고 쓰게 하는 공유 파일시스템이다. 리눅스 프로그램이 쓰는 POSIX 파일 권한과 경로를 지원하므로 로컬 폴더를 읽는 분석 도구를 고치지 않고 쓸 수 있다. S3 버킷과 연결하면 객체가 파일로 나타나고 바뀐 파일을 다시 S3로 내보낼 수 있다 ([AWS 2026, What is Amazon FSx for Lustre?](https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html)). 그림 2-2b에서는 세 서버가 reference와 샘플 파일이 든 폴더 하나를 함께 쓴다. 유전체 분석에서는 샘플 하나의 데이터가 100 GB를 넘는 일이 많고 약 10 GB인 reference 묶음을 정렬(alignment)과 변이 호출 단계가 함께 읽는다 ([AWS 2020, Using Amazon FSx for Lustre for genomics workflows on AWS](https://aws.amazon.com/blogs/storage/using-amazon-fsx-for-lustre-for-genomics-workflows-on-aws/)). AWS가 이 글에서 소개한 구성은 용도별로 파일시스템 세 개를 만들어 AWS Batch가 시작한 모든 서버에 연결했다. 임시 작업용인 scratch 유형은 데이터를 복제하지 않으므로 파일 서버에 장애가 나면 파일을 잃을 수 있다. 파일시스템은 지울 때까지 요금이 생기므로 결과를 S3로 내보낸 뒤 지운다. 서버 한 대에서 샘플을 하나씩 처리한다면 S3와 로컬 디스크로 충분하다. 표 2-3은 파일별로 먼저 고려할 저장소를 정리한 것이다.

**표 2-3. 유전체 파일별로 먼저 고려할 저장소.**

| 파일 | 저장소 | 이유 |
|---|---|---|
| 원본 FASTQ | S3 | 오래 보관하고 여러 작업이 읽는다 |
| 좌표순 정렬(sort)의 임시 BAM | Instance store 또는 EBS | 짧은 시간에 여러 번 읽고 쓴다 |
| 완성된 BAM, CRAM, VCF | S3 | 서버를 없앤 뒤에도 읽고 공유한다 |
| 운영체제와 분석 도구 | EBS | 인스턴스를 중지해도 유지된다 |
| 여러 서버가 함께 쓰는 작업 폴더 | FSx for Lustre | 같은 파일을 동시에 읽고 쓴다 |

---

## S3 스토리지 클래스와 비용

S3는 객체마다 스토리지 클래스(storage class)를 정할 수 있고 클래스에 따라 저장 요금과 꺼내는 요금이 다르다. 기본 클래스인 `S3 Standard`는 꺼내는 요금과 최소 보관 기간이 없다. `Standard-IA`와 Glacier 계열은 저장 요금이 `S3 Standard`보다 낮고 데이터를 꺼낼 때 GB당 요금을 받는다. 최소 보관 기간은 `Standard-IA` 30일, `Glacier Instant Retrieval`과 `Glacier Flexible Retrieval` 90일, `Glacier Deep Archive` 180일이다. 그보다 일찍 지워도 정해진 기간만큼 저장 요금을 낸다. `Glacier Instant Retrieval`은 바로 읽을 수 있고 `Glacier Flexible Retrieval`과 `Glacier Deep Archive`의 객체는 복원 요청을 보내고 기다린 뒤에 읽는다. `Intelligent-Tiering`은 객체마다 마지막으로 읽은 날을 살펴 30일 동안 읽지 않으면 Infrequent Access, 90일 동안 읽지 않으면 Archive Instant Access 계층으로 옮긴다. 객체를 다시 읽으면 Frequent Access 계층으로 돌아오며 꺼내는 요금은 없고 객체 1,000개당 월 0.0025달러의 관리 요금을 낸다. 표 2-4에 클래스별 제한과 요금을 정리했다 ([AWS 2026, Understanding and managing Amazon S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html); [AWS 2026, Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)).

**표 2-4. S3 스토리지 클래스의 제한과 요금.** 2026년 12월 `us-east-1`의 가격이며 요청 요금은 뺐다. 저장 요금은 GB당 월 요금이고 0.023달러는 첫 50 TB 구간의 값이다. `Intelligent-Tiering`의 관리 요금도 뺐다. Glacier의 꺼내는 요금과 시간은 복원 방식 Expedited, Standard, Bulk 가운데 Standard를 기준으로 했다. 한 가용 영역에만 저장하는 One Zone 계열은 뺐다.

| 클래스 | 저장 요금 | 꺼내는 요금(GB당) | 최소 보관 기간 | 읽기까지 걸리는 시간 |
|---|---|---|---|---|
| `S3 Standard` | 0.023달러 | 없음 | 없음 | 밀리초 |
| `Intelligent-Tiering` | 계층별 0.023, 0.0125, 0.004달러 | 없음 | 없음 | 밀리초 |
| `Standard-IA` | 0.0125달러 | 0.01달러 | 30일 | 밀리초 |
| `Glacier Instant Retrieval` | 0.004달러 | 0.03달러 | 90일 | 밀리초 |
| `Glacier Flexible Retrieval` | 0.0036달러 | 0.01달러 | 90일 | 3~5시간 |
| `Glacier Deep Archive` | 0.00099달러 | 0.02달러 | 180일 | 보통 12시간 이내 |

데이터를 자주 꺼내면 저장 요금이 낮은 클래스의 전체 비용이 더 커질 수 있다. FASTQ 1,000 GB를 `S3 Standard`에 두면 저장 요금은 월 23달러다. 같은 파일을 `Standard-IA`에 두면 월 12.5달러이고 전체를 한 번 읽을 때 10달러를 더 낸다. 한 달에 한 번 전부 읽으면 22.5달러로 `S3 Standard`와 비슷하고 두 번 읽으면 32.5달러로 더 비싸다. `Glacier Deep Archive`의 저장 요금은 월 0.99달러지만 Standard 방식으로 전체를 한 번 꺼내는 요금은 20달러이고 복원은 보통 12시간 안에 끝난다. 더 느린 Bulk 방식은 2.5달러이고 보통 48시간 안에 끝난다. 복원한 임시 사본을 두는 동안에는 그 저장 요금도 낸다 ([AWS 2026, Restoring an archived object](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects.html)). 분석과 검증이 이어지는 동안에는 FASTQ와 결과를 `S3 Standard`에 두고 다시 읽을 시기를 예상하기 어려우면 `Intelligent-Tiering`을 쓴다. 논문을 낸 뒤 거의 읽지 않는 원본은 Glacier 계열로 옮길 수 있다. 크기가 128 KB보다 작은 객체는 `Standard-IA`와 `Glacier Instant Retrieval`에서 128 KB로 계산하고 `Intelligent-Tiering`에서는 계층을 옮기지 않으므로 작은 로그 파일이 많으면 먼저 하나로 묶는다. `Glacier Flexible Retrieval`과 `Glacier Deep Archive`는 객체마다 메타데이터 40 KB의 저장 요금을 더 받는다. 정한 날짜가 지나면 클래스를 바꾸는 lifecycle rule의 설정과 1 PB 규모의 비용 계산은 20장에서 다룬다.

---

## IAM Role과 최소 권한

IAM(Identity and Access Management)은 AWS 계정에서 누가 어떤 자원에 어떤 동작을 할 수 있는지 정하는 서비스다. IAM User는 한 사람이나 프로그램을 나타내며 비밀번호나 액세스 키처럼 직접 바꾸거나 지울 때까지 유효한 장기 자격 증명을 가질 수 있다. IAM Role은 권한을 묶어 이름을 정해 둔 것이다. 사람이나 서비스가 Role을 맡으면(assume) 정해진 시간 동안만 유효한 임시 자격 증명을 받는다 ([AWS 2026, IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)). EC2, Batch, Lambda, HealthOmics가 다른 AWS 자원을 쓸 때 Role을 맡는다. EC2에서는 Role을 담는 instance profile을 인스턴스에 연결한다. 인스턴스 메타데이터는 인스턴스 안에서만 접속할 수 있는 주소로 제공되는 정보다. AWS CLI와 프로그램에서 AWS를 호출하는 라이브러리인 SDK는 여기서 임시 자격 증명을 읽고 이것으로 S3 요청에 서명해 누가 보낸 요청인지 증명한다. AWS는 이전 자격 증명이 만료되기 최소 5분 전에 새 자격 증명을 제공하고 ([AWS 2026, Retrieve security credentials from instance metadata](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-metadata-security-credentials.html)), 만료된 자격 증명으로 보낸 요청은 거부한다 ([AWS 2026, Temporary security credentials in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)). 애니메이션 2-1에서 자격 증명이 교체되는 동안 분석 프로그램은 같은 버킷을 계속 읽는다. 스크립트나 노트북에 액세스 키를 적지 않아도 되고 자격 증명이 유출되어도 만료 시각이 지나면 쓸 수 없다. AWS는 사람이 접속할 때도 IAM Identity Center처럼 기관의 로그인과 연결하는 방식으로 임시 자격 증명을 쓰도록 권한다 ([AWS 2026, Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)).

<iframe src="../assets/animations/ch02-role-credentials.html" title="EC2가 IAM Role의 임시 자격 증명을 받아 쓰고 교체하는 과정" loading="lazy" style="display:block;width:100%;height:505px;margin:1.5em 0 1em;border:0">

![EC2가 IAM Role의 임시 자격 증명을 받아 쓰고 교체하는 과정](../assets/animations/ch02-role-credentials.png)

</iframe>

**애니메이션 2-1. IAM Role의 임시 자격 증명.** EC2 인스턴스가 메타데이터에서 얻은 자격 증명으로 S3의 FASTQ를 읽는다. 만료되기 전에 새 자격 증명을 받아 읽기를 이어 가며 만료된 자격 증명으로 보낸 요청은 거부된다. 막대의 길이는 유효 시간의 비율이고 실제 시간을 나타내지 않는다. 버킷과 파일 이름은 가상의 예다.

Role에는 정책이 두 가지 필요하다. 신뢰 정책(trust policy)은 누가 Role을 맡을 수 있는지 정하고 권한 정책(permissions policy)은 맡은 뒤에 할 수 있는 동작을 정한다. 최소 권한 원칙(least privilege)은 작업에 필요한 동작과 자원만 허용하는 것이다. 유전체 데이터는 개인의 민감 정보일 수 있으므로 서버마다 읽을 수 있는 버킷을 제한한다. 이 문단 뒤의 JSON은 입력 버킷을 읽고 결과 버킷에 쓰는 서버의 권한 정책이며 신뢰 정책에는 EC2 서비스가 이 Role을 맡을 수 있다고 따로 적는다. 버킷 이름은 가상의 예다. 객체 목록을 보는 `s3:ListBucket`은 버킷의 ARN(AWS 자원마다 정해진 고유한 이름)에, 객체를 읽고 쓰는 `s3:GetObject`와 `s3:PutObject`는 `/*`가 붙은 객체의 ARN에 허용한다. 삭제 권한과 입력 버킷에 쓰는 권한을 주지 않았으므로 스크립트에 잘못된 삭제 명령이 들어 있어도 다른 정책이 허용하지 않는 한 S3가 요청을 거부한다. `s3:PutObject`가 있으면 결과 버킷에서 같은 키의 객체를 덮어쓸 수 있으므로 결과 파일의 키는 실행마다 다르게 정한다. 결과 버킷의 목록까지 비교하는 `aws s3 sync`를 쓰려면 그 버킷에도 `s3:ListBucket`을 허용한다. HealthOmics의 run도 Role을 맡아 실행되며 AWS는 이때도 필요한 버킷과 동작만 허용하도록 권한다 ([AWS 2023, Secure your genomic workflows and data with AWS HealthOmics](https://aws.amazon.com/blogs/industries/secure-your-genomic-workflows-and-data-with-aws-healthomics/)). 버킷 암호화와 접근 기록은 16장에서 다룬다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::lab-wgs-raw"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::lab-wgs-raw/*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::lab-wgs-results/*"
    }
  ]
}
```
