# 14장. goofys, s3fs, s3fuse와 S3 마운트 도구

변이에 주석을 다는 도구 VEP를 AWS Batch의 작업 100개로 나누어 실행한다고 하자. VEP는 캐시 폴더와 reference FASTA의 경로를 `--dir_cache`와 `--fasta` 옵션으로 받는다. 이 자료가 연구실의 S3 버킷에 있으면 보통 작업이 시작될 때마다 인스턴스의 디스크로 복사한다. 자료가 500 GB이면 작업 100개가 복사하는 양은 모두 50 TB다. 작업마다 복사가 끝날 때까지 변이 주석을 시작하지 못한다. Genomics England는 500 GB가 넘는 VEP 참조 자료가 든 S3 버킷을 인스턴스의 폴더로 연결해 이 복사를 없앴다 ([AWS 2026, Optimize Nextflow workflows on AWS Batch with Mountpoint for Amazon S3](https://aws.amazon.com/blogs/hpc/optimize-nextflow-workflows-on-aws-batch-with-mountpoint-for-amazon-s3/)). 저장소를 폴더로 연결하는 일을 마운트(mount)라고 한다. 버킷을 마운트하면 VEP처럼 파일 경로만 받는 도구가 코드를 고치지 않고도 S3의 객체를 읽는다. 파일 이름을 바꾸거나 내용 일부를 고치는 명령은 마운트 도구와 버킷 유형에 따라 성공하기도 하고 오류를 내기도 한다.

---

## FUSE와 S3 마운트의 동작

리눅스 프로그램은 `open`, `read`, `write`, `rename` 같은 시스템 호출로 커널에 파일 작업을 요청하고 커널은 그 요청을 해당 폴더의 파일시스템에 넘긴다. FUSE(Filesystem in Userspace)는 파일의 데이터와 메타데이터를 일반 프로세스가 제공할 수 있게 하는 커널 기능이다 ([Linux Kernel 2026, FUSE Overview](https://www.kernel.org/doc/html/latest/filesystems/fuse/fuse.html)). S3 마운트 도구는 이 프로세스로 실행되면서 커널이 넘겨준 호출을 S3 API 요청으로 바꾼다(**그림14-1**). 그래서 프로그램은 로컬 디스크의 파일을 읽을 때와 같은 호출로 S3의 객체를 읽는다. 프로그램이 파일의 한 부분을 `read`로 요청하면 마운트 도구는 그 부분이 든 바이트 범위를 적은 GetObject 요청을 S3에 보낸다. 바이트 범위 요청의 원리는 13장에서 설명한다. AWS가 만든 마운트 도구인 Mountpoint for Amazon S3로 마운트한 폴더에서 `ls`를 실행하면 ListObjectsV2 요청이 되고 요청 한 번은 객체를 1,000개까지 돌려준다 ([AWS 2026, ListObjectsV2](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListObjectsV2.html)). S3의 키는 `ref/genome.fa`처럼 하나의 문자열이고 마운트 도구가 키를 `/`에서 나누어 `ref` 폴더 안의 `genome.fa` 파일로 보여 준다. 큰 파일을 새로 쓰면 마운트 도구는 데이터를 여러 조각으로 나누어 올리고(multipart upload) 프로그램이 파일을 닫을 때 업로드를 끝낸다.

![그림 14-1. FUSE와 마운트 도구가 파일 호출을 S3 요청으로 바꾸는 경로](../assets/figures/ch14_fig01_fuse-translation_v2.png)

**그림 14-1. FUSE와 마운트 도구가 파일 호출을 S3 요청으로 바꾸는 경로.** (a) EC2 인스턴스의 프로그램이 `/mnt/s3` 아래의 파일을 읽으면 커널의 FUSE가 호출을 마운트 도구에 넘기고 마운트 도구가 S3 API로 버킷에 요청한다. 검은 화살표는 요청, 남색 화살표는 데이터다. (b) 버킷의 키를 `/`에서 나누면 마운트한 폴더의 구조가 된다. (c) 파일 호출과 S3 요청의 대응. 가로 화살표는 마운트 도구가 보내는 요청이다. 남색 칸은 읽거나 쓰는 바이트이고 흰 칸과 회색 칸은 읽지 않은 부분이다. 파일의 일부를 읽으면 그 부분이 든 바이트 범위를 요청한다. 큰 새 파일은 UploadPart 요청으로 조각을 올리고 파일을 닫을 때 CompleteMultipartUpload 요청으로 객체 하나를 완성한다.

유닉스 계열 운영체제의 파일 동작을 정한 표준이 POSIX다. POSIX 파일은 중간의 몇 바이트만 고치거나 끝에 내용을 덧붙일 수 있고 여러 프로세스가 파일 잠금으로 쓰는 순서를 정할 수 있다. S3 객체는 저장한 뒤 중간의 내용을 고칠 수 없다. 일부만 바꾸려 해도 새 내용을 담은 객체를 같은 키에 다시 저장한다. 파일의 소유자와 권한도 S3 객체의 기본 속성에 없어서 마운트 도구는 정해진 기본값을 보여 주거나 객체의 메타데이터에 따로 적는다. S3는 2020년 12월부터 강한 읽기 후 쓰기 일관성(strong read-after-write consistency)을 제공하므로 저장이 끝난 객체를 바로 읽거나 목록을 조회하면 새 내용이 나온다 ([AWS 2020, Strong read-after-write consistency](https://aws.amazon.com/about-aws/whats-new/2020/12/amazon-s3-now-delivers-strong-read-after-write-consistency-automatically-for-all-applications/)). S3는 여러 프로그램의 쓰기 순서를 정하는 파일 잠금을 제공하지 않는다. 두 프로그램이 같은 키에 동시에 쓰면 S3는 시각이 늦은 요청의 객체를 최종 내용으로 삼는다 ([AWS 2026, Amazon S3 data consistency model](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel)).

---

## 도구별 지원 범위와 유지보수 상태

Mountpoint for Amazon S3는 AWS가 만든 오픈소스 클라이언트이며 리눅스에서만 쓸 수 있다 ([AWS 2026, Mountpoint for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mountpoint.html)). 큰 객체를 여러 클라이언트가 읽는 작업과 새 객체를 한 클라이언트가 앞에서부터 차례로 쓰는 작업에 맞추어져 있다. S3 API로 효율적으로 처리할 수 없는 파일 동작을 요청받으면 오류를 돌려준다 ([Mountpoint for Amazon S3 2026, File system behavior](https://github.com/awslabs/mountpoint-s3/blob/main/doc/SEMANTICS.md)). 기본 설정에서는 이미 있는 파일을 덮어쓰거나 지울 수 없다. 버킷을 마운트할 때 `--allow-overwrite`를 주면 파일 전체를 새 내용으로 바꿀 수 있고 `--allow-delete`를 주면 파일을 지울 수 있다. 여러 작업이 같은 이름으로 동시에 쓰면 `--allow-overwrite`가 없어도 먼저 올라간 객체가 바뀔 수 있으므로 작업마다 출력 이름을 다르게 정한다. 파일 중간의 바이트를 고치는 쓰기는 어떤 옵션으로도 할 수 없다. `fsync`는 그때까지 쓴 내용의 저장을 확정하는 시스템 호출이다. 기본 설정에서는 쓰는 도중에 `fsync`를 부르면 업로드가 끝나고 그 파일에는 더 쓸 수 없다. 파일 끝에 덧붙이기(append)와 파일 이름 바꾸기(rename)를 할 수 있는지는 버킷 유형에 따라 다르다. 보통 만드는 버킷은 범용 버킷(general purpose bucket)이고 디렉터리 버킷(directory bucket)은 지연이 짧은 S3 Express One Zone 스토리지 클래스에 쓰는 버킷이다. Mountpoint의 append와 rename은 S3 Express One Zone의 디렉터리 버킷에서만 된다. Append를 쓰려면 `--incremental-upload`도 준다. 심볼릭 링크, 파일 잠금, 권한 변경은 지원하지 않는다. 최근 배포판은 2026년 12월에 나온 1.26.0이다 ([Mountpoint for Amazon S3 2026, Changelog](https://github.com/awslabs/mountpoint-s3/blob/main/mountpoint-s3/CHANGELOG.md)).

Go로 만든 goofys는 속도를 우선하고 POSIX 기능은 일부만 지원하는 도구다 ([goofys 2023, README](https://github.com/kahing/goofys)). 파일을 앞에서부터 차례로 쓰는 것만 지원하므로 기존 파일의 중간을 고치거나 끝에 덧붙이는 쓰기는 실패한다. 파일의 소유자와 권한을 저장하지 않고 링크도 지원하지 않는다. 프로그램이 `fsync`로 저장을 확정하려 해도 이 호출을 무시하고 파일을 닫을 때 업로드를 끝낸다. 폴더 이름은 그 안의 항목이 1,000개를 넘으면 바꿀 수 없다. 마지막 배포판 0.24.0은 2020년 4월에 나왔고 저장소 기본 브랜치의 마지막 커밋은 2023년 6월이다. 새로 만드는 분석 환경에는 배포가 이어지는 다른 도구를 고른다. 오래된 파이프라인이 goofys를 쓰고 있다면 쓰기와 이름 바꾸기가 들어간 단계부터 다른 도구로 시험한다.

셋 가운데 POSIX 동작을 가장 많이 지원하는 도구는 s3fs-fuse다 ([s3fs-fuse 2026, README](https://github.com/s3fs-fuse/s3fs-fuse)). 파일 중간의 수정과 append, 심볼릭 링크, 권한과 소유자를 지원하며 리눅스 외에 macOS와 FreeBSD에서도 쓸 수 있다. 파일의 일부만 고쳐도 객체 전체를 다시 쓰며 바뀌지 않은 부분은 S3 안에서 복사해 전송량을 줄인다. S3의 파일을 읽거나 쓸 때는 먼저 로컬 캐시나 임시 파일을 만들므로 인스턴스의 디스크에 여유 공간이 필요하다 ([s3fs-fuse 2026, s3fs manual](https://github.com/s3fs-fuse/s3fs-fuse/blob/master/doc/man/s3fs.1.in)). 서버 측 암호화와 IAM Role, 요청 계정이 접근 책임을 지는 requester pays 버킷을 위한 옵션이 있고 S3와 호환되는 다른 저장소의 주소도 지정할 수 있다. 같은 버킷을 마운트한 여러 클라이언트의 쓰기 순서는 조율하지 않는다. 최근 배포판은 2026년 12월에 나온 1.98이다. Ubuntu에서 `apt install s3fs`로 설치하는 `s3fs`가 s3fs-fuse다. 이름이 비슷한 `s3fuse`는 Amazon S3와 Google Storage를 마운트하는 별도의 FUSE 드라이버다 ([s3fuse 2026, README](https://github.com/tarickb/s3fuse)). `pip install s3fs`로 설치하는 `s3fs`는 파이썬 코드에서 S3 객체를 파일처럼 여는 라이브러리이며 버킷을 폴더로 마운트하지 않는다 ([fsspec 2026, s3fs](https://github.com/fsspec/s3fs)). Reference 자료를 읽기만 하는 작업에는 Mountpoint를 쓰고 파일 중간의 수정이나 심볼릭 링크가 필요한 기존 도구에는 s3fs-fuse를 시험한다. **표14-1**에 파일 동작마다 세 도구가 지원하는지를 적었다. 표의 RenameObject는 객체의 이름을 바꾸는 S3 API다.

**표 14-1. S3 마운트 도구가 지원하는 파일 동작(2026년 12월 기준).**

| 파일 동작 | Mountpoint, 범용 버킷 | Mountpoint, S3 Express One Zone | goofys | s3fs-fuse |
|---|---|---|---|---|
| 파일의 일부 읽기 | 지원 | 지원 | 지원 | 지원 |
| 새 파일 쓰기 | 앞에서부터 차례로 | 앞에서부터 차례로 | 앞에서부터 차례로 | 순서 제한 없음 |
| 기존 파일 덮어쓰기 | `--allow-overwrite` 필요 | `--allow-overwrite` 필요 | 지원 | 지원 |
| 파일 중간 수정 | 오류 | 오류 | 오류 | 객체를 다시 씀 |
| 파일 끝에 덧붙이기 | 오류 | `--incremental-upload` 필요 | 오류 | 객체를 다시 씀 |
| 파일 이름 바꾸기 | 오류 | RenameObject 호출(같은 이름의 파일이 있으면 `--allow-overwrite` 필요) | 복사한 뒤 삭제 | 복사한 뒤 삭제 |
| 폴더 이름 바꾸기 | 오류 | 오류 | 복사한 뒤 삭제(항목이 1,000개를 넘으면 오류) | 객체마다 복사한 뒤 삭제 |
| 파일 지우기 | `--allow-delete` 필요 | `--allow-delete` 필요 | 지원 | 지원 |
| 심볼릭 링크 | 오류 | 오류 | 오류 | 지원 |
| 최근 배포판 | 1.26.0(2026년 12월) | 1.26.0(2026년 12월) | 0.24.0(2020년 4월) | 1.98(2026년 12월) |

---

## 파일 이름 바꾸기와 버킷 유형

많은 프로그램이 결과를 `sample.bam.tmp` 같은 임시 이름으로 쓰고 다 쓴 뒤에 `sample.bam`으로 이름을 바꾼다. 로컬 파일시스템 안에서는 이름만 바뀌므로 파일이 커도 바로 끝나고 다른 프로그램이 쓰다 만 `sample.bam`을 읽는 일도 막을 수 있다. S3 범용 버킷에는 이름을 바꾸는 API가 없다. 그래서 goofys와 s3fs-fuse는 객체를 새 키로 복사한 다음 원래 키의 객체를 지운다. 복사는 S3 안에서 이루어지지만 객체가 클수록 오래 걸린다. CopyObject 요청 한 번으로 복사할 수 있는 크기는 5 GB까지이며 더 큰 객체는 조각으로 나누어 복사한다 ([AWS 2026, Copying, moving, and renaming objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/copy-object.html)). 애니메이션 14-1의 위쪽은 s3fs-fuse가 기본 설정으로 6 GiB 파일의 이름을 바꾸는 과정이다. 이때 s3fs-fuse는 512 MiB 이상인 객체를 512 MiB 조각으로 나누어 최대 10개씩 동시에 복사하고 모든 조각을 새 객체로 완성한 뒤 원래 객체를 지운다 ([s3fs-fuse 2026, s3fs manual](https://github.com/s3fs-fuse/s3fs-fuse/blob/master/doc/man/s3fs.1.in); [s3fs-fuse 2026, s3fs.cpp](https://github.com/s3fs-fuse/s3fs-fuse/blob/master/src/s3fs.cpp)). 완성과 삭제 사이에 연결이 끊기면 두 키가 모두 버킷에 있게 된다. 폴더의 이름을 바꾸면 그 안의 객체마다 복사와 삭제를 반복한다. Hadoop의 S3 커넥터도 같은 방식으로 이름을 바꾸기 때문에 임시 폴더의 이름을 최종 이름으로 바꾸어 작업을 확정하는 방식은 느리고 중간에 실패할 수 있다고 문서에서 경고한다 ([Apache Hadoop 2026, Committing work to S3 with the S3A committers](https://hadoop.apache.org/docs/stable/hadoop-aws/tools/hadoop-aws/committers.html)).

<iframe src="../assets/animations/ch14-rename.html" title="파일 이름 바꾸기가 S3 범용 버킷과 디렉터리 버킷에서 처리되는 과정" loading="lazy" style="display:block;width:100%;height:490px;margin:1.5em 0 1em;border:0">

![파일 이름 바꾸기가 S3 범용 버킷과 디렉터리 버킷에서 처리되는 과정](../assets/animations/ch14-rename.png)

</iframe>

**애니메이션 14-1. 버킷 유형에 따른 파일 이름 바꾸기.** 위쪽은 범용 버킷을 s3fs-fuse로 마운트한 경우다. Multipart upload를 시작해 6 GiB 객체를 512 MiB 조각 12개로 새 키에 복사하고 새 객체를 완성한 뒤 원래 객체를 지운다. 아래쪽은 S3 Express One Zone의 디렉터리 버킷을 Mountpoint로 마운트한 경우다. RenameObject 요청 한 번으로 객체의 키만 바뀌고 데이터는 이동하지 않는다. 두 경우를 차례로 보이며 재생 속도는 실제 시간과 비례하지 않는다. 노란색은 처리 중인 조각과 요청이다. 객체의 정보를 조회하는 요청은 세지 않았다.

S3에서 이름을 바꾸는 API인 RenameObject는 S3 Express One Zone의 디렉터리 버킷에서만 쓸 수 있다. 이 API는 데이터를 옮기지 않고 객체의 이름을 한 번에 바꾸며 객체의 크기와 관계없이 보통 밀리초 단위로 끝난다 ([AWS 2026, Renaming objects in directory buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/directory-buckets-objects-rename.html)). Mountpoint는 1.19.0판부터 디렉터리 버킷의 파일 이름을 바꿀 때 RenameObject를 호출한다 ([Mountpoint for Amazon S3 2026, Changelog](https://github.com/awslabs/mountpoint-s3/blob/main/mountpoint-s3/CHANGELOG.md)). 같은 이름의 파일이 이미 있으면 `--allow-overwrite`로 마운트했을 때만 그 파일을 바꾼다 ([Mountpoint for Amazon S3 2026, File system behavior](https://github.com/awslabs/mountpoint-s3/blob/main/doc/SEMANTICS.md)). Mountpoint에서 폴더 이름은 어느 버킷에서도 바꿀 수 없다. 디렉터리 버킷은 만들 때 고른 가용 영역 하나에 데이터를 저장하고 버킷 이름은 `amzn-s3-demo-bucket--usw2-az1--x-s3`처럼 영역 ID와 `--x-s3`로 끝난다. 그 가용 영역에 장애가 나도 보존해야 하는 결과는 범용 버킷에도 저장한다. 범용 버킷을 Mountpoint로 마운트한 상태에서 파이프라인이 `mv`로 결과의 이름을 바꾸면 그 단계는 오류로 끝난다. 이 오류를 피하려면 결과를 로컬 디스크에 쓰고 프로그램이 정상으로 끝났는지 확인한 뒤 `aws s3 cp`로 올린다. 마운트한 폴더에 처음부터 최종 이름으로 쓰면 프로그램이 도중에 강제로 종료되어도 커널이 파일을 닫으므로 Mountpoint가 그때까지 쓴 내용을 최종 이름의 객체로 올릴 수 있다.

---

## 작은 파일, 임시 파일, 데이터베이스 파일

파일이 많은 폴더를 마운트하면 데이터의 양이 적어도 S3 요청 수가 늘어난다. 작은 파일 1만 개를 읽는 프로그램은 GetObject 요청을 적어도 1만 번 보내고 요청마다 네트워크를 오가는 시간이 든다. 공식 s3fs-fuse 문서도 폴더 목록 같은 메타데이터 작업이 네트워크 지연 때문에 느리다고 밝힌다. 같은 파일을 반복해 읽는 작업이라면 Mountpoint의 `--cache` 옵션으로 읽은 데이터를 인스턴스의 디스크에 보관할 수 있다. 이 옵션을 켜면 파일 크기 같은 메타데이터도 메모리에 보관하고 기본 1분 동안 다시 확인하지 않으므로 그사이 다른 프로그램이 바꾼 객체의 옛 내용을 읽을 수 있다 ([Mountpoint for Amazon S3 2026, Mountpoint configuration](https://github.com/awslabs/mountpoint-s3/blob/main/doc/CONFIGURATION.md)). 분석이 끝날 때까지 바뀌지 않는 reference 파일에는 캐시를 쓰고 다른 작업이 계속 갱신하는 폴더에는 쓰지 않는다. 작은 파일을 많이 만드는 단계에서는 파일마다 업로드 요청이 생기므로 출력 폴더를 로컬 디스크에 둔다. 자주 함께 읽는 작은 파일은 하나의 파일로 묶어 두면 요청 수가 줄어든다. 배열 데이터를 묶는 방법은 16장에서 다룬다.

SQLite 같은 데이터베이스 파일과 정렬 단계의 임시 파일은 로컬 디스크에 둔다. 데이터베이스는 파일 중간을 자주 고치므로 Mountpoint와 goofys에서는 쓰기가 실패하고 s3fs-fuse에서는 고친 내용을 저장할 때마다 객체를 다시 쓴다. SQLite는 쓰는 순서를 파일 잠금으로 정하는데 잠금이 정확히 동작하지 않는 네트워크 파일시스템에서 데이터베이스가 손상된 사례가 있다 ([SQLite 2026, SQLite Over a Network](https://www.sqlite.org/useovernet.html)). `samtools sort`는 정렬할 데이터가 메모리에 다 들어가지 않으면 임시 BAM을 여러 개 쓰고 마지막에 하나로 합친다. 임시 파일의 위치를 지정하지 않으면 출력 파일과 같은 폴더에 `out.bam.tmp.nnnn.bam` 형식의 이름으로 만든다 ([samtools 2026, samtools-sort manual](http://www.htslib.org/doc/samtools-sort.html)). 출력 경로가 마운트한 버킷이면 임시 파일도 모두 S3에 올라가고 합칠 때 다시 내려받는다. Mountpoint의 기본 설정에서는 파일을 지울 수 없으므로 정렬이 끝난 뒤에도 임시 객체가 버킷에 쌓일 수 있다. 정렬할 때는 임시 파일과 출력 파일을 인스턴스의 디스크로 쓰는 EBS나 instance store(6장)에 두고 완성된 BAM만 S3에 올린다. 아래 명령에서 `/scratch`는 로컬 디스크를 연결한 폴더이고 버킷 이름은 가상의 값이다. `&&`로 두 명령을 이으면 정렬이 정상으로 끝났을 때만 업로드한다.

```bash
samtools sort -@ 8 -T /scratch/sample01.tmp -o /scratch/sample01.bam /scratch/sample01.unsorted.bam && \
  aws s3 cp /scratch/sample01.bam s3://amzn-s3-demo-bucket/results/sample01.bam
```

---

## Amazon S3 Files

AWS는 2026년 4월에 S3 버킷을 공유 파일시스템으로 연결하는 관리형 서비스 S3 Files를 내놓았다 ([AWS 2026, Launching S3 Files](https://aws.amazon.com/blogs/aws/launching-s3-files-making-s3-buckets-accessible-as-file-systems/)). AWS의 관리형 공유 파일시스템인 Amazon EFS를 이용해 만든 서비스이며 인스턴스는 네트워크로 폴더를 공유하는 프로토콜인 NFS(4.1과 4.2판)로 파일시스템을 마운트한다. 범용 버킷 전체를 연결하거나 `reference/`처럼 키의 앞부분(prefix)이 같은 객체만 연결할 수 있고 EC2와 Lambda, 컨테이너를 실행하는 ECS와 EKS에서 함께 쓴다. Mountpoint가 지원하지 않는 파일 중간의 수정, 파일 잠금, 권한 변경을 할 수 있고 범용 버킷의 파일에도 append를 할 수 있다 ([AWS 2026, Working with Amazon S3 Files](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files.html)). 최근에 쓴 데이터와 작은 파일은 지연이 짧은 파일시스템 저장 공간에 두고 1 MiB 이상의 큰 읽기는 S3에서 바로 보낸다. 파일을 고친 뒤 60초 동안 추가 쓰기가 없으면 S3 Files가 바뀐 파일을 버킷에 새 객체 버전으로 저장한다 ([AWS 2026, Understanding how synchronization works](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-synchronization.html)). 그래서 S3 Files는 같은 키의 이전 내용을 버전으로 보관하는 S3 Versioning을 켠 버킷에서만 쓸 수 있다. S3 Files의 사용량은 파일시스템 저장 공간에 둔 데이터의 양, 파일시스템의 읽기와 쓰기량, 버킷과 주고받는 S3 요청 수로 집계된다. S3 요청은 파일시스템 내용을 버킷과 동기화할 때와 큰 파일을 S3에서 바로 읽을 때 생긴다 ([AWS 2026, How S3 Files is metered](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-metering.html)). 이전 버전의 객체가 누적되어 차지하는 저장 공간과 정리 방법은 23장에서 다룬다.

S3 Files에서 폴더 이름을 바꾸면 마운트한 파일시스템에는 새 이름이 바로 나타난다. 버킷에서는 S3 Files가 객체를 하나씩 새 키로 저장하고 원래 객체를 지우며 파일 10만 개가 든 폴더라면 몇 분이 걸린다 ([AWS 2026, S3 Files performance specifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-performance.html)). 그동안 S3 API로 버킷을 조회하는 프로그램은 옛 prefix와 새 prefix를 모두 본다. 같은 파일을 파일시스템과 S3 API에서 각각 고쳐 충돌이 나면 S3 Files는 버킷의 내용을 따르고 파일시스템에서 고친 파일은 최상위 폴더에 있는 `.s3files-lost+found-`로 시작하는 숨은 폴더로 옮긴다 ([AWS 2026, Understanding how synchronization works](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-synchronization.html)). 이런 충돌을 피하려면 파일을 쓰는 경로를 파일시스템과 S3 API 가운데 하나로 정한다. S3 Glacier Flexible Retrieval이나 Deep Archive에 있는 객체는 S3 Files와 Mountpoint에서 모두 복원한 뒤에만 읽을 수 있다 ([AWS 2026, Unsupported features, limits, and quotas](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-quotas.html); [Mountpoint for Amazon S3 2026, File system behavior](https://github.com/awslabs/mountpoint-s3/blob/main/doc/SEMANTICS.md)). 여러 연구원이 S3에 있는 표와 노트북을 함께 고치거나 파일 잠금이 필요한 도구를 S3 데이터에 쓸 때 S3 Files를 검토한다. Mountpoint 문서는 POSIX 기능 전체가 필요한 작업에 S3 버킷과 연결할 수 있는 Amazon FSx for Lustre를 권한다 ([AWS 2026, Mountpoint for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mountpoint.html)).

---

## 직접 접근(htslib)과 마운트의 비교

BAM의 한 구간을 읽을 때 `samtools`에는 S3 주소를 줄 수도 있고 마운트한 폴더의 경로를 줄 수도 있다. S3 주소를 받으면 `samtools` 안의 라이브러리 htslib가 BAM 헤더와 인덱스를 읽고 필요한 바이트 범위를 찾아 S3에 바로 요청한다(**그림14-2**). 경로를 받으면 htslib가 같은 범위를 `read`로 요청하고 커널과 마운트 도구가 그 호출을 GetObject 요청으로 바꾼다. 두 경로 모두 BAM 전체를 내려받지 않고 구간을 읽는다. 마운트 도구가 실제로 요청하는 범위는 프로그램이 읽은 범위와 조금 다를 수 있다. 예를 들어 프로그램이 파일을 앞에서부터 차례로 읽으면 Mountpoint는 처리량을 높이려고 범위를 나누어 여러 GetObject 요청을 동시에 보낸다 ([Mountpoint for Amazon S3 2026, Mountpoint configuration](https://github.com/awslabs/mountpoint-s3/blob/main/doc/CONFIGURATION.md)). 인덱스를 쓰지 않는 프로그램은 마운트한 폴더에서도 파일을 처음부터 끝까지 읽으므로 객체 전체가 전송된다. 마운트에는 인스턴스마다 도구를 설치하고 실행해 두는 준비가 필요하다. 마운트 프로세스가 멈추면 그 폴더를 쓰는 작업도 실패한다.

![그림 14-2. BAM을 직접 읽는 경로와 마운트해서 읽는 경로](../assets/figures/ch14_fig02_direct-and-mount_v2.png)

**그림 14-2. BAM을 직접 읽는 경로와 마운트해서 읽는 경로.** (a) `samtools`에 S3 주소를 주면 htslib가 인덱스에서 찾은 바이트 범위를 S3에 바로 요청한다. (b) 마운트한 폴더의 경로를 주면 htslib의 파일 호출이 커널의 FUSE와 마운트 도구를 거쳐 S3 요청이 된다. (c) S3를 직접 읽지 못하고 인덱스도 쓰지 않는 도구는 마운트한 파일을 처음부터 끝까지 읽는다. 점선 상자는 `samtools` 프로그램이고 htslib는 그 안의 라이브러리다. 검은 화살표는 요청, 남색 화살표는 데이터이고 요청은 여러 번 나누어 보낸다. 남색 칸은 전송되는 바이트이며 맨 앞 칸은 BAM 헤더다. (a)와 (b)의 `samtools` 아래에 있는 막대는 그 구간의 리드이고 (c)의 왼쪽 막대는 도구가 읽은 파일 전체다. BAM을 나눈 칸의 수는 가상의 예다.

S3 주소를 받는 도구에는 주소를 바로 준다. `samtools`, `bcftools`, `tabix`로 BAM, CRAM, VCF의 구간을 읽는 작업이 여기에 든다. 마운트 도구를 설치하지 않아도 되고 요청이 거치는 단계도 적다. 그 대신 htslib는 인스턴스의 IAM Role을 직접 조회하지 않으므로 비공개 버킷을 읽으려면 Role의 임시 자격 증명을 htslib에 따로 넘긴다 ([HTSlib 2026, htslib-s3-plugin manual page](https://www.htslib.org/doc/htslib-s3-plugin.html)). 자격 증명을 넘기는 방법과 오래 걸리는 작업에서 갱신하는 방법은 13장에서 설명한다. VEP의 캐시처럼 여러 파일이 든 폴더를 경로로만 받는 도구에는 마운트를 쓴다. 캐시 폴더에 작은 파일이 많으면 Mountpoint의 `--cache`를 켜고 로컬 디스크로 복사한 경우와 처리 시간을 비교한다. 자체 스크립트라면 먼저 S3를 직접 읽도록 고칠 수 있는지 본다. 파이썬의 `pandas`는 `s3fs` 라이브러리가 설치되어 있으면 `read_csv`에 S3 주소를 줄 수 있다 ([pandas 2026, Reading and writing remote files](https://pandas.pydata.org/docs/user_guide/io.html#reading-writing-remote-files)). 결과를 쓰는 단계에서는 도구가 S3에 직접 쓸 수 있는지, 다 쓴 파일을 `aws s3 cp`로 올려도 되는지 확인한다. 마운트 도구를 거쳐 쓰는 방법은 새 파일을 앞에서부터 차례로 쓰는 프로그램에만 적용한다. **표14-2**에 두 방법의 준비와 동작을 나란히 적었다.

**표 14-2. S3 직접 접근과 마운트의 비교.**

| 항목 | 애플리케이션의 직접 접근 | 마운트한 폴더의 경로 |
|---|---|---|
| S3에 요청을 보내는 프로그램 | htslib 같은 애플리케이션의 라이브러리 | Mountpoint, goofys, s3fs-fuse |
| 쓸 수 있는 도구 | S3 주소를 지원하는 도구 | 파일 경로를 받는 도구 |
| 인스턴스의 준비 | S3를 지원하도록 빌드한 도구, htslib에 따로 넘긴 자격 증명(13장) | 마운트 도구의 설치와 실행, IAM Role |
| 일부만 읽기 | 인덱스로 찾은 범위를 요청 | 프로그램이 읽은 범위를 도구가 요청으로 변환 |
| 파일 수정과 이름 바꾸기 | 새 객체로 저장 | **표14-1**처럼 도구와 버킷 유형에 따라 다름 |
| 쓰는 예 | BAM, CRAM, VCF의 구간 조회 | VEP 캐시, reference 폴더의 공유 |

---

## 연구 워크플로의 파일 배치

여러 작업이 읽기만 하는 reference 자료는 읽기 전용으로 마운트하고 작업이 만드는 중간 파일은 로컬 디스크에 두고 완성된 결과는 S3에 올린다(**그림14-3**). Genomics England는 AWS Batch에서 워크플로 도구 Nextflow로 VEP를 실행할 때 500 GB가 넘는 참조 자료를 Mountpoint로 읽는다. 다른 입력 파일은 Nextflow가 EBS 볼륨으로 복사한다. 이 구성을 만들려면 인스턴스의 시작 설정을 저장한 launch template에서 Mountpoint를 설치하고 버킷을 마운트한다. Batch 작업은 컨테이너에서 실행되므로 Nextflow의 `aws.batch.volumes` 설정으로 마운트한 폴더를 컨테이너에 연결한다. 컨테이너를 일반 사용자(비루트)로 실행하면 마운트할 때 `--allow-other`도 준다. 이 옵션을 허용하지 않는다는 오류가 나면 `/etc/fuse.conf`에 `user_allow_other` 줄을 넣는다. Nextflow 프로세스에는 마운트한 폴더의 경로를 `val` 입력으로 넘긴다. `path` 입력으로 넘기면 Nextflow가 그 폴더를 작업 폴더에 준비하려다 오류를 낸다 ([AWS 2026, Optimize Nextflow workflows on AWS Batch with Mountpoint for Amazon S3](https://aws.amazon.com/blogs/hpc/optimize-nextflow-workflows-on-aws-batch-with-mountpoint-for-amazon-s3/)). 아래 명령은 버킷의 `reference/` prefix만 읽기 전용으로 마운트하고 목록을 확인한 뒤 연결을 해제한다. 해제할 때 권한 오류가 나면 `sudo umount /mnt/ref`로 실행한다. `--read-only`를 주면 이 폴더에서 실행한 명령이 버킷의 객체를 바꾸거나 지우지 못한다. VEP는 FASTA의 인덱스가 없으면 처음 실행할 때 만들므로 인덱스를 미리 만들어 FASTA와 함께 버킷에 올려 둔다 ([Ensembl 2026, VEP options](https://www.ensembl.org/info/docs/tools/vep/script/vep_options.html)). 버킷 이름은 가상의 값이며 인스턴스의 IAM Role에는 이 prefix의 목록을 보고 객체를 읽는 권한을 준다.

```bash
sudo mkdir -p /mnt/ref
sudo chown "$USER" /mnt/ref
mount-s3 --read-only --prefix reference/ amzn-s3-demo-bucket /mnt/ref
ls /mnt/ref
umount /mnt/ref
```

![그림 14-3. 변이 주석 작업의 파일 배치](../assets/figures/ch14_fig03_workflow-placement_v2.png)

**그림 14-3. 변이 주석 작업의 파일 배치.** (a) AWS Batch의 여러 작업이 같은 reference 자료를 Mountpoint로 읽는다. 샘플의 VCF는 작업마다 EBS로 복사하고 중간 파일도 EBS에 쓴다. 완성된 주석 VCF만 결과 버킷에 올린다. 점선 화살표는 마운트, 남색 화살표는 복사와 업로드, 검은 실선 화살표는 VEP의 읽기와 쓰기다. EBS는 인스턴스에 연결한 볼륨이다. 인스턴스 하나가 작업 하나를 실행하는 경우이며 마운트는 인스턴스가 시작될 때 한다. (b) 작업 하나를 실행하는 동안 파일이 있는 기간. 연한 초록 바탕은 작업이 실행되는 동안이다. 막대의 높이는 쌓인 데이터의 양이며 같은 줄 안에서만 비교한다. Reference 자료는 S3에 계속 있고 진한 초록 띠는 VEP가 그 일부를 읽는 때다. EBS의 파일은 주석 VCF를 결과 버킷에 올린 뒤 지운다. 샘플 이름, 작업 수, 시간의 비율은 가상의 예다.

기존 도구를 마운트한 폴더에서 처음 실행할 때는 샘플 하나로 시험한다. 도구가 파일을 어떻게 쓰는지는 리눅스의 `strace`로 볼 수 있다. 먼저 입력과 출력을 모두 로컬 디스크에 두고 아래처럼 실행하면 파일을 열고 고치고 이름을 바꾸고 지우고 잠그는 시스템 호출이 `calls.txt`에 기록된다. 출력 파일의 이름을 바꾸거나(`rename`) 지우거나(`unlink`), 덧붙이기로 열거나(`O_APPEND`), 앞쪽으로 돌아가 다시 쓴(`lseek` 다음의 `write`나 `writev`, 앞쪽 위치에 쓴 `pwrite64`나 `pwritev`) 기록이 있는지 본다. 이런 기록이 있으면 쓰려는 마운트 도구가 그 동작을 지원하는지 **표14-1**에서 확인한다. 지원하지 않으면 도구의 임시 폴더와 출력 폴더를 로컬 디스크로 바꾼다. 쓰는 도중에 `fsync`나 `fdatasync`를 부르거나 `ftruncate`로 파일 크기를 바꾸는 도구도 출력 폴더를 로컬 디스크에 둔다. `flock` 호출이 있거나 `fcntl`의 인자에 `F_SETLK`, `F_SETLKW`, `F_OFD_SETLK`, `F_OFD_SETLKW`가 있으면 파일 잠금을 쓰는 도구이므로 로컬 디스크에서 실행한다. 그다음 마운트한 폴더를 입력이나 출력으로 지정해 같은 샘플을 다시 실행하고 버킷에 완성된 파일이 하나씩만 있는지 `aws s3 ls`로 확인한다. 작업이 중간에 멈추는 경우도 한 번 만들어 보고 다시 실행했을 때 쓰다 만 파일을 정상 결과로 읽지 않는지 본다. 처리 시간은 자료를 로컬 디스크로 복사한 뒤 실행한 시간과 비교한다. 여러 번 반복해 읽는 파일이라면 처음에 한 번 복사하는 방법이 더 빠를 수 있다.

```bash
strace -f -e trace=%file,lseek,write,writev,pwrite64,pwritev,ftruncate,fsync,fdatasync,flock,fcntl -o calls.txt \
  your-tool --input /scratch/input.txt --output /scratch/output.txt
```
