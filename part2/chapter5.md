# 5장. EC2에서 시작하는 실전 분석 환경

전장 유전체 시퀀싱(whole-genome sequencing, WGS) 샘플 하나의 FASTQ가 S3 버킷에 도착했는데 연구실 서버는 다른 작업으로 가득 차 있다고 하자. EC2에서 서버를 하나 빌려 정렬을 돌리려면 인스턴스 유형, 운영체제, 네트워크, 권한, 디스크를 차례로 정해야 한다. 이때 고른 값에 따라 실행 시간과 요금이 달라지고, 분석을 마친 뒤 파일이 보존되는지도 달라진다. 메모리가 32 GiB인 서버에서 약 31 GB짜리 인덱스를 쓰는 정렬기를 돌리면 다른 프로그램이 쓸 메모리가 거의 없다. 정렬한 BAM을 서버에 딸린 로컬 디스크에만 저장하고 서버를 중지하면 그 BAM은 지워진다. 서버를 종료할 때 EBS 볼륨이 함께 삭제되는지는 볼륨마다 있는 설정값이 정한다. 아래에서는 서울 리전에서 WGS 샘플 하나를 정렬하는 서버를 예로 들어 유형 선택, 생성, 접속, 디스크 사용, 종료를 순서대로 설명한다. 리전과 인스턴스 이름, IAM Role의 원리는 2장에 있고, 여러 서버를 자동으로 늘리고 줄이는 방법은 6장과 7장에 있다.

---

## 분석별 인스턴스 선택

