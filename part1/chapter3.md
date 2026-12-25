# 3장. Amazon EC2와 가상 서버의 선택

시퀀싱 센터에서 도착한 전장유전체(WGS) 30명분 FASTQ 파일 3 TB를 2장에서 설명한 Amazon S3 버킷에 올린 연구실이 곧바로 마주치는 벽은 계산 자원이다. 연구실에 놓인 8코어, 메모리 16 GB 데스크톱에서 `bwa-mem2`로 사람 유전체 정렬을 시작하면 프로세스가 오류 메시지 없이 `Killed` 한 줄만 출력하고 강제로 멈춘다. 사람 참조 유전체 인덱스와 서열 파일, 스레드별 작업 메모리를 합한 용량이 16 GB를 넘기 때문이다. 메모리 64 GB 워크스테이션 한 대를 따로 빌려 실행하더라도 코어 8개로 30명분 정렬을 차례대로 처리하면 며칠 동안 다른 연구원이 컴퓨터를 기다려야 한다. 새 64코어, 메모리 256 GiB 물리 서버를 연구비로 구입하면 견적과 납품에 몇 달이 걸리고 30명 분석이 끝난 뒤에는 전기를 쓰며 유휴 상태로 서 있게 된다. Amazon Elastic Compute Cloud(Amazon EC2)는 필요한 크기의 CPU, 메모리, 로컬 디스크, 가속기를 갖춘 가상 서버를 몇 분 안에 빌려 쓰고 작업이 끝나면 반납하는 서비스다. 실행한 시간만큼 초 단위로 요금을 내므로 분석량이 많은 날에는 32 vCPU 서버를 여러 대 켜고 분석이 없는 주에는 서버를 꺼 두어 계산 요금을 0원으로 유지한다. 오믹스 분석이 도중에 멈추거나 예산을 초과하지 않게 서버를 고르려면 물리 서버가 가상 서버로 나뉘는 원리, 인스턴스 이름의 해독법, 분석 병목별 시리즈 선택, AMI와 네트워크 설정의 기초, 생명주기와 요금 모델 및 계정 한도를 차례대로 익혀 둔다.

---

## 가상 서버의 원리와 하드웨어 자원

