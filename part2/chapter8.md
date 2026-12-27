# 8장. Spot, Batch, Fleet로 하는 대규모 병렬 작업 운영

유전자 집합 하나가 질환과 연관되는지 permutation test로 검정한다고 하자. 표현형 라벨을 섞고 통계량을 다시 계산하는 데 2초가 걸리면 100,000회를 반복하는 데 vCPU 하나로 약 56시간이 든다. 이 계산은 500회씩 200개로 나누어 여러 서버에서 실행하고 결과를 합칠 수 있다. 조각 하나는 약 17분이면 끝나고 실패한 조각만 다시 계산하면 된다. 그래서 도중에 중단될 수 있지만 유휴 용량을 활용하는 Spot Instance를 쓰기에 알맞다. 조각이 수백 개로 늘면 한꺼번에 실행하지 못할 수 있다. 계정이 동시에 쓸 수 있는 vCPU 수에는 한도가 있어서 한도를 넘은 조각은 앞의 조각이 끝날 때까지 기다린다. 서버가 중단되면 그 서버가 어느 조각을 계산하고 있었는지도 찾아야 한다. 7장에서 본 AWS Batch는 조각을 대기열에 넣고 필요한 만큼 서버를 늘리며 재시도를 설정하면 실패한 조각을 다시 실행한다. 이 permutation test의 횟수와 계산 시간은 가상의 예다. 이 검정은 한 번에 5분이 걸리는 7장의 permutation test와는 다르다.

---

## 독립 작업으로 나뉘는 오믹스 계산

