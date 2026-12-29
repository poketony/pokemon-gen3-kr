# 포켓몬스터 3세대 한글 패치

GBA용 루비·사파이어·파이어레드·리프그린·에메랄드의 비공식 한글 패치를 배포합니다. 원본 ROM은 포함하지 않습니다.

## 최신 패치 다운로드

게임과 원본 언어를 찾은 뒤 **원본 버전**을 눌러 패치 하나를 받으세요. 표의 v1.0, v1.1, v1.2는 각각 초판, Rev 1, Rev 2를 뜻합니다.

| 게임 | 영어판 (EN) | 일본어판 (JP) |
|---|---|---|
| 루비 | [v1.0](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/01_Ruby_EN_v1.0_AGB-AXVE_KR.xdelta) · [v1.1](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/01_Ruby_EN_v1.1_AGB-AXVE_KR.xdelta) · [v1.2](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/01_Ruby_EN_v1.2_AGB-AXVE_KR.xdelta) | [v1.0](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/01_Ruby_JP_v1.0_AGB-AXVJ_KR.xdelta) · [v1.1](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/01_Ruby_JP_v1.1_AGB-AXVJ_KR.xdelta) |
| 사파이어 | [v1.0](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/02_Sapphire_EN_v1.0_AGB-AXPE_KR.xdelta) · [v1.1](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/02_Sapphire_EN_v1.1_AGB-AXPE_KR.xdelta) · [v1.2](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/02_Sapphire_EN_v1.2_AGB-AXPE_KR.xdelta) | [v1.0](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/02_Sapphire_JP_v1.0_AGB-AXPJ_KR.xdelta) · [v1.1](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/02_Sapphire_JP_v1.1_AGB-AXPJ_KR.xdelta) |
| 파이어레드 | [v1.0](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/03_FireRed_EN_v1.0_AGB-BPRE_KR.xdelta) · [v1.1](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/03_FireRed_EN_v1.1_AGB-BPRE_KR.xdelta) | [v1.0](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/03_FireRed_JP_v1.0_AGB-BPRJ_KR.xdelta) · [v1.1](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/03_FireRed_JP_v1.1_AGB-BPRJ_KR.xdelta) |
| 리프그린 | [v1.0](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/04_LeafGreen_EN_v1.0_AGB-BPGE_KR.xdelta) · [v1.1](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/04_LeafGreen_EN_v1.1_AGB-BPGE_KR.xdelta) | [v1.0](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/04_LeafGreen_JP_v1.0_AGB-BPGJ_KR.xdelta) · [v1.1](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/04_LeafGreen_JP_v1.1_AGB-BPGJ_KR.xdelta) |
| 에메랄드 | [v1.0](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/05_Emerald_EN_v1.0_AGB-BPEE_KR.xdelta) | [v1.0](https://github.com/poketony/pokemon-gen3-kr/releases/latest/download/05_Emerald_JP_v1.0_AGB-BPEJ_KR.xdelta) |

[전체 파일과 이전 릴리스 보기](https://github.com/poketony/pokemon-gen3-kr/releases)

## 적용 방법

1. 직접 보유한 원본에서 추출한 게임 파일과 세이브 파일을 백업하세요.
2. 아래 표에서 원본 파일의 SHA-1을 대조하세요. Windows PowerShell에서는 `Get-FileHash -Algorithm SHA1 .\original.gba`로 확인할 수 있습니다.
3. xdelta3 호환 패처에서 원본 파일과 내려받은 패치를 선택하고 새 파일로 저장하세요. 업데이트할 때도 깨끗한 원본에 적용하세요.

명령줄에서 적용하려면 원본과 패치 이름을 다음 예시에 맞춰 바꾸세요.

```sh
xdelta3 -d -s original.gba patch.xdelta korean.gba
```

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

## 오류 제보

[Issues](https://github.com/poketony/pokemon-gen3-kr/issues)에 게임명, 원본 언어와 버전, 사용한 릴리스 태그, 문제가 발생하는 위치와 재현 방법을 적어 주세요. ROM이나 세이브 파일은 첨부하지 마세요.
