# 마음의 날씨

감정을 글로 기록하고, 여러 사람이 광장에 남긴 기록을 한 장의 AI 이미지로 만들어 각자의 편지함에 전달하는 서비스입니다.

**김준영 · Java 백엔드 개발 및 AWS 배포 · 4인 팀 프로젝트**  
**2026 K-디지털트레이닝 벤처·스타트업 유형 우수상** (팀 수상, 2026.07.16) · [수상 증빙](#수상-및-증빙)

## 30초 요약

- **무엇을 만들었나요?** 개인 방에서는 기록의 정서에 어울리는 날씨를 보여주고, 광장에서는 여러 사람의 참여 기록을 모아 공동 이미지를 완성합니다.
- **무엇을 맡았나요?** 광장 참여 데이터 저장과 완료 처리, AI 이미지 생성·S3 저장 연동, GitHub Actions 기반 백엔드 배포를 맡았습니다. 프론트엔드에서는 화면 개발이 아닌 Amplify 배포를 맡았습니다.
- **지금 볼 수 있나요?** 데모 운영은 종료됐습니다. 아래에서 원본 코드, 대표 변경 기록, 배포 실행 기록을 바로 볼 수 있습니다.

## 김준영이 직접 구현한 기능

| 제가 맡은 일 | 어떻게 구현했는지 | 확인할 근거 |
| --- | --- | --- |
| **참여 글 저장과 이미지 생성 분리** | 참여 글이 저장된 뒤에 완료 조건을 검사하고, 오래 걸릴 수 있는 AI 이미지 생성과 편지함 전달은 비동기로 처리했습니다. | [이벤트 추가](https://github.com/guddlrdl123/WeatherOfTheHeart-/commit/90cb2be9b58229a305c98503acf333329037317c) · [비동기 완료 처리](https://github.com/guddlrdl123/WeatherOfTheHeart-/commit/31e75ae2b16eb22a966e8bd8ffa33ed6919d8932) |
| **AI 결과 이미지 S3 저장 연동** | 결과 이미지를 서버 인스턴스에 두지 않고 S3에 저장하고, 편지함에서 결과를 조회할 수 있도록 이미지 URL을 연결했습니다. | [S3 저장 서비스](https://github.com/guddlrdl123/WeatherOfTheHeart-/commit/2e23cf18935c7294275b866c177eb4528411068c) · [광장 완료 흐름에 S3 연결](https://github.com/guddlrdl123/WeatherOfTheHeart-/commit/1f39b4498936033e7c88e2769ba3a21e4c0cb609) |
| **백엔드 자동 배포 구성** | GitHub Actions에서 Java 21로 빌드하고, 실행 JAR과 `Procfile`을 ZIP으로 묶어 Elastic Beanstalk에 배포하도록 구성했습니다. | [워크플로 추가](https://github.com/guddlrdl123/WeatherOfTheHeart-/commit/6695eed8084033ac4d012ce77f4d21c1d7188b54) · [배포 성공 기록(2026.07.01)](https://github.com/guddlrdl123/WeatherOfTheHeart-/actions/runs/28488782913) |

이 저장소는 **개인 기여를 설명하는 문서형 포트폴리오**입니다. 전체 코드는 [원본 팀 저장소](https://github.com/guddlrdl123/WeatherOfTheHeart-)에 있습니다. 위 링크는 제 변경 기록이며, 현재 코드는 이후 팀원이 개선한 부분도 포함합니다. [직접 작성한 커밋과 팀 후속 변경 구분](docs/MY_CONTRIBUTIONS.md#커밋-귀속과-팀-후속-개선)

## 주요 사용자 흐름

- **개인 방:** 글을 적고 오브젝트를 고르면 글의 정서에 어울리는 날씨를 AI가 추천합니다. 과거 기록은 개인 방과 캘린더에서 다시 확인할 수 있습니다.
- **광장:** 여러 사람이 오브젝트와 기록을 하나의 공간에 남깁니다. 광장별 완료 기준을 충족하거나 방장이 종료하면 결과를 만드는 흐름이 시작됩니다.
- **편지함:** 정상 처리 시 광장 기록으로 만든 이미지가 S3에 저장되고, 참여자는 편지함에서 결과를 확인합니다. 이미지가 참여 요청 응답에 바로 포함되지는 않습니다.

## 데이터 및 요청 처리 흐름

```mermaid
flowchart TD
    Request["광장 참여 요청"] --> Save["요청 검증 및 참여 글 저장"]
    Save --> Event["DB 커밋 이후 비동기 완료 검사"]
    Event --> Ready{"완료 조건 충족?"}
    Ready -->|"예"| Result["이미지 생성 · S3 저장 · 편지함 전달"]
    Ready -->|"아니요"| Wait["다음 참여 대기"]
```

- [참여 요청 코드](https://github.com/guddlrdl123/WeatherOfTheHeart-/blob/40a127ecd8baf8b110a438e9ef1a858a0bf6e77b/backend/src/main/java/com/woth/backend/plaza/PlazaService.java#L186-L233): 완료 상태 → 사용자 조회 → 중복 참여·오브젝트 검사 → 정원 검사 → 저장 순서입니다.
- [완료 처리 코드](https://github.com/guddlrdl123/WeatherOfTheHeart-/blob/40a127ecd8baf8b110a438e9ef1a858a0bf6e77b/backend/src/main/java/com/woth/backend/plaza/PlazaCompletionService.java): 참여 글 저장 트랜잭션의 커밋 이후에 `AFTER_COMMIT`과 `@Async`로 이미지 생성과 전달을 처리합니다.
- [시스템·배포 구조와 시퀀스 다이어그램](docs/ARCHITECTURE.md) · [담당 기능 상세](docs/MY_CONTRIBUTIONS.md)

## 프로젝트 정보

| 구분 | 사용 기술 |
| --- | --- |
| 백엔드 | Java 21, Spring Boot 4.0.6, Spring Data JPA, MySQL |
| AI·인프라 | OpenAI API, AWS S3, RDS for MySQL, Elastic Beanstalk, GitHub Actions |
| 프론트엔드 | React 19, TypeScript, Vite, AWS Amplify |

## 검증 현황과 기술적 한계

- **배포:** GitHub Actions의 빌드·패키징·배포 성공 기록이 있습니다. 해당 배포 빌드는 `-x test`를 사용했으므로 테스트 통과 기록은 아닙니다.
- **동시 요청:** 생성 중 상태를 확인해 중복 실행을 제한하지만, 이 검사만으로 동시에 들어오는 요청의 중복을 완전히 방지한다고 볼 수는 없습니다.
- **검증 범위:** 프로젝트의 응답 시간이나 성공률을 실측한 자료는 없어 개선 수치를 제시하지 않습니다. 광장 동시 요청과 이미지 저장 실패는 우선적으로 테스트를 보강할 사례입니다.

[코드·배포 확인 근거](docs/README_AUDIT.md) · [문제 해결 과정과 보완점](docs/PROJECT_REVIEW.md)

## 실행 방법과 상태 확인

실행하려면 [원본 팀 저장소](https://github.com/guddlrdl123/WeatherOfTheHeart-)를 내려받아 Java 21, Node.js, 로컬 MySQL을 준비합니다. Windows 명령, 환경변수 설정, API와 상태 확인 방법은 [실행·배포 안내](docs/RUN_GUIDE.md)에 정리했습니다. 현재 AWS 데모를 운영하는 것은 아닙니다.

## 수상 및 증빙

**2026 K-디지털트레이닝 벤처·스타트업 유형 우수상**  
SW 잡브릿지-DAY 통합프로젝트 발표회 · 2026.07.16 · (사)한국경영혁신중소기업협회(MAINBiz) 주관·수여 · 4인 팀 수상

![마음의 날씨 팀 우수상 증빙](images/award.jpg)
