# 로맨싱 사가 -민스트럴 송- 리마스터 한글패치

Romancing SaGa -Minstrel Song- Remastered 비공식 한글패치입니다.

**대상:** Steam판 Romancing SaGa -Minstrel Song- Remastered (빌드 20304646)

대사 8,759개와 메뉴·아이템·설명 29,115개 문구, 그림 속 글자 605장을 한국어로 바꿉니다. 인물·지명·용어는 공식 한국어판 게임 화면에 나오는 표기를 기준으로 했고, 일부는 다르게 정했습니다.

## 받기

- [Romancing-SaGa-Minstrel-Song-Korean-Patch-v1.10.zip](https://github.com/m4k2g1p9-coder/romancing-saga-minstrel-song-korean-patch/releases/download/v1.10/Romancing-SaGa-Minstrel-Song-Korean-Patch-v1.10.zip)

[Releases](https://github.com/m4k2g1p9-coder/romancing-saga-minstrel-song-korean-patch/releases)에서도 받을 수 있습니다.

## 설치

1. 게임을 완전히 종료합니다.
2. ZIP을 새 폴더에 모두 풉니다. 안에 든 `data.zip`은 풀지 않습니다.
3. `설치.cmd`를 실행하면 "한글패치 설치" 창이 열리고, Steam 라이브러리에서 찾은 게임 폴더가 "게임 설치 폴더" 칸에 채워집니다. 찾지 못했거나 다른 곳에 설치했다면 **[찾아보기...]**로 폴더를 고르거나, 경로를 붙여 넣거나, 게임 폴더를 창 또는 `설치.cmd` 위에 끌어다 놓습니다. 폴더를 확인하고 **[설치]**를 누릅니다.
4. 한국어는 게임의 일본어 자리에 들어갑니다. 게임이 영어로 나오면 타이틀 화면의 설정 > 언어 설정에서 일본어로 바꾸세요. 게임 도중에는 바꿀 수 없습니다.

게임 폴더가 있는 드라이브에 약 6GB의 여유 공간이 필요합니다. 큰 파일 여러 개를 다시 만들기 때문에 설치에 몇 분 걸릴 수 있습니다.

되돌리려면 `원상복구.cmd`를 실행해 창의 **[원상복구]**를 누릅니다. 설치 상태는 `상태확인.cmd`를 실행해 **[상태 확인]**을 눌러 볼 수 있습니다. Steam 업데이트 전에는 먼저 원상복구하세요. 게임 버전이 달라 설치가 멈추면 패치도 새 버전이 필요합니다.

## 이전 판에서 올리기

이전 판이 설치되어 있으면 원상복구하지 않아도 됩니다. 게임을 끄고 새 ZIP을 새 폴더에 모두 푼 뒤, 새 판의 설치.cmd에서 [설치]를 누르면 바뀐 파일만 교체합니다. 게임 폴더의 _ko_patch_backup은 원본 백업이라 지우면 안 됩니다.

## 알려진 제한

- 게임 속 영상은 원본 그대로입니다.
- 이름 입력 화면의 자판은 가나 그대로여서 한글 이름은 입력할 수 없습니다.
- 영어로 그려진 메뉴 그림과 로고, 글자를 알아볼 수 없는 작은 그림은 원본 그대로입니다.
- 게임을 처음부터 끝까지 플레이하며 확인하지는 못했습니다. 글자가 깨지거나 잘린 화면이 있으면 Issues로 알려 주세요.

## 설치기 구조

ZIP에 게임 본체나 원본 파일은 들어 있지 않습니다. 바뀌는 부분만 담은 차분이라 정품 게임이 있어야 설치됩니다.

- `data.zip`: 바뀌는 파일마다 원본 대비 차분(B4K1 형식)과 SHA-256 목록(`manifest.json`)이 들어 있습니다.
- `patch.ps1 -Mode Install`: 원본 SHA-256을 확인하고 임시 파일로 한글 파일을 만든 뒤, 해시가 맞을 때만 원본을 `_ko_patch_backup`에 보관하고 교체합니다. 이전 판이 설치되어 있으면 바뀐 파일만 새 판으로 교체합니다. 버전이 다른 파일이 하나라도 있으면 아무것도 바꾸지 않습니다.
- `patch.ps1 -Mode Restore`: 백업을 되돌립니다.
- `patch.ps1 -Mode Check`: 상태만 보여 줍니다.

설치기는 Windows 기본 PowerShell 5.1만 사용합니다.

## 라이선스

한글 글꼴은 Noto Serif KR, Noto Sans KR, 고운바탕(Gowun Batang), 고운돋움(Gowun Dodum)(SIL Open Font License 1.1)을 씁니다. 비공식 팬 번역이며, 원작의 모든 권리는 원 저작권자에게 있습니다.

오류는 [Issues](https://github.com/m4k2g1p9-coder/romancing-saga-minstrel-song-korean-patch/issues)로 알려 주세요.
