<p align="center"><img src="assets/dsfa.png" width="96" height="96" alt="DSFA"></p>

<h1 align="center">DSFA</h1>
<p align="center"><b>Double Shift, Find Anything</b><br>왼쪽 Shift를 두 번 누르면 열리는 Windows용 런처</p>

<p align="center">
  <a href="https://github.com/jesus4000/DSFA-releases/releases/latest"><b>내려받기 · Download</b></a> ·
  <a href="https://www.dicetree.com/dsfa/">소개 · Website</a> ·
  <a href="https://www.dicetree.com/dsfa/privacy.html">개인정보 처리방침 · Privacy</a>
</p>

이 저장소는 DSFA의 **설치 파일을 배포하는 곳**입니다. 소스 코드는 들어 있지 않습니다.
This repository only distributes the **DSFA installers**. It does not contain source code. [English below](#english).

---

## DSFA는

하던 일 위로 작은 검색 상자를 띄워, PC 안의 것을 바로 찾는 가벼운 런처입니다.

- **앱과 파일**: 몇 글자만 치면 프로그램을 열고 파일로 바로 갑니다. 초성이나 작은 오타도 찾습니다.
- **글 속 문장**: 파일 이름뿐 아니라 문서와 메모 안의 글로도 찾습니다.
- **말하듯이**: "지난주에 받은 PDF"처럼 적어도 찾습니다.
- **메모**: 메모와 업무 일지가 들어 있고, 단축키나 마우스 동작으로 엽니다.

지금은 **베타** 버전입니다. 아직 버그가 있을 수 있습니다.

## 설치할 수 있는 PC

| | |
|---|---|
| 운영 체제 | Windows 10 버전 1903 이상, 또는 Windows 11 |
| 프로세서 | 64비트 x64 (Intel, AMD) |
| 지원하지 않음 | 32비트(x86) Windows, ARM PC |
| 권한 | 관리자 권한 없이 설치합니다 (내 계정에만 설치) |

뜻으로 찾기(문맥 검색)는 지원되는 그래픽 카드가 있을 때만 설치 중에 고를 수 있습니다. 없어도 나머지 기능은 그대로 씁니다.

## 설치

1. [최신 릴리스](https://github.com/jesus4000/DSFA-releases/releases/latest)에서 설치 파일을 받습니다.

   | 파일 | 내용 |
   |---|---|
   | `DSFA-<버전>-setup.exe` | 무료판 |
   | `DSFA-Pro-<버전>-setup.exe` | Pro판 |

2. 받은 파일을 실행합니다. 설치 파일은 아직 코드 서명이 되어 있지 않아 Windows가 "Windows의 PC 보호" 창을 띄울 수 있습니다. **추가 정보 → 실행**을 누르면 진행됩니다.
3. 설치가 끝나면 **왼쪽 Shift를 두 번** 눌러 검색 상자를 엽니다.

### 받은 파일 확인 (선택)

PowerShell에서 아래 값을 릴리스의 `latest.json`(무료판) 또는 `latest-pro.json`(Pro판)에 적힌 `sha256`과 비교합니다.

```powershell
(Get-FileHash "$env:USERPROFILE\Downloads\DSFA-0.1.0-beta-setup.exe" -Algorithm SHA256).Hash.ToLower()
```

## 업데이트와 제거

- 새 버전이 나오면 앱이 알아서 받아 설치합니다. 설정의 "업데이트"에서 끌 수 있습니다.
- 제거는 Windows **설정 → 앱 → 설치된 앱 → DSFA → 제거**.
- 예전 이름(DeskWand)으로 설치했다면 그 항목은 따로 제거해 주세요. 메모와 설정은 DSFA를 처음 실행할 때 옮겨집니다.

## 버그 신고와 문의

- 앱의 트레이 아이콘 메뉴에 있는 **버그 신고**, 또는 이 저장소의 [Issues](https://github.com/jesus4000/DSFA-releases/issues)
- 메일: admin@dicetree.com

---

<a name="english"></a>

## English

DSFA is a lightweight launcher for Windows. Tap **left Shift twice** and a small search box opens over whatever you are doing.

- **Apps and files**: type a few letters to open a program or jump to a file. Small typos still match.
- **Sentences inside**: search the text inside your documents and memos, not only their names.
- **Like you'd say it**: "the PDF I downloaded last week" works.
- **Memos**: a built-in memo pad and work log, opened with a hotkey or a mouse gesture.

This is a **beta** version and may still have bugs.

### Supported PCs

| | |
|---|---|
| Operating system | Windows 10 version 1903 or later, or Windows 11 |
| Processor | 64-bit x64 (Intel or AMD) |
| Not supported | 32-bit (x86) Windows, ARM PCs |
| Rights | Installs without administrator rights (current user only) |

Search by meaning is offered during setup only on PCs with a supported graphics card. Everything else works without one.

### Install

1. Download an installer from the [latest release](https://github.com/jesus4000/DSFA-releases/releases/latest): `DSFA-<version>-setup.exe` (free edition) or `DSFA-Pro-<version>-setup.exe` (Pro edition).
2. Run it. The installers are not code-signed yet, so Windows may show "Windows protected your PC". Choose **More info → Run anyway**.
3. Tap **left Shift twice** to open the search box.

To verify a download, compare its SHA-256 with the `sha256` value in the release's `latest.json` (free) or `latest-pro.json` (Pro):

```powershell
(Get-FileHash "$env:USERPROFILE\Downloads\DSFA-0.1.0-beta-setup.exe" -Algorithm SHA256).Hash.ToLower()
```

### Updates and removal

- The app downloads and installs new versions by itself. You can turn this off under "Updates" in the settings.
- To remove it: Windows **Settings → Apps → Installed apps → DSFA → Uninstall**.

### Bugs and contact

Use **Report a bug** in the tray menu, open an [issue](https://github.com/jesus4000/DSFA-releases/issues), or write to admin@dicetree.com.

---

© 2026 [DiceTree](https://www.dicetree.com/)
