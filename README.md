# Sonolbot 0.1.29

[English](#english) · [한국어만 보기](README.ko.md) · [전체 설치본 받기](https://github.com/volition79/sonolbot-universal/releases/download/v0.1.29/sonolbot_universal.zip) · [체크섬](https://github.com/volition79/sonolbot-universal/releases/download/v0.1.29/SHA256SUMS.txt)

SHA-256: 7e18e40dc92f783c843a77be2316ebc88dbe9d46f5616867b7b00142cca88d1f

소놀봇을 컴퓨터에서 켜 두면 휴대폰 텔레그램에서 내 봇에게 메시지를 보내 이 컴퓨터의 Codex 또는 Claude Code와 대화할 수 있습니다. 처음에는 내 계정 한 개와 봇 한 개만 연결해 봅시다.

**준비물** 텔레그램에 로그인한 계정, 인터넷에 연결된 Windows x64 PC 또는 Mac, 클로드나 챗GPT 중 하나에 대해 유료 구독중이어야 합니다.

**(기존 사용중이고 업데이트 하려는 경우)**  컨트롤 패널의 **업데이트 확인**을 눌러, 버전 목록을 불러오세요. **0.1.29 → 설치 파일 받기 → 적용**을 선택하면 업데이트됩니다.

## 1. 내 컴퓨터에서 컨트롤 패널 열기

GitHub 안내 페이지에서 **전체 설치본 받기**를 누르거나 [공식 배포 페이지](https://github.com/volition79/sonolbot-universal/releases/tag/v0.1.29)의 Assets에서 **sonolbot_universal.zip**을 받으세요. 초록색 Code 메뉴와 Source code는 설치용 파일이 아닙니다.

내 컴퓨터에 맞는 방법으로 압축을 풀고 컨트롤 패널을 여세요.

**Windows 64비트(x64)** 파일 탐색기에서 ZIP을 오른쪽 클릭하고 **모두 압축 풀기**를 선택합니다. 내 계정으로 파일을 저장할 수 있는 로컬 폴더를 고르세요. `sonolbot_universal` → `windows-amd64` 안의 `컨트롤패널실행.bat`를 두 번 클릭합니다. 확장자가 숨겨져 있으면 이름이 ‘컨트롤패널실행’으로 보일 수 있습니다. 0.1.29는 Windows Native 전용입니다. WSL과 Ubuntu를 준비할 필요가 없습니다.

**Mac에서 한 번에 실행하기**

1. Finder에서 ZIP을 두 번 클릭해 압축을 모두 풀고 `sonolbot_universal` 폴더를 여세요.
2. 왼쪽 위 ** → 이 Mac에 관하여**를 여세요. **칩** 항목이 보이면 `macos-arm64` 폴더를, **프로세서** 항목에 Intel이 표시되면 `macos-amd64` 폴더를 선택하세요.
3. 선택한 **폴더 아이콘을 오른쪽 클릭**하고 **서비스 → 폴더에서 새로운 터미널 열기**를 누르세요. 트랙패드에서는 두 손가락으로 클릭해도 됩니다.
4. 아래 **한 줄 전체를 복사**해 열린 터미널에 **⌘V**로 붙여 넣고 **Return**(Enter) 키를 누르세요. 두 종류의 Mac에서 같은 명령을 사용합니다.

공식 ZIP을 푼 폴더에서만 실행하세요. 이 명령은 내 계정에 필요한 파일 5개의 실행 권한을 부여한 뒤 컨트롤 패널을 엽니다.

```sh
/bin/chmod u+x "./1.컨트롤패널실행.command" "./Sonolbot/6.컨트롤패널.command" "./Sonolbot/scripts/run_go_client.sh" "./Sonolbot/sonolbot-go-client/sonolbot-client" "./Sonolbot/sonolbot-go-client/sonolbot-control-panel" && "./1.컨트롤패널실행.command"
```

> **‘개발자를 확인할 수 없음’ 경고가 뜨나요?**
>
> [공식 ZIP과 일치하는지 확인](#mac에서-열리지-않을-때)하고 개발자 확인 경고만 뜰 때 아래 단계를 따르세요. **파일 손상이나 악성코드 감지 경고가 뜨면 실행을 중단하세요.**
>
> 1. 화면 왼쪽 위 ** → 시스템 설정**을 여세요.
> 2. **개인정보 보호 및 보안**을 누르고 아래로 스크롤하세요.
> 3. 차단된 파일 이름이 방금 실행한 파일과 같으면 **그래도 열기**를 누르세요.
> 4. 확인 창이 다시 뜨면 **열기**를 누르세요.

터미널 메뉴나 **그래도 열기** 버튼이 보이지 않으면 [Mac에서 열리지 않을 때](#mac에서-열리지-않을-때)를 확인하세요.

**처음 언어를 묻는 창**이 보이면 한국어는 `1`, 영어는 `2`를 입력하고 Enter를 누르세요. **Sonolbot Control Panel** 창이 보이면 첫 단계가 끝났습니다. 실행 파일과 옆의 `Sonolbot` 폴더는 항상 함께 두세요. 이 폴더에 설정과 작업이 저장됩니다.

## 2. 사용할 AI 하나 준비하기

1. 패널 위쪽에서 **Codex** 또는 **Claude Code** 줄을 찾습니다. 처음에는 이미 사용하는 계정을 고르세요.

2. 설치가 필요하면 **Codex 설치** 또는 **Claude Code 설치**를 클릭하고 설치 대상을 확인합니다. 설치가 끝날 때까지 패널을 열어 두세요. 이미 설치됐으면 이 단계를 건너뜁니다.

3. 로그인이 필요하면 같은 줄의 **Codex 로그인** 또는 **Claude Code 로그인**을 누릅니다. **브라우저에서 로그인 페이지 열기**가 보이면 눌러 공식 로그인 화면에서 완료하세요. 패널로 돌아와 **상태 다시 확인**이 보이면 누릅니다.

4. 모델 목록이 비어 있으면 **운영/로그** 탭에서 **Codex / Rewriter** 또는 **Claude Code**를 고르고 **모델 목록 새로고침**을 누르세요. 준비 상태가 불분명할 때는 해당 AI 옆의 **진단 및 복구 → 문제 탐지하기**부터 확인하세요.

### Claude Code와 Codex 함께 사용하기 (선택)

Claude Code와 Codex를 모두 설치하고 각각 로그인해 두면 **두 AI를 동시에 사용할 수 있습니다.** 텔레그램 봇을 연결한 뒤에는 같은 작업(TASK)에서도 단계에 따라 모델을 바꿔 가며 진행할 수 있습니다.

- **Opus로 계획하고 GPT로 실행하기** — Claude Code의 Opus 계열 모델로 **플랜 모드**에서 개발 계획을 세우세요. 계획을 검토한 뒤 **이 계획대로 실행**을 누르고, 실행 모델로 Codex의 GPT 계열 모델을 고른 다음 추론 수준을 선택하면 GPT가 그 계획에 따라 개발을 진행합니다.

- **Opus 사용량을 다 쓰면 GPT로 이어가기** — Opus로 개발하다가 사용 한도에 도달하면 텔레그램에서 **Mini App 열기 → 모델 변경 → Codex의 GPT 계열 모델 선택 → 봇 기본값과 현재 TASK에 적용**을 누르세요. 채팅에서 변경 완료를 확인한 뒤 같은 TASK에 “지금까지 작업한 내용을 확인하고 남은 개발을 이어서 진행해 줘”라고 보내세요.

## 3. 텔레그램에서 내 봇 만들기

1. 휴대폰이나 컴퓨터의 텔레그램에서 공식 [@BotFather](https://t.me/BotFather)를 엽니다. 주소와 인증 표시를 확인하고 **시작**을 누르세요.

2. 대화창에 `/newbot`을 보내고, 질문이 오면 봇에 표시할 이름을 보냅니다. 예를 들면 ‘나의 작업 도우미’입니다.

3. 이어서 봇의 사용자 이름을 정합니다. 영문자·숫자·밑줄만 써서 5~32자로 만들고 끝을 `bot`으로 맞추세요. 예를 들어 `my_desk_4821_bot`처럼 입력합니다. 이미 쓰는 이름이면 숫자를 바꿔 다시 보내세요.

4. 성공 메시지에서 내 봇 주소와 **봇 토큰**을 찾습니다. 토큰은 숫자와 콜론, 긴 영문·숫자 등이 이어진 비밀 값입니다. 나중에 패널에 붙여 넣을 수 있게 BotFather 대화를 남겨 두세요. 이미 만든 봇이 있다면 새로 만들 필요 없이 BotFather에서 `/mybots`를 보내 해당 봇의 **API Token**을 확인합니다.

**토큰을 아는 사람은 봇을 제어할 수 있습니다.** 토큰은 내 컴퓨터의 ‘텔레그램 봇 토큰’ 칸에만 붙여 넣으세요. 채팅, 스크린샷, 오류 제보에 토큰이나 로그인 코드를 넣지 마세요.

## 4. 내 텔레그램 숫자 ID를 찾아 허용하기

**사용자 ID**는 봇에 메시지를 보낼 사람의 번호입니다. `@이름`, 전화번호, 그룹 ID, 패널의 `bot_id`, 토큰 앞 숫자와 구별하세요. 아래 두 방법 중 하나만 사용하세요.

- **휴대폰에서 간단히 확인**하려면 텔레그램의 [@userinfobot](https://t.me/userinfobot)을 열어 **시작**을 누르세요. 외부 운영자가 제공하는 봇으로 내 공개 프로필과 ID가 전달됩니다. 동의할 때만 사용하고 내 계정에 대해 답장으로 온 `Id` 옆 숫자만 복사하세요. 다른 사람 메시지를 전달하거나 토큰·전화번호·비밀번호를 보내지 마세요.

- **외부 봇 없이 확인**하려면 공식 [Telegram Desktop](https://desktop.telegram.org/)에서 **설정 → 고급 → Telegram 데이터 내보내기**를 엽니다. 개인 정보 항목만 선택하고 형식을 **JSON**으로 지정해 내보냅니다. 결과 폴더의 `result.json`을 텍스트 편집기로 열고 `personal_information` 안의 `user_id` 숫자를 찾습니다. 파일은 본인 컴퓨터에서만 열고 공유하지 마세요. [텔레그램 내보내기 안내](https://core.telegram.org/import-export)

1. 소놀봇 패널의 **텔레그램 봇 관리** 탭을 엽니다. 오른쪽 **선택 봇 정보** 아래로 스크롤해 **전역 허용 사용자 ID**를 찾으세요.

2. **사용자 ID** 칸에 방금 찾은 본인 숫자만 넣고 **ID 검증+추가**를 누릅니다.

3. 완료 창과 목록에 뜬 숫자가 내 ID와 같은지 한 자리씩 확인하세요. 이 버튼은 숫자 형식과 저장 여부를 확인합니다. 계정 주인이 본인인지는 확인하지 않습니다.

**이 목록은 이 설치본의 모든 봇에 적용됩니다.** 등록된 사람이 내 컴퓨터의 AI에 작업을 요청할 수 있습니다. 모르는 번호나 예시 번호를 넣지 마세요. 잘못 넣었다면 해당 번호를 선택해 **ID 삭제**를 누르세요.

## 5. 컨트롤 패널에 봇 등록하기

1. **텔레그램 봇 관리** 탭 왼쪽의 **Telegram 다중 봇 설정 → 봇 추가**를 누르세요.

2. **텔레그램 봇 토큰** 칸에 3단계에서 받은 토큰 전체를 붙여 넣습니다. `provider`에서 2단계에 준비한 `codex` 또는 `claude-code`를 선택하고 **실행 환경**이 지금 쓰는 컴퓨터와 맞는지 확인하세요.

3. **토큰 검증**을 클릭합니다. 확인된 `@사용자이름`이 내가 만든 봇과 맞으면 **등록**을 누르세요. 토큰이나 provider를 바꿨다면 다시 **토큰 검증**을 해야 합니다.

4. **봇 등록 완료** 창을 닫고 왼쪽 **봇 목록**에서 방금 등록한 행을 선택하세요. 오른쪽 **선택 봇 정보 (토큰 수정 불가)**에서 **운영 사용가능**이 체크돼 있는지 확인합니다. 새 봇은 기본으로 체크됩니다. 꺼져 있다면 체크하고 자동 저장이 끝날 때까지 기다립니다.

## 6. 첫 답장 받기

1. 컨트롤 패널 위쪽 **시작**을 누릅니다. 여기서 시작하는 ‘데몬’은 텔레그램의 새 메시지를 기다리는 프로그램입니다. **서비스 상태**를 확인하세요. 이미 실행 중이라면 다시 누르지 마세요.

2. 봇 목록에서 내 봇을 선택하고 **텔레그램 열기**를 누르거나 휴대폰에서 BotFather가 알려 준 내 봇 주소를 엽니다. 대화 상대가 내가 만든 봇인지 확인하세요.

3. 처음이라면 채팅 아래 **시작**을 누릅니다. 4단계에서 허용한 내 계정으로 개인 채팅에 **안녕, 한 문장으로 답해 줘**를 보내세요. 작업 선택을 묻는다면 **새 TASK 시작하기**를 선택하고 안내에 따라 메시지를 입력합니다.

4. 방금 보낸 질문에 대한 답장이 오면 연결이 끝났습니다. 메뉴만 보인다면 내 봇의 개인 채팅에 인사말을 보내세요. 접수 또는 진행 중이라고 나오면 같은 메시지를 보내지 말고 기다리세요.

**“이번 메시지는 모델에 전달하지 않았습니다”라고 나오면** 모델 준비가 끝난 뒤 새 인사말을 보내세요. 컴퓨터와 네트워크에 따라 준비에 수분이 걸릴 수 있습니다. 전달 여부가 불분명할 때는 먼저 작업 상태를 확인하세요.

## 다음부터 사용하는 법

같은 채팅에 ‘방금 답을 영어로 바꿔 줘’처럼 이어서 보낼 수 있습니다. TASK는 대화와 작업 파일을 묶는 단위입니다. 다른 일을 시작할 때 **새 TASK 시작하기**, 전에 하던 일로 돌아갈 때 **기존 TASK 이어하기**를 선택하세요.

휴대폰에서 계속 사용하려면 컴퓨터가 켜져 있고 잠자기 상태가 아니어야 합니다. 인터넷 연결과 서비스 실행 상태도 유지하세요. 사용을 멈출 때는 진행 중인 작업을 마치고 패널 위쪽 **중지**를 누릅니다. 다시 사용할 때는 같은 폴더에서 패널을 열고 **시작**을 누르세요.

## Mac에서 열리지 않을 때

**터미널 메뉴가 안 보이면** ⌘Space를 눌러 ‘터미널’을 검색해 여세요. `cd`를 입력하고 한 칸 띄운 뒤, 선택한 `macos-arm64` 또는 `macos-amd64` 폴더를 터미널 창에 끌어다 놓고 Return을 누르세요. 폴더 이동에 성공하면 위의 실행 명령을 붙여 넣고 Return을 누르세요.

**파일이 없거나 실행 권한 오류가 나면** `1.컨트롤패널실행.command`와 `Sonolbot` 폴더가 나란히 있는지 확인하세요. 파일이 빠졌다면 공식 ZIP을 Finder로 새 로컬 폴더에 전부 다시 푸세요. 권한 변경이 거부되면 중단하고 같은 위치의 `2.실행이안될때.txt`를 확인하세요.

**개발자를 확인할 수 없다고 나오면** 이 Mac 배포본은 Apple Developer ID 서명과 공증을 받지 않았습니다. 공식 배포 주소와 ZIP의 SHA-256이 맞는지 먼저 확인하세요. 터미널에서 `shasum -a 256`을 입력하고 마지막에 공백 한 칸을 둔 뒤 다운로드한 ZIP을 창으로 끌어다 놓고 Enter를 누릅니다. 처음 64자리가 GitHub 안내 페이지의 SHA-256 또는 같은 배포의 `SHA256SUMS.txt`와 일치해야 합니다.

출처를 신뢰하고 파일이 일치하며 개발자 확인만 차단된 경우, 열기를 시도한 뒤 ** → 시스템 설정 → 개인정보 보호 및 보안**에서 해당 파일 이름 옆 **그래도 열기**가 제공되면 이름을 다시 확인하고 승인합니다. 다른 실행 파일 경고가 이어질 수 있습니다. 버튼이 없거나 회사에서 제한했다면 관리자에게 문의하세요. [Apple의 보안 경고 안내](https://support.apple.com/ko-kr/guide/mac-help/mh40616/mac)

**손상, 악성코드, 체크섬 불일치, 출처 불명** 중 하나라도 해당하면 실행을 중단하세요. 폴더 전체의 보안 설정을 풀거나 Mac 보안 기능을 끄지 마세요.

## 막힌 단계부터 확인하기

- **등록이 회색**이면 토큰을 전부 붙여 넣었는지 확인하고 provider를 선택한 다음 **토큰 검증**을 다시 누르세요.

- **시작이 안 되면** 전역 허용 사용자 ID와 봇 목록에서 선택한 봇의 **운영 사용가능**을 확인하세요. 예전 Windows 설정에 ‘환경 확인 필요’가 뜨면 작업을 마치고 데몬을 중지한 뒤 그 봇의 **Native로 설정**을 확인합니다. 이전 환경의 인증과 미전송 입력은 자동으로 이전되지 않습니다.

- **텔레그램에 반응이 없으면** 내 개인 계정 ID, 대화 중인 봇의 `@사용자이름`, 패널의 서비스 상태를 차례로 확인합니다. 같은 봇을 다른 PC에서도 실행 중인지 확인하세요. 설정을 고친 뒤 새 인사말로 시험하세요.

- **모델은 보이는데 답장이 없으면** 설치와 로그인 상태, **진단 및 복구 → 문제 탐지하기**, 해당 봇의 **로그 보기** 순으로 확인합니다. 같은 요청을 여러 번 보내기 전에 진행 중인 작업이 있는지 살펴보세요.

---

## English

[한국어](README.ko.md) · [Download](https://github.com/volition79/sonolbot-universal/releases/download/v0.1.29/sonolbot_universal.zip) · [Checksum](https://github.com/volition79/sonolbot-universal/releases/download/v0.1.29/SHA256SUMS.txt)

SHA-256: 7e18e40dc92f783c843a77be2316ebc88dbe9d46f5616867b7b00142cca88d1f

Sonolbot connects a private Telegram chat to Codex or Claude Code on your computer. Start with one account and one bot. Your computer needs to be online and awake to reply.

**You will need** a Telegram account, a Windows x64 PC or Mac, and access to one AI provider. You can open the panel before signing in to either provider. Install only the one you intend to use.

**Already running Sonolbot?** Finish current work. Open the original panel, choose **업데이트 확인** (Check for updates) and load the version list. Choose **0.1.29 → 설치 파일 받기 → 적용** to download and apply it. The panel closes briefly and reopens. If the earlier 0.1.29 could list Codex models but could not find the Windows launcher, you can select 0.1.29 again. Keep your existing installation folder intact.

## 1. Open the control panel

Choose **Download** on the GitHub guide or open [the official release](https://github.com/volition79/sonolbot-universal/releases/tag/v0.1.29) and select **sonolbot_universal.zip** under Assets. Skip the source code archives.

**Windows x64** Right-click the ZIP in File Explorer and select **Extract All**. Choose a writable local folder. Open `sonolbot_universal` → `windows-amd64` and double-click `컨트롤패널실행.bat`. The file extension may be hidden. Windows 0.1.29 uses Windows Native only. You do not need WSL or Ubuntu.

**Mac — open the panel from Terminal**

1. In Finder, double-click the ZIP to extract it, then open `sonolbot_universal`.
2. Open **Apple menu → About This Mac**. If you see **Chip**, select `macos-arm64`. If **Processor** shows Intel, select `macos-amd64`.
3. **Right-click the folder itself** and choose **Services → New Terminal at Folder**. On a trackpad, you can use a two-finger click.
4. **Copy the entire line below**, paste it into that Terminal window with **⌘V**, then press **Return**. The command is the same for both Macs.

Run this only in the folder extracted from the official ZIP. It gives your account permission to run five files, then opens the control panel.

```sh
/bin/chmod u+x "./1.컨트롤패널실행.command" "./Sonolbot/6.컨트롤패널.command" "./Sonolbot/scripts/run_go_client.sh" "./Sonolbot/sonolbot-go-client/sonolbot-client" "./Sonolbot/sonolbot-go-client/sonolbot-control-panel" && "./1.컨트롤패널실행.command"
```

> **Does your Mac say the developer cannot be verified?**
>
> [Verify the official ZIP](#if-your-mac-blocks-the-launch) and follow these steps only if developer verification is the sole warning. **Stop if your Mac reports damage or detects malware.**
>
> 1. Open **Apple menu → System Settings**.
> 2. Select **Privacy & Security** and scroll down.
> 3. Check that the blocked file matches the one you just tried to open, then click **Open Anyway**.
> 4. When the confirmation appears, click **Open**.

If you cannot find the Terminal menu or **Open Anyway**, see [If your Mac blocks the launch](#if-your-mac-blocks-the-launch).

At the language prompt, type `2` for English or `1` for Korean and press Enter. Look for **Sonolbot Control Panel**. Keep the launcher beside its `Sonolbot` folder, which stores settings and tasks. Some panel labels appear in Korean even when you select English.

## 2. Prepare one AI provider

1. Find the **Codex** or **Claude Code** row at the top of the panel. Choose the one you have access to.

2. If it is missing, click **Codex 설치** or **Claude Code 설치** (Install). Confirm the destination and leave the panel open until installation finishes.

3. If sign-in is required, use **Codex 로그인** or **Claude Code 로그인** in that row. Open the browser sign-in link if prompted. Finish in the provider’s browser window and return to the panel. Click **상태 다시 확인** (Check again) if offered.

4. For an empty model list, go to **Operations / Logs → Codex / Rewriter** or **Claude Code** and select **모델 목록 새로고침** (Refresh model list). For help use **진단 및 복구 → 문제 탐지하기** (Troubleshooting → Check for problems).

### Using Claude Code and Codex together (optional)

Install both Claude Code and Codex and sign in to each to **keep both AI providers available at the same time**. Once you connect your Telegram bot, you can switch models between stages of the same TASK.

- **Plan with Opus and build with GPT.** Use an Opus model in Claude Code’s **Plan mode** to draft a development plan. Review it, choose **이 계획대로 실행** (Execute this plan), select a GPT model from Codex and choose a reasoning level. GPT can then implement the plan.

- **Continue with GPT if you reach your Opus usage limit.** In Telegram, choose **Open Mini App → Change model**, select a GPT model from Codex and tap **Apply to bot default and current TASK**. Once the bot confirms the change in chat, send a message in the same TASK, such as “Review the work so far and continue with the remaining development.”

## 3. Create a bot in Telegram

1. Open the verified [@BotFather](https://t.me/BotFather) chat and press **Start**.

2. Send `/newbot`. When asked, send a display name such as My Desk Assistant.

3. Choose a unique username with 5–32 Latin letters, digits or underscores, ending in `bot`. Try a name like `my_desk_4821_bot`. If it is taken, change the digits.

4. Find the bot link and token in the confirmation. If you already own a bot, send `/mybots` to BotFather, choose your bot and look for **API Token**.

**The bot token is a secret.** It starts with digits followed by a colon and a long string. Anyone with it can control the bot. Copy the whole value only into the panel’s Telegram bot token field. Keep tokens and login codes out of chats, screenshots and support requests.

## 4. Allow your own numeric Telegram user ID

Your user ID identifies the person sending messages. Using a phone number, `@username`, group ID, the bot’s `bot_id` or the digits before the colon in its token will not identify your personal account. Choose one method.

- **On a phone** you can open [@userinfobot](https://t.me/userinfobot) and press Start. This third-party bot receives your profile and ID. Use it only if comfortable sharing them. Copy the digits beside your own Id in the reply. Never send credentials, tokens, phone numbers or forwarded messages.

- **Without a third-party bot**, use [Telegram Desktop](https://desktop.telegram.org/). Go to **Settings → Advanced → Export Telegram data**. Select just your personal information and the JSON format. Open `result.json` locally in a text editor and find `user_id` inside `personal_information`. Keep the file private. [Telegram export instructions](https://core.telegram.org/import-export)

1. Open **Telegram bots** (텔레그램 봇 관리). Scroll down the right side below **Selected bot** to **Globally allowed user IDs**.

2. Paste your own digits into **User ID** and press **Verify and add ID** (ID 검증+추가).

3. Compare the saved number with the ID you found. This checks the numeric format and saves the value. It cannot establish who owns the account.

**Every bot in this installation uses this list.** An allowed person can ask the AI to work on this computer. Only add trusted IDs. Select any incorrect ID and click **Delete ID**.

## 5. Connect the bot to the control panel

1. In **Telegram bots**, find **Telegram multi-bot settings** on the left. Click **Add bot** (봇 추가).

2. Paste the entire token from step 3 into **Telegram bot token**. Under `provider` select `codex` or `claude-code` to match step 2. Check the displayed execution environment.

3. Click **Verify token**. Match the returned `@username` with your bot, then press **Register**. Verify again if you change the token or provider.

4. Select the new row in **Bot list**. On the right under **Selected bot**, check **Enabled for operation** (운영 사용가능). Newly added bots start enabled. If you change it, wait for automatic saving to finish.

## 6. Get your first reply

1. Click **Start** at the top of the panel to run the background service that listens for messages. Check the service status. Skip this step if it is already running.

2. Choose your bot and click **Open Telegram**, or follow the link BotFather sent you. Check that you are in your own bot’s private chat.

3. Press **Start** in Telegram if shown. From the account allowed in step 4, send **Hello. Please reply in one sentence.** If asked to choose a task, select **Start a new TASK** and follow the prompt.

4. Look for an actual answer to your question. If only the menu appeared, send a greeting in your bot’s private chat. If your request is queued or running, wait for it to finish.

**If the bot explicitly says the message was not sent to the model**, let the model finish getting ready and send a new greeting. Readiness may take several minutes. If delivery is uncertain, check the current task before sending anything again.

## Everyday use

Continue in the same chat for follow-up questions. A TASK groups a conversation with its work files. Use **Start a new TASK** for a separate job and **Continue an existing TASK** to return to earlier work. Keep your computer awake and online with the service running. To pause, finish your tasks and click **Stop** in the panel. Reopen the same launcher and click **Start** next time.

## If your Mac blocks the launch

**If the Terminal menu is missing**, press ⌘Space, search for Terminal and open it. Type `cd` followed by a space, drag the `macos-arm64` or `macos-amd64` folder into the window and press Return. Once the folder change succeeds, paste the command above and press Return.

**For a missing file or a permission error**, check that `1.컨트롤패널실행.command` and the `Sonolbot` folder are side by side. If files are missing, extract the entire official ZIP again in Finder into a fresh local folder. If permission changes are denied, stop and check `2.실행이안될때.txt` beside the launcher.

This Mac distribution has no Apple Developer ID signature or notarization. For an unidentified developer warning, check the official download address and the SHA-256 first. Type `shasum -a 256` followed by a space in Terminal, drag the original ZIP into the window and press Return. Compare all 64 characters with the checksum on GitHub or the release’s `SHA256SUMS.txt`.

If the download is trusted and verified and the only issue is developer identification, try opening it, then look under **Apple menu → System Settings → Privacy & Security**. Choose **Open Anyway** only for that exact file if the option is available. Additional components can prompt separately. On a managed Mac, ask the administrator if blocked. [Apple’s guidance](https://support.apple.com/guide/mac-help/mh40616/mac)

Stop if the file is damaged, flagged as malicious, from an unknown source or has a mismatched checksum. Keep system security protections enabled.

## Troubleshooting

- **Register is disabled** — Check the full token and provider, then click **Verify token** again.

- **Service will not start** — Check the allowed ID list and **Enabled for operation**. For a legacy Windows environment prompt, finish active work, stop the service, select the bot, then review **Native로 설정**. Previous credentials and unsent inputs do not transfer automatically.

- **No response** — Check the allowed account, bot username and service status. Check whether another computer is using the same bot. Send a new greeting after fixing the settings.

- **Models appear but no answer arrives** — Check sign-in and run **진단 및 복구 → 문제 탐지하기** for the selected provider. Inspect **View logs** on the bot row. Check for active work before repeating a request.