AWS 데이터센터에는 CPU 코어가 백 개를 넘고 메모리가 수 테라바이트에 이르는 대형 물리 서버가 랙 단위로 배치되어 있다. 연구실 한 곳의 정렬 작업은 이 물리 서버 전체를 필요로 하는 경우가 드물므로 AWS는 하이퍼바이저(hypervisor)라는 소프트웨어 계층으로 물리 서버 한 대를 서로 격리된 여러 대의 가상 컴퓨터로 나누어 빌려준다. 공유 연구동 한 채를 잠금장치가 달린 독립 실험실 여러 개로 나누어 각 연구팀에 배정하면 한 방의 실험은 옆방의 시료나 전원과 완전히 격리된다. EC2에서 이렇게 독립적으로 할당받은 가상 서버 한 대를 인스턴스(instance)라 부르며 그림 3-2a가 한 가용 영역의 물리 서버 위에 여러 인스턴스가 나뉘어 놓인 구조를 보인다. 최신 세대의 EC2는 AWS Nitro System 위에서 동작하며 네트워크 처리, 스토리지 연결, 보안 검증을 전용 하드웨어 카드인 Nitro Card로 분리하고 경량화된 Nitro Hypervisor가 CPU와 메모리 격리만 맡아 물리 서버에 가까운 계산 성능을 낸다 ([AWS 2026, Instances built on the AWS Nitro System](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-nitro-instances.html)). 인스턴스 안의 Linux 운영체제에 CPU 하나로 보이는 단위를 vCPU라 부른다. 생물정보학 도구에서 `bwa-mem2 mem -t`나 `samtools sort -@` 옵션으로 스레드 수를 지정할 때 기준이 되는 값이 바로 vCPU 수다. Intel 프로세서를 쓰는 `c6i.8xlarge`는 동시 멀티스레딩(SMT, 하이퍼스레딩)을 적용해 물리 코어 16개에 vCPU 32개를 배정하는 반면 AWS Graviton 프로세서를 쓰는 `c8g.8xlarge`는 물리 코어 하나가 곧 vCPU 하나여서 32 vCPU가 물리 코어 32개 전체를 독점한다 ([AWS 2026, Compute optimized instances](https://docs.aws.amazon.com/ec2/latest/instancetypes/co.html); [AWS 2026, Optimize CPU options](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-optimize-cpu.html)). AMD 유형은 세대마다 구성이 달라서 `c6a`는 물리 코어 하나에 vCPU 두 개를, `m7a`는 물리 코어 하나에 vCPU 하나를 배정한다. 물리 코어 하나를 두 스레드가 나누어 쓰는 유형에서는 `-t` 값을 물리 코어 수에서 vCPU 수로 두 배 늘려도 연산 장치와 캐시를 공유하므로 계산 속도가 두 배까지 빨라지지는 않으며 vCPU 수를 넘는 스레드를 지정하면 문맥 전환 비용이 커져 속도가 떨어진다.

계산 중에 참조 유전체 인덱스와 정렬 버퍼를 올려 두는 공간이 메모리(RAM)다. AWS 사양표는 메모리를 2진 단위인 GiB(1 GiB는 1,024의 세제곱 바이트, 약 1.074 GB)로 적는 반면 많은 생물정보학 도구 매뉴얼과 디스크 제조사는 10진 단위인 GB(10의 아홉제곱 바이트)를 쓰므로 32 GB는 약 29.8 GiB에 해당한다. RNA-seq aligner인 STAR의 사람 유전체 인덱스는 약 31 GB(약 28.9 GiB)를 차지하고 ([STAR 2026, STAR manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf)) `bwa-mem2`는 인덱스 약 10 GB, 참조 서열 약 6.2 GB, 스레드별 작업 메모리를 함께 올리므로 운영체제와 파일 캐시가 쓰는 공간까지 감안해 여유 있는 메모리를 골라야 한다(도구별 실측값은 6장에서 다룬다). 실행 중인 프로그램이 물리 메모리를 모두 써 버리고 스왑 공간도 없으면 Linux 커널의 Out-Of-Memory(OOM) killer가 메모리를 가장 많이 점유한 프로세스에 종료 신호(SIGKILL, 종료 코드 137)를 보내 즉시 멈춘다. 이때 터미널에는 도구 자체의 오류 설명 없이 `Killed` 한 단어만 출력되며 직후 `dmesg -T | grep -i oom`을 실행하면 커널이 메모리 부족으로 프로세스를 강제 종료한 기록을 확인할 수 있다. 애니메이션 3-1은 AWS Nitro 하이퍼바이저로 격리된 x86-64 AMD 유형 `c7a.2xlarge`(8 vCPU, 16 GiB)와 `r7a.2xlarge`(8 vCPU, 64 GiB)에 약 28.9 GiB STAR 인덱스를 적재할 때 16 GiB 인스턴스만 OOM으로 종료되고 64 GiB 인스턴스는 영향 없이 paired FASTQ 정렬을 마치는 과정을 보여 준다. EC2 인스턴스의 CPU 명령어 구조(아키텍처)는 Intel과 AMD가 쓰는 x86-64와 AWS Graviton이 쓰는 64비트 Arm으로 나뉜다. Intel과 AMD의 x86-64 명령어에 맞춰 컴파일된 실행 파일은 Arm 프로세서에서 바로 돌아가지 않으므로 Graviton 인스턴스를 고르기 전에 분석 파이프라인의 모든 도구가 Arm을 지원하는지 확인해야 한다. `samtools`, `bcftools`, `bwa`, `bwa-mem2`는 Bioconda에서 Arm용 `linux-aarch64` 패키지를 제공하지만 ([Bioconda 2026, samtools](https://bioconda.github.io/recipes/samtools/README.html); [bcftools](https://bioconda.github.io/recipes/bcftools/README.html); [bwa](https://bioconda.github.io/recipes/bwa/README.html); [bwa-mem2](https://bioconda.github.io/recipes/bwa-mem2/README.html)) STAR의 공식 README는 x86-64 호환 프로세서를 요구 사항으로 적고 있으며 ([STAR 2026, README](https://github.com/alexdobin/STAR)) 일부 상용 분석기나 오래된 바이너리는 `linux-64`만 배포한다. CPU 외에 행렬 연산을 수천 개의 소형 연산 장치로 동시에 처리하는 GPU(NVIDIA L4, H100 등)는 딥러닝 기반 basecalling, 단백질 구조 예측, single-cell 모델 학습에 쓰이고 내부 회로를 특정 알고리즘에 맞게 재구성하는 FPGA(Xilinx Virtex UltraScale+ 등)는 Illumina DRAGEN처럼 전용 하드웨어 가속을 지원하는 유전체 분석에 쓰인다 ([AWS 2026, Accelerated computing instances](https://docs.aws.amazon.com/ec2/latest/instancetypes/ac.html)).

<iframe src="../assets/animations/ch03-ec2-hypervisor-oom.html" title="AWS Nitro 하이퍼바이저 격리와 메모리 크기별 STAR 정렬 결과" loading="lazy" style="display:block;width:100%;height:550px;margin:1.5em 0 1em;border:0">

![AWS Nitro 하이퍼바이저 격리와 메모리 크기별 STAR 정렬 결과](../assets/animations/ch03-ec2-hypervisor-oom.png)

</iframe>

**애니메이션 3-1. AWS Nitro 하이퍼바이저 격리와 메모리 크기별 STAR 정렬 결과.** 같은 8 vCPU(물리 코어 8개) x86-64 인스턴스라도 물리 메모리가 16 GiB인 `c7a.2xlarge`는 약 28.9 GiB(31 GB) 사람 유전체 STAR 인덱스를 올리는 도중 상한을 초과해 Linux OOM killer가 `Killed`(종료 코드 137)로 종료한다. AWS Nitro 하이퍼바이저가 인스턴스별 CPU와 메모리를 격리하므로 옆의 64 GiB `r7a.2xlarge`는 영향 없이 인덱스를 적재하고 paired FASTQ 리드(R1, R2) 12쌍을 염색체 좌표에 정렬해 `S01.bam`을 완성한다. 리드 24개와 정지 화면의 배치 수치는 가상의 예이며 정지 화면은 정렬이 끝난 시점의 상태다.

---

## EC2 인스턴스 이름의 구성

EC2에서 빌릴 서버의 사양 조합을 인스턴스 유형(instance type)이라 하며 이름은 시리즈, 세대, 옵션, 크기를 차례로 적은 규칙을 따른다 ([AWS 2026, Amazon EC2 instance type naming conventions](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-type-names.html)). 그림 3-1a의 `c8gd.8xlarge`에서 첫 글자 `c`는 계산 비중이 큰 작업에 맞춘 compute optimized 시리즈이고 숫자 `8`은 8세대다. 세대 뒤에 붙는 옵션 글자 `g`는 AWS Graviton 프로세서를, `d`는 물리 서버 본체에 장착된 고속 로컬 NVMe SSD가 있음을 뜻한다. 점(`.`) 뒤의 `8xlarge`는 서버 크기를 가리키며 32 vCPU를 의미하고 `c` 시리즈에서 이 크기의 메모리는 64 GiB다. 점 앞의 시리즈, 세대, 옵션을 합친 `c8gd` 같은 묶음을 인스턴스 패밀리(instance family)라 부른다. 시리즈 글자는 용도에 따라 나뉘어 `m`은 범용, `c`는 계산 최적화, `r`은 메모리 최적화, `i`와 첫 글자 `d`는 로컬 저장 장치 최적화에 해당한다. 가속기 계열에서는 `g`가 그래픽과 추론 및 중규모 딥러닝 모델 학습에 쓰는 GPU, `p`가 대규모 딥러닝 학습에 쓰는 GPU, `f`가 FPGA를 갖춘 유형이고 `hpc`는 노드 사이의 통신이 잦은 고성능 계산에 맞춘 유형이다. 오믹스 분석에서 정렬, variant calling, 품질 관리(QC), 대화형 노트북처럼 소프트웨어를 직접 설치해 실행하는 작업은 이 이름 규칙을 읽어 하드웨어 구성을 빠르게 가늠할 수 있다.

![그림 3-1. EC2 인스턴스 이름과 크기](../assets/figures/ch03_fig01_instance-name.png)

**그림 3-1. EC2 인스턴스 이름과 크기.** (a) `c8gd.8xlarge`의 각 글자가 가리키는 서버의 구성. 시리즈는 vCPU 하나당 메모리를 정하고 크기는 vCPU, 메모리, 로컬 SSD의 양을 정한다. 메모리 막대 하나는 8 GiB이다. (b) 32 vCPU인 `c8g`, `m8g`, `r8g`의 메모리와 시간당 요금. 요금은 2026년 12월 `us-east-1`의 Linux On-Demand 가격이며 On-Demand는 약정 없이 쓴 시간만큼 내는 요금이다.

옵션 글자는 프로세서 제조사와 부가 하드웨어를 구분한다. `i`는 Intel, `a`는 AMD, `g`는 AWS Graviton 프로세서를 가리키므로 같은 6세대라도 `c6i`는 Intel Ice Lake, `c6a`는 AMD EPYC, `c6g`는 Graviton2를 쓴다. Graviton 세대가 올라갈수록 이름의 숫자도 커져 `c7g`는 Graviton3, `c8g`는 Graviton4, `c9g`는 Graviton5 프로세서를 탑재한다 ([AWS 2026, Amazon EC2 C9g instances](https://aws.amazon.com/ec2/instance-types/c9g/)). 옵션 `d`는 물리 호스트 내부에 직접 연결된 로컬 NVMe SSD(instance store)를 포함한다는 표시이며 이름 맨 첫 글자로 쓰는 `d` 시리즈(밀집 스토리지 전용)와 위치로 구별한다. 옵션 `n`은 네트워크와 EBS 대역폭을 강화한 유형이고 `z`는 높은 CPU 동작 주파수를 제공하는 유형이다. 옵션 `e`의 뜻은 시리즈마다 달라서 `i7ie` 같은 저장 최적화 시리즈에서는 추가 저장 용량을, `r` 계열 같은 메모리 최적화 시리즈에서는 추가 메모리를 가리킨다. GPU 시리즈인 `g6`은 NVIDIA L4 GPU와 AMD EPYC 프로세서를 조합해 추론과 소규모 학습에 적합하고 `p5`는 8개의 NVIDIA H100 GPU와 고속 네트워크를 결합해 대규모 딥러닝 학습을 처리한다 ([AWS 2026, Accelerated computing instances](https://docs.aws.amazon.com/ec2/latest/instancetypes/ac.html)). 옵션 글자 조합을 읽을 줄 알면 콘솔 목록에 수백 개의 이름이 늘어서 있어도 CPU 제조사, Arm 여부, 로컬 SSD 유무를 한눈에 가려낼 수 있다.

크기 표기에서 `large`는 2 vCPU, `xlarge`는 4 vCPU이며 `xlarge` 앞의 숫자를 4에 곱한 값이 vCPU 수다. `c7g.large`는 2 vCPU와 4 GiB, `c7g.8xlarge`는 32 vCPU와 64 GiB, `c7g.16xlarge`는 64 vCPU와 128 GiB로 크기에 비례해 vCPU, 메모리, 로컬 SSD, 네트워크 대역폭이 함께 늘어난다. 시리즈별 vCPU 하나당 메모리 비율은 `c` 시리즈 2 GiB, `m` 시리즈 4 GiB, `r` 시리즈 8 GiB이므로 vCPU 수가 같아도 메모리 용량은 네 배까지 달라진다. 그림 3-1b의 세 유형은 모두 32 vCPU를 제공하지만 메모리는 `c8g.8xlarge` 64 GiB, `m8g.8xlarge` 128 GiB, `r8g.8xlarge` 256 GiB로 두 배씩 늘어나며 2026년 12월 `us-east-1` Linux On-Demand 요금은 시간당 각각 1.28달러(1.27616달러), 1.44달러(1.43616달러), 1.89달러(1.88512달러)다 ([AWS 2026, EC2 On-Demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/)). 점 뒤에 `metal`이 붙은 크기는 하이퍼바이저 계층 없이 물리 서버 전체의 CPU와 메모리를 직접 쓰는 베어메탈(bare metal) 유형이다. 표 3-1은 계산, 범용, 메모리, 저장, GPU, FPGA 시리즈의 대표 인스턴스를 같은 규칙으로 읽어 정리한 예다. 새 세대와 유형이 수시로 출시되고 리전마다 제공하는 패밀리가 다르므로 분석 서버를 정하기 전에 공식 목록과 리전별 제공 여부를 확인한다 ([AWS 2026, Amazon EC2 instance types](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-types.html)). 실제로 2026년 12월 기준으로 서울 리전(`ap-northeast-2`)에는 `m6id`가 제공되지만 8세대 `m8id`는 제공되지 않으므로 리전 확인을 건너뛰면 CLI 실행 단계에서 오류가 난다.

**표 3-1. 인스턴스 이름과 사양의 예.**

| 이름 | 프로세서와 가속기 | vCPU / 메모리 | 로컬 NVMe SSD | 특징 |
|---|---|---|---|---|
| `c5.9xlarge` | Intel Xeon Platinum 8124M | 36 / 72 GiB | 없음 | 5세대, 옵션 글자가 없는 Intel 유형 |
| `c6i.8xlarge` | Intel Ice Lake | 32 / 64 GiB | 없음 | 6세대 Intel, 물리 코어 16개 |
| `c6a.16xlarge` | AMD EPYC 7R13 | 64 / 128 GiB | 없음 | 6세대 AMD |
| `c7gd.8xlarge` | AWS Graviton3 | 32 / 64 GiB | 1 × 1,900 GB | 7세대 Arm, 로컬 SSD |
| `c8g.24xlarge` | AWS Graviton4 | 96 / 192 GiB | 없음 | 8세대 Arm, 물리 코어 96개 |
| `c8gd.16xlarge` | AWS Graviton4 | 64 / 128 GiB | 2 × 1,900 GB | 8세대 Arm, 로컬 SSD |
| `c9g.8xlarge` | AWS Graviton5 | 32 / 64 GiB | 없음 | 9세대 Arm, 물리 코어 32개 |
| `m7a.xlarge` | AMD EPYC 9R14 | 4 / 16 GiB | 없음 | 범용 AMD, 물리 코어 4개 |
| `r7iz.32xlarge` | Intel Sapphire Rapids | 128 / 1,024 GiB | 없음 | 메모리형, 높은 CPU 주파수 |
| `i7ie.6xlarge` | Intel Emerald Rapids | 24 / 192 GiB | 2 × 7,500 GB | 로컬 저장 용량을 늘린 유형 |
| `g6.4xlarge` | AMD EPYC 7R13, NVIDIA L4 1개(22 GiB) | 16 / 64 GiB | 1 × 600 GB | GPU 추론과 소규모 딥러닝 |
| `p5.48xlarge` | AMD EPYC 7R13, NVIDIA H100 8개(640 GiB) | 192 / 2,048 GiB | 8 × 3,800 GB | 대규모 딥러닝 학습, Linux 전용 |
| `f2.6xlarge` | AMD EPYC 7R13, Xilinx VU47P FPGA 1개(80 GiB) | 24 / 256 GiB | 1 × 940 GB | FPGA 가속, DRAGEN 지원 |

---

## 오믹스 분석의 병목과 인스턴스 시리즈

분석 작업을 느리게 만들거나 중단시키는 가장 부족한 하드웨어 자원을 병목(bottleneck)이라 한다. 인스턴스 시리즈는 분석 단계에서 먼저 포화되는 자원을 가장 효율적으로 갖춘 유형으로 고른다. 그림 3-2b는 대표적인 오믹스 작업 네 가지의 CPU, 메모리, 디스크 입출력, GPU 점유 양상과 대응 시리즈를 나란히 보인다. 리드를 기준 유전체에 맞추는 `bwa-mem2` 정렬(alignment)과 샘플 단위 variant calling은 여러 스레드로 계산을 나눌 수 있고 CPU 연산이 대부분을 차지하므로 메모리가 충분한 범위에서 `c` 시리즈를 우선 시험한다. 여러 샘플의 변이를 합치는 joint genotyping, 대형 annotation 표의 결합, 사람 유전체 인덱스가 약 31 GB에 이르는 STAR 정렬, 대규모 genotype 분석 도구인 Hail의 집계처럼 메모리가 먼저 차오르는 단계에는 vCPU당 8 GiB 메모리를 제공하는 `r` 시리즈를 쓴다. BAM 파일의 리드를 유전체 좌표순으로 정렬(sort)하는 `samtools sort`는 전체 리드를 메모리에 담지 못하면 부분별로 정렬한 임시 BAM 파일을 디스크에 기록한 뒤 마지막에 병합한다. `samtools sort`의 스레드당 메모리 사용량은 `-m` 옵션으로 정하며 기본값은 768 MiB다 ([Samtools 2026, samtools-sort](https://www.htslib.org/doc/samtools-sort.html)). 수백 GB 규모의 임시 파일을 빠르게 읽고 쓰는 단계에는 `i` 시리즈나 `c8gd`처럼 로컬 NVMe SSD가 달린 유형이 알맞다. GPU가 필요한 딥러닝 기반 유전체 서열 모델, 단백질 구조 예측, single-cell 표현 학습에는 `g` 시리즈나 `p` 시리즈를 고르며 관리형 머신러닝 학습 환경은 15장에서 다룬다. `f` 시리즈는 FPGA 전용으로 개발된 소프트웨어가 있을 때 선택하며 Illumina DRAGEN은 `f2` 인스턴스에서 실행할 수 있다 ([AWS 2025, Enabling Rapid Genomic and Multiomic Data Analysis with Illumina DRAGEN v4.4 on Amazon EC2 F2 Instances](https://aws.amazon.com/blogs/hpc/enabling-rapid-genomic-and-multiomic-data-analysis-with-illumina-dragen-v4-4-on-amazon-ec2-f2-instances/)). `hpc` 시리즈는 여러 노드가 계산 도중 MPI 통신으로 데이터를 계속 주고받는 시뮬레이션에 쓰며 샘플마다 독립적으로 돌리는 유전체 정렬에는 별도 통신망이 필요하지 않다. 표 3-2에 시리즈별 특징과 먼저 시험할 오믹스 작업을 정리했다.

![그림 3-2. 물리 서버의 가상화와 오믹스 병목별 시리즈 선택](../assets/figures/ch03_fig02_virtualization-bottlenecks.png)

**그림 3-2. 물리 서버의 가상화와 오믹스 병목별 시리즈 선택.** (a) 한 가용 영역 안의 물리 서버가 AWS Nitro Hypervisor를 통해 서로 격리된 EC2 인스턴스 세 대로 나뉘는 구조. 각 인스턴스는 리전과 아키텍처에 맞는 AMI에서 부팅되어 고유한 vCPU, 메모리, 로컬 디스크 자원을 할당받는다. (b) 대표적인 오믹스 작업 네 가지에서 먼저 포화되는 하드웨어 자원과 우선 시험하는 인스턴스 시리즈. 막대의 길이는 작업별 병목 자원의 상대적인 점유 양상을 나타낸 개념도다.

**표 3-2. 인스턴스 시리즈와 먼저 시험할 오믹스 작업.**

| 시리즈 | 특징 | 먼저 시험할 작업 |
|---|---|---|
| `m` | CPU와 메모리가 1:4 GiB로 균형을 이룬다 | Jupyter 노트북, 소규모 QC, 병목 측정용 시험 실행 |
| `c` | vCPU당 2 GiB 메모리로 계산 비중이 높다 | `bwa-mem2` 정렬(alignment), 샘플 단위 variant calling, permutation 검정 |
| `r` | vCPU당 8 GiB 메모리를 제공한다 | Joint genotyping, 큰 annotation 표 결합, STAR, Hail 집계 |
| `i`, 옵션 `d` | 고속 로컬 NVMe SSD가 달려 있다 | `samtools sort` 임시 BAM, 구간 분할 중간 파일의 고속 입출력 |
| `g`, `p` | NVIDIA GPU를 탑재한다 | 딥러닝 basecalling, 단백질 구조 예측, single-cell 모델 학습 |
| `f` | 회로를 재구성하는 FPGA가 있다 | DRAGEN처럼 FPGA 가속을 지원하는 전용 소프트웨어 |
| `hpc` | 노드 사이의 통신 대역폭이 크다 | 여러 노드가 계산 중 계속 통신하는 MPI 병렬 시뮬레이션 |

새 파이프라인의 병목을 미리 알지 못하면 `m8g.xlarge`(Arm 지원 도구)나 `m8i.xlarge`(x86-64 전용 도구) 같은 작은 범용 인스턴스에서 샘플 하나나 염색체 하나를 먼저 시험 실행한다. 실행하는 동안 터미널에서 `top`으로 CPU와 메모리 점유율을 관찰하고 `free -h`로 여유 물리 메모리와 버퍼 사용량을 확인한다. 디스크 입출력 병목은 `iostat -x 5`의 대기 시간과 장치 점유율(`%util`)로 파악하며 명령 앞에 `/usr/bin/time -v`를 붙여 실행하면 종료 시점에 출력되는 `Maximum resident set size` 항목으로 최대 메모리 사용량을 정확히 잴 수 있다. CPU 사용률이 계속 100%에 가깝고 메모리 여유가 크면 `c` 시리즈에서 vCPU 수를 늘려 확장성을 확인한다. 메모리 부족으로 OOM `Killed` 오류가 나거나 최대 메모리 사용량이 인스턴스 메모리의 80%를 넘으면 `r` 시리즈로 옮기거나 한 번에 처리하는 염색체 구간을 줄인다. CPU 사용률이 낮게 유지되면서 디스크 대기가 길어지면 로컬 NVMe SSD가 포함된 `d` 옵션 유형이나 `i` 시리즈를 시험한다. 디스크 대기가 병목인 상태에서 vCPU 수만 큰 인스턴스로 옮기면 실행 시간은 거의 줄지 않는데 시간당 요금만 높아진다. 로컬 SSD 옵션의 비용 효율은 시간당 단가 상승폭과 실행 시간 단축폭의 손익분기로 계산한다. 2026년 12월 `us-east-1` Linux On-Demand 기준으로 `c8g.8xlarge`는 시간당 1.28달러(1.27616달러), 로컬 SSD 1,900 GB가 포함된 `c8gd.8xlarge`는 1.57달러(1.56768달러)로 약 23% 비싸다 ([AWS 2026, EC2 On-Demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/)). 1.27616을 1.56768로 나누면 약 0.814이므로 로컬 SSD 덕분에 전체 실행 시간이 19% 넘게 단축되면 시간당 단가가 높은 `c8gd.8xlarge`의 작업당 총비용이 더 낮아진다. `bwa-mem2`와 STAR의 구체적인 메모리 실측 배치는 6장에서, Spot Instance로 대량 샘플을 병렬 처리하는 방법은 8장에서 다룬다.

---

## AMI, 네트워크 위치, 보안 그룹의 기초

EC2 인스턴스를 생성할 때 하드웨어 유형 외에 처음 접하는 네 가지 설정이 AMI, VPC와 서브넷, IPv4 주소, 보안 그룹이다. AMI(Amazon Machine Image)는 인스턴스의 루트 디스크를 부팅하는 데 필요한 운영체제, 커널, 기본 시스템 도구를 묶어 둔 읽기 전용 소프트웨어 이미지다 ([AWS 2026, Amazon Machine Images (AMI)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)). 같은 운영체제라도 AMI는 리전과 CPU 아키텍처(`x86_64` 또는 `arm64`)마다 별도의 ID를 가지며 한 번 `x86_64` AMI로 만든 인스턴스는 나중에 중지해 유형을 바꿀 때도 x86-64 유형으로만 바꿀 수 있다 ([AWS 2026, Compatibility for changing the instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/resize-limitations.html)). 오믹스 분석에서는 SSM Agent와 AWS CLI가 기본으로 들어 있는 Amazon Linux 2023이나 커뮤니티 문서가 풍부한 Ubuntu LTS를 흔히 쓰며 ([AWS 2026, AL2023 on Amazon EC2](https://docs.aws.amazon.com/linux/al2023/ug/ec2.html)) GPU 인스턴스에서 딥러닝을 돌릴 때는 NVIDIA CUDA, cuDNN, PyTorch 드라이버가 미리 설치된 AWS Deep Learning AMI(DLAMI)를 고르면 드라이버 충돌 없이 바로 학습을 시작할 수 있다 ([AWS 2026, What is the AWS Deep Learning AMI?](https://docs.aws.amazon.com/dlami/latest/devguide/what-is-dlami.html)). 인스턴스가 배치되는 네트워크 울타리는 Amazon Virtual Private Cloud(Amazon VPC)이며 한 리전 안에서 해당 AWS 계정에만 격리된 가상 네트워크다 ([AWS 2026, What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)). VPC 내부는 다시 서브넷(subnet)이라는 주소 구역으로 나뉘며 서브넷 하나는 반드시 하나의 가용 영역(AZ) 안에만 놓인다 ([AWS 2026, Subnets for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)). 2장에서 설명한 S3 Standard가 한 리전 내 3개 이상의 가용 영역에 객체를 자동 복제하는 것과 달리 EC2 인스턴스 한 대는 지정한 서브넷이 속한 단일 가용 영역에서 실행되며 4장에서 다룰 기본 Amazon EBS 볼륨도 그 같은 가용 영역에 있어야 연결된다. 서브넷은 인터넷 게이트웨이로 가는 경로가 라우팅 테이블에 열려 있어 퍼블릭 IP를 통해 인터넷과 직접 통신하는 퍼블릭 서브넷과, 인터넷 직접 경로를 막아 두고 필요한 아웃바운드 통신만 NAT 게이트웨이나 S3 gateway endpoint로 통과시키는 프라이빗 서브넷으로 나뉜다. 새 AWS 계정에는 리전마다 기본 VPC와 가용 영역별 퍼블릭 서브넷이 미리 만들어져 있어 초기 실습에서는 별도 네트워크 설계 없이 바로 서버를 띄울 수 있다.

서브넷 안에 생성된 모든 EC2 인스턴스는 VPC 내부 통신에 쓰이는 프라이빗 IPv4 주소를 자동으로 부여받으며 이 주소는 인스턴스를 중지했다가 다시 시작해도 그대로 유지된다. 퍼블릭 서브넷에서 인터넷 접속이 필요하면 자동 할당 퍼블릭 IPv4 주소를 함께 받을 수 있으나 이 주소는 인스턴스를 중지할 때 AWS에 반납되고 다시 시작할 때 새 주소로 바뀐다 ([AWS 2026, How EC2 instance stop and start works](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/how-ec2-instance-stop-start-works.html)). 고정된 공인 주소가 꼭 필요한 웹 서버 같은 용도에는 Elastic IP를 별도로 할당한다. AWS는 자동 할당 주소와 Elastic IP를 포함해 계정에 연결된 모든 퍼블릭 IPv4 주소에 시간당 0.005달러(30일 기준 3.6달러)의 요금을 부과하므로 외부 인터넷에서 직접 접속하지 않는 분석 워커에는 퍼블릭 IPv4를 붙이지 않으면 보안 노출과 시간당 주소 요금을 함께 줄인다 ([AWS 2026, Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/)). 인스턴스의 네트워크 입구에서 들어오는 통신(인바운드)과 나가는 통신(아웃바운드)을 프로토콜, 포트 번호, 출발지 및 목적지 주소 기준으로 걸러 내는 가상 방화벽이 보안 그룹(security group)이다 ([AWS 2026, Control traffic to your AWS resources using security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)). 보안 그룹은 연결 상태를 기억하는 상태 저장(stateful) 방화벽이므로 인스턴스가 먼저 S3로 FASTQ 내려받기 요청이나 Bioconda 패키지 설치 요청을 보내면 인바운드 규칙을 하나도 열지 않아도 그 응답 패킷은 자동으로 들어온다. 반대로 인바운드 규칙으로 허용한 외부 요청에 대한 응답 역시 아웃바운드 규칙과 무관하게 자동으로 나간다. 새 보안 그룹을 직접 만들면 인바운드 규칙은 0개이고 아웃바운드는 모두 허용된 상태로 시작하지만 EC2 콘솔의 시작 마법사에서는 SSH 접속용 22번 포트를 전 세계 주소(`0.0.0.0/0`)에 여는 규칙이 제안되기 쉬워 그대로 생성하면 수 분 안에 자동화된 로그인 시도가 몰린다. AWS 보안 모범 사례는 22번 SSH 인바운드 포트를 막아 두고 AWS Systems Manager의 Session Manager로 접속하도록 권한다 ([AWS 2026, SEC06-BP03 Reduce manual management and interactive access](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_protect_compute_reduce_manual_management.html)). Session Manager는 인스턴스 내부의 SSM Agent가 AWS 쪽으로 HTTPS(443번 포트) 아웃바운드 연결을 먼저 열어 터미널을 중계하므로 인바운드 포트를 열거나 SSH 개인 키 파일을 연구원끼리 공유하지 않고도 안전하게 접속하며 구체적인 생성 명령과 접속 절차는 6장에서 실습한다.

---

## EC2 생명주기, 요금 모델, 계정 한도

EC2 인스턴스는 생성 요청 직후 준비 단계인 `pending` 상태를 거쳐 실제 운영체제가 켜진 `running` 상태가 되며 사용을 잠시 멈출 때는 `stopping`을 지나 `stopped` 상태로, 영구 삭제할 때는 `shutting-down`을 지나 `terminated` 상태로 이동한다 ([AWS 2026, Amazon EC2 instance state changes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)). 그림 3-3a가 이 상태 전이와 각 단계에서의 과금 및 데이터 유지 여부를 함께 정리한다. EC2 인스턴스 계산 요금은 `running` 상태에서만 초 단위로 부과되며 Linux 인스턴스는 시작할 때마다 최소 60초 분량이 청구되고 터미널에 접속하지 않은 채 켜 두기만 해도 같은 시간당 요금이 나간다. `pending`, 일반적인 `stopping`, `stopped`, `shutting-down`, `terminated` 상태에서는 인스턴스 계산 요금이 부과되지 않는다(메모리를 디스크에 저장하는 hibernation 중의 `stopping` 상태는 예외다). 중지(`stopped`) 상태에서는 인스턴스 계산 요금이 멈추지만 물리 메모리와 로컬 NVMe instance store의 데이터는 모두 지워지고 자동 할당 퍼블릭 IPv4 주소도 반납된다. 연결된 Amazon EBS 볼륨의 데이터는 그대로 보존되며 서버가 꺼져 있는 동안에도 할당한 EBS 용량에 대한 월 저장 요금이 계속 청구된다(EBS 과금 원리는 4장, `DeleteOnTermination` 설정과 중지 및 종료 실습은 6장에서 다룬다). 종료(`terminated`)한 인스턴스는 다시 켤 수 없으며 instance store와 기본 설정의 루트 EBS 볼륨이 함께 삭제되고 보존하도록 설정한 데이터 EBS 볼륨만 연결 해제 상태로 유지되어 삭제 전까지 저장 요금이 발생한다. 분석을 마친 뒤 다음 날 같은 환경으로 이어서 작업할 서버는 `stopped`로 두고 결과를 S3에 모두 옮겼다면 `terminated`로 정리한 뒤 불필요한 EBS 볼륨까지 지워야 예상치 못한 월말 청구서를 막는다.

![그림 3-3. EC2 상태 전이와 요금 모델의 비교](../assets/figures/ch03_fig03_lifecycle-pricing.png)

**그림 3-3. EC2 상태 전이와 요금 모델의 비교.** (a) EC2 인스턴스의 상태 전이와 상태별 계산 요금, EBS 저장 요금, 메모리 및 instance store 데이터 유지 여부. (b) `c8g.8xlarge`(32 vCPU, 64 GiB) 기준 2026년 12월 `us-east-1` Linux의 시간당 요금 비교. On-Demand(1.28달러)와 1년 선결제 없는 Compute Savings Plan(0.91달러), EC2 Instance Savings Plan(0.84달러)은 AWS 공식 요금표 값이며 Spot Instance(약 0.46달러)는 AWS Spot Instance Advisor의 평균 64% 할인율로 계산한 참고값이다.

EC2 계산 요금을 내는 방식은 크게 On-Demand, Spot Instance, Savings Plans의 세 가지로 나뉘며 그림 3-3b와 표 3-3이 단가와 제약의 차이를 보인다. On-Demand는 약정이나 선결제 없이 `running` 시간만큼 정가를 내고 AWS가 임의로 인스턴스를 중단시키지 않으므로 대화형 분석, 시험 실행, 중간 저장 없이 오래 돌아가는 단일 작업에 쓴다 ([AWS 2026, Amazon EC2 On-Demand Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-on-demand-instances.html)). `us-east-1` Linux 기준 `c8g.8xlarge`의 On-Demand 요금은 시간당 1.28달러(1.27616달러)다. Spot Instance는 AWS 데이터센터의 유휴 EC2 용량을 On-Demand 대비 최대 90% 할인된 가격에 빌려 쓰는 모델로 실행 중 성능은 On-Demand와 동일하지만 AWS가 해당 용량을 되찾아야 하면 인스턴스를 중단한다 ([AWS 2026, Spot Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances.html)). AWS는 Spot 중단 약 2분 전에 중단 알림(interruption notice)을 최선을 다해 보내며 별도 설정이 없으면 인스턴스를 종료하므로 ([AWS 2026, Spot Instance interruption notices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-instance-termination-notices.html)) 샘플별 정렬이나 permutation 검정처럼 30분 이내의 작은 조각으로 나누어 실패 시 다시 실행할 수 있는 작업에 가장 큰 비용 절감 효과를 낸다(구체적인 중단 대응과 샤딩은 8장에서 다룬다). AWS Spot Instance Advisor 기준 `us-east-1` Linux의 `c8g.8xlarge`는 평균 64% 할인(시간당 약 0.46달러)과 최근 30일 5~10%의 중단 빈도를 보인다 ([AWS 2026, Spot Instance Advisor](https://aws.amazon.com/ec2/spot/instance-advisor/)). Savings Plans는 1년 또는 3년 동안 시간당 일정 금액의 컴퓨팅 사용을 약정하는 대신 할인을 받는 모델로, 패밀리와 리전을 자유롭게 바꾸며 Fargate와 Lambda까지 적용되는 Compute Savings Plans는 최대 66%, 특정 리전의 한 인스턴스 패밀리에 약정하는 EC2 Instance Savings Plans는 최대 72%까지 할인된다 ([AWS 2026, What are Savings Plans?](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html)). 2026년 12월 AWS 공식 요금표에서 `us-east-1` `c8g.8xlarge`의 1년 선결제 없음(No Upfront) 단가는 Compute Savings Plans 시간당 0.91달러(0.91488달러, 약 28% 할인), EC2 Instance Savings Plans 시간당 0.84달러(0.84095달러, 약 34% 할인)다. 약정한 시간당 금액은 서버를 꺼 둔 시간에도 1년 내내 청구되므로 연중 상시 켜 두는 공용 서버나 일정하게 반복되는 코호트 파이프라인에만 적합하고 특정 달에만 몰아서 돌리는 연구실 분석에는 On-Demand와 Spot 조합이 더 경제적이다.

**표 3-3. EC2 주요 요금 모델의 비교.**

| 요금 모델 | 할인 수준 | 약정 기간 | Spot 중단 위험 | 적합한 오믹스 작업 |
|---|---|---|---|---|
| On-Demand | 정가 | 없음 | 없음 | 대화형 노트북, 초기 시험, 중단 복구가 어려운 장기 단일 작업 |
| Spot Instance | 최대 90% 할인(실시간 변동) | 없음 | 있음(보통 2분 전 알림 후 종료) | 샘플별 WGS 정렬 배치, permutation 샤드, 재시도 가능한 대량 병렬 작업 |
| Compute Savings Plans | 최대 66% 할인 | 1년 또는 3년 | 없음 | 연중 일정량 이상 돌아가는 여러 패밀리의 EC2, Fargate, Lambda |
| EC2 Instance Savings Plans | 최대 72% 할인 | 1년 또는 3년 | 없음 | 한 리전의 특정 패밀리를 연중 상시 운영하는 공용 서버와 고정 파이프라인 |

인스턴스 유형과 요금 모델을 정해도 AWS 계정의 Service Quotas 한도를 넘으면 서버 시작 요청이 거절된다. Service Quotas는 실수로 대형 서버를 수백 대 켜서 요금이 폭증하는 사고와 용량 오남용을 막기 위해 계정과 리전별로 동시에 실행할 수 있는 vCPU 총합을 제한하는 장치다. 새로 만든 AWS 계정의 On-Demand 표준 그룹(`A, C, D, H, I, M, R, T, Z` 패밀리 합산, quota 코드 `L-1216C47A`) 기본 한도는 리전당 5 vCPU이고 Spot 표준 그룹(`L-34B43A08`) 기본 한도 역시 5 vCPU이며 GPU(`G`, `VT`, `P`)와 FPGA(`F`) 패밀리의 기본 한도는 0 vCPU다 ([AWS 2026, Amazon EC2 On-Demand Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-on-demand-instances.html); [AWS 2026, Spot Instance quotas](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-limits.html)). 표준 한도가 5 vCPU인 상태에서는 `c8g.large`(2 vCPU) 두 대나 `m7a.xlarge`(4 vCPU) 한 대만 켤 수 있고 `m6id.4xlarge`(16 vCPU)나 `c8g.8xlarge`(32 vCPU)를 실행하면 `VcpuLimitExceeded` 오류로 거절된다. 분석을 시작하기 전에 Service Quotas 콘솔이나 아래 AWS CLI 명령으로 데이터와 같은 리전의 현재 한도를 확인하고 필요한 vCPU 수만큼 계정 수준 증설을 미리 요청해야 한다. Free plan으로 가입한 신규 계정은 사용할 수 있는 인스턴스 유형 자체가 제한될 수 있으므로 함께 확인한다 ([AWS 2026, Choosing an AWS Free Tier plan](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html)). 한도는 리전마다, 그리고 On-Demand와 Spot마다 따로 관리되므로 서울 리전(`ap-northeast-2`)에서 증설 승인을 받아도 `us-east-1` 한도는 그대로 5 vCPU로 유지된다. 첫 분석 서버를 실제로 띄우고 접속하는 절차는 6장에서, 대량 Spot 병렬 작업을 위한 vCPU quota 산정과 Batch 설정은 8장에서 이어서 다룬다.

```bash
aws service-quotas get-service-quota \
  --service-code ec2 \
  --quota-code L-1216C47A \
  --region ap-northeast-2 \
  --query 'Quota.Value'
```
