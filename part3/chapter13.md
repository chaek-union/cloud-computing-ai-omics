# 13장. htslib의 S3 접근과 파일 스트리밍

WGS 샘플 200개의 BAM이 S3에 있고, 한 유전자에서 찾은 변이가 실제로 있는지 read를 보고 확인하려 한다. 확인할 구간은 수백 bp인데 30x WGS의 BAM은 파일 하나가 수십 GB다. 200개를 모두 EC2로 복사하면 수 TB의 디스크를 준비하고 복사가 끝날 때까지 기다린 뒤에야 read를 볼 수 있다. `samtools view`에 로컬 경로 대신 `s3://`로 시작하는 주소와 좌표를 주면 그 구간이 든 부분만 읽어 온다. `samtools` 안에서 이 일을 하는 라이브러리가 htslib다. `samtools`가 S3 주소를 받으면 htslib는 인덱스에서 좌표에 해당하는 파일 위치를 찾고, S3에 그 위치의 바이트를 요청하고, 받은 압축 블록을 풀어 read를 꺼낸다. 파일을 디스크에 저장하지 않고 필요한 만큼 받아 바로 처리하는 이런 방식을 스트리밍이라고 한다. 파일이 블록 단위로 압축되어 있지 않거나, 인덱스가 없거나, S3의 자격 증명이 htslib에 전달되지 않으면 구간 조회는 실패한다.

---

## 여러 분석 도구가 함께 쓰는 htslib