서로 의존하지 않는 계산은 순서를 바꾸거나 다른 서버로 옮겨 실행할 수 있다. 오믹스 분석에서는 **표8-1**의 다섯 종류가 대표적이다. Permutation testing은 표현형 라벨을 수천에서 수만 번 섞고 통계량을 다시 계산해 경험적 p-value를 얻는다. 라벨을 m번 섞었을 때 얻을 수 있는 가장 작은 p-value는 1/(m+1)이므로 ([Phipson and Smyth 2010, Permutation P-values Should Never Be Zero](https://doi.org/10.2202/1544-6115.1585)) significance level이 엄격할수록 반복 횟수가 늘어난다. Bootstrap은 표본을 다시 뽑아 같은 추정을 되풀이하고 confidence interval (CI)과 추정값의 안정성을 구한다. Simulation은 random seed마다 따로 실행하는 계산이다. 표본에서 과거 계보로 거슬러 올라가는 coalescent simulation, 세대를 앞으로 진행시키는 forward-time 유전 시뮬레이션, 통계 모델에서 모의 데이터를 만드는 일이 여기에 든다. Parametric sweep은 머신러닝 모델의 하이퍼파라미터, QC 임계값, variant calling 필터의 조합을 하나씩 실행해 비교한다. Cohort shard 분석은 수만 명의 코호트를 샘플 묶음이나 유전체 구간으로 나누어 분석하고 결과를 합친다. 대규모 VCF의 구간별 annotation과 single-cell 데이터의 배치별 전처리도 같은 방식으로 나눈다.

**표 8-1. 독립 작업으로 나뉘는 오믹스 계산.**

| 작업 유형 | 작업 하나의 계산 | 나누는 단위 | 결과를 합치는 방법 |
|---|---|---|---|
| Permutation, label shuffling | 라벨을 섞고 통계량 계산 | 반복 범위와 seed | 관측값 이상인 통계량의 수 b를 세어 (b+1)/(m+1) 계산 |
| Bootstrap | 표본을 다시 뽑아 추정 | 반복 범위와 seed | 추정값을 모아 CI 계산 |
| Simulation | seed 하나로 모의 데이터 생성과 분석 | seed | seed별 결과를 모아 분포 계산 |
| Parametric sweep | 파라미터 조합 하나로 분석 실행 | 파라미터 조합 | 조합별 결과를 한 표에서 비교 |
| Cohort shard 분석 | 샘플 묶음이나 유전체 구간 하나를 분석 | 샘플 목록이나 구간 | 구간이나 샘플 순서대로 합침 |

다섯 종류는 연구 목적이 달라도 실행을 준비하는 방법이 같다. 먼저 작업마다 달라지는 값인 seed, 반복 범위, 파라미터 조합, 샘플 묶음, 유전체 구간을 표로 적는다. 이 표를 manifest라고 하고 manifest의 한 행이 맡은 계산 묶음을 샤드(shard)라고 한다. 작업 하나가 샤드 하나를 계산하고 샤드 번호를 넣은 이름으로 결과 파일을 저장한다. 샤드 하나가 실패해도 다른 샤드의 결과는 그대로 쓴다. Seed와 입력, 소프트웨어 버전을 고정하면 실패한 샤드를 다시 계산해 같은 결과를 얻을 수 있다. 계산 도중 서버끼리 중간값을 계속 주고받는 작업은 이 방법으로 나눌 수 없다. AWS도 서버 사이의 의존성이 강한(tightly coupled) 작업에는 Spot Instance를 권하지 않는다 ([AWS 2026, Best practices for Amazon EC2 Spot](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html)). 모든 샤드의 통계량을 모아 p-value를 구하는 마지막 계산은 샤드가 다 끝난 뒤 별도의 작업으로 실행한다.

---

## Spot 중단과 2분 알림

Spot Instance는 AWS 데이터센터의 유휴 EC2 용량을 탄력적으로 배정받아 쓰는 실행 방식이다. 실행 중의 성능과 기능은 On-Demand와 같지만 EC2가 그 용량을 다시 써야 하면 인스턴스를 중단(interruption)시킨다 ([AWS 2026, Best practices for Amazon EC2 Spot](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html)). 중단된 인스턴스는 따로 정하지 않으면 terminate된다 ([AWS 2026, Behavior of Spot Instance interruptions](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/interruption-behavior.html)). EC2는 stop하거나 terminate하기 2분 전에 중단 알림(interruption notice)을 보낸다. 알림은 AWS 서비스의 이벤트를 받아 다른 작업을 시작시키는 Amazon EventBridge로 오고 인스턴스 안에서는 자기 정보를 조회하는 instance metadata의 `http://169.254.169.254/latest/meta-data/spot/instance-action`에서 확인한다. AWS는 이 항목을 5초마다 확인하도록 권한다. 알림의 전달은 보장되지 않으므로(best effort) 받지 못할 수도 있다. 중단 때 메모리 내용을 디스크에 저장하고 멈추는 hibernate를 하도록 설정하면 알림과 동시에 hibernate가 시작되어 2분의 여유가 없다 ([AWS 2026, Spot Instance interruption notices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-instance-termination-notices.html)). 중단될 위험이 커졌을 때 오는 rebalance recommendation은 2분 알림보다 먼저 올 수 있지만 두 신호가 함께 올 때도 있다 ([AWS 2026, EC2 instance rebalance recommendations](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/rebalance-recommendations.html)).

큰 BAM 파일을 정렬하던 작업을 2분 안에 끝내고 결과를 모두 올리기는 어렵다. 알림을 받지 못하는 경우까지 생각하면 서버가 갑자기 없어져도 잃는 계산이 적도록 작업을 나누어야 한다. AWS Batch 문서는 Spot에서 한 시간 이상 걸리는 작업을 피하고 작업을 30분 이하로 나누거나 중간 상태를 저장한 checkpoint를 쓰도록 권한다 ([AWS 2026, Use Amazon EC2 Spot best practices for AWS Batch](https://docs.aws.amazon.com/batch/latest/userguide/bestpractice6.html)). 17분짜리 permutation 샤드가 중단되면 최대 17분의 계산만 다시 하면 되므로 checkpoint 없이 다시 실행한다. 입력, manifest, 결과는 인스턴스의 디스크와 별도로 S3에 저장한다. 인스턴스가 terminate될 때 EBS와 instance store의 데이터가 어떻게 되는지는 6장에서 설명한다. Batch는 중단 알림을 받은 인스턴스에 새 작업을 배치하지 않고 실행 중인 작업만 계속하게 한다. 이 Spot Instance draining 기능은 2026년 10월 9일 이후 만들거나 갱신한 컴퓨팅 환경 가운데 컨테이너 실행 서비스인 Amazon ECS를 쓰는 환경에서 기본으로 켜진다 ([AWS 2026, Use Amazon EC2 Spot best practices for AWS Batch](https://docs.aws.amazon.com/batch/latest/userguide/bestpractice6.html)). 한 시간 넘게 걸리고 도중에 멈추면 처음부터 다시 해야 하는 계산에는 On-Demand가 맞다 ([AWS 2026, Amazon EC2 On-Demand or Amazon EC2 Spot](https://docs.aws.amazon.com/batch/latest/userguide/bestpractice5.html)).

---

## Spot vCPU quota와 용량 부족

EC2 Fleet은 요청 한 번으로 수십, 수백, 수천 대의 인스턴스를 시작할 수 있다 ([AWS 2026, EC2 Fleet and Spot Fleet](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Fleets.html)). Fleet에 요청하는 용량을 target capacity라고 하며 인스턴스나 vCPU 같은 단위의 수로 적는다. 기본 한도는 fleet 하나에 10,000, 한 리전의 모든 fleet을 합해 100,000이다 ([AWS 2026, Quotas for EC2 Fleet and Spot Fleet](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/fleet-quotas.html)). 새 계정에서는 이 한도에 이르기 전에 Spot vCPU quota에 걸린다. Spot vCPU quota는 계정과 리전마다 동시에 실행할 수 있는 Spot 인스턴스의 vCPU 합계이고 C, M, R 계열이 들어가는 Standard 그룹의 기본값은 5다. G, P 같은 가속 인스턴스 그룹의 기본값은 0이다 ([AWS 2026, Spot Instance quotas](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-limits.html)). `c7i.large` 1,000대는 vCPU 2,000개를 쓰므로 기본값에서는 대부분을 시작하지 못한다. **그림8-1**은 vCPU 하나를 쓰는 샤드 200개를 `c7i.large`에서 실행할 때의 차이를 보인다. Quota가 5이면 vCPU 2개짜리 서버를 두 대만 띄울 수 있어 샤드가 4개씩 실행되고 전체 계산에 약 13시간 53분이 걸린다. Quota가 64이면 1시간 7분, 256이면 200개가 모두 동시에 실행되어 17분이 걸린다. EC2가 사용량에 따라 quota를 자동으로 조정하지만 큰 분석을 앞두고 있으면 Service Quotas 콘솔에서 `All Standard (A, C, D, H, I, M, R, T, Z) Spot Instance Requests` 항목의 증가를 미리 요청한다. 같은 계정과 리전에서 다른 연구원이 쓰는 Spot 인스턴스도 이 합계에 들어간다. 현재 quota는 아래의 명령으로 확인한다. `L-34B43A08`은 Standard 그룹의 Spot vCPU quota를 가리키는 코드다. `--region`에는 분석을 실행할 리전을 적는다.

```bash
aws service-quotas get-service-quota \
  --service-code ec2 \
  --quota-code L-34B43A08 \
  --region us-east-1 \
  --query 'Quota.Value'
```

![그림 8-1. Spot vCPU quota에 따른 동시 실행 수와 전체 계산 시간](../assets/figures/ch08_fig01_vcpu-quota_v2.png)

**그림 8-1. Spot vCPU quota에 따른 동시 실행 수와 전체 계산 시간.** Quota는 한 계정이 한 리전에서 동시에 쓸 수 있는 Spot vCPU의 합계다. (a) `c7i.large`(vCPU 2개)에서 vCPU 하나를 쓰는 샤드를 실행할 때 동시에 도는 샤드의 수. 칸 하나가 vCPU 하나이고 초록색 칸이 샤드를 계산한다. 점선 상자 하나는 더 띄울 수 있는 서버 한 대다. (b) 샤드 200개를 모두 끝내는 데 걸리는 시간. 색 띠 하나가 동시에 실행된 샤드 묶음 하나이며 묶음마다 1,000초가 걸린다. Quota 64의 마지막 묶음은 샤드 8개다. 샤드의 수와 계산 시간은 가상의 예이고 quota 안에서 띄울 수 있는 서버를 필요한 만큼 모두 띄운다고 보았다. 인스턴스를 시작하는 시간, Spot 중단, Batch의 `maxvCpus` 설정은 계산에 넣지 않았다. Standard 그룹의 기본 quota 5는 AWS 문서의 값이다.

Quota가 충분해도 AWS에 빈 용량이 없으면 인스턴스를 받지 못한다. AWS는 Spot에서 요청한 용량 전체를 바로 주거나 계속 유지한다고 보장하지 않는다. 인스턴스 타입 하나와 가용 영역 하나를 묶은 단위를 Spot capacity pool이라고 하며 빈 용량은 pool마다 다르고 수시로 바뀐다. 그래서 AWS는 작업마다 적어도 10개의 인스턴스 타입을 허용하고 VPC의 모든 가용 영역을 쓰도록 권한다 ([AWS 2026, Best practices for Amazon EC2 Spot](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html)). Permutation 샤드처럼 특별한 하드웨어가 필요 없는 작업은 `c7i`, `c6i`, `m7i`, `m6i`의 여러 크기를 함께 허용할 수 있다. Batch 작업이 `RUNNABLE` 상태에서 오래 기다리면 `aws batch describe-jobs --jobs <작업 ID> --query 'jobs[0].statusReason'`으로 이유를 확인한다. Array job에서는 상위 작업이 `PENDING`으로 표시되므로 `aws batch list-jobs --array-job-id <상위 작업 ID> --job-status RUNNABLE`로 기다리는 하위 작업을 찾아 그 ID를 넣는다. 이유는 대기열의 맨 앞에서 기다리는 작업에 적힌다 ([AWS 2026, Jobs stuck in a RUNNABLE status](https://docs.aws.amazon.com/batch/latest/userguide/job_stuck_in_runnable.html)). `CAPACITY:INSUFFICIENT_INSTANCE_CAPACITY`가 있으면 용량이 부족하다는 뜻이므로 인스턴스 타입을 더 허용한다 ([AWS 2026, Jobs stuck in RUNNABLE due to capacity](https://docs.aws.amazon.com/batch/latest/userguide/job_stuck_in_runnable_capacity.html)). Batch가 늘릴 수 있는 vCPU의 최댓값은 컴퓨팅 환경의 `maxvCpus`로 정한다. Batch는 필요하면 이 값을 인스턴스 한 대만큼 넘길 수 있다 ([AWS 2026, Instance type allocation strategies for AWS Batch](https://docs.aws.amazon.com/batch/latest/userguide/allocation-strategies.html)). 그래서 quota보다 충분히 작은 인스턴스 타입만 허용하고 `maxvCpus`를 quota에서 가장 큰 타입의 vCPU 수를 뺀 값으로 정하면 이 컴퓨팅 환경만으로는 quota를 넘지 않는다. 같은 계정과 리전에서 다른 Spot 인스턴스도 쓰고 있으면 그 vCPU 수도 뺀다. **표8-2**는 큰 분석을 제출하기 전에 확인할 항목이다.

**표 8-2. 대규모 Spot 작업을 제출하기 전에 확인할 값.**

| 항목 | 정해지는 것 | 확인할 내용 |
|---|---|---|
| Spot vCPU quota | 계정과 리전에서 동시에 실행하는 Spot vCPU의 합계 | 띄울 인스턴스의 수에 인스턴스당 vCPU를 곱한 값을 quota와 비교 |
| Batch 컴퓨팅 환경의 `maxvCpus` | Batch가 늘릴 수 있는 vCPU의 최댓값 | Spot vCPU quota에서 다른 Spot 인스턴스가 쓰는 vCPU 수와 가장 큰 인스턴스 타입의 vCPU 수를 뺀 값으로 설정 |
| Fleet target capacity | EC2 Fleet을 직접 쓸 때 요청할 수 있는 용량 | Fleet당 10,000, 리전 합계 100,000의 기본값과 비교 |
| 빈 용량 | 지금 받을 수 있는 인스턴스의 수 | 인스턴스 타입 10개 이상과 모든 가용 영역을 허용 |
| 샤드 하나의 계산 시간 | 중단될 때 다시 해야 하는 계산의 양 | 샤드 하나를 직접 실행해 30분 이하인지 측정 |

---

## 샤드와 array job

샤드의 크기는 시작에 드는 시간과 중단될 때 잃는 계산을 비교해 정한다. 2초짜리 permutation을 하나씩 제출하면 작업을 배치하고 컨테이너를 시작하는 시간이 계산보다 길어질 수 있다. AWS는 몇 초짜리 계산을 여러 개 묶어 작업 하나가 3~5분 걸리게 하도록 권한다 ([AWS 2026, When to use AWS Batch](https://docs.aws.amazon.com/batch/latest/userguide/bestpractice1.html)). Spot에서는 30분 이하로 나누도록 권하므로 샤드 하나를 3분에서 30분 사이로 정한다. Permutation 500회는 1,000초, 약 17분이므로 이 범위에 든다. 샤드를 제출하기 전에 하나를 직접 실행해 시간과 메모리를 재고 그 값으로 묶을 횟수를 정한다. 샤드마다 계산 시간이 크게 다르면 가장 오래 걸리는 샤드를 기준으로 나눈다. 예를 들어 유전체를 같은 길이로 나누어도 변이 수가 많은 구간은 더 오래 걸린다. Bootstrap 1,000회, 시뮬레이션 seed 10,000개, 파라미터 조합 5,000개도 같은 방법으로 묶는다.

AWS Batch의 array job은 같은 작업 정의를 쓰는 작업 여러 개를 요청 한 번으로 제출한다. Array 크기는 2에서 10,000까지 정할 수 있고 크기를 200으로 정하면 하위 작업(child job) 200개가 생긴다. 각 하위 작업은 환경 변수 `AWS_BATCH_JOB_ARRAY_INDEX`로 0부터 199까지 서로 다른 번호를 받는다 ([AWS 2026, Array jobs](https://docs.aws.amazon.com/batch/latest/userguide/array_jobs.html)). 번호를 seed로 바로 쓸 수도 있지만 manifest에서 번호에 맞는 행을 읽으면 샘플 목록이나 유전체 구간도 같은 스크립트로 처리할 수 있다. **그림8-2**에서 37번 하위 작업은 manifest의 38번째 행을 읽고 seed 1037로 라벨을 500번 섞는다. 번호는 0부터, 파일의 행은 1부터 세므로 하나 차이가 난다. 샤드가 10,000개를 넘으면 manifest와 array job을 함께 여러 개로 나누거나 한 샤드의 반복 횟수를 늘린다. 한 하위 작업이 실패해도 다른 하위 작업은 계속 실행되고 모두 끝난 뒤 상위 작업이 `FAILED`로 표시된다. 결과를 합치는 작업은 `--depends-on jobId=<array job의 ID>`를 넣어 제출하면 모든 하위 작업이 성공한 뒤 시작한다. 하위 작업이 하나라도 끝내 실패하면 합치는 작업도 실행되지 않고 `FAILED`가 된다 ([AWS 2026, Job dependencies](https://docs.aws.amazon.com/batch/latest/userguide/job_dependencies.html)).

![그림 8-2. Permutation 100,000회를 샤드 200개로 나눈 array job](../assets/figures/ch08_fig02_array-job_v2.png)

**그림 8-2. Permutation 100,000회를 샤드 200개로 나눈 array job.** (a) Manifest의 한 행이 샤드 하나이고 하위 작업은 자기 번호에 1을 더한 행을 읽는다. (b) 37번 하위 작업은 환자군과 대조군 라벨을 섞어 통계량을 구하는 일을 500번 되풀이한다. (c) 샤드마다 결과 파일 하나를 S3에 저장하고 마지막 작업이 200개 파일을 모아 null distribution을 만든 뒤 관측값과 비교한다. 막대의 높이는 통계량의 개수다. 행 번호와 열 이름은 설명을 위해 적었으며 파일에는 넣지 않는다. 샘플의 점수와 라벨은 가상의 예이고 분포는 그 값으로 라벨을 100,000번 섞어 계산했다.

아래의 첫 명령은 샤드 200개의 manifest를 만들어 S3에 올리고 이어지는 `run_shard.sh`는 컨테이너 안에서 하위 작업마다 실행된다. 버킷 이름은 가상의 값이다. `permute.R`은 연구자가 만든 분석 코드이고 표현형과 유전자 집합 점수 같은 입력 파일도 이 코드가 S3에서 읽는다고 가정한다. `BUCKET`과 `MANIFEST`는 작업을 제출할 때 정한다. 스크립트는 계산이 끝난 뒤 결과 파일을 한 번에 올린다. S3는 객체의 일부만 저장하지 않으므로 ([AWS 2026, PutObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObject.html)) 파일이 있으면 업로드가 끝난 것이다. 업로드 도중 서버가 중단되면 파일이 보이지 않고 다시 실행된 샤드가 처음부터 계산한다. Seed를 manifest에 적어 두었으므로 어느 서버에서 다시 실행해도 같은 라벨 순서로 계산한다. 스크립트가 `set -euo pipefail`로 시작하므로 분석 코드가 오류를 내면 업로드하지 않고 오류 종료 코드(0 외의 값)로 끝난다. Batch는 이 종료 코드를 보고 작업의 성공과 실패를 나눈다. 이미 끝난 샤드의 결과가 달라지도록 분석 코드나 입력을 바꾸었으면 스크립트의 `KEY`에 적은 결과 경로도 새로 정하고 다음 절에서 빠진 샤드를 찾는 명령의 경로도 같은 값으로 바꾼다. 같은 경로를 쓰면 예전 결과가 있는 샤드를 건너뛰어 두 버전의 결과가 섞인다.

```bash
for i in $(seq 0 199); do
  printf 'shard-%03d\t%d\t500\n' "$i" "$((1000 + i))"
done > manifest.tsv
aws s3 cp manifest.tsv s3://my-lab-bucket/perm/
```

```bash
#!/bin/bash
# run_shard.sh: manifest의 한 행을 읽어 샤드 하나를 계산한다
set -euo pipefail

aws s3 cp "s3://${BUCKET}/perm/${MANIFEST}" manifest.tsv

# 번호는 0부터, 행은 1부터 센다. 번호가 없으면 첫 행을 읽는다
# 열은 shard_id, seed, n_perm이다
LINE=$((${AWS_BATCH_JOB_ARRAY_INDEX:-0} + 1))
read -r SHARD SEED N_PERM <<< "$(sed -n "${LINE}p" manifest.tsv)"
if [ -z "$SHARD" ]; then
  echo "${MANIFEST}에 ${LINE}번째 행이 없다" >&2
  exit 1
fi
KEY="perm/results/${SHARD}.tsv.gz"

# 결과가 이미 있으면 다시 계산하지 않는다
if aws s3api head-object --bucket "$BUCKET" --key "$KEY" > /dev/null 2>&1; then
  echo "${SHARD}: 결과가 있어 건너뛴다"
  exit 0
fi

Rscript permute.R --seed "$SEED" --n "$N_PERM" --out "${SHARD}.tsv.gz"
aws s3 cp "${SHARD}.tsv.gz" "s3://${BUCKET}/${KEY}"
```

---

## 재시도, timeout, 빠진 샤드의 재실행

샤드가 실패하는 원인은 여러 가지이고 원인마다 할 일이 다르다. Spot 중단은 같은 샤드를 다른 서버에서 실행하면 해결되지만 코드 오류나 잘못된 입력은 몇 번을 다시 실행해도 똑같이 실패한다. Batch의 재시도는 오류 종료 코드(0 외의 값), EC2 인스턴스의 장애나 종료, AWS 내부 오류로 실패한 작업에 적용된다. 기본값은 한 번만 시도하는 것이고 시도 횟수는 1에서 10까지 정할 수 있다. `evaluateOnExit`에 조건을 적으면 실패 원인에 따라 다시 실행할지 끝낼지를 정한다 ([AWS 2026, Automated job retries](https://docs.aws.amazon.com/batch/latest/userguide/job_retries.html)). 다음 설정은 서버가 중단되어 `statusReason`이 `Host EC2`로 시작하는 실패와 컨테이너를 시작하지 못한 실패만 다시 실행하고 다른 실패는 바로 끝낸다. `attempts`는 첫 시도를 포함한 횟수다. 마지막의 `EXIT` 조건을 빼면 어느 조건에도 맞지 않는 실패까지 다시 실행된다. 재시도하는 작업은 대기열의 맨 앞에 놓인다 ([AWS 2026, Use Amazon EC2 Spot best practices for AWS Batch](https://docs.aws.amazon.com/batch/latest/userguide/bestpractice6.html)). 애니메이션 8-1은 서버 한 대가 중단되었을 때 그 서버에서 계산하던 샤드만 다시 실행되는 과정을 보인다. 다른 서버의 샤드는 계속 계산되고 이미 저장된 결과는 다시 계산되지 않는다.

```json
{
  "attempts": 5,
  "evaluateOnExit": [
    {"onStatusReason": "Host EC2*", "action": "RETRY"},
    {"onStatusReason": "Task failed to start*", "action": "RETRY"},
    {"onReason": "*", "action": "EXIT"}
  ]
}
```

<iframe src="../assets/animations/ch08-spot-rerun.html" title="Spot 서버 한 대가 중단된 뒤 끝나지 않은 샤드만 다시 실행되는 과정" loading="lazy" style="display:block;width:100%;height:466px;margin:1.5em 0 1em;border:0">

![Spot 서버 한 대가 중단된 뒤 끝나지 않은 샤드만 다시 실행되는 과정](../assets/animations/ch08-spot-rerun.png)

</iframe>

**애니메이션 8-1. Spot 중단 뒤 끝나지 않은 샤드의 재실행.** 서버 네 대가 샤드를 두 개씩 계산한다. 서버 한 대가 중단 알림을 받고 2분 뒤 종료되면, 계산하던 샤드 두 개는 대기열의 맨 앞으로 돌아가 새 서버에서 처음부터 다시 계산된다. 중단 전후의 몇 분은 다른 구간보다 느리게 재생하며 계산이 끝난 뒤 서버가 줄어드는 과정은 그리지 않았다. 서버와 샤드의 수, 계산 시간은 가상의 예다.

무한 반복에 빠진 프로세스는 실패로 끝나지 않으므로 재시도로 처리할 수 없다. Batch에는 기본 timeout이 없어서 따로 정하지 않으면 멈춘 컨테이너가 끝날 때까지 vCPU와 메모리 자원을 계속 점유한다. `attemptDurationSeconds`에 60초 이상의 값을 적으면 한 번의 시도가 그 시간을 넘을 때 Batch가 작업을 종료한다. 먼저 종료를 요청하는 `SIGTERM` 신호를 보내고 30초 뒤에도 컨테이너가 실행 중이면 `SIGKILL`로 강제 종료한다. Timeout으로 종료된 작업은 재시도하지 않는다. 다른 이유로 실패해 재시도할 때는 시간을 처음부터 다시 잰다 ([AWS 2026, Job timeouts](https://docs.aws.amazon.com/batch/latest/userguide/job_timeouts.html)). 17분짜리 샤드라면 두 배가 넘는 40분, 2,400초가 알맞다. 너무 짧게 정하면 느린 인스턴스 타입에서 정상으로 계산하던 샤드까지 강제로 종료된다. **그림8-3**은 이 설정에서 네 샤드가 끝나는 과정이고 **표8-3**에 원인마다 할 일을 정리했다. 위의 JSON을 `retry.json`으로 저장하고 다음과 같이 제출한다. 작업 대기열, 작업 정의, 컴퓨팅 환경의 역할과 거기에 적을 값은 7장에서 설명한다.

```bash
aws batch submit-job \
  --job-name perm-100k \
  --job-queue spot-queue \
  --job-definition perm-shard:1 \
  --array-properties size=200 \
  --retry-strategy file://retry.json \
  --timeout attemptDurationSeconds=2400 \
  --container-overrides 'environment=[{name=BUCKET,value=my-lab-bucket},{name=MANIFEST,value=manifest.tsv}]'
```

![그림 8-3. 실패 원인에 따른 재시도와 종료](../assets/figures/ch08_fig03_retry-timeout_v2.png)

**그림 8-3. 실패 원인에 따른 재시도와 종료.** 가로 방향은 첫 시도를 시작한 뒤의 시간이고 빨간 막대는 시도가 중단되거나 실패한 때다. 샤드 012는 한 번에 끝난다. 샤드 037은 7분에 중단 알림을 받고 9분에 멈춘 뒤, 3분을 기다려 다른 서버에서 처음부터 다시 계산한다. 샤드 081은 분석 코드가 종료 코드 1을 내어 재시도하지 않는다. 샤드 144는 반복에 빠져 40분 timeout에서 끝나고 재시도하지 않는다. 앞의 두 샤드만 S3에 결과 파일이 있다. 샤드 번호와 시각은 가상의 예다.

**표 8-3. 샤드가 실패하는 원인과 처리 방법.**

| 원인 | Batch의 처리 | 연구자가 할 일 |
|---|---|---|
| Spot 중단 | `Host EC2*` 조건에 맞아 자동으로 재시도 | 재시도 횟수를 모두 쓴 샤드만 다시 제출 |
| 컨테이너를 시작하지 못한 오류 | `Task failed to start*` 조건에 맞아 자동으로 재시도 | 되풀이되면 이미지 주소와 IAM Role을 확인 |
| 코드 오류, 잘못된 입력 | `EXIT` 조건에 맞아 바로 `FAILED` | CloudWatch Logs에서 오류를 읽고 고친 뒤 다시 제출. 이미 끝난 샤드의 결과도 달라지면 결과 경로를 새로 정하고 전체를 다시 계산 |
| 끝나지 않는 계산 | Timeout에서 종료하고 재시도하지 않음 | 입력과 코드를 확인하고 필요하면 샤드를 더 작게 나눔 |
| 결과 파일 누락 | 처리하지 않음 | Manifest와 S3의 결과 목록을 비교 |

Batch의 상태와 별도로 결과 파일의 목록도 확인한다. Batch는 `SUCCEEDED`와 `FAILED` 작업의 상태를 적어도 7일 동안 보관한다 ([AWS 2026, Job states](https://docs.aws.amazon.com/batch/latest/userguide/job_states.html)). S3의 manifest와 결과 파일은 지우기 전까지 그대로 있으므로 몇 달 뒤에도 어느 샤드가 끝났는지 알 수 있다. 아래의 명령은 결과 파일의 목록을 manifest와 비교해 결과가 없는 샤드의 행만 골라 새 manifest를 만든다. 행이 12개이면 `MANIFEST` 값을 새 파일로 바꾸고 array 크기를 12로 정해 다시 제출한다. Array 크기는 2 이상이어야 하므로 샤드가 하나만 빠졌으면 `--array-properties`를 빼고 일반 작업으로 제출한다. 이때는 번호가 없으므로 `run_shard.sh`가 manifest의 첫 행을 읽는다. 빠진 샤드를 모두 계산한 뒤 결과를 합치는 작업을 다시 제출한다.

```bash
aws s3 cp s3://my-lab-bucket/perm/manifest.tsv .

# S3에 결과가 있는 샤드의 이름
aws s3 ls s3://my-lab-bucket/perm/results/ \
  | awk '{print $4}' | sed 's/\.tsv\.gz$//' > done.txt

# 결과가 없는 샤드의 행만 고른다
awk 'FILENAME == "done.txt" {done[$1]; next} !($1 in done)' \
  done.txt manifest.tsv > manifest-rerun.tsv

wc -l < manifest-rerun.tsv
aws s3 cp manifest-rerun.tsv s3://my-lab-bucket/perm/
```

---

## Batch, EC2 Fleet, Ansible의 선택 기준

Ansible로 Spot 인스턴스를 수백 대 만들고 서버마다 반복 범위를 나누어 주는 방법도 쓸 수 있다. 팀이 SSH와 Linux 운영에 익숙하고 계산을 한 번만 하면 된다면 컨테이너와 대기열을 새로 배우는 것보다 빨리 끝낼 수 있다. 그러나 서버가 중단되면 playbook을 실행한 사람이 어느 범위가 끝나지 않았는지 찾아 다시 나누어야 한다. Quota 때문에 실제로 몇 대가 떴는지, 인스턴스 타입이 섞여도 결과가 같은 이름으로 모이는지도 직접 확인해야 한다. Ansible에서 EC2를 만드는 `ec2_instance` 모듈은 Spot 인스턴스 생성을 지원하지 않고 `ec2_spot_instance` 모듈을 쓰도록 안내한다 ([Ansible 2026, amazon.aws.ec2_instance module](https://docs.ansible.com/ansible/latest/collections/amazon/aws/ec2_instance_module.html); [Ansible 2026, amazon.aws.ec2_spot_instance module](https://docs.ansible.com/ansible/latest/collections/amazon/aws/ec2_spot_instance_module.html)). `ec2_spot_instance` 모듈은 `RequestSpotInstances` API를 호출한다 ([Ansible 2026, ec2_spot_instance.py](https://github.com/ansible-collections/amazon.aws/blob/main/plugins/modules/ec2_spot_instance.py)). AWS는 이 API를 더 투자할 계획이 없는 legacy API로 분류하고 쓰지 않도록 강하게 권한다 ([AWS 2026, RequestSpotInstances](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_RequestSpotInstances.html)). 그래서 한 번만 실행할 계산도 Spot 인스턴스는 뒤에서 설명할 EC2 Fleet의 `instant` 유형으로 시작하고 서버 설정과 반복 범위의 배분만 Ansible로 한다. 여러 번 되풀이할 분석에서는 Ansible로 AMI, 공통 패키지, 진단 스크립트를 준비하고 서버를 늘리는 일은 Batch나 EC2 Fleet에 맡긴다. 샤드를 서버에 나누는 일은 Batch가 맡고 EC2 Fleet을 쓰면 연구실의 스케줄러가 맡는다. Ansible의 playbook은 7장에서 설명한다.

EC2 Fleet은 인스턴스를 관리하고 Batch는 작업을 관리한다. Fleet은 콘솔에서 만들 수 없고 명령줄에서 요청한다. 요청에는 AMI와 보안 그룹 같은 시작 설정을 저장한 launch template, 필요한 용량, 허용할 인스턴스 타입, 서브넷을 적는다. 요청 유형이 `maintain`이면 중단된 Spot 인스턴스를 자동으로 보충하고 `request`와 `instant`는 용량을 한 번만 요청한다 ([AWS 2026, EC2 Fleet and Spot Fleet request types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-fleet-request-type.html)). 새 인스턴스가 어느 샤드를 계산할지는 정해 주지 않으므로 연구실이 스케줄러를 따로 운영해야 한다. 콘솔에서 만들 수 있는 Spot Fleet은 `RequestSpotInstances`처럼 legacy API를 쓰므로 새로 시작할 때는 EC2 Fleet이나 인스턴스 수를 정한 범위에서 유지하는 Auto Scaling group을 쓴다 ([AWS 2026, Which is the best fleet method to use?](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/which-fleet-method-to-use.html)). Batch는 작업 대기열, array job, 재시도, timeout, 로그를 제공하고 대기열에 쌓인 작업에 맞추어 인스턴스를 늘린다. Spot을 쓰는 컴퓨팅 환경에서는 할당 전략을 `SPOT_PRICE_CAPACITY_OPTIMIZED`로 정한다. 중단될 가능성이 낮으면서 운영 효율이 높은 pool을 고르는 전략이며 AWS는 대부분의 경우 `SPOT_CAPACITY_OPTIMIZED`보다 이 전략을 권한다. 할당 전략을 적지 않으면 `BEST_FIT`이 쓰인다 ([AWS 2026, Instance type allocation strategies for AWS Batch](https://docs.aws.amazon.com/batch/latest/userguide/allocation-strategies.html)). EC2 Fleet에서 같은 역할을 하는 전략은 `price-capacity-optimized`이며 기본값이 `lowest-price`이므로 직접 바꾸어야 한다 ([AWS 2026, Best practices for Amazon EC2 Spot](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html)).

**표8-4**는 상황에 따라 먼저 검토할 구성이다. 대기열과 재시도 설정을 한 번 만들어 두면 다음 분석에서는 manifest, 이미지, 결과 경로만 바꾸어 바로 쓸 수 있으므로 되풀이하는 분석에는 Batch를 권한다. 이 장의 permutation test라면 Spot을 쓰는 컴퓨팅 환경과 작업 대기열을 먼저 만든다. 컨테이너 이미지에는 AWS CLI, R, `run_shard.sh`, `permute.R`을 넣는다. 작업 정의에는 이 이미지와 S3 버킷을 읽고 쓸 IAM Role을 적는다. 어느 구성을 고르든 manifest와 결과 파일은 S3에 저장한다. 그러면 Ansible로 시작한 분석을 나중에 Batch로 옮겨도 이미 끝난 샤드를 다시 계산하지 않는다. 처음 실행할 때는 array 크기를 2로 정해 샤드 두 개만 제출하고 결과 파일과 로그, 실제 계산 시간을 확인한 뒤 200개를 제출한다.

**표 8-4. 상황에 따른 대규모 병렬 작업의 구성.**

| 상황 | 먼저 검토할 구성 | 연구실이 직접 할 일 |
|---|---|---|
| 되풀이하는 대규모 분석, 여러 사람이 함께 쓰는 대기열 | AWS Batch array job과 Spot 컴퓨팅 환경 | 컨테이너 이미지, IAM Role, manifest, 재시도와 timeout 설정 |
| 자체 스케줄러를 운영하고 인스턴스를 세밀하게 제어 | EC2 Fleet | 작업 배분, 재시도, 로그 수집 |
| 한 번만 실행하는 계산, SSH와 Ansible에 익숙한 작은 팀 | EC2 Fleet의 `instant` 유형으로 시작한 Spot 인스턴스와 Ansible | 범위 배분, 중단된 서버의 확인과 재실행, 인스턴스 종료 |
