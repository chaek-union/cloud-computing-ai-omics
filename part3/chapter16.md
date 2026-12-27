# 16장. 클라우드 네이티브 single-cell과 spatial omics - Zarr, AnnData, OME-Zarr, SOMA

COVID-19 연구에서 모은 기관지폐포세척액의 single-cell RNA-seq 자료로 T세포 유전자 `CTLA4`와 `FOXP3`, 점액 유전자 `MUC5AC`의 발현을 확인하려는 연구실이 있다. 공개된 자료에는 SARS-CoV-2 PCR-positive 검체와 PCR-negative 검체에서 얻은 세포 275,056개가 들어 있다([AnnData 2026, read_lazy 튜토리얼](https://anndata.scverse.org/en/latest/tutorials/notebooks/read_lazy.html)). 행렬의 열은 유전자 24,444개와 세포 표면 단백질을 잰 항체 296개를 합해 24,740개다. 필요한 값은 유전자 세 개의 발현량인데 파일을 내려받아 여는 방식에서는 행렬 전체를 받은 뒤에야 첫 그래프를 그릴 수 있다. 세포가 수천만 개로 늘면 파일을 저장할 디스크와 행렬을 올릴 메모리도 부족해진다. 공간오믹스(spatial omics) 실험에서는 발현 행렬에 조직 이미지, 세포 경계, 분자의 좌표가 더해져 자료의 종류도 늘어난다. 클라우드용 저장 형식은 배열을 작은 조각으로 나누어 S3에 두고 분석 프로그램이 필요한 조각만 요청하게 한다. Zarr는 배열을 이런 조각으로 저장하는 형식이고 OME-Zarr는 Zarr로 현미경 이미지를 저장하는 규격이다. AnnData는 발현 행렬에 세포와 유전자의 정보를 함께 담는 데이터 구조이고 SpatialData는 여기에 이미지와 좌표를 더해 담는다. SOMA는 여러 데이터셋의 세포를 한꺼번에 질의하려고 만든 명세이며 CELLxGENE Census가 이 명세로 만든 자료를 공개한다.

---

## 파일 전체 다운로드의 한계

Single-cell RNA-seq의 정량 결과는 세포를 행으로, 유전자를 열로 둔 `cells x genes` 행렬이다. 세포 하나에서 검출되는 유전자는 일부이므로 행렬의 값은 대부분 0이다. 앞의 COVID-19 자료에서는 항체를 포함한 24,740개 열에서 0이 아닌 값이 373,298,284개로 전체 칸의 약 5.5%다. 0이 많은 행렬은 0이 아닌 값과 그 위치만 적는 희소 행렬(sparse matrix)로 저장한다. 이 자료를 희소 행렬로 메모리에 올리면 값과 위치에 약 4.5 GB가 필요하고 0까지 모두 적는 밀집 행렬로 바꾸면 약 54 GB가 필요하다. 세포 수가 늘면 두 크기도 함께 늘어난다. CELLxGENE Census의 2025년 11월 8일 공개판에는 사람 세포가 중복을 포함해 1억 6천만 개 넘게 들어 있다([CZI 2026, Census data releases](https://chanzuckerberg.github.io/cellxgene-census/cellxgene_census_docsite_data_release_info.html)). 이만한 자료를 파일 하나로 배포하면 유전자 하나를 보려는 사용자도 전체를 옮기는 데 네트워크 시간과 디스크가 든다.

같은 행렬은 정렬과 정량이 끝난 뒤에도 여러 번 읽힌다. Batch integration, 세포를 낮은 차원의 좌표로 옮기는 embedding, cell type annotation은 방법과 설정을 바꾸어 가며 실행하고 결과를 비교하기 때문이다. Open Problems는 이런 분석 방법들을 같은 데이터셋과 같은 지표로 비교하는 공개 benchmark다([Luecken 2025, Nature Biotechnology](https://doi.org/10.1038/s41587-025-02694-w)). AWS가 2021년에 소개한 구성에서는 연구자가 방법을 Docker container로 만들어 GitHub에 올리면 container image가 Amazon ECR에 저장된다. Nextflow는 AWS Batch에 작업을 보내 EC2 Spot 인스턴스에서 각 방법을 실행하고 데이터는 S3에 둔다. 당시 batch integration 과제 하나에서도 방법 16개를 데이터셋 19개에 적용하고 지표 11개로 평가했다([AWS 2021, Driving innovation in single-cell analysis on AWS](https://aws.amazon.com/blogs/publicsector/driving-innovation-single-cell-analysis-aws/)). 작업마다 파일 전체를 받는 방식이라면 같은 데이터가 작업 수만큼 S3에서 인스턴스로 전송된다. AWS Batch의 구성은 7장에서, Spot 인스턴스와 재시도는 8장에서 설명한다.

`h5ad`는 AnnData를 HDF5 파일 하나로 저장한 형식이다. 로컬 디스크에 있는 `h5ad`는 `backed="r"` 옵션으로 열어 행렬 `X`를 메모리에 모두 올리지 않고 쓸 수 있다([AnnData 2026, read_h5ad](https://anndata.readthedocs.io/en/latest/generated/anndata.io.read_h5ad.html)). S3에 있는 `h5ad`를 이 함수로 열려면 먼저 파일을 내려받아야 한다. **그림16-1**은 앞의 COVID-19 자료를 파일 전체로 받을 때와 조각으로 읽을 때를 비교한다. Google Cloud Storage에 있는 이 자료의 공개 저장소에는 유전자별로 정렬한 희소 행렬이 있고 압축한 크기는 3,054.9 MB다. 행렬은 여러 조각으로 나뉘어 조각마다 객체 하나로 저장되어 있으며 이 조각을 chunk라고 부른다. S3에서도 같은 방식으로 저장하고 읽는다. `MUC5AC`, `FOXP3`, `CTLA4`의 발현량을 읽을 때 요청하는 chunk는 값 3개, 세포 번호 3개, 시작 위치 1개로 모두 7개이고 합한 크기는 10.4 MB로 전체의 약 0.34%다. 메타데이터와 세포, 유전자 이름을 읽는 요청은 이 값에 넣지 않았다. 필요한 chunk만 메모리에 올리므로 노트북의 디스크 공간을 덜 쓰고 내려받는 시간도 줄어든다.

![그림 16-1. 파일 전체 다운로드와 chunk 단위 읽기](../assets/figures/ch16_fig01_whole-file-and-chunks_v2.png)

**그림 16-1. 파일 전체 다운로드와 chunk 단위 읽기.** (a) 파일 하나로 저장한 행렬은 유전자 세 개를 볼 때도 전체를 내려받는다. (b) Chunk로 나누어 저장한 행렬에서는 유전자 세 개의 값이 든 chunk만 요청한다. 파란 칸은 0이 아닌 값이고 노란색은 고른 유전자의 열과 (b)의 버킷에서 읽는 chunk다. 값과 세포 번호는 따로 저장되지만 (b)의 버킷에는 두 chunk를 한 칸으로 합쳐 그렸고 시작 위치의 chunk는 그리지 않았다. 노란 칸 3개가 객체 6개이고 여기에 시작 위치의 객체 1개를 더하면 7개다. 크기는 Google Cloud Storage에 공개된 COVID-19 자료의 `layers/X_csc`에서 2026년 12월에 객체 크기를 확인해 합한 값이며 같은 자료를 S3에 둔 것으로 그렸다. (a)의 파일 크기는 모든 객체를 합한 값으로 대신했다. 행렬의 값과 chunk 수는 가상의 예다.

---

## Zarr의 chunk와 sharding

Zarr는 N차원 배열을 같은 모양의 chunk로 나누고 chunk마다 따로 압축해 저장한다. 배열의 크기, chunk의 모양, 자료형, 압축 방법은 `zarr.json`이라는 메타데이터 파일에 적는다. Chunk의 이름은 격자에서의 순서로 정해지며 버전 3의 기본 규칙에서는 `c/2/1`처럼 쓴다([Zarr 2026, Default chunk key encoding](https://zarr-specs.readthedocs.io/en/latest/v3/chunk-key-encodings/default/index.html)). 예를 들어 4,000 x 4,000 배열을 500 x 500 chunk로 나누었다면 1,200번째 행과 700번째 열의 값은 `c/2/1`에 있다. 프로그램은 메타데이터를 읽은 뒤 필요한 chunk의 이름을 계산하고 S3에 그 이름의 객체를 요청한다. BAM이나 VCF에서는 별도의 인덱스 파일로 위치를 찾으며 그 과정은 13장에서 설명한다. 서로 다른 chunk는 독립된 객체이므로 작업자 여러 개가 동시에 읽고 쓸 수 있다. 한 chunk에 여러 작업자가 동시에 쓰면 값이 손상될 수 있으므로 작업을 나눌 때는 작업자마다 맡는 범위를 chunk 경계에 맞춘다([Zarr 2026, Optimizing performance](https://zarr.readthedocs.io/en/stable/user-guide/performance/)).

읽어야 하는 chunk의 수는 chunk의 모양과 조회 방향에 따라 달라진다. 애니메이션 16-1은 세포 24개와 유전자 24개의 작은 행렬에서 이 차이를 센다. 세포 4개와 유전자 24개를 chunk 하나에 넣으면 유전자 하나를 볼 때 chunk 6개를 모두 읽는다. 세포 24개와 유전자 4개를 chunk 하나에 넣으면 같은 유전자를 chunk 1개에서 읽지만 세포 하나를 볼 때는 6개를 모두 읽는다. 세포 4개와 유전자 4개씩 나누면 어느 방향으로 조회해도 chunk 36개 가운데 6개만 읽으므로 두 방향의 조회가 모두 많은 배열에 맞는다. 압축 라이브러리 Blosc를 쓸 때는 압축하기 전 크기가 1 MB 이상인 chunk가 대체로 빠르다([Zarr 2026, Optimizing performance](https://zarr.readthedocs.io/en/stable/user-guide/performance/)). Chunk가 너무 크면 필요 없는 값까지 함께 내려받으므로 실제 조회로 시간을 재어 크기를 정한다. 이미 저장한 배열의 chunk 모양은 그대로 바꿀 수 없고 새 배열을 만들어 값을 복사한다. 자료를 올리기 전에 유전자를 고르는 조회와 세포를 고르는 조회 가운데 어느 쪽이 많은지 정하면 다시 저장하는 일을 줄일 수 있다.

<iframe src="../assets/animations/ch16-chunk-reads.html" title="Chunk의 모양과 조회 방향에 따라 달라지는 읽기 횟수" loading="lazy" style="display:block;width:100%;height:500px;margin:1.5em 0 1em;border:0">

![Chunk의 모양과 조회 방향에 따라 달라지는 읽기 횟수](../assets/animations/ch16-chunk-reads.png)

</iframe>

**애니메이션 16-1. Chunk의 모양과 조회 방향에 따른 읽기 횟수.** 세포 24개와 유전자 24개로 줄인 가상의 예다. 초록 칸은 0이 아닌 값이고 진할수록 값이 크다. S3 버킷에 저장한 chunk가 메모리의 행렬로 옮겨 온다. 노란 바탕의 chunk는 조회한 값이 들어 있어 읽는 chunk이고 진한 노란 줄은 조회한 유전자나 세포다. 마지막 장면에서는 chunk 36개를 9개씩 묶어 shard 객체 4개로 저장하며 노란 막대는 먼저 읽는 색인, 회색 막대는 읽지 않는 색인이다.

Chunk를 잘게 나누면 객체의 수가 늘어난다. 압축하기 전 크기가 100 GB인 배열을 1 MB chunk로 나누면 객체 10만 개가 생긴다. 객체가 많으면 올리기, 복사, 목록 조회에 필요한 요청도 많아진다. Zarr 버전 3의 sharding은 여러 chunk를 shard라는 객체 하나에 묶어 저장한다. 같은 배열에서 chunk 1,000개를 1 GB shard 하나로 묶으면 객체는 100개로 줄어든다([Zarr 2026, Optimizing performance](https://zarr.readthedocs.io/en/stable/user-guide/performance/)). Shard 안에는 각 chunk의 시작 위치와 길이를 적은 색인이 있으며 기본 위치는 객체의 끝이다([Zarr 2023, Sharding codec](https://zarr-specs.readthedocs.io/en/latest/v3/codecs/sharding-indexed/)). 프로그램은 색인을 먼저 읽고 필요한 chunk가 있는 바이트 범위만 다시 요청한다. 읽는 단위는 chunk 그대로이고 쓰는 단위는 shard로 커진다. 1 GB shard로 저장할 때는 shard 하나를 만들 만큼의 자료를 메모리에 모아 한 번에 써야 하므로 병렬로 쓰는 작업도 shard 경계에 맞추어 나눈다.

배열이 여러 개인 저장소에서는 메타데이터를 읽는 요청도 늘어난다. AnnData 하나를 저장하면 발현 행렬, 세포 정보, embedding마다 배열과 `zarr.json`이 생긴다. Consolidated metadata는 저장소 전체의 메타데이터를 가장 위의 `zarr.json` 하나에 모아 처음 여는 데 필요한 요청을 줄인다. 버전 3 형식에서 이 기능은 아직 정식 명세에 들어가지 않았고 `zarr-python`이 실험적으로 지원한다([Zarr 2026, Consolidated metadata](https://zarr.readthedocs.io/en/stable/user-guide/consolidated_metadata/)). AnnData의 `write_zarr()`는 이 메타데이터를 기본으로 만든다([AnnData 2026, Zarr v3 guide](https://anndata.scverse.org/en/latest/tutorials/zarr-v3.html)). 저장한 뒤 배열을 더하거나 지우면 모아 둔 메타데이터가 실제와 달라지므로 다시 모은다. `zarr-python`은 기본으로 요청을 10개까지 동시에 보낸다. 큰 배열을 조각으로 나누어 병렬로 계산하는 Python 라이브러리인 Dask와 함께 쓰면 Dask 스레드마다 이 한도가 적용되어 전체 요청이 스레드 수만큼 곱해진다([Zarr 2026, Optimizing performance](https://zarr.readthedocs.io/en/stable/user-guide/performance/)). 작업자를 늘렸는데 속도가 그대로라면 두 설정을 곱한 값부터 계산한다.

---

## AnnData의 Zarr 저장과 원격 읽기

AnnData는 발현 행렬과 그 설명을 한 객체에 담는 Python 데이터 구조다. 발현 행렬은 `X`에, 정규화한 값이나 원래 count처럼 크기가 같은 다른 행렬은 `layers`에 넣는다. 세포마다 적는 정보는 `obs`, 유전자마다 적는 정보는 `var`, UMAP 좌표처럼 세포마다 여러 값이 있는 배열은 `obsm`에 둔다. 이 구조를 디스크에 저장하는 형식으로 HDF5 기반의 `h5ad`와 Zarr가 있으며 두 형식은 같은 이름의 요소를 같은 계층으로 저장한다([AnnData 2026, On-disk format](https://anndata.readthedocs.io/en/latest/fileformat-prose.html)). `h5ad`는 파일 하나라서 노트북에 복사하고 동료에게 보내기 쉽다. Zarr로 저장하면 **그림16-2a**처럼 요소마다 폴더와 배열이 생기고 S3에서는 이 경로가 객체의 키가 된다. AnnData 0.13부터 `write_zarr()`는 Zarr 버전 3 형식으로 저장하고 압축 전 크기 1 GB를 목표로 shard를 자동으로 만든다. 0.14에서는 버전 2 형식으로 쓰는 설정이 없어졌으므로 버전 2만 읽는 도구에 자료를 넘길 때는 0.13에서 `anndata.settings.zarr_write_format`을 2로 바꾸어 저장한다([AnnData 2026, Release notes](https://anndata.readthedocs.io/en/latest/release-notes/index.html)).

발현 행렬이 희소 행렬이면 `X`는 1차원 배열 `data`, `indices`, `indptr`로 나뉘어 저장된다. `data`에는 0이 아닌 값이, `indices`에는 그 값의 열이나 행 번호가, `indptr`에는 행이나 열마다 값이 시작하는 위치가 들어 있다. CSR(compressed sparse row)은 세포 순서로, CSC(compressed sparse column)는 유전자 순서로 값을 이어 적는다. **그림16-2b**에서 유전자 하나의 값은 CSR에서 배열 여러 곳에 흩어져 있고 CSC에서 한 구간에 모여 있다. Chunk는 이 1차원 배열을 앞에서부터 일정한 길이로 자른 조각이다. 유전자 하나를 CSR에서 찾으려면 `indices`의 chunk를 모두 읽어야 하고 CSC에서는 `indptr`로 구간을 찾아 그 구간의 chunk만 읽으면 된다. 세포를 골라 읽는 모델 학습에는 CSR을, 유전자를 골라 그리는 그래프에는 CSC를 쓴다. 두 조회가 모두 많으면 `X`를 CSR로 두고 `layers`에 CSC를 하나 더 저장할 수 있으며 이때 저장 용량은 행렬 하나만큼 늘어난다.

![그림 16-2. AnnData와 Zarr 저장 구조](../assets/figures/ch16_fig02_anndata-to-zarr_v2.png)

**그림 16-2. AnnData와 Zarr 저장 구조.** (a) AnnData의 요소와 Zarr 저장소의 경로. 행렬의 행은 세포, 열은 유전자이고 같은 색은 같은 요소다. `c/0`과 `c/1`은 chunk나 shard의 번호이며 배열마다 있는 `zarr.json`을 비롯한 일부 경로는 생략했다. (b) 세포 4개와 유전자 5개로 만든 가상의 예를 CSR과 CSC로 저장한 모습. 굵은 선은 값 3개씩 나눈 chunk의 경계이고 `indptr`는 chunk 하나에 들어 있다. 노란색은 유전자 g3의 값과 위치, 연한 노란색은 읽는 chunk의 나머지 칸이다. CSR에서는 `indices`의 chunk 3개를 모두 읽어 g3을 찾고 `data`의 chunk 2개를 읽으며 세포 번호는 `indptr`로 알아낸다. CSC에서는 `indptr`로 위치를 찾아 `data`와 `indices`의 chunk를 1개씩 읽는다. `indptr`의 마지막 값은 0이 아닌 값의 전체 개수다.

아래 코드는 도입에 나온 COVID-19 자료에서 유전자 세 개의 발현량만 읽는다. `pip install "anndata[lazy]" zarr`로 필요한 패키지를 설치하면 그대로 실행된다. 이 자료는 Google Cloud Storage에 공개되어 있어 AWS 계정 없이 읽을 수 있고 Zarr 버전 2로 저장되어 있어 메타데이터 파일과 chunk의 이름이 버전 3과 다르다. `read_lazy()`는 메타데이터와 세포, 유전자 이름을 먼저 읽고 발현 행렬은 읽을 준비만 해 둔다. 이 저장소는 `X`를 CSR로, `layers/X_csc`를 CSC로 저장했으므로 유전자를 고를 때는 `X_csc`를 쓴다. `read_elem_lazy()`의 `chunks`에는 Dask가 한 번에 다룰 크기를 적으며 여기서는 세포 전체와 유전자 하나를 한 단위로 정했다. 실제 chunk 요청은 `compute()`를 부를 때 일어난다. 결과는 세포 275,056개와 유전자 3개의 희소 행렬이고 0이 아닌 값은 14,347개다. `read_lazy()`와 `read_elem_lazy()`는 `anndata.experimental`에 있는 실험적 기능이어서 버전이 바뀌면 이름이나 인자가 달라질 수 있다.

```python
import zarr
import anndata as ad

url = ("https://vitessce-demo-data.storage.googleapis.com/"
       "anndata-demos/BALF_VIB-UGent_processed_cleaned.zarr/")

group = zarr.open_consolidated(url, mode="r")
adata = ad.experimental.read_lazy(group)

genes = ["MUC5AC", "FOXP3", "CTLA4"]
csc = ad.experimental.read_elem_lazy(
    group["layers/X_csc"], chunks=(adata.n_obs, 1)
)
expression = csc[:, adata.var_names.get_indexer(genes)].compute()
print(expression.shape, expression.nnz)   # (275056, 3) 14347
```

S3에 올린 Zarr는 웹 브라우저에서도 읽을 수 있다. Vitessce는 single-cell과 공간오믹스 자료를 웹에서 보여 주는 시각화 도구로, 세포의 embedding, 유전자 발현, 조직 이미지를 연결된 화면으로 표시한다([Keller 2024, Nature Methods](https://doi.org/10.1038/s41592-024-02436-x)). 공식 예제에서는 `h5ad`를 읽어 화면에 필요한 요소만 추린 뒤 `write_zarr()`로 저장한다. 이때 chunk를 세포 전체와 유전자 몇 개의 크기로 지정해 사용자가 유전자를 바꿀 때마다 읽는 chunk를 줄인다. 화면 설정과 Zarr 저장소를 S3 버킷에 올리면 주소 하나로 결과를 공유할 수 있다([Vitessce 2026, Export data to AWS S3](https://python-docs.vitessce.io/notebooks/data_export_s3.html)). 뷰어의 웹 주소와 버킷의 주소가 다르면 버킷에 CORS(cross-origin resource sharing) 규칙을 설정해야 브라우저가 객체를 읽을 수 있다([AWS 2026, Using cross-origin resource sharing](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html)). 주소를 아는 사람이 모두 열 수 있게 하려면 객체를 공개해야 하므로 공개 동의를 받지 않은 환자 자료에는 이 방법을 쓰지 않는다. 접근 권한을 나누는 방법은 19장에서 설명한다.

---

## 공간오믹스의 이미지와 좌표

공간오믹스 자료를 확인할 때는 조직 전체를 본 뒤 관심 있는 부위를 확대한다. 한 변이 수만 화소인 이미지를 매번 전부 내려받으면 화면을 옮길 때마다 기다려야 한다. OME-Zarr는 같은 이미지를 여러 해상도로 줄여 각각 Zarr 배열로 저장하는 현미경 이미지 규격이다([Moore 2023, Histochemistry and Cell Biology](https://doi.org/10.1007/s00418-023-02209-1)). 메타데이터에는 **그림16-3a**처럼 해상도가 높은 배열부터 차례로 적고 각 배열의 화소 하나가 실제로 몇 마이크로미터인지도 적는다. 뷰어는 조직 전체를 보일 때 해상도가 낮은 배열을 읽고 확대하면 해상도가 높은 배열에서 화면에 들어오는 chunk만 읽는다. 세포나 핵의 분할 결과는 화소마다 세포 번호를 적은 정수 배열로 만들어 `labels`에 둔다([OME 2024, NGFF 0.5](https://ngff.openmicroscopy.org/0.5/index.html)). OME-Zarr 0.5는 Zarr 버전 3을 쓰며 2026년 9월에 나온 0.6에는 좌표계와 좌표 변환을 적는 방법이 더해졌다([OME 2026, Version history](https://ngff.openmicroscopy.org/specifications/0.6/version_history.html)). 이미지를 만드는 프로그램과 읽는 프로그램이 지원하는 버전이 다를 수 있으므로 저장하기 전에 두 쪽을 모두 확인한다.

발현 행렬과 이미지를 함께 분석하려면 두 자료의 위치를 맞춰야 한다. SpatialData는 공간오믹스 자료를 `Images`, `Labels`, `Points`, `Shapes`, `Tables`의 다섯 요소로 나누어 담는 데이터 구조이자 저장 형식이다. `Images`는 조직 사진, `Labels`는 cell segmentation 결과, `Points`는 전사체 분자의 좌표, `Shapes`는 세포 경계나 측정 지점(spot)의 도형이다. `Tables`는 AnnData로 저장한 발현 행렬이며 좌표 대신 어느 요소의 몇 번 세포나 spot에 해당하는지를 적는다([SpatialData 2026, Data model](https://spatialdata-spec.scverse.org/data-model.html)). 저장할 때 이미지와 분할 결과는 OME-Zarr 배열로, 분자의 좌표와 도형은 표 형식인 Parquet 파일로, 발현 행렬은 AnnData의 Zarr로 한 폴더에 들어간다([SpatialData 2026, Storage format](https://spatialdata-spec.scverse.org/storage-format.html)). 이미지, 분할 결과, 좌표, 도형에는 저마다 고유한 좌표계가 있고 이동, 확대, 회전 같은 변환을 적어 공통 좌표계로 옮긴다. **그림16-3b**에서 세포 경계와 분자의 좌표는 변환을 거쳐 조직 이미지 위에 겹치고 표의 행은 세포 번호로 경계와 연결된다. 유방암 조직의 연속 절편을 Xenium으로 두 번, Visium으로 한 번 측정해 SpatialData의 공통 좌표계에서 비교한 사례가 있다. Xenium은 전사체 분자의 위치를 하나씩 찾는 기술이고 Visium은 지름 55 μm인 spot마다 전사체를 모아 시퀀싱하는 기술이다([Gaspard-Boulinc 2025, Nature Reviews Genetics](https://doi.org/10.1038/s41576-025-00845-y)). Visium spot의 위치에서 집계한 세포 유형 비율의 Pearson 상관계수 중앙값은 Xenium 반복 실험 사이에서 0.88이었고 Visium의 발현량에서 cell2location으로 추정한 비율과 Xenium에서 집계한 비율 사이에서 0.69였다([Marconato 2025, Nature Methods](https://doi.org/10.1038/s41592-024-02212-x)).

![그림 16-3. OME-Zarr와 SpatialData](../assets/figures/ch16_fig03_ome-zarr-spatialdata_v2.png)

**그림 16-3. OME-Zarr와 SpatialData.** (a) OME-Zarr의 해상도별 배열. 분홍색은 조직, 보라색 원은 핵이다. 배열 0의 해상도가 가장 높고 다음 배열로 갈수록 가로와 세로의 화소 수가 반으로 준다. 격자는 chunk이고 노란색은 화면에 보이는 부위를 그리려고 읽는 chunk다. 배열 2에서는 핵이 흐려져 조직의 모양만 구분된다. (b) SpatialData의 다섯 요소. Cell segmentation 결과의 색은 이웃한 세포를 구분하려고 칠했으며 공통 좌표계에서는 조직의 색과 섞여 보인다. 이미지, cell segmentation 결과, 분자의 좌표, 도형은 변환을 거쳐 공통 좌표계에 겹치고 표는 세포 번호로 연결된다. 점의 색은 유전자 g1, g2, g3의 전사체이고 표에는 세포 5개의 경계 안에 있는 점을 센 값만 적었다. 굵은 테두리는 표에서 칠한 행의 세포다. 조직, 세포, 표의 값은 가상의 예다.

좌표가 있는 자료에서는 이웃한 세포의 종류, 세포 사이의 신호 전달, 발현이 비슷한 조직 영역을 분석할 수 있다. Single-cell RNA-seq(scRNA-seq)은 조직을 세포로 풀어 측정하므로 많은 유전자의 발현을 세포마다 얻지만 세포가 조직의 어디에 있었는지는 기록되지 않는다. Visium의 spot 하나에는 여러 세포가 들어가므로 scRNA-seq을 참조로 삼아 spot 안의 세포 유형 비율을 추정하며 이 계산을 deconvolution이라고 한다([Gaspard-Boulinc 2025, Nature Reviews Genetics](https://doi.org/10.1038/s41576-025-00845-y)). Xenium처럼 분자를 현미경으로 세는 기술은 정해 둔 유전자 목록만 측정한다. 딥러닝 모델 gimVI는 서로 다른 세포에서 얻은 scRNA-seq과 spatial transcriptomics 자료를 함께 학습해 공간 실험에서 측정하지 않은 유전자의 발현을 추정한다([Lopez 2019, arXiv](https://arxiv.org/abs/1905.02269)). 공간 자료의 유전자는 모두 scRNA-seq에도 있어야 하고 두 조직이 다르면 추정이 부정확해진다. `scvi-tools` 1.5부터 gimVI는 `scviva-tools`로 옮겨져 원래 패키지에서는 더 관리하지 않고 1.6에서 사용 중단(deprecation)으로 표시할 예정이다. 옛 코드를 실행할 때는 패키지 버전을 고정한다([scvi-tools 2026, gimVI](https://docs.scvi-tools.org/en/stable/user_guide/models/gimvi.html)). Spatial transcriptomics 자료와 scRNA-seq 자료를 한 벌로 묶은 45쌍에서 방법 8개를 비교한 연구는 상관계수를 비롯한 지표 네 개의 순위를 합쳐 점수를 매겼고 다른 방법보다 순위가 높을수록 점수가 1에 가깝다. 45쌍의 평균 점수는 Tangram이 0.96, gimVI가 0.84였다([Li 2022, Nature Methods](https://doi.org/10.1038/s41592-022-01480-9)). 추정한 발현량은 측정값과 다른 `layers`나 표에 저장하고 어떤 참조 자료와 모델로 얻었는지 함께 적는다.

---

## CELLxGENE Census와 TileDB-SOMA

CELLxGENE Discover는 여러 연구의 single-cell 자료를 같은 형식의 세포 정보와 유전자 이름으로 정리해 공개하는 플랫폼이다. 연구 하나의 자료만 필요하면 데이터셋별 `h5ad`를 내려받으면 된다. CELLxGENE Census는 이 데이터셋들을 이어 붙여 파일을 나누어 받지 않고 조건에 맞는 세포만 질의하게 한 자료다([CZI 2025, Nucleic Acids Research](https://doi.org/10.1093/nar/gkae1142)). 2025년 11월 8일 공개판에는 다섯 종의 데이터셋 1,845개가 들어 있다. 사람 세포는 162,025,130개지만 여러 데이터셋에 겹쳐 실린 세포를 한 번만 세면 99,633,637개다([CZI 2026, Census data releases](https://chanzuckerberg.github.io/cellxgene-census/cellxgene_census_docsite_data_release_info.html)). 세포 수나 비율을 계산할 때는 `is_primary_data == True` 조건으로 겹친 세포를 뺀다. 장기 지원판(LTS)은 2023년 5월부터 2025년 11월까지 여섯 번 나왔고 CZI는 LTS를 공개 후 적어도 5년 동안 유지할 계획이라고 밝혔다. 논문에는 날짜로 된 버전을 적어 같은 자료를 다시 부를 수 있게 한다. 매주 나오는 판은 한 달 뒤 지워지므로 결과를 보고하는 분석에는 LTS를 쓴다.

Census의 데이터 구조는 SOMA(Stack Of Matrices, Annotated)라는 명세를 따른다. SOMA의 실험(`Experiment`) 하나에는 세포 표 `obs`와 측정값 `ms`가 있고 `ms` 안에 측정 종류별로 행렬 `X`와 유전자 표 `var`가 들어 있다([SOMA 2026, SOMA specification](https://github.com/single-cell-data/SOMA)). TileDB-SOMA는 이 명세를 TileDB로 구현한 Python과 R 패키지다. TileDB는 별도의 서버를 켜지 않고 S3에 있는 배열을 직접 읽으며 조건에 맞는 세포를 먼저 `obs`에서 찾고 그 세포의 행만 `X`에서 가져온다. 결과가 메모리보다 클 때는 일정한 크기로 나누어 차례로 읽는 함수를 쓴다. 나누어 읽는 방식으로 메모리 8 GB인 노트북에서 세포 6,500만 개와 유전자 6만여 개의 평균과 분산을 계산한 결과가 보고되었다([CZI 2025, Nucleic Acids Research](https://doi.org/10.1093/nar/gkae1142)). 아래 코드는 `pip install cellxgene-census`로 패키지를 설치한 뒤 정상 뇌 조직의 microglia에서 `CX3CR1`과 `P2RY12`의 count를 읽어 AnnData로 만들며 결과를 모두 메모리에 올린다. 유전자 이름은 겹칠 수 있어 `feature_id`에 Ensembl ID를 적었고 세포 정보는 필요한 열만 골랐다. 자료가 미국 서부(us-west-2) 리전에 있으므로 이 코드는 같은 리전의 EC2에서 실행한다. 2026년 12월에 한국의 컴퓨터에서 시험했을 때는 조건에 맞는 세포 259,526개를 찾는 데 약 4분이 걸렸고 발현량은 40분이 지나도 다 받지 못했다.

```python
import cellxgene_census

with cellxgene_census.open_soma(census_version="2025-11-08") as census:
    adata = cellxgene_census.get_anndata(
        census,
        organism="Homo sapiens",
        obs_value_filter=(
            "tissue_general == 'brain' and cell_type == 'microglial cell' "
            "and disease == 'normal' and is_primary_data == True"
        ),
        var_value_filter="feature_id in ['ENSG00000168329', 'ENSG00000169313']",
        obs_column_names=["dataset_id", "assay", "donor_id"],
    )
```

**표16-1**에는 형식마다 담는 자료, S3에서의 모습, 맞는 작업을 적었다. 연구실에서 만든 자료를 노트북에서 분석하고 동료와 주고받을 때는 `h5ad`로 충분하다. 같은 자료를 여러 사람이 원격으로 읽거나 웹에서 보여 줄 때는 AnnData를 Zarr로 저장한다. 조직 이미지가 있으면 이미지는 OME-Zarr로 저장하고 발현 행렬과 좌표까지 묶을 때는 SpatialData를 쓴다. 여러 연구의 세포를 조건으로 골라 모으는 일에는 Census처럼 SOMA로 만든 자료를 쓴다. 형식 하나를 고른 뒤에도 다른 형식으로 바꿀 수 있다. Census의 질의 결과는 AnnData로 돌려받아 Python 분석 패키지 Scanpy에서 분석하고 다시 `h5ad`나 Zarr로 저장한다. SpatialData의 표도 AnnData이므로 발현 분석에 쓰던 코드를 그대로 쓴다.

**표 16-1. Single-cell과 공간오믹스 자료의 저장 형식.**

| 형식 | 담는 자료 | S3에서의 모습 | 맞는 작업 |
|---|---|---|---|
| `h5ad` | AnnData 하나 | 객체 1개 | 노트북 분석, 파일 전달 |
| AnnData Zarr | AnnData 하나 | 요소와 chunk 또는 shard별 객체 | 원격 부분 읽기, 웹 시각화 |
| OME-Zarr | 해상도별 이미지와 cell segmentation 결과 | 해상도와 chunk 또는 shard별 객체 | 큰 이미지의 확대와 이동 |
| SpatialData | 이미지, cell segmentation 결과, 분자의 좌표, 도형, 발현 행렬 | Zarr 배열과 Parquet 파일 | 이미지와 발현의 공동 분석 |
| TileDB-SOMA | 여러 데이터셋의 세포, 유전자, 발현 행렬 | TileDB 배열을 이루는 여러 객체 | 조건에 맞는 세포의 대규모 질의 |

---

## AWS 배치와 운영

S3에 둔 배열을 조각으로 읽을 때는 계산하는 인스턴스를 버킷과 같은 리전에 둔다. 요청마다 네트워크를 왕복하므로 거리가 멀수록 chunk 하나를 받는 시간이 길어지고 다른 리전으로 보내는 데이터는 외부 네트워크 대역폭의 제약도 받는다([AWS 2026, Performance guidelines for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance-guidelines.html)). Census를 많이 질의하는 분석이라면 us-west-2에 EC2나 Amazon SageMaker AI의 notebook 인스턴스를 만들고 작은 결과 파일만 연구실이 쓰는 리전으로 복사한다. 인터넷에 연결하지 않은 private subnet에서는 S3 gateway endpoint를 만들어 NAT Gateway를 거치지 않고 S3에 직접 접속한다. Gateway endpoint는 버킷과 같은 리전에 만들어야 한다. 연구실 서버처럼 VPC 밖에 있는 컴퓨터는 gateway endpoint를 쓸 수 없다([AWS 2026, Gateway endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)). AWS가 공개한 예제에서는 private subnet의 Fargate에서 Dask cluster를 실행해 여러 배열을 파일 하나에 담는 NetCDF 형식의 NASA 기상 자료를 Zarr로 바꾸며 S3에는 VPC endpoint로 접속한다. 같은 글에서 ERA5 기상 자료의 한 지점에 대한 13년 치 값을 작업자 10개인 Dask cluster로 조회한 평균 시간은 NetCDF에서 193.1초, Zarr에서 4.7초였다. 두 자료는 chunk 크기도 다르므로 이 차이에는 chunk 크기의 영향이 섞여 있다([AWS 2023, Decrease geospatial query latency using Zarr](https://aws.amazon.com/blogs/publicsector/decrease-geospatial-query-latency-minutes-seconds-using-zarr-amazon-s3/)). Amazon SageMaker AI의 구성은 15장에서, Fargate와 AWS Batch는 7장에서 설명한다.

작업자를 늘리면 S3가 받는 요청도 늘어난다. Prefix는 객체 키의 앞부분이다. S3는 요청이 많은 prefix를 별도의 파티션으로 나누며 이렇게 나뉜 prefix마다 초당 PUT, COPY, POST, DELETE 요청 3,500건 또는 GET, HEAD 요청 11,000건 이상을 처리한다([AWS 2026, Best practices design patterns](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)). 요청이 갑자기 늘어 S3가 처리 용량을 넓히는 동안에는 `503 Slow Down` 오류가 생길 수 있다. 이 오류는 CloudWatch의 S3 요청 지표에서 5xx 오류로 확인하며 요청 지표는 버킷에서 따로 켠다. 오류가 반복되면 동시에 보내는 요청 수를 줄이고 재시도 간격을 늘린다. 이웃한 chunk를 이어서 읽는 작업이라면 shard로 묶어 요청 수를 줄일 수 있다. 객체가 작을수록 같은 용량을 읽고 쓰는 데 필요한 S3 API 요청 수가 급격히 늘어난다. 예를 들어 100 GB 배열을 1 MB chunk로 나누어 올리면 객체 10만 개에 대해 PUT 요청이 10만 번 생기고 전체를 한 번 스캔할 때도 GET 요청이 10만 번 발생한다. 반대로 chunk 100개를 shard 하나로 묶으면 같은 100 GB를 다루는 요청 수가 1,000번으로 줄어 prefix 처리량 한도에 여유가 생긴다. 같은 자료를 여러 번 다시 저장하거나 수백 명이 동시에 읽으면 요청 수가 곱해지므로 23장에서 작은 객체의 요청 증폭과 점검 방법을 함께 다룬다.

AnnData는 2026년에 Zarr의 기본 버전을 3으로 바꾸고 버전 2로 쓰는 설정을 없앴으며 gimVI는 다른 패키지로 옮겨졌다. 저장한 자료를 몇 년 뒤에도 열려면 자료와 함께 Zarr 형식의 버전, 패키지 버전, chunk와 shard의 크기를 기록한다. 실험적 기능으로 만든 저장소는 다른 버전의 패키지에서 열리는지 확인한 뒤 원본 `h5ad`나 이미지를 지운다. 저장 구조가 바뀌어도 세포, 유전자, 측정값이 같은지는 행과 열의 수, 0이 아닌 값의 수, 행별 합계를 비교해 확인한다. S3에 올린 뒤에는 로컬과 버킷의 객체 수와 전체 크기를 비교한다. `zarr-python`은 저장소에 없는 chunk를 기본값(fill value)으로 채워 읽으므로 올리다가 빠진 객체가 있어도 오류 없이 0이 나올 수 있다([Zarr 2026, Working with arrays](https://zarr.readthedocs.io/en/stable/user-guide/arrays/)). 배열 설정에서 `read_missing_chunks`를 `False`로 바꾸면 없는 chunk를 읽을 때 오류가 난다. 다만 `zarr-python`은 값이 모두 기본값인 chunk를 저장하지 않으므로 이 방법으로 검사할 자료는 `zarr.config.set({"array.write_empty_chunks": True})`를 먼저 실행한 뒤 `write_zarr()`로 저장한다. 언어 모델로 cluster에 세포 유형의 이름을 붙인 사례는 21장에서, 기업의 파이프라인 운영 사례는 22장에서 소개한다.