인스턴스 유형은 사용할 도구의 메모리 사용량, 동시에 쓸 수 있는 코어 수, 임시 파일의 크기를 보고 고른다. 유형 이름에서 패밀리, 세대, 크기를 읽는 법은 2장에서 설명했다. 6세대 Intel 유형 가운데 `c6id.4xlarge`, `m6id.4xlarge`, `r6id.4xlarge`는 모두 16 vCPU와 950 GB NVMe 디스크 하나를 제공하며 메모리는 각각 32, 64, 128 GiB다 ([AWS 2026, Compute optimized instances](https://docs.aws.amazon.com/ec2/latest/instancetypes/co.html), [General purpose instances](https://docs.aws.amazon.com/ec2/latest/instancetypes/gp.html), [Memory optimized instances](https://docs.aws.amazon.com/ec2/latest/instancetypes/mo.html)). 약정 없이 쓴 시간만큼 내는 온디맨드 요금은 서울 리전에서 2026년 12월 기준으로 시간당 0.924, 1.1676, 1.4536달러다 ([AWS 2026, EC2 On-Demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/)). 짧은 리드를 정렬하는 bwa-mem2는 사람 유전체의 인덱스 약 10 GB를 메모리에 올린다 ([bwa-mem2 2026, README](https://github.com/bwa-mem2/bwa-mem2)). 여기에 정방향과 역상보 서열을 염기마다 1바이트로 적은 참조 서열 파일도 통째로 올리며, 길이가 약 3.1 Gb인 사람 유전체에서 그 크기는 약 6.2 GB다 ([bwa-mem2 2026, fastmap.cpp](https://github.com/bwa-mem2/bwa-mem2/blob/master/src/fastmap.cpp)). 정렬 결과를 좌표 순서로 바꾸는 `samtools sort`는 스레드마다 기본으로 768 MiB를 쓰므로 8스레드에는 6 GiB가 필요하다 ([samtools 2026, samtools sort](http://www.htslib.org/doc/samtools-sort.html)). 세 값을 더하면 약 21 GiB이고, bwa-mem2는 스레드마다 수백 MB에서 약 4 GB의 작업용 메모리를 더 쓴다 ([bwa-mem2 2020, issue 115](https://github.com/bwa-mem2/bwa-mem2/issues/115)). 같은 이슈에 보고된 실측에서는 사람 WGS 샘플 두 개가 12스레드에서 최대 55.35 GB와 58.65 GB를 썼다. 그림 5-1a에서 32 GiB인 `c6id.4xlarge`의 빈 메모리는 약 11 GiB이므로 실행 도중 메모리가 모자랄 수 있다. 아래 예에서는 64 GiB인 `m6id.4xlarge`에서 bwa-mem2를 12스레드로 돌린다. 58.65 GB에 `samtools sort`의 6 GiB를 더하면 약 61 GiB로 이 서버에서도 여유가 적으므로, 메모리가 모자라면 스레드를 줄이거나 128 GiB인 `r6id.4xlarge`를 쓴다. RNA-seq 정렬기인 STAR의 사람 유전체 인덱스는 약 31 GB이고 ([STAR 2026, STAR manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf)), 그림 5-1b에서 보듯이 32 GiB 서버의 메모리를 거의 다 차지한다. STAR의 README는 포유류 유전체에 32 GB의 메모리가 이상적이라고 안내하지만 ([STAR 2026, README](https://github.com/alexdobin/STAR)), 운영체제와 BAM 정렬에도 메모리가 필요하므로 STAR도 64 GiB인 `m6id.4xlarge`에서 먼저 시험한다. STAR는 x86-64 프로세서를 요구하므로 `c8gd`처럼 Arm 기반 Graviton을 쓰는 유형을 고르기 전에는 도구가 Arm을 지원하는지 확인한다.

![그림 5-1. 메모리 용량과 정렬 도구의 사용량](../assets/figures/ch05_fig01_memory-fit.png)

**그림 5-1. 메모리 용량과 정렬 도구의 사용량.** 막대는 메모리 모듈이고 칩 하나가 4 GiB다. 세 유형은 vCPU 수와 로컬 디스크가 같고 메모리 용량만 다르다. (a) bwa-mem2가 올리는 사람 유전체의 인덱스와 참조 서열, `samtools sort` 8스레드가 쓰는 메모리. 스레드마다 bwa-mem2가 더 쓰는 작업용 메모리는 그리지 않았다. (b) STAR의 사람 유전체 인덱스가 쓰는 메모리. 도구 문서의 GB 값은 GiB로 바꾸었다. 운영체제와 입출력 버퍼도 메모리를 쓰므로 프로그램이 실제로 쓸 수 있는 빈칸은 그림보다 적다.

표 5-1은 작업별로 처음 시험할 유형을 정리한 것이다. Jupyter에서 작은 발현 행렬이나 QC 표를 다룰 때는 `m` 계열의 작은 크기로 시작하고, 행렬을 메모리에 올렸을 때의 사용량을 보고 크기를 바꾼다. Permutation 검정은 반복을 코어마다 나누어 돌릴 수 있으므로 vCPU당 요금이 낮은 `c` 계열이 맞는다. 여러 샘플의 변이 표와 큰 annotation 표를 메모리에서 합치는 작업에는 vCPU당 메모리가 8 GiB인 `r` 계열을 시험한다. 임시 파일이 950 GB보다 커지면 로컬 디스크가 더 큰 `i` 계열을 고를 수 있으며, `i7ie.6xlarge`는 7,500 GB NVMe 디스크 두 개를 제공한다 ([AWS 2026, Storage optimized instances](https://docs.aws.amazon.com/ec2/latest/instancetypes/so.html)). `f` 계열에는 회로를 다시 구성할 수 있는 칩인 FPGA가 있으며, Illumina의 유전체 분석 프로그램 DRAGEN처럼 FPGA용으로 만든 프로그램만 이 칩을 쓴다. AWS가 AstraZeneca, Illumina와 함께 DRAGEN으로 WGS 샘플 6개를 분석한 시험에서 `f2.6xlarge`는 이전 세대인 `f1.4xlarge`보다 실행 시간이 최대 60% 짧고 비용이 최대 70% 낮았다 ([AWS 2026, Evaluating next-generation cloud compute for large-scale genomic processing](https://aws.amazon.com/blogs/hpc/evaluating-next-generation-cloud-compute-for-large-scale-genomic-processing/)). 이 시험은 FPGA 인스턴스 두 세대를 비교했고 CPU 인스턴스는 다루지 않았다. `hpc` 계열은 여러 서버가 계산 도중 계속 데이터를 주고받는 MPI 작업에 쓰며, 샘플마다 따로 돌리는 정렬에는 필요하지 않다.

**표 5-1. 작업별로 처음 시험할 인스턴스 유형.**

| 작업 | 먼저 확인할 자원 | 처음 시험할 유형 |
|---|---|---|
| Jupyter, 작은 QC 표 | 불러올 행렬의 크기 | `m8i.xlarge`(4 vCPU, 16 GiB) |
| Permutation 검정 | 코어 수 | `c8i.4xlarge`(16 vCPU, 32 GiB) |
| bwa-mem2 정렬과 `samtools sort` | 메모리 약 21 GiB와 스레드별 작업용 메모리, 임시 BAM | `m6id.4xlarge`(16 vCPU, 64 GiB, NVMe 950 GB) |
| STAR로 사람 RNA-seq 정렬 | 인덱스 약 31 GB | `m6id.4xlarge`(16 vCPU, 64 GiB, NVMe 950 GB) |
| 여러 샘플의 변이 표와 annotation 결합 | 한꺼번에 올릴 표의 크기 | `r6id.4xlarge`(16 vCPU, 128 GiB, NVMe 950 GB) |
| 임시 파일이 950 GB를 넘는 sort | 로컬 디스크 용량 | `i7ie.6xlarge`(24 vCPU, 192 GiB, NVMe 7,500 GB 2개) |
| DRAGEN | FPGA와 소프트웨어 라이선스 | `f2.6xlarge`(24 vCPU, 256 GiB, NVMe 940 GB) |

첫 실행에서는 한 샘플의 리드 일부만 돌려 자원 사용량을 잰다. EC2는 CPU 사용률을 지표 수집 서비스인 CloudWatch에 기본으로 보내지만 메모리 사용량은 보내지 않는다. 메모리는 CloudWatch agent를 설치해 `mem_used_percent`로 모으거나 ([AWS 2026, Metrics collected by the CloudWatch agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/metrics-collected-by-CloudWatch-agent.html)), 서버에서 `free -h`로 확인한다. CloudWatch agent를 쓰려면 서버의 IAM Role에 관리형 정책 `CloudWatchAgentServerPolicy`를 더한다 ([AWS 2026, CloudWatch agent prerequisites](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/prerequisites.html)). 명령 앞에 `/usr/bin/time -v`를 쓰면 그 명령이 가장 많이 쓴 메모리가 `Maximum resident set size`에 나온다. 파이프로 이은 명령은 따로 재므로 bwa-mem2와 samtools 앞에 각각 쓴다. CPU 사용률이 100%에 가깝고 메모리에 여유가 있으면 vCPU가 더 많은 `c` 유형을 시험하고, 메모리가 먼저 차면 `m`이나 `r`을 시험한다. CPU 사용률이 낮은데 실행이 느리면 `iostat -x 5`로 디스크를 기다리는 시간이 긴지 본다. `time`이나 `iostat`이 없으면 `sudo dnf install time sysstat`로 설치한다. 루트 볼륨이 EBS인 인스턴스는 중지한 뒤 유형을 바꾸어 다시 시작할 수 있다. 중지하면 instance store가 지워지므로 필요한 파일을 먼저 옮긴다. 새 유형은 기존 AMI와 프로세서 아키텍처가 같아야 하므로 x86 AMI로 만든 `m6id`를 Graviton 기반 `m8gd`로 바꿀 수는 없다 ([AWS 2026, Compatibility for changing the instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/resize-limitations.html)).

---

## 첫 인스턴스의 구성과 생성

그림 5-2는 WGS 샘플 하나를 정렬하는 서버와 그 서버에 연결되는 자원이다. 인스턴스는 한 가용 영역에 있는 서브넷에서 실행되고, 서브넷은 VPC라는 계정 전용 가상 네트워크에 속한다. 서버는 입력 FASTQ가 있는 S3 버킷과 같은 리전에 만든다. 같은 리전의 S3와 EC2 사이에서는 데이터 전송 요금이 없고, 다른 리전의 버킷에서 읽으면 GB마다 전송 요금이 붙는다 ([AWS 2026, Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)). 기본으로 만드는 EBS 볼륨은 같은 가용 영역에 있는 인스턴스에만 연결되므로, 보관해 둔 볼륨을 다시 쓰려면 새 서버도 그 가용 영역에 만들어야 한다. 보안 그룹은 인스턴스로 들어오고 나가는 연결을 거르며, IAM Role은 서버에서 실행한 명령이 S3 버킷에 접근하도록 허용한다. 서브넷에서 나가는 트래픽의 경로는 라우팅 테이블에 적으며, VPC를 인터넷에 연결하는 장치가 인터넷 게이트웨이다. 퍼블릭 서브넷에는 인터넷 게이트웨이로 가는 경로가 있고, 프라이빗 서브넷에는 그 경로가 없어 그 안의 서버는 NAT 게이트웨이를 거쳐 인터넷으로 나간다. 라우팅 테이블에 S3 gateway endpoint를 연결하면 두 게이트웨이를 거치지 않고 같은 리전의 S3에 접근하며 추가 요금이 없다 ([AWS 2026, Gateway endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)). 프라이빗 서브넷의 서버가 NAT 게이트웨이를 거쳐 FASTQ를 받으면 처리한 GB마다 요금이 붙으므로, 큰 파일을 옮기기 전에 endpoint가 있는지 확인한다. 처음 만들 때는 계정에 기본으로 있는 VPC와 서브넷을 써도 된다.

![그림 5-2. WGS 정렬용 EC2 서버와 연결된 자원](../assets/figures/ch05_fig02_ec2-environment.png)

**그림 5-2. WGS 정렬용 EC2 서버와 연결된 자원.** 초록 화살표는 파일의 이동이고 번호는 순서다. 검은 화살표는 접속과 디스크 연결, 빨간 선은 막힌 연결이다. (1) S3 입력 버킷의 FASTQ를 gateway endpoint를 거쳐 instance store로 복사한다. (2) 정렬한 BAM을 데이터 EBS 볼륨에 저장한다. (3) 완성된 BAM을 결과 버킷으로 복사한다. 서버의 SSM Agent가 먼저 밖으로 HTTPS 연결을 열기 때문에 연구자는 인바운드 규칙 없이 Session Manager로 접속한다. 인바운드 규칙이 없는 보안 그룹은 인터넷에서 들어오는 SSH 연결을 막으며, 연구자의 컴퓨터에서 보낸 SSH도 막힌다. S3에 보내는 요청은 서버가 먼저 시작하므로 그 응답은 인바운드 규칙 없이 들어온다. IAM Role은 서버에 두 버킷과 Session Manager를 쓸 권한을 준다. 메모리에 칠한 칸은 그림 5-1a의 사용량이며 파랑은 유전체 인덱스, 회색은 참조 서열, 초록은 `samtools sort`다. BAM 안의 회색 막대는 참조 서열이고 파란 막대는 정렬된 리드다. 인터넷 게이트웨이는 그리지 않았고, 가용 영역, 버킷 이름, 리드 서열은 가상의 예다.

아래 명령은 AWS CLI를 설치하고 로그인한 자기 컴퓨터나, 콘솔에 로그인한 브라우저에서 여는 AWS CloudShell에서 실행한다 ([AWS 2026, Installing the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html), [What is AWS CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html)). 서버를 만들기 전에 정할 값은 AMI, 인스턴스 유형, 보안 그룹, Role, 디스크다. 보안 그룹과 Role은 다음 절의 설명대로 먼저 만들어 둔다. 명령을 실행하는 사용자에게 `iam:PassRole` 권한이 없으면 Role을 지정한 요청이 거절되므로 계정 관리자에게 확인한다 ([AWS 2026, Grant a user permissions to pass a role to an AWS service](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)). 계정에는 한 리전에서 동시에 실행할 수 있는 vCPU 수의 한도인 quota도 있다. 표준 유형(A, C, D, H, I, M, R, T, Z)의 온디맨드 quota는 기본으로 모두 합해 5 vCPU이고 F 유형은 0이므로, 16 vCPU인 `m6id.4xlarge`를 만들기 전에 Service Quotas 콘솔에서 값을 확인하고 모자라면 늘려 달라고 신청한다 ([AWS 2026, Amazon EC2 On-Demand Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-on-demand-instances.html)). 뒤에서 bwa-mem2의 인덱스를 만들 때는 16 vCPU인 `r6id.4xlarge`도 쓴다. 두 서버를 동시에 켜려면 32 vCPU가 필요하고, quota가 16 vCPU이면 인덱스 서버의 작업을 마치고 종료한 뒤에 정렬 서버를 만든다. 새 계정을 만들 때 Free plan을 골랐다면 쓸 수 있는 인스턴스 유형부터 확인한다 ([AWS 2026, Choosing an AWS Free Tier plan](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html)). Quota를 여러 작업에 나누어 쓰는 방법은 7장에 있다. AMI는 운영체제와 기본 프로그램이 들어 있는 이미지이며, Amazon Linux 2023의 최신 AMI는 Systems Manager의 공개 파라미터로 지정할 수 있다 ([AWS 2026, AL2023 on Amazon EC2](https://docs.aws.amazon.com/linux/al2023/ug/ec2.html)). 루트 볼륨에는 운영체제를 두고, 분석 프로그램과 결과는 따로 만든 데이터 볼륨에 둔다. AWS도 운영체제용과 데이터용 EBS 볼륨을 나누고 데이터 볼륨은 인스턴스를 종료한 뒤에도 보존되게 설정하라고 권한다 ([AWS 2026, Best practices for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-best-practices.html)). 명령을 실행할 폴더에 저장하는 `mapping.json`은 500 GiB짜리 gp3 데이터 볼륨을 만들어 암호화하고 `DeleteOnTermination`을 `false`로 지정한다. 콘솔에서 만들 때는 인스턴스 시작 화면의 스토리지 설정에서 같은 값을 고른다. `m6id`가 서울 리전의 어느 가용 영역에 있는지는 첫 명령으로 확인한다. 2026년 12월 서울 리전의 요금표에는 `m6id`가 있고 8세대인 `m8id`는 없다. 명령에 쓴 보안 그룹, instance profile, 버킷의 이름과 ID는 모두 가상의 값이다.

```json
[
  {
    "DeviceName": "/dev/sdf",
    "Ebs": {
      "VolumeSize": 500,
      "VolumeType": "gp3",
      "Encrypted": true,
      "DeleteOnTermination": false
    }
  }
]
```

```bash
aws ec2 describe-instance-type-offerings --region ap-northeast-2 \
  --location-type availability-zone \
  --filters Name=instance-type,Values=m6id.4xlarge

aws ec2 run-instances --region ap-northeast-2 \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type m6id.4xlarge \
  --security-group-ids sg-0123456789abcdef0 \
  --iam-instance-profile Name=wgs-align-role \
  --block-device-mappings file://mapping.json \
  --metadata-options HttpTokens=required \
  --tag-specifications \
    'ResourceType=instance,Tags=[{Key=Name,Value=wgs-align},{Key=Owner,Value=kim}]' \
    'ResourceType=volume,Tags=[{Key=Project,Value=wgs-align},{Key=Owner,Value=kim}]'
```

서브넷을 지정하지 않으면 기본 VPC의 서브넷에 인스턴스가 만들어지고, 가용 영역을 직접 정하려면 그 영역에 있는 서브넷의 ID를 `--subnet-id`에 적는다. `mapping.json`에 루트 볼륨을 적지 않았으므로 루트 볼륨은 AMI에 정해진 크기와 삭제 설정을 따른다. `/dev/sdf`는 요청할 때 쓰는 이름이고, 서버 안에서는 `/dev/nvme1n1` 같은 이름으로 나타난다. 인스턴스 메타데이터는 서버 안에서만 읽을 수 있는 인스턴스 정보이며 Role의 임시 자격 증명도 여기에서 받는다. `--metadata-options`의 `HttpTokens=required`는 메타데이터를 세션 토큰이 필요한 IMDSv2 방식으로만 읽게 한다. 태그에 소유자와 과제 이름을 적어 두면 나중에 누가 만든 서버와 볼륨인지 찾을 수 있다. 같은 명령에 `--dry-run`을 넣으면 인스턴스를 만들지 않고 권한만 검사하며, 권한이 있으면 `DryRunOperation`, 없으면 `UnauthorizedOperation`이라는 오류 메시지가 나온다. 명령이 성공하면 `i-`로 시작하는 인스턴스 ID가 출력되고, 접속하거나 중지할 때 이 ID를 쓴다. 인스턴스 상태가 `running`이 된 때부터 유형에 정해진 요금이 초 단위로 붙고, 시작할 때마다 최소 1분의 요금을 낸다.

---

## 접속 경로와 권한

AWS는 22번 포트의 인바운드를 막고, 서버에 직접 들어가 명령을 실행해야 할 때는 Session Manager를 쓰라고 권한다 ([AWS 2026, SEC06-BP03 Reduce manual management and interactive access](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_protect_compute_reduce_manual_management.html)). Session Manager는 AWS Systems Manager의 기능으로, 서버에 설치된 SSM Agent가 AWS로 연결을 열고 그 연결로 셸의 입력과 출력을 주고받는다. 이 방식에는 인바운드 규칙과 키 페어가 필요하지 않다. 서버의 Role에 관리형 정책 `AmazonSSMManagedInstanceCore`를 연결하고, 서버에서 Systems Manager의 엔드포인트로 나가는 HTTPS(443번 포트) 연결을 허용한다 ([AWS 2026, Session Manager prerequisites](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-prerequisites.html)). Amazon Linux 2023의 표준 AMI에는 SSM Agent가 들어 있다. 접속하는 사람의 IAM 권한에는 `ssm:StartSession`이 필요하고, 터미널에서 접속하려면 AWS CLI와 Session Manager plugin을 자기 컴퓨터에 설치한다. 아래의 첫 명령은 서버의 셸을 연다. 두 번째 명령은 서버의 8888번 포트를 자기 컴퓨터의 8888번 포트로 전달하므로, 보안 그룹에서 포트를 열지 않고도 브라우저에서 `http://localhost:8888`로 Jupyter를 쓸 수 있다. 세션은 기본으로 20분 동안 입력이 없으면 끊기므로 ([AWS 2026, Specify an idle session timeout value](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-preferences-timeout.html)), 몇 시간 걸리는 정렬은 접속이 끊겨도 계속 실행되도록 `tmux`나 `screen` 안에서 시작한다. Amazon Linux 2023의 표준 AMI에는 `screen`이 들어 있고, `tmux`는 `sudo dnf install tmux`로 설치한다. 셸 세션의 내용은 CloudWatch Logs나 S3에 기록하도록 설정할 수 있으며, 포트 포워딩과 SSH로 연결한 세션의 내용은 기록되지 않는다.

```bash
aws ssm start-session --region ap-northeast-2 --target i-0123456789abcdef0

aws ssm start-session --region ap-northeast-2 --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["8888"],"localPortNumber":["8888"]}'
```

SSH로 접속하려면 키 페어와 22번 포트의 인바운드 규칙이 필요하다. 키 페어는 인스턴스에 저장되는 공개 키와 사용자가 보관하는 개인 키로 이루어진다. 개인 키 파일을 가진 사람은 누구나 그 서버에 접속할 수 있고, AWS는 개인 키의 사본을 보관하지 않는다 ([AWS 2026, Amazon EC2 key pairs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html)). 연구실 구성원이 키 파일 하나를 함께 쓰면 누가 접속했는지 구분할 수 없으므로 사람마다 다른 키를 쓴다. 표 5-2의 EC2 Instance Connect는 키 페어를 따로 보관하지 않고 IAM 권한으로 접속하는 방법이지만 인바운드 규칙은 필요하다. 콘솔에서 Instance Connect를 쓸 때는 AWS가 관리하는 이 서비스의 IP 주소 범위 목록(prefix list)에서 오는 SSH를 허용한다 ([AWS 2026, Prerequisites for EC2 Instance Connect](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-prerequisites.html)). 콘솔에서 인스턴스를 만들면서 새 보안 그룹을 함께 만들면 모든 IP에서 오는 SSH를 허용하는 규칙이 들어가므로, 연구실이나 자기 컴퓨터의 IP 주소로 범위를 줄인다 ([AWS 2026, Amazon EC2 instance configuration parameters](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-launch-parameters.html)). 보안 그룹은 서브넷과 같은 VPC에 만들며, 인스턴스와 따로 만들면 인바운드 규칙은 없고 모든 아웃바운드가 허용된 상태로 시작한다. Session Manager만 쓰는 서버는 이 상태를 그대로 쓴다. 보안 그룹은 연결 상태를 기억하므로 서버가 먼저 보낸 요청의 응답은 인바운드 규칙이 없어도 들어온다. 그래서 인바운드 규칙이 없는 서버에서도 S3의 파일을 내려받고 패키지를 설치할 수 있다.

**표 5-2. Linux 인스턴스에 접속하는 방법.**

| 방법 | 인바운드 규칙 | 키 페어 | 필요한 권한과 프로그램 |
|---|---|---|---|
| Session Manager | 필요 없음 | 필요 없음 | 사용자의 IAM 권한, 인스턴스의 Role, SSM Agent |
| EC2 Instance Connect | 필요 | 필요 없음 | 사용자의 IAM 권한, 인스턴스의 Instance Connect 패키지 |
| SSH 클라이언트 | 필요 | 필요 | 자기 컴퓨터의 SSH 클라이언트와 개인 키 |

서버 안에서 실행한 명령이 S3에 접근할 때는 IAM Role의 권한을 쓴다. Role은 instance profile에 담아 인스턴스에 연결하며, 인스턴스 하나에 Role 하나를 연결할 수 있다 ([AWS 2026, IAM roles for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html)). Role은 IAM 콘솔의 `Create role`에서 `AWS service`와 `EC2`를 골라 만든다. 콘솔에서 만들면 같은 이름의 instance profile이 함께 생기고, AWS CLI로 만들 때는 instance profile을 따로 만든다. 정렬 서버의 Role에는 `AmazonSSMManagedInstanceCore`에 더해 두 버킷의 권한만 준다. 입력 버킷 `my-input-bucket`에는 `s3:ListBucket`과 `s3:GetObject`, 결과 버킷 `my-output-bucket`에는 `s3:ListBucket`과 `s3:PutObject`를 허용한다. 정책의 `Resource`에는 `s3:ListBucket`이면 버킷 ARN인 `arn:aws:s3:::my-input-bucket`을, 객체를 읽고 쓰는 권한이면 뒤에 `/*`를 더한 `arn:aws:s3:::my-input-bucket/*`를 적는다 ([AWS 2026, Examples of Amazon S3 bucket and user policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-policies-s3.html)). `s3:ListBucket`이 없으면 `aws s3 sync`와 `aws s3 ls`가 버킷의 객체 목록을 읽지 못한다 ([AWS 2026, ListObjectsV2](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListObjectsV2.html)). AWS CLI와 SDK는 Role의 임시 자격 증명을 인스턴스 메타데이터에서 받아 쓰고, 이 값은 만료되기 전에 자동으로 바뀐다. 서버에서 `aws sts get-caller-identity`를 실행하면 현재 어떤 Role로 요청을 보내는지 확인할 수 있다. 액세스 키를 노트북이나 설정 파일에 저장하면 파일을 복사한 사람도 같은 권한을 쓰게 되므로 서버에는 키를 두지 않는다. Role은 인스턴스를 실행한 뒤에도 연결하거나 바꿀 수 있어, 권한이 빠졌다는 이유로 서버를 다시 만들 필요는 없다. 임시 자격 증명이 발급되는 과정과 최소 권한 원칙은 2장에서 설명했다.

---

## EBS와 instance store의 운용

EC2 서버에서 쓰는 디스크는 EBS 볼륨과 instance store로 나뉜다. EBS 볼륨은 네트워크로 연결되는 블록 스토리지이고, 기본으로 만든 볼륨은 인스턴스에서 분리해 같은 가용 영역의 다른 인스턴스에 연결할 수 있다. Instance store는 인스턴스가 실행되는 호스트 컴퓨터에 물리적으로 연결된 디스크다 ([AWS 2026, Instance store temporary block storage](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html)). `m6id.4xlarge`의 950 GB NVMe 디스크가 여기에 들며 요금은 인스턴스 요금에 포함되어 있다. Instance store 볼륨은 인스턴스를 만들 때만 연결되고, 떼어 다른 인스턴스로 옮길 수 없다. 재부팅하면 데이터가 유지되지만 인스턴스를 중지하거나 종료하면 모든 블록이 지워지고, 디스크가 고장 나도 데이터를 잃는다 ([AWS 2026, Data persistence for instance store volumes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-store-lifetime.html)). 이 때문에 표 5-3처럼 다시 만들 수 있는 파일만 instance store에 둔다. S3에서 복사한 FASTQ와 `samtools sort`의 임시 BAM이 그런 파일이다. 작업 중인 결과와 설치한 프로그램은 EBS에 두고, 원본과 완성된 결과는 여러 서버에서 읽을 수 있는 S3에 보관한다.

**표 5-3. 정렬 작업에서 파일을 두는 위치.**

| 파일 | 위치 | 이유 |
|---|---|---|
| 원본 FASTQ, 완성된 BAM, CRAM, VCF | S3 | 인스턴스와 관계없이 보관하고 여러 서버에서 읽는다 |
| 복사한 FASTQ, sort 임시 BAM | Instance store | 읽고 쓰는 양이 많고 지워져도 다시 만들 수 있다 |
| 참조 유전체 인덱스, conda 환경, 쓰고 있는 BAM | 데이터 EBS 볼륨 | 서버를 중지해도 유지된다 |
| 운영체제 | 루트 EBS 볼륨 | 부팅에 필요하다 |

EBS 볼륨을 만들 때는 종류, 크기, 처리량을 정한다. 범용 SSD인 `gp3`의 저장 요금에는 초당 읽기와 쓰기 횟수인 IOPS 3,000과 초당 125 MiB의 처리량이 포함되어 있고, 더 필요하면 요금을 내고 따로 늘린다 ([AWS 2026, General Purpose SSD volumes](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html)). 초당 125 MiB로 100 GiB 파일을 처음부터 끝까지 읽으면 약 14분이 걸린다. 정렬처럼 큰 파일을 이어서 읽는 작업이 디스크를 기다린다면 IOPS보다 처리량을 먼저 늘린다. 인스턴스가 EBS와 주고받을 수 있는 속도에도 한도가 있으며, `m6id.4xlarge`가 계속 낼 수 있는 처리량은 초당 625 MB다 ([AWS 2026, General purpose instances](https://docs.aws.amazon.com/ec2/latest/instancetypes/gp.html)). `gp3a`는 만든 크기와 관계없이 실제로 저장한 양에 요금을 매기는 종류로, IOPS와 처리량의 요금은 따로 낸다. AWS는 250 GiB보다 작은 볼륨에는 `gp3`를, 1.5 TiB보다 크거나 빈 공간이 보통 250 GiB보다 많은 볼륨에는 `gp3a`를 권한다 ([AWS 2026, General Purpose SSD volumes](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html)). 사용 중인 볼륨의 크기는 늘릴 수 있지만 줄일 수는 없으며, 늘린 뒤에는 `sudo xfs_growfs /data`로 파일시스템도 늘린다 ([AWS 2026, Amazon EBS Elastic Volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-modify-volume.html)). 처음에는 작게 만들고 부족할 때 늘리면 쓰지 않는 용량에 요금을 내는 일을 줄일 수 있다.

새 볼륨과 instance store는 파일시스템을 만들고 마운트해야 쓸 수 있다. 서버 안의 NVMe 장치 이름은 볼륨을 요청할 때 적은 이름이나 순서와 다를 수 있으므로 `lsblk`의 크기와 일련번호로 구분한다 ([AWS 2026, EBS volumes and NVMe](https://docs.aws.amazon.com/ebs/latest/userguide/nvme-ebs-volumes.html)). EBS 볼륨의 `SERIAL` 열에는 볼륨 ID가 붙임표 없이 `vol0123456789abcdef0`처럼 나온다. `mkfs`는 장치에 있던 데이터를 지우므로, 전에 쓰던 EBS 볼륨을 다시 연결했을 때는 실행하지 않고 바로 마운트한다. `FSTYPE` 열이 비어 있으면 아직 파일시스템이 없는 장치다. `lsblk`는 크기를 GiB 단위로 나타낸다. EBS 볼륨의 `VolumeSize`도 GiB 단위이므로 500으로 만든 볼륨은 500G로 나오고, 950 GB instance store는 약 885G로 나온다. 아래의 첫 명령으로 장치 이름을 확인하고, 둘째 블록의 `DATA`와 `SCRATCH`를 그 이름으로 바꾼 뒤 실행한다. `/data`는 EBS 볼륨이고 `/scratch`는 instance store다. 두 이름이 뒤바뀌면 결과가 instance store에 저장되어 중지할 때 지워지므로, 마지막의 `df -h`에서 두 폴더의 크기를 확인한다. 서버를 다시 시작한 뒤에도 `/data`가 마운트되게 하려면 장치 이름보다 안정적인 UUID를 `/etc/fstab`에 적고 `nofail` 옵션을 넣는다. `nofail`이 있으면 볼륨을 찾지 못해도 부팅이 계속된다. `/scratch`는 서버를 중지할 때마다 지워져 파일시스템부터 새로 만들어야 하므로 `/etc/fstab`에 적지 않는다.

```bash
lsblk -o NAME,SIZE,SERIAL,FSTYPE,MOUNTPOINT
```

```bash
# lsblk에서 확인한 장치 이름으로 바꾼다
DATA=/dev/nvme1n1
SCRATCH=/dev/nvme2n1

sudo mkfs -t xfs "$DATA"
sudo mkfs -t xfs "$SCRATCH"
sudo mkdir -p /data /scratch
sudo mount "$DATA" /data
sudo mount "$SCRATCH" /scratch
sudo chown "$(id -un)" /data /scratch

echo "UUID=$(sudo blkid -s UUID -o value "$DATA") /data xfs defaults,nofail 0 2" | sudo tee -a /etc/fstab
df -h /data /scratch
```

정렬을 시작하기 전에 bwa-mem2와 samtools를 설치하고 참조 유전체의 인덱스를 만든다. 두 프로그램은 conda의 Bioconda 채널에 있다 ([Bioconda 2026, bwa-mem2](https://bioconda.github.io/recipes/bwa-mem2/README.html)). Amazon Linux 2023에는 conda가 들어 있지 않으므로 아래의 첫 블록으로 Miniforge를 설치하고 ([conda-forge 2026, Download](https://conda-forge.org/download/)) `/data/env`에 환경을 만든다. Session Manager는 `sh`로 셸을 열기 때문에 ([AWS 2026, Configure shell preferences](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-preferences-shell-config.html)) 블록을 실행하기 전에 `screen bash`를 따로 입력해 `screen` 안에서 bash를 연다. 접속이 끊겼다가 다시 들어오면 `screen -r`로 실행 중인 화면에 돌아간다. 새 셸을 열었을 때는 `bash`, `source /data/miniforge3/bin/activate`, `conda activate /data/env`를 차례로 실행한다. 유전체 길이가 N Gb이면 bwa-mem2의 인덱스를 만드는 데 28N GB의 메모리가 필요하므로 ([bwa-mem2 2026, README](https://github.com/bwa-mem2/bwa-mem2)), 약 3.1 Gb인 사람 유전체에는 약 87 GB를 쓴다. 이 작업은 128 GiB인 `r6id.4xlarge`에서 한 번만 실행한다. 이 서버도 `run-instances`의 `--instance-type`과 `Name`, `Project` 태그를 바꾸어 만들고 `/data`를 마운트하며, Role에는 `my-input-bucket`의 `ref/` 아래에 쓰는 `s3:PutObject`를 더한다. 참조 서열 `GRCh38.fa`는 미리 `my-input-bucket`의 `ref/`에 올려 둔다. 두 번째 블록이 오류 없이 끝나 인덱스가 S3에 복사되었으면 서버를 종료하고, `DeleteOnTermination`이 `false`여서 보존된 데이터 볼륨도 삭제한다. 정렬 서버에서는 첫 블록과 세 번째 블록을 실행한다. HG002는 유전체 분석의 표준 시료로 쓰이는 공개 샘플이고, `-R`은 어느 샘플에서 나온 리드인지를 BAM에 적는 옵션이다. `samtools sort`는 정렬할 리드가 정해진 메모리에 다 들어가지 않으면 일부를 정렬해 임시 BAM으로 쓰고 마지막에 병합한다. 임시 BAM은 기본으로 출력 파일과 같은 폴더에 생긴다. `-T /scratch/HG002`는 임시 파일을 instance store에 쓰게 하고, `-o /data/HG002.bam`은 완성된 BAM을 EBS에 쓰게 한다. 메모리가 모자라 bwa-mem2가 중단되면 `samtools sort`가 그때까지 받은 리드만으로 BAM을 만들 수 있다. `set -o pipefail`은 파이프의 앞쪽에 있는 bwa-mem2가 실패했을 때도 파이프 전체를 실패로 처리하고, `&&`는 앞의 명령이 성공했을 때만 다음 명령을 실행한다. 마지막의 `aws s3 ls`가 BAM과 인덱스의 크기를 출력하지 않으면 오류 메시지를 읽고 실패한 명령부터 다시 실행하며, 정렬이 중단되었으면 정렬부터 다시 실행한다. 두 파일이 버킷에 있으면 EBS의 BAM은 지워도 된다. 여러 샘플을 처리할 때는 샘플 하나가 끝날 때마다 `/scratch`의 FASTQ를 지워 다음 샘플에 쓸 공간을 만든다.

```bash
# 두 서버에서 각각 한 번 실행한다
curl -fsSL -o /data/Miniforge3.sh \
  https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
bash /data/Miniforge3.sh -b -p /data/miniforge3
source /data/miniforge3/bin/activate
conda create -y -p /data/env -c conda-forge -c bioconda bwa-mem2 samtools
conda activate /data/env
```

```bash
# 인덱스 서버(r6id.4xlarge)에서 한 번만 실행한다
aws s3 cp s3://my-input-bucket/ref/GRCh38.fa /data/ref/GRCh38.fa &&
  bwa-mem2 index /data/ref/GRCh38.fa &&
  aws s3 sync /data/ref/ s3://my-input-bucket/ref/
```

```bash
# 정렬 서버(m6id.4xlarge)에서 실행한다
set -o pipefail
aws s3 sync s3://my-input-bucket/ref/ /data/ref/
aws s3 sync s3://my-input-bucket/HG002/ /scratch/fastq/

bwa-mem2 mem -t 12 -R '@RG\tID:HG002\tSM:HG002\tPL:ILLUMINA' /data/ref/GRCh38.fa \
  /scratch/fastq/HG002_R1.fastq.gz /scratch/fastq/HG002_R2.fastq.gz |
  samtools sort -@ 8 -T /scratch/HG002 -o /data/HG002.bam - &&
  samtools index /data/HG002.bam &&
  aws s3 cp /data/HG002.bam s3://my-output-bucket/HG002/ &&
  aws s3 cp /data/HG002.bam.bai s3://my-output-bucket/HG002/ &&
  aws s3 ls s3://my-output-bucket/HG002/
```

---

## 중지와 종료 뒤의 데이터와 비용

중지(stop)한 인스턴스는 나중에 다시 시작할 수 있고, 종료(terminate)한 인스턴스는 되돌릴 수 없다. 애니메이션 5-1은 정렬을 마친 서버를 한 번 중지했다가 다시 시작하고 마지막에 종료하는 동안 파일이 어떻게 되는지를 보여 준다. 중지하면 메모리와 instance store의 데이터는 지워지고, 연결된 EBS 볼륨의 데이터는 유지된다 ([AWS 2026, How EC2 instance stop and start works](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/how-ec2-instance-stop-start-works.html)). 다시 시작한 인스턴스는 대개 다른 호스트 컴퓨터에서 실행되며, instance store는 빈 상태로 연결된다. 장치 이름을 `lsblk`로 다시 확인하고 `/scratch`의 `mkfs`, `mount`, `chown`만 다시 실행하며, BAM이 있는 `/data`에는 `mkfs`를 실행하지 않는다. 자동으로 받은 퍼블릭 IPv4 주소는 중지할 때 반납되고 시작할 때 새 주소를 받는다. Elastic IP와 프라이빗 IPv4 주소는 중지해도 바뀌지 않는다. 인스턴스 ID가 그대로이므로 Session Manager로는 같은 명령을 써서 다시 접속할 수 있다. 서버 안에서 `sudo shutdown -h now`를 실행해도 EBS를 루트로 쓰는 인스턴스는 기본으로 중지된다. 이때 종료되도록 바꾸는 설정이 `InstanceInitiatedShutdownBehavior`이므로, 작업이 끝난 뒤 자동으로 끄는 스크립트를 쓰기 전에 값을 확인한다.

<iframe src="../assets/animations/ch05-stop-terminate.html" title="중지와 종료 뒤에 EBS와 instance store의 파일이 어떻게 되는지 보이는 장면" loading="lazy" style="display:block;width:100%;height:491px;margin:1.5em 0 1em;border:0">

![중지와 종료 뒤에 EBS와 instance store의 파일이 어떻게 되는지 보이는 장면](../assets/animations/ch05-stop-terminate.png)

</iframe>

**애니메이션 5-1. 중지와 종료 뒤의 파일.** 리드의 색은 염색체를 나타내고, 회색은 아직 위치를 찾지 않은 리드다. `samtools sort`의 임시 BAM은 instance store에, 완성된 BAM은 데이터 EBS 볼륨에 쓴다. 서버를 중지하면 instance store에 있던 FASTQ와 `samtools flagstat`으로 만든 정렬 통계 `flagstat.txt`가 지워지고 EBS 볼륨 두 개는 유지된다. 종료하면 루트 볼륨이 삭제되고, `DeleteOnTermination`이 `false`인 데이터 볼륨과 S3에 복사한 BAM은 유지된다. 리드 24개는 가상의 예이며, 정지 화면은 종료한 뒤의 상태다.

종료하면 instance store의 데이터가 지워지고, EBS 볼륨의 삭제 여부는 볼륨마다 있는 `DeleteOnTermination` 값이 정한다. 값이 `true`이면 인스턴스와 함께 삭제되고 `false`이면 연결되지 않은 볼륨으로 계정에 보존된다. 기본값은 표 5-4처럼 볼륨을 연결한 때와 방법에 따라 다르다 ([AWS 2026, Preserve data when an instance is terminated](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/preserving-volumes-on-termination.html)). 같은 데이터 볼륨도 인스턴스를 만들 때 콘솔에서 추가하면 보존되고, AWS CLI로 추가하면서 값을 적지 않으면 삭제된다. 인스턴스를 시작한 뒤에는 콘솔의 Storage 탭이나 아래의 첫 명령으로 실제 값을 확인한다. 두 번째 명령은 실행 중인 인스턴스에서 `/dev/sdf` 볼륨의 값을 `false`로 바꾼다. 종료 방지 기능(`DisableApiTermination`)을 켜면 콘솔과 AWS CLI에서 실수로 종료하는 것을 막을 수 있지만, 서버 안에서 실행한 shutdown으로 종료되는 경우는 막지 못한다. 표 5-5처럼 루트 볼륨은 종료할 때 기본으로 삭제된다. 삭제된 EBS 볼륨은 특정 시점의 사본인 스냅샷이나 Recycle Bin의 보존 규칙을 미리 만들어 두었을 때만 복원할 수 있으므로 ([AWS 2026, Delete an Amazon EBS volume](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-deleting-volume.html)), 종료하기 전에 결과가 S3에 있는지 확인한다. 아래의 두 번째 블록은 서버를 중지하는 명령과 다시 시작하는 명령이다. 마지막 블록은 서버를 종료하고, 종료가 끝나기를 기다렸다가 보존된 데이터 볼륨을 삭제하며 되돌릴 수 없다.

```bash
aws ec2 describe-instances --region ap-northeast-2 \
  --instance-ids i-0123456789abcdef0 \
  --query 'Reservations[].Instances[].BlockDeviceMappings[].[DeviceName,Ebs.VolumeId,Ebs.DeleteOnTermination]' \
  --output table

aws ec2 modify-instance-attribute --region ap-northeast-2 \
  --instance-id i-0123456789abcdef0 \
  --block-device-mappings '[{"DeviceName":"/dev/sdf","Ebs":{"DeleteOnTermination":false}}]'
```

```bash
# 작업을 멈출 때
aws ec2 stop-instances --region ap-northeast-2 --instance-ids i-0123456789abcdef0

# 중지한 서버를 다시 쓸 때
aws ec2 start-instances --region ap-northeast-2 --instance-ids i-0123456789abcdef0
```

```bash
# 결과를 S3에 복사한 뒤에만 실행한다
aws ec2 terminate-instances --region ap-northeast-2 --instance-ids i-0123456789abcdef0
aws ec2 wait instance-terminated --region ap-northeast-2 --instance-ids i-0123456789abcdef0
aws ec2 delete-volume --region ap-northeast-2 --volume-id vol-0123456789abcdef0
```

**표 5-4. `DeleteOnTermination`을 지정하지 않았을 때의 기본값.**

| 볼륨 | 연결한 때 | 연결한 방법 | terminate할 때 |
|---|---|---|---|
| 루트 | 인스턴스를 만들 때 | 콘솔, AWS CLI | 삭제 |
| 루트 | 만든 뒤 | 콘솔, AWS CLI | 보존 |
| 데이터 | 인스턴스를 만들 때 | 콘솔 | 보존 |
| 데이터 | 인스턴스를 만들 때 | AWS CLI | 삭제 |
| 데이터 | 만든 뒤 | 콘솔, AWS CLI | 보존 |

**표 5-5. 재부팅, stop, terminate 뒤의 데이터와 요금.**

| 대상 | 재부팅 | stop | terminate |
|---|---|---|---|
| 메모리 | 지워짐 | 지워짐 | 지워짐 |
| Instance store | 유지 | 지워짐 | 지워짐 |
| 루트 EBS 볼륨 | 유지 | 유지 | 기본값은 삭제 |
| 데이터 EBS 볼륨 | 유지 | 유지 | `DeleteOnTermination` 값에 따름 |
| 자동 할당 퍼블릭 IPv4 | 유지 | 반납, 시작할 때 새 주소 | 반납 |
| 인스턴스 요금 | 계속 | 멈춤 | 멈춤 |
| EBS 저장 요금 | 계속 | 계속 | 보존된 볼륨만 계속 |

중지한 서버에서도 EBS 볼륨의 요금은 계속 나온다. 서울 리전에서 `gp3`의 저장 요금은 GB당 월 0.0912달러이므로 ([AWS 2026, Amazon EBS pricing](https://aws.amazon.com/ebs/pricing/)) 500 GiB 볼륨은 서버를 한 번도 켜지 않아도 한 달에 45.6달러다. 같은 서버를 하루 8시간 켜면 인스턴스 요금은 약 9.34달러이고, 30일 동안 계속 켜 두면 인스턴스 요금만 약 841달러다. 퍼블릭 IPv4 주소에는 시간당 0.005달러가 따로 붙어 30일이면 3.6달러다 ([AWS 2026, Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/)). 다음 날 이어서 쓸 서버는 중지하고, 결과를 S3에 옮겼고 같은 환경을 다시 만들 수 있으면 종료한 뒤 데이터 볼륨도 삭제한다. 중단된 뒤 다시 실행할 수 있는 정렬이나 permutation 작업은 온디맨드보다 싼 Spot Instance로 돌릴 수 있다. Spot은 AWS가 용량을 회수할 때 보통 2분 전에 알리고 ([AWS 2026, Spot Instance interruption notices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-instance-termination-notices.html)) 기본으로 인스턴스를 종료하므로 ([AWS 2026, Behavior of Spot Instance interruptions](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/interruption-behavior.html)), 중간 결과를 S3에 저장하고 다시 실행하는 방법이 필요하며 이 방법은 7장에서 설명한다. Jupyter처럼 오래 켜 두고 직접 조작하는 서버는 온디맨드로 쓴다. 인스턴스를 종료해도 보존된 볼륨, 스냅샷, Elastic IP에는 요금이 붙는다. AMI를 등록 해제해도 그 AMI에 연결된 스냅샷은 기본으로 삭제되지 않는다 ([AWS 2026, Deregister an Amazon EC2 AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/deregister-ami.html)). 아래 명령은 리전에 있는 연결되지 않은 볼륨, 자기 계정의 스냅샷, Elastic IP를 차례로 보여 준다. 여러 리전과 계정에서 쓰지 않는 자원을 찾고 예산 알림을 설정하는 방법은 20장에 있다.

```bash
aws ec2 describe-volumes --region ap-northeast-2 \
  --filters Name=status,Values=available \
  --query 'Volumes[].[VolumeId,Size,CreateTime]' --output table
aws ec2 describe-snapshots --region ap-northeast-2 --owner-ids self \
  --query 'Snapshots[].[SnapshotId,VolumeSize,StartTime]' --output table
aws ec2 describe-addresses --region ap-northeast-2
```
