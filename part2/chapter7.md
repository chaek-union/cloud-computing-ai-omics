# 7장. 대규모 작업 자동화 - Ansible, AWS Batch, Lambda

한 번 돌리는 데 5분 걸리는 permutation test를 10,000번 반복하려면 코어 하나로 833시간, 약 35일이 걸린다. 단일 코어 서버 50대에 200번씩 나누어 주면 계산은 17시간 안에 끝난다. 그 대신 서버 50대에 R과 패키지를 설치하고 스크립트를 복사해야 한다. 사람이 하나씩 접속해 설정하면 어떤 서버에는 다른 버전이 설치되고 어떤 서버에는 파일이 빠진다. 계산이 시작된 뒤에는 멈춘 서버가 있는지, 10,000번 가운데 몇 번이 끝났는지, 어느 번호를 다시 실행해야 하는지 확인해야 한다. 결과 파일을 모으고 다음 분석을 시작하는 일도 사람이 해야 한다. 인스턴스 한 대로 한두 번 분석할 때는 손으로 해도 되던 일이지만 같은 작업을 수백 번 넘게 반복하면 서버를 설정하고 실패를 확인하는 시간 때문에 분석이 늦어진다. AWS에서는 서버 설정을 Ansible에, 작업의 실행과 재시도를 AWS Batch에, 파일이 도착했을 때 다음 작업을 시작하는 일을 Lambda에 맡길 수 있다.

---

## 반복 실행에 필요한 세 가지 자동화

반복 실행을 자동화하는 일은 구성 관리(configuration management), 배치 실행(batch execution), 이벤트 자동화(event automation)로 나눌 수 있다(**표7-1**). 구성 관리는 여러 서버에 같은 프로그램과 같은 파일을 두는 일이다. 배치 실행은 많은 작업을 대기열에 넣고 작업마다 계산 자원을 배정하고 실패한 작업을 다시 실행하는 일이다. 이벤트 자동화는 파일이 S3에 올라오거나 작업의 상태가 바뀔 때 정해 둔 코드를 실행하는 일이다. Permutation test에서는 R과 스크립트를 서버에 설치하는 일이 구성 관리이고 10,000번의 반복을 실행하며 실패한 번호를 다시 돌리는 일이 배치 실행이다. 입력 파일이 올라오면 작업을 제출하고 작업이 실패하면 알림을 보내는 일은 이벤트 자동화다. 세 도구 가운데 필요한 것만 쓴다. Batch를 쓰면 R과 패키지를 컨테이너 이미지에 한 번 넣어 두고 모든 작업에서 같은 이미지를 실행하므로 Ansible 없이도 환경이 같다. 계산에 쓴 서버와 컨테이너는 작업이 끝나면 지우므로 어느 도구를 쓰든 입력과 결과는 S3에 둔다.

**표 7-1. Ansible, AWS Batch, Lambda가 하는 일.**

| 도구 | 하는 일 | 오믹스 분석의 예 |
|---|---|---|
| Ansible | 여러 서버에 같은 환경을 설치한다 | Permutation test를 실행할 EC2에 R, 패키지, 스크립트를 설치한다 |
| AWS Batch | 작업을 대기열에 넣어 실행하고 재시도와 용량 조절을 맡는다 | 샘플별 QC, Monte Carlo simulation, 컨테이너로 만든 정렬 단계를 실행한다 |
| AWS Lambda | 이벤트가 생기면 짧은 코드를 실행한다 | S3에 올라온 파일을 검사하고 Batch 작업을 제출하고 알림을 보낸다 |

---

## Ansible을 이용한 서버 환경 구성