시퀀싱 데이터 파일을 읽고 쓰는 C 라이브러리인 htslib는 2013년에 SAMtools와 BCFtools에서 파일을 다루는 코드를 떼어 내 만들었고, 2014년에 버전 1.0이 나왔다 ([Bonfield et al. 2021, HTSlib: C library for reading/writing high-throughput sequencing data](https://doi.org/10.1093/gigascience/giab007)). SAM, BAM, CRAM, VCF, BCF, FASTA, FASTQ와 이 파일들의 인덱스를 읽고 쓴다. `samtools`는 정렬 파일을, `bcftools`는 변이 파일을 다루지만 파일을 열고, 압축을 풀고, 인덱스를 찾고, 원격 저장소에 요청을 보내는 코드는 둘 다 htslib의 것이다. Python의 `pysam`과 R의 `Rsamtools`도 htslib를 불러 쓴다. 2021년에 htslib를 직접 연결해 쓰는 GitHub 프로젝트는 약 900개, `pysam`을 거쳐 쓰는 프로젝트는 약 1만 개로 추정되었다 ([Bonfield et al. 2021](https://doi.org/10.1093/gigascience/giab007)). 표 13-1에 분석 도구, htslib, 파일 형식, 저장 위치의 관계를 정리했다. 도구가 저장 위치에 접근할 때는 늘 가운데의 htslib를 거친다. 그래서 htslib가 S3를 읽을 수 있게 되자 표의 도구들도 코드를 거의 고치지 않고 S3 주소를 입력으로 받게 되었다.

**표 13-1. 분석 도구와 htslib의 역할.**

| 구분 | 예 | 하는 일 |
|---|---|---|
| 분석 도구 | `samtools`, `bcftools`, `tabix`, `pysam`, `Rsamtools` | 사용자가 실행하거나 코드에서 호출한다 |
| 공통 라이브러리 | `htslib` | 파일 열기, 압축 풀기, 인덱스 찾기, 원격 요청을 처리한다 |
| 파일 형식 | SAM, BAM, CRAM, VCF, BCF, FASTA | read, 변이, 참조 서열을 저장한다 |
| 저장 위치 | 로컬 디스크, HTTP와 HTTPS, S3, Google Cloud Storage, HealthOmics의 S3 URI | 파일이 실제로 있는 곳이다 |

저장 위치의 차이는 htslib의 가장 아래에 있는 `hFILE`이 처리한다. `hFILE`은 로컬 디스크, HTTP, S3, Google Cloud Storage의 파일을 같은 함수로 읽게 하므로 BAM이나 VCF를 해석하는 코드는 파일이 어디에 있는지 알 필요가 없다. 같은 BAM을 두고 어떤 프로그램은 `s3://` 주소를 바로 열고 어떤 프로그램은 파일을 먼저 복사하라고 하는 까닭도 파일을 읽는 라이브러리가 다르기 때문이다. Java 도구가 많이 쓰는 HTSJDK는 htslib와 따로 만든 라이브러리여서 S3를 읽을 수 있는지 그 도구의 문서에서 확인한다. 반대로 htslib를 쓰는 도구라도 S3 기능을 빼고 설치했을 수 있다. `samtools --version`을 실행했을 때 `HTSlib compilation details` 아래에 `libcurl=yes`와 `S3=yes`가 나오면 S3 주소를 열 수 있다. `pysam`은 자기 안에 htslib를 따로 넣어 배포하고, 설치할 때 필요한 라이브러리를 찾지 못하면 기본 기능만 켠다 ([pysam 2026, INSTALL](https://github.com/pysam-developers/pysam/blob/master/INSTALL)). 같은 서버에서 `samtools`는 S3를 읽는데 `pysam`은 읽지 못한다면 이 차이부터 확인한다.

---

## BGZF 블록과 virtual offset

일반 gzip 파일은 앞에서부터 차례로 압축을 풀어야 하므로 파일 뒤쪽의 한 줄만 읽으려 해도 그 앞을 모두 지나간다. BGZF(Blocked GNU Zip Format)는 데이터를 작은 블록으로 나눠 블록마다 따로 gzip으로 압축한 뒤 이어 놓은 형식이다. 블록 하나의 크기는 압축하기 전에도, 압축한 뒤에도 64 KiB를 넘지 않는다 ([Samtools/GA4GH 2026, SAM 명세 4.1절](https://samtools.github.io/hts-specs/SAMv1.pdf)). 블록의 헤더에는 압축된 블록의 크기에서 1을 뺀 값인 `BSIZE`가 있어서 압축을 풀지 않고도 다음 블록이 어디서 시작하는지 알 수 있다. 블록마다 따로 압축했으므로 시작 위치만 알면 어느 블록이든 바로 풀 수 있다. BAM, BCF, `.vcf.gz`가 BGZF를 쓴다. 파일의 끝에는 내용이 없는 28바이트 블록을 두어, 도구가 이 블록을 찾지 못하면 전송 중에 잘린 파일로 의심할 수 있게 한다. BGZF 파일은 `gunzip`으로도 풀리지만, `gzip`으로 만든 `.vcf.gz`는 확장자가 같아도 블록이 나뉘어 있지 않다. 이런 파일에 `tabix`로 인덱스를 만들면 `the compression of ... is not BGZF`라는 오류가 나며, 압축을 푼 뒤 `bgzip`으로 다시 압축하면 해결된다.

숏리드 BAM에서는 블록 하나에 read가 수백 개 들어가므로 read 하나를 가리키려면 블록의 위치와 블록 안의 위치가 모두 필요하다. SAM 명세는 이 두 값을 64비트 정수 하나에 담아 virtual offset이라고 부른다. 앞의 48비트(`coffset`)는 압축된 파일에서 블록이 시작하는 바이트 위치이고, 뒤의 16비트(`uoffset`)는 그 블록을 푼 데이터에서의 바이트 위치다. 그림 13-1의 BAM은 길이 10 Mbp의 가상 염색체를 30x로 시퀀싱했다고 가정하고 만든 모의 파일이며, 크기는 92.4 MB이고 블록은 8,813개다. 이 파일의 인덱스에 적힌 virtual offset 3027056066847을 앞의 48비트와 뒤의 16비트로 가르면 `coffset`은 46,189,210이고 `uoffset`은 287이다. 파일의 46,189,210바이트 위치에 있는 블록을 풀고 앞의 287바이트를 건너뛰면 이 virtual offset이 가리키는 read가 시작된다. S3에 보내는 요청에는 `coffset`만 쓰고, `uoffset`은 블록을 받아서 푼 다음에 쓴다. 두 virtual offset을 비교하면 어느 쪽이 파일의 앞에 있는지 알 수 있다. 두 값의 차이는 바이트 수로 읽을 수 없는데, 앞의 48비트는 압축된 크기를, 뒤의 16비트는 압축을 푼 크기를 세기 때문이다.

![그림 13-1. BGZF 블록과 virtual offset](../assets/figures/ch13_fig01_bgzf-virtual-offset.png)

**그림 13-1. BGZF 블록과 virtual offset.** (a) BAM 파일은 따로 압축한 BGZF 블록이 이어진 것이고 끝에 28바이트의 빈 블록이 있다. 4,410번째 블록(10,343바이트)을 풀면 65,275바이트가 되고 그 안에 read가 차례로 들어 있다. 초록색 read가 (b)의 값이 가리키는 read다. Read에서는 시작 좌표, 염기, 품질만 그렸고 막대의 높이가 염기 품질이다. 칸의 너비는 실제 크기에 비례하지 않는다. (b) 인덱스에 적힌 virtual offset 하나를 64비트로 펼친 것. 노란 48비트는 블록이 시작하는 위치이고 초록 16비트는 푼 데이터 안의 위치다. 파일과 값은 모의 BAM에서 가져왔다.

---

## 좌표를 파일 위치로 바꾸는 인덱스

인덱스는 `chr1:5000001-5010000` 같은 좌표를 받아 읽기 시작할 virtual offset을 찾게 해 주는 별도의 파일이다. 인덱스를 만들려면 데이터가 염색체와 좌표 순서로 정렬되어 있어야 한다. BAM에 쓰는 BAI는 염색체를 여섯 단계의 bin으로 나누며, bin의 크기는 512 Mbp, 64 Mbp, 8 Mbp, 1 Mbp, 128 kbp, 16 kbp다 ([Samtools/GA4GH 2026, SAM 명세 5절](https://samtools.github.io/hts-specs/SAMv1.pdf)). Read는 자신을 통째로 포함하는 가장 작은 bin에 속한다. BAI에는 bin마다 그 bin에 속한 read가 모여 있는 파일 구간의 시작과 끝이 virtual offset으로 적혀 있고, 이 파일 구간을 chunk라고 부른다. 앞의 10 kbp 구간과 겹치는 bin은 단계마다 하나씩 여섯 개다(그림 13-2a). 큰 bin에는 조회할 구간에서 멀리 떨어진 read의 chunk도 들어 있다. BAI는 염색체를 16,384 bp씩 나눈 창마다 그 창과 겹치는 첫 read의 위치도 적어 두며, 이 표를 linear index라고 한다. 이 위치보다 앞에서 끝나는 chunk는 읽지 않아도 된다. 모의 BAM에서 구간에 걸친 read 2,050개를 꺼낼 때 풀어야 하는 블록은 8,813개 가운데 12개다(그림 13-2b). 앞의 두 블록에는 구간에 걸친 read가 없는데, linear index가 16,384 bp 창의 첫 read를 가리키므로 구간보다 조금 앞에서 읽기 시작하기 때문이다. 창의 경계에 걸친 read는 16 kbp bin에 다 들어가지 않아 더 큰 bin에 속하며, 이 첫 read는 bin 623에 있다. 조회할 구간이 창의 경계를 지나면 이런 read도 결과에 들어가야 하므로 여섯 단계를 모두 찾는다.

![그림 13-2. BAI로 읽을 블록을 찾는 과정](../assets/figures/ch13_fig02_index-lookup.png)

**그림 13-2. BAI로 읽을 블록을 찾는 과정.** (a) `chr1:5000001-5010000`과 겹치는 bin은 단계마다 하나씩 여섯 개다. 단계마다 가로축의 범위가 다르며, 보라색 bin을 여덟으로 나눈 것이 다음 단계다. (b) 가장 작은 bin 4986 주변의 read와 블록. 파란 read는 구간에 걸친 read이고, 노란 블록 12개는 조회할 때 푸는 블록이며, 회색은 나머지다. 블록은 그 안에 든 read의 시작 좌표에 맞춰 놓았다. 첫 블록은 그림 13-1의 4,410번째 블록과 같다. 16,384 bp 창의 첫 read를 적은 linear index가 가리키는 블록부터 차례로 풀고, 구간을 지난 read가 나오면 멈춘다. Read는 5개에 하나꼴로 그렸다. 모의 BAM의 값이다.

BAI의 가장 큰 bin이 512 Mbp이므로 이보다 긴 염색체는 BAI로 인덱스를 만들 수 없다. 사람의 1번 염색체는 약 249 Mbp여서 문제가 없지만, 염색체가 512 Mbp보다 긴 종에는 CSI를 쓴다. CSI는 가장 작은 bin의 크기(`min_shift`)와 단계의 수(`depth`)를 파일에 적어 바꿀 수 있게 한 형식이다 ([Samtools/GA4GH 2026, CSI 명세](https://samtools.github.io/hts-specs/CSIv1.pdf)). `min_shift`가 14이고 `depth`가 5이면 BAI와 같은 bin이 된다. CSI에는 linear index가 없고, 그 대신 bin마다 그 bin과 겹치는 첫 레코드의 위치(`loffset`)를 적는다. VCF와 BED처럼 탭으로 나눈 파일에 쓰는 TBI는 BAI와 같은 bin을 쓰면서 염색체와 좌표가 몇 번째 열에 있는지도 기록한다. CRAM은 BGZF를 쓰지 않으며, read를 slice라는 묶음으로 나눠 압축한다. CRAM의 인덱스인 CRAI에는 slice마다 염색체, 시작 좌표, 길이, 파일 안의 위치, 크기가 대개 한 줄로 적혀 있다 ([Samtools/GA4GH 2026, CRAM 명세](https://samtools.github.io/hts-specs/CRAMv3.pdf)). Read 하나를 꺼낼 때도 그 read가 든 slice 전체를 푼다. 표 13-2에 형식마다 쓰는 인덱스와 만드는 명령을 정리했다.

**표 13-2. 파일 형식별 압축 방식과 인덱스.**

| 파일 | 압축 방식 | 인덱스 | 인덱스를 만드는 명령 | 구간 조회로 얻는 것 |
|---|---|---|---|---|
| BAM | BGZF | BAI(기본), CSI | `samtools index`, CSI는 `samtools index -c` | 구간에 걸친 read |
| CRAM | slice별 압축, 참조 서열과 다른 염기만 저장 | CRAI | `samtools index`(`-c`를 주어도 CRAI) | 구간에 걸친 read |
| VCF(`.vcf.gz`) | BGZF | CSI(기본), TBI | `bcftools index`, TBI는 `bcftools index -t` | 구간의 변이 |
| BCF | BGZF, 이진 형식 | CSI | `bcftools index` | 구간의 변이 |
| BED, GFF(`.gz`) | BGZF | TBI(기본), CSI | `tabix -p bed`, `tabix -p gff` | 구간과 겹치는 줄 |

---

## S3 plugin의 바이트 범위 요청

S3의 `GetObject` API는 HTTP의 `Range` 헤더를 받아 객체에서 지정한 바이트만 돌려준다. 헤더에 `Range: bytes=46189210-47237785`를 적으면 두 위치를 포함해 그 사이의 1,048,576바이트(1 MiB)가 온다. 객체의 일부를 보냈다는 뜻으로 응답 코드는 200 대신 206이 된다. 요청 하나에는 범위를 하나만 넣을 수 있으므로 떨어져 있는 두 곳을 읽으려면 요청을 두 번 보낸다 ([AWS 2026, GetObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html)). 이 API를 쓰는 htslib의 S3 plugin은 `s3://버킷/키` 형식의 주소를 받아 이 요청으로 바꾼다 ([HTSlib 2026, htslib-s3-plugin manual page](https://www.htslib.org/doc/htslib-s3-plugin.html)). 사용자는 로컬 경로를 쓰던 명령에서 파일 이름만 S3 주소로 바꾸면 된다. 아래 명령은 한 구간에 걸친 read의 수를 센다. 버킷 이름은 가상의 값이다.

```bash
samtools view -c s3://example-lab-wgs/bam/sample01.bam chr1:5000001-5010000
```

애니메이션 13-1은 같은 구간을 앞의 모의 BAM(`sample.bam`)에서 조회할 때 htslib 1.25가 보내는 요청을 순서대로 보여 준다. S3처럼 응답하는 로컬 서버에 BAM을 두고 요청을 기록해서 만들었다. 가장 먼저 파일의 처음 1 MiB를 받아 형식을 알아내고, 마지막 28바이트를 받아 파일이 잘리지 않았는지 확인한 뒤, 처음 1 MiB를 다시 받아 헤더를 읽는다. 다음으로 인덱스를 찾는다. 이름이 `sample.bam.csi`와 `sample.csi`인 파일을 차례로 요청하고, 둘 다 없으면 `sample.bam.bai`를 통째로 받는다. 마지막으로 인덱스가 가리킨 46,189,210바이트 위치부터 1 MiB를 받아 블록을 풀고 read 2,050개를 센다. 요청 7번에 받은 데이터는 약 3.2 MB로 파일 크기의 3.4%다. 같은 파일을 구간 없이 처음부터 끝까지 세면 요청은 91번, 받은 데이터는 93.4 MB다. 구간 조회에서 받는 양은 구간의 길이와 read의 깊이에 따라 정해지므로, 깊이가 같으면 수십 GB의 WGS BAM에서도 헤더와 구간을 받는 양은 비슷하다. 인덱스는 통째로 받으며 그 크기는 유전체 길이에 비례한다.

<iframe src="../assets/animations/ch13-region-query.html" title="S3에 있는 BAM에서 한 구간을 조회할 때 받는 바이트와 푸는 블록" loading="lazy" style="display:block;width:100%;height:506px;margin:1.5em 0 1em;border:0">

![S3에 있는 BAM에서 한 구간을 조회할 때 받는 바이트와 푸는 블록](../assets/animations/ch13-region-query.png)

</iframe>

**애니메이션 13-1. S3에 있는 BAM에서 한 구간을 조회할 때 보내는 요청.** 위쪽 띠는 92.4 MB의 모의 BAM 전체이고, 노란 부분이 받은 바이트다. 파일의 앞부분(두 번)과 끝부분, 인덱스, 구간이 든 1 MiB를 차례로 받은 뒤, 그 1 MiB에 든 블록 약 100개 가운데 앞의 12개를 풀면 구간에 걸친 read가 나온다.

버전 1.23부터 htslib는 S3를 1 MiB씩 나눠 읽어 구간 조회 때 필요 이상으로 받는 데이터를 줄였다 ([HTSlib 2025, 1.23 release notes](https://github.com/samtools/htslib/releases/tag/1.23); [hfile_s3.c](https://github.com/samtools/htslib/blob/1.23/hfile_s3.c)). 1.23과 1.23.1에는 여러 구간을 한꺼번에 조회할 때 S3에서 엉뚱한 위치를 읽는 오류가 있었고 1.24에서 고쳤다 ([HTSlib 2026, 1.24 release notes](https://github.com/samtools/htslib/releases/tag/1.24)). 이 오류를 보고한 사용자는 명령이 오류 메시지 없이 끝났는데 read가 약 3% 빠진 결과를 얻었다 ([htslib issue 2043](https://github.com/samtools/htslib/issues/2043)). 1.25는 크기가 1 MiB의 배수인 파일을 끝까지 읽지 못하던 오류를 고쳤다 ([HTSlib 2026, 1.25 release notes](https://github.com/samtools/htslib/releases/tag/1.25); [htslib issue 2097](https://github.com/samtools/htslib/issues/2097)). S3의 파일을 읽는 서버에는 htslib 1.25 이상을 설치하고 분석 기록에 버전을 적는다. 설치된 버전은 `samtools --version`의 둘째 줄에 나온다. 원격 BAM이나 VCF에서 구간을 조회하면 htslib는 인덱스를 명령을 실행한 폴더에 내려받고, 다음에 같은 이름의 인덱스가 그 폴더에 있으면 S3에 묻지 않고 그 파일을 쓴다. S3의 BAM을 다시 만들었거나 다른 버킷에 이름이 같은 BAM이 있으면 맞지 않는 인덱스로 엉뚱한 블록을 읽게 된다. 이런 오류를 피하려면 버킷이나 분석 단계마다 작업 폴더를 따로 만들고, BAM을 바꾼 뒤에는 폴더에 저장된 인덱스(`.bai`, `.csi`, `.tbi`, `.crai`)를 지운다.

---

## S3 plugin의 인증과 리전 설정

S3 plugin은 주소에 적힌 키, 환경 변수, `~/.aws/credentials`, `~/.s3cfg`의 순서로 자격 증명을 찾고, 프로필이 여럿이면 `AWS_PROFILE`에 적힌 것을 쓴다 ([HTSlib 2026, htslib-s3-plugin manual page](https://www.htslib.org/doc/htslib-s3-plugin.html)). 액세스 키를 주소에 직접 넣으면 셸 기록과 작업 로그에 키가 그대로 저장되므로 이 방법은 쓰지 않는다. EC2에 IAM Role을 연결했다면 AWS CLI는 Role의 임시 자격 증명을 스스로 받아 오지만 htslib에는 이 기능이 없다. 같은 서버에서 `aws s3 ls`는 되는데 `samtools view s3://...`는 권한 오류로 끝나는 일이 생긴다. 이때는 AWS CLI가 받은 자격 증명을 환경 변수로 넘긴다 ([AWS 2026, configure export-credentials](https://docs.aws.amazon.com/cli/latest/reference/configure/export-credentials.html)). 리전은 `AWS_DEFAULT_REGION`으로 정하며, 값이 없으면 `us-east-1`로 요청한다. 아래의 첫 줄은 임시 자격 증명을, 둘째 줄은 버킷이 있는 서울 리전을 환경 변수로 지정한다.

```bash
eval "$(aws configure export-credentials --format env)"
export AWS_DEFAULT_REGION=ap-northeast-2
samtools view -c s3://example-lab-wgs/bam/sample01.bam chr1:5000001-5010000
```

5장에서 설명한 Role의 임시 자격 증명은 정해진 시간이 지나면 만료된다. 환경 변수로 넘긴 값은 저절로 갱신되지 않으므로 몇 시간씩 걸리는 작업은 도중에 권한 오류로 멈출 수 있다. AWS CLI도 환경 변수에 있는 옛 값을 먼저 읽으므로, 다시 받을 때는 `unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN AWS_CREDENTIAL_EXPIRATION`을 실행한 뒤 위의 `eval` 줄을 실행한다. 긴 작업에서는 이 환경 변수들을 지우고, htslib만 읽을 자격 증명 파일을 따로 만들어 `samtools`를 실행하는 셸의 `AWS_SHARED_CREDENTIALS_FILE`에 그 경로를 지정한다. 환경 변수에 키가 있으면 htslib는 파일을 읽지 않는다. 파일에는 `aws_access_key_id`, `aws_secret_access_key`, `aws_session_token`과 만료 시각인 `expiry_time`(예: `2026-12-25T09:00:00Z`)을 적는다. 만료 1분 전부터 htslib가 이 파일을 다시 읽으므로, 그 전에 새 자격 증명으로 파일을 바꾸는 프로그램을 함께 실행한다. EC2에서 쓸 수 있는 갱신 스크립트가 S3 plugin 매뉴얼에 있다. 이 스크립트는 실행한 폴더의 `credentials` 파일을 통째로 바꾸므로 새 폴더를 만들어 그 안에서 실행하고, 다른 사용자가 키를 읽지 못하도록 먼저 `umask 077`을 실행한다. `~/.aws`에서 실행하면 저장해 둔 다른 프로필이 지워진다. 버전 1.25에는 파일에 `region` 같은 다른 항목이 있으면 자격 증명을 다시 읽다가 프로그램이 비정상 종료할 수 있는 오류가 있으므로 위의 네 항목만 적는다 ([htslib commit ac8ea94](https://github.com/samtools/htslib/commit/ac8ea94ba)). 리전은 앞에서처럼 `AWS_DEFAULT_REGION`으로 지정한다.

권한은 BAM과 인덱스 두 파일에 모두 필요하다. 인덱스를 읽을 권한이 없으면 `Could not retrieve index file`이라는 오류가 나온다. 버킷에 대한 `s3:ListBucket` 권한이 없으면 S3는 없는 파일을 요청했을 때도 404 대신 403을 돌려주므로, 권한 오류가 나면 파일 이름과 인덱스가 있는지도 확인한다 ([AWS 2026, GetObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html)). 10장의 HealthOmics sequence store에 있는 read set도 S3 URI로 열 수 있고(보관 상태이면 먼저 활성화한다), BAM과 CRAM의 인덱스는 read set을 가져올 때 자동으로 만들어진다. HealthOmics의 S3 URI는 버킷에 접근하는 별도의 주소인 S3 access point를 가리키며 htslib 1.20부터 그대로 열린다 ([AWS 2026, Accessing HealthOmics read sets with Amazon S3 URIs](https://docs.aws.amazon.com/omics/latest/dev/s3-access.html)). 그보다 오래된 버전에서는 `HTS_S3_HOST`에 리전의 S3 주소를 지정하거나, 파일과 인덱스 각각의 presigned URL(정해진 시간 동안만 쓸 수 있는 서명된 주소)을 만들어 `samtools view -X`에 차례로 주거나, Mountpoint로 마운트한다(14장).

---

## BAM, CRAM, VCF의 구간 조회

BAM은 파일과 인덱스만 있으면 구간을 읽을 수 있다. 여러 샘플에서 후보 변이 주변의 read만 모으려면 아래의 첫 명령처럼 구간을 작은 BAM으로 저장하고 인덱스를 만든다. 유전자 패널처럼 구간이 많으면 BED 파일을 `-L`로 주고 `-M`을 함께 쓴다. `-M`이 없으면 `samtools`는 파일 전체를 읽으면서 BED와 겹치는 read를 고르고, `-M`이 있으면 인덱스로 구간을 찾아가 겹치는 구간을 한 번만 읽는다 ([samtools 2026, samtools-view manual page](https://www.htslib.org/doc/samtools-view.html)). Read를 눈으로 볼 때는 컴퓨터에 설치한 IGV에 BAM과 인덱스의 주소를 넣는다. IGV도 화면에 보이는 구간만 요청하므로 수십 GB의 BAM을 내려받지 않고 열 수 있다. 비공개 버킷의 파일이면 IGV에도 AWS 자격 증명을 설정하거나 presigned URL을 넣는다 ([AWS 2026, Accessing HealthOmics read sets with Amazon S3 URIs](https://docs.aws.amazon.com/omics/latest/dev/s3-access.html)). 저장한 작은 BAM은 원본의 일부이므로 파일 이름이나 기록에 원본의 S3 주소와 구간을 적어 둔다. 전체 depth나 정렬 비율 같은 통계는 원본에서 계산한다.

```bash
samtools view -b -o sample01.roi.bam s3://example-lab-wgs/bam/sample01.bam chr1:5000001-5010000
samtools index sample01.roi.bam
samtools view -b -M -L panel.bed -o sample01.panel.bam s3://example-lab-wgs/bam/sample01.bam
```

CRAM은 대개 참조 서열과 다른 염기만 저장하므로 read를 되살리려면 정렬에 쓴 참조 서열이 필요하다. NovaSeq X read 1천만 개로 잰 예에서 BAM은 515.1 MB, CRAM 3.1은 175.5 MB였다 ([HTSlib 2026, Reference Sequences](https://www.htslib.org/doc/reference_seqs.html)). 파일이 작아 저장 비용이 줄지만, 스트리밍할 때 CRAM, CRAI, 참조 서열을 모두 준비해야 한다. 참조 서열은 `-T`로 지정한 FASTA, `REF_CACHE` 폴더, `REF_PATH`에 적힌 위치, CRAM 헤더의 `UR`에 적힌 로컬 파일의 순서로 찾는다. 버전 1.21까지는 `REF_PATH`를 정하지 않으면 유럽생물정보학연구소(EBI)의 서버에서 참조 서열을 받아 왔고, 1.22부터는 받아 오지 않는다 ([HTSlib 2025, 1.22 release notes](https://github.com/samtools/htslib/releases/tag/1.22)). 예전에는 옵션 없이 실행되던 명령이 새 버전에서 참조 서열을 찾지 못해 멈출 수 있으므로 `-T`로 FASTA를 지정한다. 다른 참조 서열을 주면 slice에 저장된 참조 서열의 검사값(MD5)과 맞지 않아 오류가 난다. 참조 FASTA는 모든 샘플이 함께 쓰므로 계산하는 서버의 디스크에 한 번 복사해 두면 샘플마다 다시 받지 않아도 된다.

```bash
samtools view -b -T GRCh38.fa -o sample02.roi.bam s3://example-lab-wgs/cram/sample02.cram chr1:5000001-5010000
```

VCF와 BCF에서는 `bcftools`의 구간 옵션을 구별해서 쓴다. `-r`은 인덱스로 구간을 찾아가고, `-t`는 파일 전체를 차례로 읽으면서 구간에 맞는 변이를 고른다 ([bcftools 2026, bcftools manual](https://samtools.github.io/bcftools/bcftools.html)). S3에 있는 코호트 VCF에 `-t`만 쓰면 파일 전체가 전송된다. 두 옵션은 결과도 다를 수 있다. `-r`은 구간 앞에서 시작해 구간까지 이어지는 결실도 포함하지만, `-t`는 시작 위치(POS)가 구간 안에 있는 변이만 고른다. 구간이 여러 개면 `-R`에 BED 파일을 주며, 이 옵션도 인덱스를 쓴다. BED의 시작 좌표는 0부터 세는데, 파일 이름이 `.bed`나 `.bed.gz`로 끝나지 않으면 `bcftools`가 1부터 센 좌표로 읽어 한 염기가 어긋난다. gnomAD처럼 공개 버킷에 있는 변이 자료도 같은 방법으로 구간만 조회하며, 버킷의 경로는 11장에 있다. BCF는 VCF와 같은 내용을 이진 형식으로 저장한 것으로, 929개 샘플의 자료에서 압축된 VCF보다 5배 빨리 읽혔다 ([Bonfield et al. 2021](https://doi.org/10.1093/gigascience/giab007)). BCF를 읽지 못하는 도구도 있으므로 다음 단계의 도구가 지원하는지 먼저 확인한다. VCF에서는 변이 하나가 한 줄이고 그 줄에 모든 샘플의 유전형이 들어 있다. 샘플 하나를 `-s`로 골라도 그 구간의 모든 샘플이 든 블록을 받아야 하므로 전송량은 줄지 않는다. 결과에는 그 샘플의 유전형이 `0/0`인 줄도 나오므로, 변이가 있는 줄만 보려면 `-c 1`을 함께 쓴다. 행과 열을 나눠 저장해 원하는 쪽만 읽는 형식은 16장에서 설명한다.

```bash
bcftools view -r chr1:5000001-5010000 -s sample01 s3://example-lab-wgs/vcf/cohort.chr1.vcf.gz
```

---

## 스트리밍과 복사의 선택 기준

스트리밍과 복사 가운데 무엇을 쓸지는 파일에서 읽을 부분의 크기와 읽는 횟수로 정한다. 모의 BAM에서 한 구간을 조회하면 S3에서 받는 데이터는 3.2 MB이고, 파일을 복사하면 92.4 MB다(그림 13-3). 파일 전체를 한 번 읽으면 두 방식이 받는 양은 거의 같다. 전체를 세 번 읽는 분석에서는 스트리밍이 세 배를 받고, 복사한 파일은 두 번째부터 로컬 디스크에서 읽는다. 요청 수도 함께 늘어난다. 버전 1.25의 htslib는 1 MiB마다 요청을 하나씩 보내므로 50 GiB의 BAM을 처음부터 끝까지 읽으면 GET 요청이 약 51,200번이다. S3는 GET 요청의 수로 요금을 매기고, 같은 리전의 EC2로 보내는 데이터에는 전송 요금을 매기지 않는다 ([AWS 2026, Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)). 연구실 서버나 다른 리전에서 S3 주소를 열면 스트리밍한 데이터에도 전송 요금이 붙는다. S3를 읽는 계산은 버킷과 같은 리전의 EC2에서 실행한다.

![그림 13-3. 스트리밍과 복사에서 S3가 보내는 데이터](../assets/figures/ch13_fig03_stream-or-copy.png)

**그림 13-3. 스트리밍과 복사에서 S3가 보내는 데이터.** (a) 스트리밍은 분석할 때마다 필요한 부분(노란색)을 S3에서 받는다. (b) 복사는 EC2에서 명령을 실행해 파일 전체를 EBS에 한 번 저장하고, 그 뒤에는 EBS에서 읽는다. (c) 세 작업에서 S3가 보내는 데이터의 양. 스트리밍은 로컬 서버에 둔 모의 BAM에서 잰 값으로 헤더와 인덱스를 받은 양을 포함하며, 전체를 3번 읽는 값은 한 번 읽은 값의 세 배로 계산했다. 복사는 파일의 크기다.

여러 사람이 같은 파일의 서로 다른 구간을 볼 때는 S3에 파일 하나를 두고 스트리밍한다. 복사본을 여러 개 만들면 디스크 비용이 늘고, 원본이 바뀐 뒤 옛 복사본을 쓰는 사람이 생긴다. 파일 전체를 여러 번 읽는 분석은 EBS나 instance store(6장)에 복사한 뒤 시작한다. 전체를 한 번만 읽는 작업은 어느 쪽도 가능하지만, 스트리밍하다가 자격 증명이 만료되거나 연결이 끊기면 처음부터 다시 실행한다. S3 주소를 받지 않는 도구에는 파일을 복사하거나, 버킷을 폴더처럼 마운트해 로컬 경로를 준다. 마운트 도구마다 할 수 있는 파일 작업이 다르므로 14장에서 비교한다. 같은 파이프라인 안에서도 두 방식을 섞을 수 있다. 큰 BAM에서는 필요한 구간을 스트리밍해 작은 BAM으로 저장하고, 여러 번 읽는 참조 서열과 중간 파일은 로컬 디스크에 둔다. 표 13-3에 자주 하는 작업별로 읽는 방식과 확인할 점을 정리했다.

**표 13-3. 작업에 따른 읽기 방식과 확인할 점.**

| 작업 | 읽는 방식 | 확인할 점 |
|---|---|---|
| 후보 변이 주변의 read 확인, IGV로 보기 | 스트리밍 | BAM과 같은 위치에 둔 BAI나 CSI |
| 유전자 패널 구간의 QC | 스트리밍 | htslib 1.25 이상, `-M -L` 옵션 |
| 코호트 VCF에서 대상 구간의 변이 annotation | 스트리밍 | `-r`이나 `-R` 옵션 |
| 보관 비용을 줄인 CRAM의 구간 조회 | 스트리밍 | 계산하는 서버에 둔 참조 FASTA |
| 파일 전체를 한 번 읽는 통계와 형식 변환 | 스트리밍 또는 복사 | 작업 시간보다 긴 자격 증명의 유효 시간 |
| 파일 전체를 여러 번 읽는 분석 | 복사 | 파일과 중간 결과가 모두 들어가는 디스크 용량 |
| S3 주소를 받지 않는 도구 | 복사 또는 마운트 | 도구가 하는 파일 작업(읽기, 새로 쓰기, 고쳐 쓰기) |
