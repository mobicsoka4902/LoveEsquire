# Love Esquire 비공식 한국어 패치 v1.0.1

개인이 만든 무료·비영리 팬 한국어 패치입니다.
원작사 Yangyang Mobile과 공식 배포처가 제작하거나 승인한 공식 제품이 아닙니다.
게임 및 원작 관련 권리는 해당 권리자에게 있습니다.

> 게임 본편이 필요합니다. Steam에서 정품을 구매해 주세요.

## 원작 게임

필리핀의 인디 개발팀 Yangyang Mobile이 2019년에 낸 연애 시뮬레이션 RPG입니다.
기사의 종자가 되어 능력을 키우고 전투를 치르며, 다섯 명의 히로인 중 한 명과 이어지는 것을 목표로 합니다.

- Steam: https://store.steampowered.com/app/849740/

## 번역 범위

- 전 루트 대사: 에이미, 지젤, 베아트리체, 카말라, 벨
- 공통 장면, 튜토리얼, 교차 장면(호수의 여인, 하렘 엔딩)
- 달력 일지, 메뉴·시스템 문구, 아이템·도전 과제·화자 이름

게임 대본이 쓰는 대사는 모두 한국어로 나옵니다.
질투 장면에 나오는 키는 피트·인치 대신 cm로 옮겼습니다.

## 번역 방식

이 패치의 번역은 AI(Claude)로 만든 뒤, 게임 화면에서 직접 확인하며 고쳤습니다.
어색하거나 틀린 문장이 있으면 Issues로 알려 주세요.

## 지원 환경

- Steam판 (Windows)
- 다른 판매처 판본과 Mac·Linux판은 확인하지 않았습니다.
- 한글은 게임 글꼴이 아니라 Windows 대체 글꼴로 표시됩니다.

## 설치

1. [`release/LoveEsquire_ko_v1.0.1.zip`](release/LoveEsquire_ko_v1.0.1.zip)을 받습니다.
2. 압축 안의 `Love Esquire` 폴더를 Steam 게임 폴더의 **상위 폴더**(`steamapps\common`)에 그대로 덮어씁니다.
   - 게임 폴더: Steam 라이브러리에서 게임 우클릭 → 관리 → 로컬 파일 보기
   - 보통 `C:\Program Files (x86)\Steam\steamapps\common\Love Esquire`
3. 게임 폴더에 생긴 `KoreanPatch\한글로_바꾸기.reg`를 실행합니다.
   - Steam판에는 언어 메뉴가 없어서, 게임이 독일어 칸을 읽도록 레지스트리 값 하나를 바꿉니다. 한국어는 **독일어 칸 자리**에 들어가 있습니다.
4. 탐색기 주소창에 `%USERPROFILE%\AppData\LocalLow\Yangyang Mobile\Love Esquire`를 붙여 넣고, 그 폴더의 `localized.sq`, `vntext.sq`, `xmlloc.sq` 세 파일을 지웁니다.
   - 게임은 처음 켤 때 대사 파일을 이 폴더에 복사해 두고 그것만 읽습니다. 지우지 않으면 패치가 반영되지 않습니다.
   - 게임을 한 번도 켠 적이 없으면 넘어가도 됩니다.
5. 게임을 켜면 한국어로 나옵니다.

### 되돌리기·삭제

- `KoreanPatch\영어로_되돌리기.reg`를 실행하면 영어로 돌아갑니다.
- 완전히 지우려면 Steam에서 게임 우클릭 → 속성 → 설치된 파일 → "게임 파일 무결성 확인"을 한 뒤, 4번 폴더의 세 파일을 지웁니다.

## 다른 한국어 패치와의 관계

디시인사이드 인디게임 갤러리에 다른 분이 만든 러브 에스콰이어 한국어 패치(0.65)가 따로 있습니다.
이 패치는 그것과 별개로 처음부터 만든 번역이며, 두 패치를 함께 설치하면 안 됩니다.
창작마당(Workshop) 자료는 들어 있지 않습니다.

## 알려진 문제

- 메뉴 문구 한 줄(`skiptut01`)은 영어 원문이 비어 있어 번역하지 않았습니다.
- 게임이 업데이트되면 대사 파일이 바뀌어 패치가 맞지 않을 수 있습니다.

## 들어 있는 것

| 경로 | 내용 |
|---|---|
| `Love Esquire_Data/StreamingAssets/SqlText/localized.sq` | 메뉴·시스템 문구 |
| `Love Esquire_Data/StreamingAssets/SqlText/vntext.sq` | 대사 |
| `Love Esquire_Data/StreamingAssets/SqlText/xmlloc.sq` | 아이템·도전 과제·화자 이름·달력 일지 |
| `KoreanPatch/한글로_바꾸기.reg`, `영어로_되돌리기.reg` | 언어 전환용 레지스트리 파일 |

저장소 구성: `release/`에 설치용 압축, `patch/`에 같은 내용을 풀어 둔 파일, `설치방법.txt`에 설치 순서가 있습니다.

## 패치 파일 정보

- `localized.sq` — 118,784 bytes, MD5 `c9206f6239d3b62c69975afc676658cd`
- `vntext.sq` — 9,195,520 bytes, MD5 `89f7beabfaaf78790ea9c9643ba4753f`
- `xmlloc.sq` — 548,864 bytes, MD5 `d6f051a1920daa4db8b23c5209434494`

## 변경 기록

- v1.0.1 — 독일어로 남아 있던 대사 849줄(에이미·베아트리체·지젤 4장 일부, 인사·선물·상점·전투·훈련 대사) 번역, 빈 대사 채움, 오역·누락 약 50줄 수정, 깨진 기울임 태그 수정
- v1.0.0 — 첫 공개판