Ansible은 서버가 갖추어야 할 상태를 YAML 파일인 playbook에 적고 그 내용을 여러 서버에 똑같이 적용하는 도구다 ([Ansible 2026, Introduction to Ansible](https://docs.ansible.com/ansible/latest/getting_started/introduction.html)). 관리할 서버에 전용 프로그램을 설치하지 않고 SSH로 접속해 작업한다. Playbook에는 작업(task)을 실행할 순서대로 적으며 작업마다 패키지 설치나 파일 복사 같은 일을 하는 module을 하나씩 부른다. Ansible은 한 작업을 모든 서버에서 마친 뒤 다음 작업으로 넘어간다. 대부분의 module은 서버가 이미 적어 둔 상태인지 먼저 확인하고 같으면 아무것도 바꾸지 않는다 ([Ansible 2026, Ansible playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html)). **그림7-1a**는 사람이 하나씩 설정한 서버 네 대다. R이나 분석 폴더, 스크립트가 없는 서버도 있고 옛 스크립트가 들어 있는 서버도 있다. 여기에 playbook을 실행하면 서버마다 부족한 항목만 바뀌어 네 대가 같은 상태가 된다(**그림7-1b**). 서버를 몇 대 더 만든 뒤 같은 playbook을 다시 실행해도 이미 설정한 서버는 그대로이고 새 서버만 바뀐다.

![사람이 설정해 상태가 서로 다른 서버 네 대와 playbook을 실행해 상태가 같아진 서버 네 대](../assets/figures/ch07_fig01_ansible-playbook_v2.png)

**그림 7-1. Playbook을 이용한 서버 환경의 통일.** (a) 사람이 하나씩 설정한 서버 네 대. R이 없는 서버, 분석 폴더와 스크립트가 없는 서버, 옛 스크립트가 들어 있는 서버가 섞여 있다. (b) 같은 서버에 playbook을 실행한 결과. `changed`는 Ansible이 바꾼 항목이고 `ok`는 이미 맞아서 그대로 둔 항목이다. 서버의 상태와 스크립트 버전은 가상의 예다.

아래의 두 파일은 permutation test용 Ubuntu 서버에 R과 분석 스크립트를 설치한다. 첫 파일은 작업할 서버를 찾는 inventory다. `amazon.aws.aws_ec2` plugin은 태그와 리전으로 EC2 인스턴스를 검색하므로 서버의 주소를 손으로 적지 않아도 된다 ([Ansible 2026, amazon.aws.aws_ec2 inventory](https://docs.ansible.com/ansible/latest/collections/amazon/aws/aws_ec2_inventory.html)). 파일 이름은 `aws_ec2.yml`로 끝나야 하고 명령을 실행하는 컴퓨터에는 `amazon.aws` collection(module과 plugin의 묶음)과 Python 패키지 `boto3`, `botocore`가 있어야 한다. EC2를 조회할 수 있는 AWS 자격 증명도 설정하고 서버에 접속할 SSH 키는 `--private-key`로 지정한다. 둘째 파일이 playbook이고 `permute.R`은 이 파일과 같은 폴더에 둔다. `state: present`는 R이 설치되어 있는지만 확인하고 버전은 비교하지 않는다. 모든 서버에 같은 버전을 설치하려면 `r-base=버전`과 R 본체인 `r-base-core=버전`을 함께 적고 R 패키지를 설치하는 작업은 따로 더한다 ([Ansible 2026, ansible.builtin.apt module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/apt_module.html)). 리전과 태그, 파일 이름은 자기 환경에 맞게 바꾼다.

```yaml
# lab.aws_ec2.yml
plugin: amazon.aws.aws_ec2
regions:
  - ap-northeast-2
filters:
  tag:Project: permutation
  instance-state-name: running
```

```yaml
# permutation.yml
- name: Permutation 서버 설정
  hosts: all
  remote_user: ubuntu
  become: true
  tasks:
    - name: R 설치
      ansible.builtin.apt:
        name: r-base
        state: present
        update_cache: true
    - name: 분석 폴더 생성
      ansible.builtin.file:
        path: /opt/permutation
        state: directory
        owner: ubuntu
        mode: "0755"
    - name: 분석 스크립트 복사
      ansible.builtin.copy:
        src: permute.R
        dest: /opt/permutation/permute.R
        mode: "0755"
```

```bash
ansible-playbook -i lab.aws_ec2.yml --private-key ~/.ssh/lab-key.pem permutation.yml
```

Ansible은 기본 설정에서 한 번에 서버 5대씩 작업하므로 서버가 50대면 `-f 30`처럼 동시에 작업할 수를 늘린다 ([Ansible 2026, Controlling playbook execution](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_strategies.html)). 어떤 서버에서 작업이 실패하면 그 서버는 나머지 작업에서 빠지고 마지막에 서버별로 성공과 실패의 수가 나온다. 같은 방법으로 환경 변수를 설정하고 참조 유전체를 내려받고 서버마다 맡을 반복 번호를 나누고 로그를 모을 위치를 정할 수 있다. 버전까지 적은 playbook을 Git에 넣어 두면 무엇을 어떤 순서로 설치했는지 기록되므로 몇 달 뒤에 같은 분석을 다시 하거나 다른 학생이 이어받을 때 저장소에 그 버전이 있는 동안에는 같은 서버를 다시 만들 수 있다. EC2 인스턴스를 만드는 일도 Ansible로 할 수 있다. `amazon.aws.ec2_instance`는 On-Demand 인스턴스를 만들고 Spot Instance를 만들 때는 `amazon.aws.ec2_spot_instance`를 쓴다 ([Ansible 2026, amazon.aws.ec2_instance module](https://docs.ansible.com/ansible/latest/collections/amazon/aws/ec2_instance_module.html)). 다만 Ansible은 playbook 실행이 끝나면 서버를 지켜보지 않는다. 계산 도중 멈춘 작업을 다시 실행하고 대기 중인 작업의 수에 맞춰 서버를 늘리거나 줄이고 수천 개 작업의 상태를 추적하는 일은 AWS Batch로 한다.

---

## AWS Batch의 구성 요소와 작업 실행

AWS Batch는 컨테이너로 만든 작업을 대기열에 받아 계산 자원을 배정하고 실행하는 관리형 서비스다 ([AWS 2026, What is AWS Batch?](https://docs.aws.amazon.com/batch/latest/userguide/what-is-batch.html)). 사용자는 작업 정의(job definition), 작업 대기열(job queue), 컴퓨팅 환경(compute environment)을 만들어 두고 작업(job)을 제출한다(**그림7-2**). 작업 정의에는 컨테이너 이미지, 실행할 명령, 필요한 vCPU와 메모리, 작업이 S3를 읽고 쓸 때 사용할 IAM Role을 적는다. 작업 대기열은 제출한 작업이 자원을 배정받을 때까지 기다리는 곳이다. 대기열 하나에 컴퓨팅 환경을 세 개까지 순서를 정해 연결할 수 있고 따로 정하지 않으면 먼저 제출한 작업부터 실행한다. 급한 작업을 넣는 대기열에는 높은 우선순위를 줄 수 있다 ([AWS 2026, Components of AWS Batch](https://docs.aws.amazon.com/batch/latest/userguide/batch_components.html); [AWS 2026, AWS Batch service quotas](https://docs.aws.amazon.com/batch/latest/userguide/service_limits.html)). 컴퓨팅 환경에는 On-Demand와 Spot 가운데 무엇을 쓸지, 어떤 인스턴스 타입을 허용할지, vCPU를 최소 몇 개에서 최대 몇 개까지 쓸지 적는다. EC2 인스턴스 외에 서버를 직접 관리하지 않고 컨테이너를 실행하는 AWS Fargate와 Amazon ECS Managed Instances에서도 작업을 실행할 수 있다. Batch 자체는 별도 관리 서버를 상시 띄우지 않으며 작업을 실행하는 동안 배정된 EC2나 Fargate 계산 자원만 사용한다 ([AWS 2026, What is AWS Batch?](https://docs.aws.amazon.com/batch/latest/userguide/what-is-batch.html)).

![작업 정의와 작업 대기열, 컴퓨팅 환경을 거쳐 컨테이너가 실행되고 결과가 S3에 저장되는 AWS Batch의 구성](../assets/figures/ch07_fig02_batch-components_v2.png)

**그림 7-2. AWS Batch의 구성 요소.** (a) 작업 정의에는 컨테이너 이미지, 명령, vCPU와 메모리, IAM Role을 적고 작업을 제출하는 명령에서 작업 정의와 대기열의 이름을 지정한다. (b) 제출한 작업은 작업 대기열에서 순서를 기다린다. (c) 컴퓨팅 환경의 인스턴스에서 vCPU가 비면 Batch가 다음 작업의 컨테이너를 실행한다. 결과 파일은 작업이 S3에 저장하고 화면에 출력한 내용은 CloudWatch Logs에 저장된다. 이름과 수치는 가상의 예다.

Batch가 관리하는 컴퓨팅 환경에서는 대기열의 작업에 필요한 만큼 vCPU 수가 최솟값과 최댓값 사이에서 늘고 줄어든다 ([AWS 2026, ComputeResource](https://docs.aws.amazon.com/batch/latest/APIReference/API_ComputeResource.html)). 최솟값을 0으로 정하면 실행할 작업이 없을 때 인스턴스를 모두 종료할 수 있다. 제출한 작업은 `SUBMITTED` 상태가 되고 먼저 끝나야 할 다른 작업이 있으면 `PENDING`에서 기다린다. 실행할 조건이 되면 `RUNNABLE`로 바뀌고 자원을 배정받으면 `STARTING`에서 컨테이너 이미지를 내려받은 뒤 `RUNNING`으로 넘어간다 ([AWS 2026, Job states](https://docs.aws.amazon.com/batch/latest/userguide/job_states.html)). 프로그램의 종료 코드가 0이면 `SUCCEEDED`, 0이 아니면 재시도 횟수가 아직 있는 작업은 `RUNNABLE`로 돌아가고 재시도 횟수를 다 쓴 작업은 `FAILED`가 된다. 기본 설정에서는 재시도 없이 한 번만 실행한다. 애니메이션 7-1에서는 vCPU를 1개씩 쓰는 작업 40개를 최대 16 vCPU인 컴퓨팅 환경에 제출한다. 인스턴스 한 대당 vCPU가 4개이므로 네 대까지 늘어난 뒤에는 나머지 작업이 `RUNNABLE`에서 기다리다가 vCPU가 빌 때마다 하나씩 실행되고 대기열이 비면 인스턴스가 차례로 종료된다. 최댓값보다 많은 vCPU가 필요할 만큼 작업을 제출하면 동시에 점유하는 vCPU 수는 최댓값 부근에서 제한되고 전체 완료 시각이 늦어진다. 누적 계산 자원 사용량은 작업의 수와 개별 실행 시간에 비례해 늘어난다. 인스턴스를 고르는 방식에 따라 vCPU 수가 최댓값을 인스턴스 한 대만큼 넘을 때도 있다. 작업이 `RUNNABLE` 상태에서 오래 대기하면 컴퓨팅 환경의 최댓값, 허용한 인스턴스 타입, 계정에 허용된 vCPU 한도(quota)를 차례로 확인한다.

<iframe src="../assets/animations/ch07-batch-queue-scaling.html" title="대기열의 작업 수에 따라 인스턴스가 늘고 줄어드는 AWS Batch" loading="lazy" style="display:block;width:100%;height:515px;margin:1.5em 0 1em;border:0">

![대기열의 작업 수에 따라 인스턴스가 늘고 줄어드는 AWS Batch](../assets/animations/ch07-batch-queue-scaling.png)

</iframe>

**애니메이션 7-1. 대기열의 길이에 따른 인스턴스 수의 변화.** 카드 하나가 vCPU 1개를 쓰는 작업이고 인스턴스 한 대에는 vCPU가 4개 있다. 노란색은 방금 vCPU를 배정받은 작업이고 카드 안의 막대는 작업이 진행된 정도다. 아래 그래프는 `RUNNABLE`에서 기다리는 작업의 수와 실행 중인 인스턴스의 vCPU 수를 같은 시간 축에 그렸다. 작업의 수와 실행 시간은 가상의 예다.

Permutation test처럼 명령은 같고 입력만 다른 작업은 array job으로 한 번에 제출한다. 배열의 크기는 2부터 10,000까지이므로 10,000회 반복을 하위 작업(child job) 10,000개로 제출할 수 있다 ([AWS 2026, Array jobs](https://docs.aws.amazon.com/batch/latest/userguide/array_jobs.html)). 하위 작업은 0부터 시작하는 자기 번호를 환경 변수 `AWS_BATCH_JOB_ARRAY_INDEX`로 받는다. 아래 `run.sh`는 이 번호에 1을 더해 random seed로 쓰고 결과를 번호가 들어간 이름으로 S3에 저장한다. S3의 파일 목록과 1부터 10,000까지의 번호를 비교하면 끝나지 않은 반복을 찾을 수 있다. 샘플별로 분석할 때는 샘플과 파일 경로를 한 줄씩 적은 manifest를 S3에 두고 번호에 해당하는 줄을 읽게 한다. 버킷, 대기열, 작업 정의의 이름은 가상의 값이다. 컨테이너 이미지에는 R과 AWS CLI를 설치하고 `run.sh`는 `PATH`에 들어 있는 `/usr/local/bin`에, `permute.R`은 작업 폴더에 넣는다. `permute.R`은 `--seed`와 `--out` 인수를 받도록 작성하고 `run.sh`에는 실행 권한을 준다. 작업 정의에서는 명령을 `run.sh`로 정하고 IAM Role에 결과 버킷에 쓰는 권한을 준다.

```bash
#!/bin/bash
# run.sh: 하위 작업 하나가 permutation을 한 번 실행한다
set -euo pipefail
seed=$((AWS_BATCH_JOB_ARRAY_INDEX + 1))
Rscript permute.R --seed "$seed" --out "perm_${seed}.tsv"
aws s3 cp "perm_${seed}.tsv" "s3://lab-example-results/permutation/perm_${seed}.tsv"
```

```bash
aws batch submit-job \
  --job-name permutation-test \
  --job-queue lab-queue \
  --job-definition permutation-r \
  --array-properties size=10000 \
  --retry-strategy attempts=3 \
  --timeout attemptDurationSeconds=1800
```

`--retry-strategy attempts=3`은 작업이 실패하면 처음 실행을 포함해 세 번까지 시도하라는 뜻이다. `--timeout`은 한 번의 시도가 1,800초를 넘으면 작업을 종료한다. 시간 초과로 종료된 작업은 다시 시도하지 않으므로 평소 실행 시간보다 넉넉하게 정한다 ([AWS 2026, Job timeouts](https://docs.aws.amazon.com/batch/latest/userguide/job_timeouts.html)). 하위 작업 하나가 끝내 실패해도 다른 하위 작업은 계속 실행되고 모두 끝난 뒤 상위 작업이 `FAILED`가 된다. 상위 작업은 그때까지 `PENDING`으로 표시된다 ([AWS 2026, Job states](https://docs.aws.amazon.com/batch/latest/userguide/job_states.html)). 실패한 이유는 로그를 저장하는 서비스인 CloudWatch Logs의 `/aws/batch/job` 로그 그룹에서 찾는다. 이 로그는 기본 설정에서 지워지지 않으므로 보관 기간을 정해 둔다. 몇 초 만에 끝나는 계산은 작업을 배정하는 시간이 계산 시간보다 길 수 있다. AWS는 이런 계산을 여러 개 묶어 작업 하나가 3~5분 걸리게 하라고 권한다 ([AWS 2026, When to use AWS Batch](https://docs.aws.amazon.com/batch/latest/userguide/bestpractice1.html)). 한 번에 5분 걸리는 이 예의 permutation은 묶지 않아도 된다.

대규모 병렬 배치 작업을 탄력적으로 처리하려면 컴퓨팅 환경을 Spot Instance로 만든다. Spot Instance는 EC2의 유휴 용량을 활용해 대규모 병렬 작업을 처리하되 AWS에 용량이 필요해지면 인스턴스를 중단해 종료하거나 중지하거나 최대 절전 상태로 바꾸는 실행 방식이다. 보통 2분 전에 알리지만 그 알림이 반드시 온다고 보장하지는 않는다 ([AWS 2026, Best practices for Amazon EC2 Spot](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html); [AWS 2026, Spot Instance interruption notices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-instance-termination-notices.html)). 샘플별 정렬, permutation test, Monte Carlo simulation, bootstrap, 매개변수 조합 탐색처럼 작업이 서로 독립적이고 실패한 작업만 다시 실행하면 되는 계산에 알맞다. 입력과 결과를 S3에 두고 재시도 횟수를 정해 두면 중단된 인스턴스에서 실행하던 작업만 다시 실행된다. 여러 시간 걸리는 작업은 중간 결과를 S3에 저장해 이어서 실행하게 하거나 짧은 작업으로 나눈다. AWS는 Spot에서 한 시간 이상 걸리는 작업을 피하고 30분 이하로 나누라고 권한다 ([AWS 2026, Use Amazon EC2 Spot best practices for AWS Batch](https://docs.aws.amazon.com/batch/latest/userguide/bestpractice6.html)). 중단된 작업의 재시도 조건, 인스턴스 타입과 가용 영역을 여러 개 허용하는 방법, 계정의 vCPU quota, 반복 여러 개를 샤드(shard)라는 단위로 묶는 방법은 8장에서 설명한다.

---

## Lambda를 이용한 이벤트 자동화

AWS Lambda는 서버를 만들지 않고 짧은 코드를 실행하는 서비스다 ([AWS 2026, What is AWS Lambda?](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)). 코드를 함수로 등록하고 S3에 새 객체가 생기는 것 같은 이벤트를 연결해 두면 이벤트가 생길 때마다 Lambda가 함수를 실행한다. 함수는 이벤트가 들어올 때만 실행되어 메모리와 실행 시간만큼 계산 자원을 쓰고 이벤트가 없을 때는 유휴 서버를 켜 두지 않는다. 오믹스 분석에서는 업로드된 파일의 검사, 메타데이터 확인, manifest 작성, Batch 작업이나 HealthOmics run의 시작, 알림 발송에 쓴다. 2026년 12월 기준으로 한 번의 실행은 최대 30분이고 메모리와 임시 저장소 `/tmp`는 각각 최대 10,240 MB다 ([AWS 2026, Lambda quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)). 한 사람의 whole genome FASTQ는 수십 GB 이상이므로 `/tmp`에 내려받아 정렬할 수 없다. 정렬, variant calling, 여러 샘플의 joint genotyping처럼 오래 걸리거나 큰 임시 저장소가 필요한 계산은 Batch, EMR(9장), HealthOmics(10장)에서 실행한다. Lambda 함수에는 입력을 확인하고 이런 서비스에 작업을 제출하는 일만 맡긴다.

시퀀싱 센터가 S3 버킷에 FASTQ를 올리는 경우를 예로 들 수 있다(**그림7-3**). S3의 알림은 객체가 하나 생길 때마다 발생하므로 FASTQ에 연결하면 샘플 네 개의 R1과 R2에 함수가 여덟 번 실행되고 먼저 실행된 함수는 아직 올라오지 않은 파일을 찾지 못한다. 그래서 센터가 모든 FASTQ를 올린 뒤 마지막에 샘플 이름과 FASTQ 파일 이름을 적은 표인 sample sheet를 올리기로 정하고 이름이 `samplesheet.csv`로 끝나는 객체에만 알림을 연결한다. S3 알림은 객체 이름의 앞부분(prefix)과 뒷부분(suffix)으로 대상을 고를 수 있다 ([AWS 2026, Configuring event notifications using object key name filtering](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-filtering.html)). 함수는 sample sheet를 읽어 적혀 있는 FASTQ가 모두 S3에 있는지 확인한다. 모두 있으면 샘플 수만큼의 array job을 Batch에 제출하고 빠진 파일이 있으면 오류를 내고 끝난다. 각 하위 작업은 sample sheet에서 자기 번호에 해당하는 줄을 읽어 샘플 하나를 정렬한다. 머리글 다음 줄이 0번이다. Batch는 작업의 상태가 바뀔 때마다 Amazon EventBridge에 이벤트를 보낸다. EventBridge는 이벤트를 다른 서비스로 전달하므로 `FAILED` 이벤트를 알림 발송 서비스인 Amazon SNS에 연결하면 실패한 작업을 메일로 알릴 수 있다 ([AWS 2026, Sending Amazon SNS alerts for failed job events](https://docs.aws.amazon.com/batch/latest/userguide/batch_sns_tutorial.html)).

![시퀀싱 센터의 업로드에서 Lambda의 검사와 Batch 작업 제출, 실패 알림까지의 과정](../assets/figures/ch07_fig03_s3-lambda-batch_v2.png)

**그림 7-3. S3 업로드로 시작하는 정렬 작업.** (a) 시퀀싱 센터가 FASTQ를 모두 올린 뒤 sample sheet를 올린다. (b) Sample sheet가 생기면 Lambda 함수가 실행되어 적혀 있는 FASTQ가 모두 있는지 확인한다. `P4_R2.fastq.gz`가 빠진 아래쪽에서는 작업을 제출하지 않는다. (c) 모두 있으면 샘플마다 하위 작업이 하나인 array job을 제출한다. 정렬 결과인 BAM은 S3에 저장한다. 실패한 작업은 EventBridge와 SNS를 거쳐 연구자에게 메일로 알린다. 샘플과 버킷의 이름은 가상의 예다.

아래는 이 검사와 제출을 하는 Python 함수다. Sample sheet에는 `sample`, `fastq_1`, `fastq_2` 열이 있고 FASTQ가 `incoming/run042/`처럼 같은 폴더에 있다고 가정한다. 대기열과 작업 정의의 이름은 함수의 환경 변수로 받고 sample sheet의 S3 경로는 환경 변수 `SAMPLE_SHEET`로 하위 작업에 넘긴다. 함수의 IAM Role에는 버킷의 목록과 객체를 읽는 권한, `batch:SubmitJob` 권한, 로그를 쓰는 권한을 준다. `list_objects_v2`는 한 번에 객체를 1,000개까지 돌려주므로 한 폴더의 파일이 그보다 많으면 목록을 끝까지 나누어 읽는 `boto3`의 paginator를 쓴다. Lambda의 제한 시간은 기본 3초이므로 1분 정도로 늘린다 ([AWS 2026, Configure Lambda function timeout](https://docs.aws.amazon.com/lambda/latest/dg/configuration-timeout.html)). Array job의 크기는 2 이상이어야 하므로 이 함수는 샘플이 둘 이상일 때 쓴다. 함수가 오류를 내면 Lambda는 기본 설정에서 1분 뒤에 다시 실행하고 또 실패하면 2분 뒤에 한 번 더 실행한다 ([AWS 2026, How Lambda handles errors and retries with asynchronous invocation](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html)). 그때까지 파일이 없으면 작업이 제출되지 않으므로 빠진 파일을 올린 뒤 sample sheet를 다시 올린다. 앞에서 연결한 메일은 Batch 작업의 실패만 알린다. 함수의 실패도 메일로 받으려면 함수의 on-failure destination을 SNS로 정하고 함수의 IAM Role에 `sns:Publish` 권한을 더한다 ([AWS 2026, Capturing records of Lambda asynchronous invocations](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-retain-records.html)).

```python
import csv
import io
import os
from urllib.parse import unquote_plus

import boto3

s3 = boto3.client("s3")
batch = boto3.client("batch")


def lambda_handler(event, context):
    info = event["Records"][0]["s3"]
    bucket = info["bucket"]["name"]
    key = unquote_plus(info["object"]["key"])  # 예: incoming/run042/samplesheet.csv
    folder = key.rsplit("/", 1)[0]

    body = s3.get_object(Bucket=bucket, Key=key)["Body"].read().decode("utf-8")
    samples = list(csv.DictReader(io.StringIO(body)))

    found = s3.list_objects_v2(Bucket=bucket, Prefix=folder + "/")
    uploaded = {obj["Key"].rsplit("/", 1)[1] for obj in found["Contents"]}
    needed = [row[col] for row in samples for col in ("fastq_1", "fastq_2")]
    missing = [name for name in needed if name not in uploaded]
    if missing:
        raise FileNotFoundError(f"S3에 없는 FASTQ: {missing}")

    job = batch.submit_job(
        jobName="align-" + folder.rsplit("/", 1)[-1],
        jobQueue=os.environ["JOB_QUEUE"],
        jobDefinition=os.environ["JOB_DEFINITION"],
        arrayProperties={"size": len(samples)},
        containerOverrides={
            "environment": [{"name": "SAMPLE_SHEET", "value": f"s3://{bucket}/{key}"}]
        },
    )
    return job["jobId"]
```

실제로 쓸 때는 같은 이벤트가 두 번 이상 올 수 있다는 점을 고려한다. S3의 알림은 적어도 한 번 전달되도록 만들어져 있어 드물게 중복된다 ([AWS 2026, Amazon S3 Event Notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html)). 제출한 run의 이름을 S3나 DynamoDB(키로 값을 찾는 데이터베이스)에 기록하고 이미 있는 이름이면 작업을 다시 제출하지 않게 한다. 함수가 결과를 입력과 같은 버킷에 쓰면 그 결과가 다시 함수를 실행해 끝없이 반복될 수 있다. AWS는 입력과 결과의 버킷을 나누거나 입력이 들어오는 prefix에만 알림을 연결하라고 안내한다 ([AWS 2026, Process Amazon S3 event notifications with Lambda](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html)). Lambda 함수 안에서 Batch 작업이 끝나기를 기다리면 대기 시간 동안에도 함수 실행 시간이 계속 소모되고 30분이 지나면 함수가 종료된다. 정렬이 끝난 뒤 variant calling을 하고 다시 QC를 하는 것처럼 단계가 이어지면 AWS Step Functions를 쓴다. Step Functions의 단계를 `batch:submitJob.sync`로 적으면 Batch 작업을 제출하고 끝날 때까지 기다린 뒤 다음 단계를 시작한다 ([AWS 2026, Run AWS Batch workloads with Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/connect-batch.html)).

---

## 작업에 맞는 도구 선택

먼저 자동화하려는 일이 **표7-1**의 어느 줄에 해당하는지 확인한다. 직접 관리할 서버가 여러 대이고 프로그램과 파일을 같게 맞춰야 하면 Ansible을 쓴다. 독립적인 계산을 수백 개 넘게 실행하고 실패한 것만 다시 돌려야 하면 Batch를 쓴다. 파일이 올라오거나 작업이 끝났을 때 다음 작업을 시작하려면 Lambda를 쓰고 여러 단계가 이어지면 Step Functions를 쓴다. 오믹스 분석에서는 계산을 Spot Instance로 만든 Batch 컴퓨팅 환경에서 실행하고 작업의 제출은 Lambda에 맡기고 입력과 결과를 S3에 두는 조합으로 시작할 수 있다. 여기에 직접 관리하는 분석 서버가 더 있으면 그 서버의 설정에 Ansible을 쓴다. 처음에는 배열 크기를 2로 제출해 결과와 로그를 확인하고 10 정도로 늘려 결과 파일이 번호대로 생기는지 본 다음 전체를 제출한다. 같은 분석을 정기적으로 반복하게 되면 그때 Lambda로 제출을 자동화한다.

배치 작업을 실행하는 방법은 Batch 말고도 있다(**표7-2**). 연구실이나 기관이 이미 여러 서버의 컨테이너를 관리하는 시스템인 Kubernetes를 운영하고 있고 배치 작업, 웹 서비스, 노트북, 모델 추론을 한 클러스터에서 실행하려면 Amazon EKS가 맞다. Batch를 이미 있는 EKS 클러스터에 연결해 작업을 pod(Kubernetes가 컨테이너를 실행하는 단위)로 실행할 수도 있다 ([AWS 2026, Getting started with AWS Batch on Amazon EKS](https://docs.aws.amazon.com/batch/latest/userguide/getting-started-eks.html)). 학교의 HPC에서 쓰던 스케줄러 Slurm의 스크립트와 공유 파일시스템을 AWS에서 그대로 쓰려면 AWS Parallel Computing Service(AWS PCS)나 AWS ParallelCluster를 쓴다. AWS PCS는 AWS가 Slurm을 관리하는 서비스이고 ParallelCluster는 사용자가 클러스터를 만들고 관리하는 오픈소스 도구다. AWS는 ParallelCluster 문서의 첫머리에서 HPC와 AI 작업에 AWS PCS를 권한다 ([AWS 2026, What is AWS ParallelCluster](https://docs.aws.amazon.com/parallelcluster/latest/ug/what-is-aws-parallelcluster.html); [AWS 2026, What is AWS Parallel Computing Service?](https://docs.aws.amazon.com/pcs/latest/userguide/what-is-service.html)). ParallelCluster 3.16.0부터는 AWS Batch를 스케줄러로 쓸 수 없으므로 옛 안내서를 따라 할 때 버전을 확인한다 ([AWS 2026, Schedulers supported by AWS ParallelCluster](https://docs.aws.amazon.com/parallelcluster/latest/ug/schedulers-v3.html)). Kubernetes나 Slurm을 쓰고 있지 않은 연구실이라면 Batch로 시작한다. 클러스터를 따로 운영하지 않아도 되고 On-Demand와 Spot을 함께 쓰면서 작업이 있을 때만 인스턴스를 실행할 수 있다.

**표 7-2. 배치 작업을 실행하는 서비스의 비교.**

| 서비스 | 알맞은 경우 | 필요한 준비 |
|---|---|---|
| AWS Batch | 컨테이너로 만든 독립적인 작업을 많이 실행한다 | 컨테이너 이미지. 몇 초짜리 계산은 여러 개를 묶는다 |
| Amazon EKS | 배치 작업과 웹 서비스, 노트북을 Kubernetes 클러스터 하나에서 실행한다 | Kubernetes 클러스터와 사용자의 역할별 권한(RBAC) 관리 |
| AWS PCS | Slurm과 공유 파일시스템을 쓰던 분석을 AWS로 옮긴다 | Slurm 사용법. 클러스터의 네트워크와 저장소 설정 |
| AWS ParallelCluster | Slurm 클러스터의 구성을 직접 정하고 관리한다 | Slurm 사용법과 클러스터 운영 지식 |
