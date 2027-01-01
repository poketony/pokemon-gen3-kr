# 포켓몬스터 3세대 한글패치

> **이곳에서 배포하는 한글패치가 가장 최신이며, 지금까지의 모든 수정 사항이 반영된 완전판입니다. 다른 곳에서 별도로 한글패치를 다운로드하실 필요가 없습니다.**

**처음이라면 [1단계](#start)부터 따라 해 보세요.** 내 게임의 언어와 버전을 이미 안다면 아래에서 게임 이름을 눌러 다운로드 표로 바로 이동하세요.

[루비·사파이어](#ruby-sapphire) · [파이어레드·리프그린](#firered-leafgreen) · [에메랄드](#emerald) · [오류 제보](#report)

한글패치(`.xdelta`)에는 게임을 한글로 바꾸는 데 필요한 수정 내용이 들어 있어요. 패치만으로는 게임을 실행할 수 없어요.

> **원본 게임 파일(`.gba`) + 한글패치(`.xdelta`) → 한글로 즐길 수 있는 새 게임 파일(`.gba`)**

이곳에서는 비공식 한글패치만 배포해요. 직접 가지고 있는 게임보이 어드밴스(GBA) 게임팩에서 추출한 원본 파일을 준비해 주세요. 원본과 저장 파일(`.sav`)은 다른 폴더에 한 번 복사해 두세요.

<a id="start"></a>
## 1. 내 게임에 맞는 번호 찾기

1. [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)를 새 탭에서 열어요. 컴퓨터에서는 Ctrl 키를 누른 채 링크를 클릭하면 돼요. 프로그램을 따로 설치할 필요가 없어요.
2. **ROM file** 옆의 파일 선택 버튼을 눌러 원본 `.gba` 파일을 골라요. 압축 파일(`.zip`)이라면 먼저 압축을 풀어 주세요.
3. **CRC32** 옆에 뜨는 **여덟 자리 코드**를 확인해요. 이 번호로 내 게임에 맞는 패치를 찾을 수 있어요.
4. 그 화면을 열어 둔 채 이 페이지로 돌아오세요. 아래 표에서 같은 번호를 찾으면 돼요. 대문자와 소문자는 구별하지 않아도 돼요.

예를 들어 번호가 `61641576`이면 [루비·사파이어 표](#ruby-sapphire)에서 루비 영어판의 **v1.1 받기**를 누르세요.

### 같은 게임인데 왜 버전이 여러 개인가요?

같은 게임도 처음 나온 뒤에 오류를 고쳐 다시 발매한 경우가 있어요. 이렇게 고친 판을 **리비전(Rev)**이라고 불러요. 화면이 비슷해 보여도 파일 안의 내용이 조금씩 달라서 서로 다른 패치가 필요해요.

| 원본 파일 이름에 적힌 표시 | 뜻 | 표에서 고를 버전 |
|---|---|---|
| 초판 또는 Rev 0 | 처음 나온 판 | v1.0 |
| Rev 1 | 한 번 고친 판 | v1.1 |
| Rev 2 | 두 번 고친 판 | v1.2 |

**아래 패치는 모두 최신 한글패치예요.** v1.0과 v1.2는 원본 게임의 버전이에요. 내 원본이 v1.0이라면 v1.0 하나만 받으세요. 파일 이름에 버전이 없거나 표와 다르면 CRC32를 기준으로 고르세요.

## 2. 한글패치 하나 받기

내 게임의 **CRC32와 같은 줄**에서 **받기**를 누르세요. 파일 이름에 `EN`이 있으면 영어판용, `JP`가 있으면 일본어판용이에요.

<a id="ruby-sapphire"></a>
### 루비·사파이어

<p align="center">
  <img src="assets/ruby-sapphire.png" width="560" alt="포켓몬스터 루비·사파이어">
</p>

<!-- notes:ruby-sapphire -->

**최근 변경 사항 · 2026.12.30**

- 따옴표로 묶인 말이나 숫자 뒤에 ‘은/는’, ‘이/가’ 같은 조사가 잘못 붙는 문제를 고쳤습니다.
- 이지챗의 기본 배틀 인사말에 ‘간다’가 나오도록 고쳤습니다.
- 싱어송아저씨가 노래할 때 한글 가사와 띄어쓰기가 제대로 표시되도록 고쳤습니다.
- 포켓몬 교환 화면에서 이전에 표시된 닉네임의 일부가 남는 문제를 고쳤습니다.
- 원작에 내장된 「나무열매 수리 프로그램」을 한글화했습니다.
  - 루비·사파이어 원작에서 발생하는 나무열매 관련 버그를 수리하기 위한 공식 프로그램입니다.

[변경 이력 보기](CHANGELOG.md#ruby-sapphire)

<!-- /notes:ruby-sapphire -->

| 게임 | 원본 언어 | CRC32 | 최신 패치 |
|---|---|---|---|
| 루비 | 영어 | `F0815EE7` | [v1.0 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/01_Ruby_EN_v1.0_AGB-AXVE_KR.xdelta) |
| 루비 | 영어 | `61641576` | [v1.1 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/01_Ruby_EN_v1.1_AGB-AXVE_KR.xdelta) |
| 루비 | 영어 | `AEAC73E6` | [v1.2 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/01_Ruby_EN_v1.2_AGB-AXVE_KR.xdelta) |
| 루비 | 일본어 | `CEE9471A` | [v1.0 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/01_Ruby_JP_v1.0_AGB-AXVJ_KR.xdelta) |
| 루비 | 일본어 | `B448A337` | [v1.1 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/01_Ruby_JP_v1.1_AGB-AXVJ_KR.xdelta) |
| 사파이어 | 영어 | `554DEDC4` | [v1.0 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/02_Sapphire_EN_v1.0_AGB-AXPE_KR.xdelta) |
| 사파이어 | 영어 | `BAFEDAE5` | [v1.1 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/02_Sapphire_EN_v1.1_AGB-AXPE_KR.xdelta) |
| 사파이어 | 영어 | `9CC4410E` | [v1.2 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/02_Sapphire_EN_v1.2_AGB-AXPE_KR.xdelta) |
| 사파이어 | 일본어 | `FD1EEB78` | [v1.0 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/02_Sapphire_JP_v1.0_AGB-AXPJ_KR.xdelta) |
| 사파이어 | 일본어 | `01BD60E3` | [v1.1 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/02_Sapphire_JP_v1.1_AGB-AXPJ_KR.xdelta) |

[패치 적용하기](#apply) · [번호 확인하기](#start) · [블로그 글 보기](https://blog.naver.com/johyunjun58/222052399542)

<a id="firered-leafgreen"></a>
### 파이어레드·리프그린

<p align="center">
  <img src="assets/firered-leafgreen.png" width="560" alt="포켓몬스터 파이어레드·리프그린">
</p>

<!-- notes:firered-leafgreen -->

**최근 변경 사항 · 2026.12.31**

- 전당등록 포켓몬 정보창에서 ID 번호 앞에 슬래시를 추가하고, 트레이너 정보창의 이름을 ID 번호와 같은 열에 맞췄습니다.
- 게임 내 대사와 기술 설명의 오타 몇 가지를 수정했습니다.
- 이름 입력 시 한글 자판이 먼저 열리며, 루비·사파이어·에메랄드 한글판과 같은 배열로 입력할 수 있습니다.
- ㅗ와 ㅏ를 차례로 눌러 ㅘ를 입력하는 등 모음을 조합할 수 있습니다.
- 여자 화자의 대사 글꼴을 ‘굴린갈무리 12’로 변경했습니다.
- 도움말 제목의 위치를 조정하고 상위 항목과 하위 항목을 구분하기 쉽도록 들여쓰기를 정리했습니다.
- 사파리존 전투 메뉴에서 ‘돌맹이’를 ‘돌멩이’로 고쳤습니다.
- 전투와 파티의 레벨·HP, 도감의 번호·페이지·키·몸무게를 일판처럼 굵은 글꼴로 표시합니다.
- 가방과 상점의 수량·가격, 기술머신 번호, 트레이너카드와 통신 기록 등의 숫자 정렬을 개선했습니다.
- 나무열매크러시와 두트리오 나무열매먹기의 점수와 순위 표시를 다듬고, 트레이너카드의 나무열매크러시 횟수에 ‘회’를 붙였습니다.

[변경 이력 보기](CHANGELOG.md#firered-leafgreen)

<!-- /notes:firered-leafgreen -->

**나무열매 수리 프로그램 · 2026.12.30**

- 원작에 내장된 「나무열매 수리 프로그램」을 한글화했습니다.
  - 루비·사파이어 원작에서 발생하는 나무열매 관련 버그를 수리하기 위한 공식 프로그램입니다.

| 게임 | 원본 언어 | CRC32 | 최신 패치 |
|---|---|---|---|
| 파이어레드 | 영어 | `DD88761C` | [v1.0 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/03_FireRed_EN_v1.0_AGB-BPRE_KR.xdelta) |
| 파이어레드 | 영어 | `84EE4776` | [v1.1 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/03_FireRed_EN_v1.1_AGB-BPRE_KR.xdelta) |
| 파이어레드 | 일본어 | `3B2056E9` | [v1.0 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/03_FireRed_JP_v1.0_AGB-BPRJ_KR.xdelta) |
| 파이어레드 | 일본어 | `BB640DF7` | [v1.1 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/03_FireRed_JP_v1.1_AGB-BPRJ_KR.xdelta) |
| 리프그린 | 영어 | `D69C96CC` | [v1.0 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/04_LeafGreen_EN_v1.0_AGB-BPGE_KR.xdelta) |
| 리프그린 | 영어 | `DAFFECEC` | [v1.1 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/04_LeafGreen_EN_v1.1_AGB-BPGE_KR.xdelta) |
| 리프그린 | 일본어 | `0A48556B` | [v1.0 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/04_LeafGreen_JP_v1.0_AGB-BPGJ_KR.xdelta) |
| 리프그린 | 일본어 | `8DA4601A` | [v1.1 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/04_LeafGreen_JP_v1.1_AGB-BPGJ_KR.xdelta) |

[패치 적용하기](#apply) · [번호 확인하기](#start) · [블로그 글 보기](https://blog.naver.com/johyunjun58/222630443363)

<a id="emerald"></a>
### 에메랄드

<p align="center">
  <img src="assets/emerald.png" width="280" alt="포켓몬스터 에메랄드">
</p>

<!-- notes:emerald -->

**최근 변경 사항 · 2026.12.30**

- 따옴표로 묶인 말이나 숫자 뒤에 ‘은/는’, ‘이/가’ 같은 조사가 잘못 붙는 문제를 고쳤습니다.
- 이지챗의 기본 배틀 인사말에 ‘간다’가 나오도록 고쳤습니다.
- 싱어송아저씨가 노래할 때 한글 가사와 띄어쓰기가 제대로 표시되도록 고쳤습니다.
- 원작에 내장된 「나무열매 수리 프로그램」을 한글화했습니다.
  - 루비·사파이어 원작에서 발생하는 나무열매 관련 버그를 수리하기 위한 공식 프로그램입니다.

[변경 이력 보기](CHANGELOG.md#emerald)

<!-- /notes:emerald -->

| 게임 | 원본 언어 | CRC32 | 최신 패치 |
|---|---|---|---|
| 에메랄드 | 영어 | `1F1C08FB` | [v1.0 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/05_Emerald_EN_v1.0_AGB-BPEE_KR.xdelta) |
| 에메랄드 | 일본어 | `4881F3F8` | [v1.0 받기](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/05_Emerald_JP_v1.0_AGB-BPEJ_KR.xdelta) |

[패치 적용하기](#apply) · [번호 확인하기](#start) · [블로그 글 보기](https://blog.naver.com/johyunjun58/222052416818)

<a id="apply"></a>
## 3. 한글 게임 파일 만들기

1. [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) 화면으로 돌아가요. **ROM file**에 원본 `.gba`가 선택돼 있는지 확인하세요.
2. **Patch file** 옆의 파일 선택 버튼을 눌러 방금 받은 **`.xdelta`** 파일을 골라요.
3. **Apply patch**를 누르면 새 **`.gba`** 파일이 내려받아져요. 저장할 이름을 묻는다면 원본과 다르게 적어 주세요. 예를 들어 `루비_한글.gba`처럼요.
4. 평소 GBA 게임을 실행하는 프로그램에서 **새로 받은 `.gba` 파일**을 열어 보세요. 대사가 한글로 나오면 성공이에요!

<details>
<summary>윈도우에서 블로그 첨부파일로 패치하려면 여기를 누르세요</summary>

이미 한글 게임 파일을 만들었다면 이 부분은 건너뛰세요.

1. [루비·사파이어 글](https://blog.naver.com/johyunjun58/222052399542), [파이어레드·리프그린 글](https://blog.naver.com/johyunjun58/222630443363), [에메랄드 글](https://blog.naver.com/johyunjun58/222052416818) 중 하나를 열어요.
2. 글 아래쪽 **질문&답변**에서 `xdeltaUI.zip`을 받아 압축을 풀어요. 폴더 안의 `xdeltaUI.exe`를 실행하세요.
3. 아래 표처럼 세 칸을 채우세요.

| 화면에 보이는 칸 | 누를 버튼 | 고를 파일 |
|---|---|---|
| Patch | Open... | 내려받은 한글패치(`.xdelta`) |
| Source File | Open... | 원본 게임 파일(`.gba`) |
| Output File | ... | 새 파일을 저장할 폴더를 고르고 `루비_한글.gba`처럼 이름을 적어요. |

맨 아래 **Patch** 버튼을 누르세요. 작업이 끝나면 **Output File**에서 정한 위치에 새로 생긴 `.gba` 파일을 실행하세요.

</details>

## 잘 안될 때는 이렇게 해 보세요

- **표에 같은 번호가 없어요.** 압축을 푼 `.gba` 파일을 골랐는지 확인하세요. 이미 다른 패치를 적용한 파일이라면 처음에 보관한 원본으로 다시 시도하세요. 번호가 다르면 다른 버전을 임의로 고르지 마세요.
- **패치를 다시 받았어요.** 업데이트할 때도 처음에 준비한 영어판이나 일본어판 원본에 새 패치를 적용하세요. 기존 한글판에 덧씌우면 안 돼요.
- **게임이 계속 영어 또는 일본어로 나와요.** 다운로드 폴더에서 방금 만든 `.gba` 파일을 열었는지 확인하세요.

<a id="report"></a>
## 어디에 제보하면 되나요?

**게임을 하다가 발견한 문제는 해당 게임의 블로그 글에 댓글로 남겨 주세요.** 오타, 어색한 번역, 글자 깨짐, 게임이 멈추는 문제 등을 알려 주세요. 어느 장소에서 무슨 행동을 했을 때 생긴 일인지 적고, 가능하면 화면 사진도 함께 올려 주세요.

[루비·사파이어 댓글 남기기](https://blog.naver.com/johyunjun58/222052399542) · [파이어레드·리프그린 댓글 남기기](https://blog.naver.com/johyunjun58/222630443363) · [에메랄드 댓글 남기기](https://blog.naver.com/johyunjun58/222052416818)

**이 배포 페이지의 문제와 개선 의견만** [GitHub Issues](https://github.com/poketony/pokemon-gen3-kr/issues)에 남겨 주세요. 다운로드 링크가 열리지 않거나 안내가 헷갈리는 경우가 여기에 해당해요.

오류가 발생한 상황을 확인하는 데 도움이 된다면 **저장 파일(`.sav`)은 첨부해도 돼요.** 게임 파일(`.gba`)은 올리지 말아 주세요.

---

[전체 파일과 이전 릴리스 보기](https://github.com/poketony/pokemon-gen3-kr/releases)

<details>
<summary>지원하는 원본 20종의 게임 코드와 SHA-1 확인하기</summary>

| 게임 | 언어 | 버전 | 게임 코드 | SHA-1 |
|---|---|---|---|---|
| 루비 | EN | v1.0 | AGB-AXVE | `f28b6ffc97847e94a6c21a63cacf633ee5c8df1e` |
| 루비 | EN | v1.1 | AGB-AXVE | `610b96a9c9a7d03d2bafb655e7560ccff1a6d894` |
| 루비 | EN | v1.2 | AGB-AXVE | `5b64eacf892920518db4ec664e62a086dd5f5bc8` |
| 루비 | JP | v1.0 | AGB-AXVJ | `5c5e546720300b99ae45d2aa35c646c8b8ff5c56` |
| 루비 | JP | v1.1 | AGB-AXVJ | `971e0d670a95e5b32240b2deed20405b8daddf47` |
| 사파이어 | EN | v1.0 | AGB-AXPE | `3ccbbd45f8553c36463f13b938e833f652b793e4` |
| 사파이어 | EN | v1.1 | AGB-AXPE | `4722efb8cd45772ca32555b98fd3b9719f8e60a9` |
| 사파이어 | EN | v1.2 | AGB-AXPE | `89b45fb172e6b55d51fc0e61989775187f6fe63c` |
| 사파이어 | JP | v1.0 | AGB-AXPJ | `3233342c2f3087e6ffe6c1791cd5867db07df842` |
| 사파이어 | JP | v1.1 | AGB-AXPJ | `01f509671445965236ac4c6b5a354fe2f1e69f13` |
| 파이어레드 | EN | v1.0 | AGB-BPRE | `41cb23d8dccc8ebd7c649cd8fbb58eeace6e2fdc` |
| 파이어레드 | EN | v1.1 | AGB-BPRE | `dd5945db9b930750cb39d00c84da8571feebf417` |
| 파이어레드 | JP | v1.0 | AGB-BPRJ | `04139887b6cd8f53269aca098295b006ddba6cfe` |
| 파이어레드 | JP | v1.1 | AGB-BPRJ | `7c7107b87c3ccf6e3dbceb9cf80ceeffb25a1857` |
| 리프그린 | EN | v1.0 | AGB-BPGE | `574fa542ffebb14be69902d1d36f1ec0a4afd71e` |
| 리프그린 | EN | v1.1 | AGB-BPGE | `7862c67bdecbe21d1d69ce082ce34327e1c6ed5e` |
| 리프그린 | JP | v1.0 | AGB-BPGJ | `5946f1b59e8d71cc61249661464d864185c92a5f` |
| 리프그린 | JP | v1.1 | AGB-BPGJ | `de9d5a844f9bfb63a4448cccd4a2d186ecf455c3` |
| 에메랄드 | EN | v1.0 | AGB-BPEE | `f3ae088181bf583e55daf962a92bb46f4f1d07b7` |
| 에메랄드 | JP | v1.0 | AGB-BPEJ | `d7cf8f156ba9c455d164e1ea780a6bf1945465c2` |

</details>
