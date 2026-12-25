# AI와 오믹스 연구를 위한 AWS 클라우드 컴퓨팅

저자: [안준용 (Joon-Yong An), 고려대학교 보건과학대학 바이오시스템의과학부](https://joonanlab.github.io/team/)

*마지막 수정: 2026년 12월 25일*

![AI와 오믹스 연구를 위한 AWS 클라우드 컴퓨팅 표지](assets/cloud-computing-ai-omics-cover.png)

---

## 이 책에 대하여

이 책은 오믹스 데이터를 AWS에 저장하고 분석하고 공유하는 방법을 설명한다. 한 사람의 전장유전체를 읽으면 수백 기가바이트가 쌓인다. 여기에 RNA-seq, single-cell, spatial transcriptomics, 이미징 오믹스 데이터를 더하면 연구실은 파일을 옮기고 분석 환경을 맞추고 같은 결과를 다시 얻는 일에 많은 시간을 쓴다. 공개 변이 데이터베이스인 gnomAD는 참조 자료를 S3에 공개하고 NCBI SRA는 클라우드 안에서 데이터를 직접 읽게 해 준다. 연구자는 파일을 연구실 서버로 내려받는 대신 데이터가 있는 리전에서 계산을 실행할 수 있다. 이 방식을 영어로 `bring compute to data`라고 부른다. 책의 앞쪽에서는 S3, EC2, EBS, IAM Role처럼 모든 작업에 쓰는 서비스를 설명한다. 뒤쪽에서는 수천 명 규모의 변이 분석, single-cell 데이터 접근, AI를 이용한 코드 작성과 변이 질의, 연구실의 자원 운영과 권한 관리를 다룬다.

유전체 분석을 처음 배우는 학부 고학년과 대학원 초급 연구자를 첫 독자로 생각하고 썼다. 임상유전학, 집단유전학, 단일세포 생물학을 연구하지만 클라우드는 처음 쓰는 연구자도 읽을 수 있다. 연구실 서버를 AWS로 옮길지 검토하는 PI에게는 자원 관리, 권한, 운영 문서를 다룬 뒷부분이 도움이 될 것이다. 리눅스 명령어와 기본적인 생물정보학 분석을 조금 안다고 가정했고 AWS 경험은 없어도 된다. 기술 용어는 처음 나올 때 풀어 쓰고 책 끝의 용어집에 모았다. 어떤 작업에 어떤 서비스를 쓰는지는 이유와 함께 적었다. 인용한 공식 문서와 논문은 해당 문장에 링크로 달았다. AWS의 서비스 이름과 사양은 자주 바뀌므로 실제로 쓰기 전에 링크한 문서에서 최신 내용을 확인한다.

---

## 목차

* [서문](getting-started.md)

### Part 1. AWS 클라우드 기본기

* [1장. 오믹스 연구에서 AWS를 쓰는 이유](part1/chapter1.md)
* [2장. Amazon S3와 객체 스토리지의 구조](part1/chapter2.md)
* [3장. Amazon EC2와 가상 서버의 선택](part1/chapter3.md)
* [4장. Amazon EBS와 블록 스토리지의 구조](part1/chapter4.md)
* [5장. AWS IAM과 IAM Role의 권한 관리](part1/chapter5.md)

### Part 2. AWS 오믹스 파이프라인 운영

* [6장. EC2에서 시작하는 실전 분석 환경](part2/chapter6.md)
* [7장. 대규모 작업 자동화 - Ansible, AWS Batch, Lambda](part2/chapter7.md)
* [8장. Spot, Batch, Fleet로 하는 대규모 병렬 작업 운영](part2/chapter8.md)
* [9장. EMR과 Hail로 하는 대규모 WGS 분석](part2/chapter9.md)
* [10장. AWS HealthOmics와 Nextflow 파이프라인](part2/chapter10.md)

### Part 3. 데이터 접근과 분석 도구

* [11장. S3에서 직접 읽는 공개 데이터 - gnomAD](part3/chapter11.md)
* [12장. 공용 오믹스 데이터의 AWS 반입 - SRA와 Open Data](part3/chapter12.md)
* [13장. htslib의 S3 접근과 파일 스트리밍](part3/chapter13.md)
* [14장. goofys, s3fs, s3fuse와 S3 마운트 도구](part3/chapter14.md)
* [15장. Amazon SageMaker AI와 오믹스 머신러닝](part3/chapter15.md)
* [16장. 클라우드 네이티브 single-cell과 spatial omics - Zarr, AnnData, OME-Zarr, SOMA](part3/chapter16.md)
* [17장. AWS에서 Claude와 Kiro로 하는 바이브 코딩](part3/chapter17.md)

### Part 4. 실제 연구 워크플로

* [18장. 시퀀싱 데이터에서 변이 해석까지 - 통합 예제](part4/chapter18.md)
* [19장. 자원 관리, 보안, 재현성의 통합 설계](part4/chapter19.md)
* [20장. 한국 연구실을 위한 AWS 운영 기준](part4/chapter20.md)
* [21장. Bedrock으로 하는 유전체 질의와 변이 해석](part4/chapter21.md)
* [22장. 산업계 사례와 데이터 브로커로 배우는 AWS 오믹스 운영](part4/chapter22.md)
* [23장. 대규모 스토리지와 자원 낭비의 진단 - 1PB WGS 운영 사례](part4/chapter23.md)

### 부록

* [용어집](glossary.md)

---

## 라이선스

이 책은 [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.ko) 라이선스를 따른다. 출처를 밝히면 비상업적 목적으로 원문 그대로 공유할 수 있다. 상업적 이용과 변경한 2차 저작물의 배포는 허용하지 않는다. 자세한 내용은 [LICENSE](LICENSE)를 참고한다.

다른 저작물에서 가져온 그림과 자료는 원래 라이선스를 따른다. 그림에 쓴 AWS 서비스 아이콘은 [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/)에서 받았다.
