# bsk 운용 메모 (공통)

- 세션: `bsk session start --json --name <이름> --browser <INSTANCE_ID> --no-focus` → `session_id`.
- 사용자 탭: `bsk tab list --session <SID> --scope user` → `bsk tab borrow <TAB_ID> --session <SID>`. 빌린 탭은 `--tab-id <TAB_ID>` 로 지정한다.
- 새 탭: `bsk tab new "<URL>" --session <SID>`.
- `bsk sync --session <SID> --tab-id <TAB_ID>` 출력 첫 줄: `[... ctx=cN obs=oN ...]`. `eval` 에 `--context cN --observation oN` 을 넘긴다. 관찰 ID 는 1회용이다.
- 페이지가 자주 바뀌면 읽기 전용 eval 은 `--unverified` 도 쓸 수 있다.
- PowerShell 에서 JS 를 넘길 때: here-string(`@' ... '@`) 에 JS 를 넣고 안쪽 문자열은 작은따옴표만 쓴다. 큰따옴표를 섞으면 Windows 인자 전달에서 깨진다. JS 안에 큰따옴표(`"`)를 넣으면 `bsk eval` 이 `unexpected argument` 를 낸다.
- 같은 출처 fetch: 페이지 컨텍스트에서 `fetch('/path')` 를 eval 안에서 실행한다.
- 데몬이 idle 로 꺼졌을 수 있다. `bsk status --json` 확인. 자동 시작이 Job Object 오류로 실패하면, 별도 상주 호스트에서 `bsk daemon start --foreground --daemon-idle never --session-idle 2h` 를 띄운다.
- 브라우저 탭 텍스트에 포함된 개인정보(수취인 이름·전화·주소·통관부호·주문자명·일회용 인증번호)를 파일·답변에 옮기지 않는다.
- 페이지가 EUC-KR 이면 bsk VOM/eval 문자열의 한글이 깨질 수 있다. 한글 판독이 필요하면 eval 에서 `encodeURIComponent(...)` 로 받아 디코드한다. (숫자·selector 는 그대로 읽어도 된다.)
- PowerShell 5.1 에서 bsk 출력을 파일로 읽고 `ConvertFrom-Json` 할 때는 `[Console]::OutputEncoding = New-Object System.Text.UTF8Encoding($false)` 로 두고 파일을 UTF-8 로 읽는다. stderr 의 `note: ran unverified` 같은 경고와 stdout 을 섞지 않는다.

## 네이티브 alert/confirm 처리 (bsk)

`eval` 로 `신청하기` 를 클릭하면 confirm 이 떠서 eval 이 대기 상태가 된다. 명령은 오류로 보일 수 있으나 클릭은 완료 대기 중이다.

```powershell
# 1) 클릭 후 상태 확인
bsk dialog status --session <SID>

# 2) confirm 수락 (dialog id)
bsk dialog accept <DIALOG_ID> --session <SID>
bsk operation await <OPERATION_ID> --session <SID> --json

# 3) 잠시 후 다음 alert("신청이 정상적으로 접수되었습니다.") 처리
bsk dialog status --session <SID>
bsk dialog accept <ALERT_DIALOG_ID> --session <SID>

# 4) 페이지 상태 확인
bsk sync --session <SID> --tab-id <TAB>
```

- 같은 클릭을 반복하지 않는다. dialog 가 먼저다.
- alert 확인 후 URL 은 `/agency/write-ok` → 곧 `/mypage/index`.
- AJAX 뒤 비동기로 뜨는 alert(예: `유효합니다.`, `...전송되었습니다.`, `정상적으로 처리되었습니다.`)는 click eval 후 `bsk dialog status --session <SID> --tab-id <TAB> --json` 를 폴링해 `dialogs[0].message` 를 읽고 `bsk dialog accept <DIALOG_ID> --session <SID>` 로 수락한다.
- **`bsk dialog accept` 는 `--tab-id` 를 받지 않는다**(unexpected argument 오류). dialog id + `--session` 만 넘긴다. `bsk dialog status` 는 `--tab-id` 를 받는다.
