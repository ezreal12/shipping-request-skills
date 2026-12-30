# 전자상거래 정보 · 일회용 인증번호 — 상세

공지 「전자상거래 정보 및 일회용 인증번호 입력 안내」(`https://joypost.co.kr/article/view/code/notice/codeNo/171608`, 2026-12-29) 원문 이미지: `joypost-shipping-request/references/notices/2026-12-29-electronic-commerce-otp.png` (SKILL.md 링크 참조).

## 1. 신청서 작성 화면의 전자상거래 정보 섹션 (신규)

필드의 실제 `input`/`select` selector(이름·id)는 작성 폼에서 실측해 기록한다.

- 상품 행(`ul#goods > li`)의 `판매업체명`: 상품URL 오른쪽 칸. 실제 구매한 쇼핑몰명(예: 애니메이트). 미기재 시 신청할 수 없다.
- 전자상거래 정보 입력 섹션(필드 라벨 기준):

| 라벨 | 비고 |
|---|---|
| 전자상거래여부 | 라디오 예(Y) / 아니오(N). 예(Y) 선택 |
| 일회용 인증번호 | `[발급하기]` → 사용자 이메일로 받은 번호 입력 |
| 주문번호 | 인증번호를 직접 입력하는 경우에만. 자동 입력되지 않아도 신청 가능 |
| 주문완료일시 (YYYYMMDDHHMMSS) | `[발급하기]` 시 자동 입력. 직접 입력 시에만 기재. 예: `20260930203010` |
| 주문자명 | 비우면 수취인명으로 처리 |
| 해외판매자부호 / 해외판매자상호 | 둘 중 하나만 입력해도 됨 |
| 구매대행업자 정보 (구매대행업체부호·명, 판매중개자부호·명, 쇼핑몰주문번호) | 해당사항이 있는 경우만 입력 |

- `[발급하기]`만으로는 입력 완료가 아니다. 메일로 받은 인증번호를 입력해야 한다.
- 자동 입력된 경우 다시 발급받지 않는다.
- 2026-08-28 이전 개인통관고유부호 발급 후 변경·갱신하지 않았다면 인증번호가 자동 입력될 수 있다.
- 발급하지 않고 등록해도 마이페이지에서 나중에 발급·입력할 수 있다.
- 인증번호는 사용자 이메일로만 간다. 에이전트가 추측하지 않고 사용자에게 받는다. 파일·로그·답변에 남기지 않는다.
- 면세 범위는 국가별로 다르다(한국 USD150 이하). 초과 세금은 수입자 부담.

## 2. 이미 제출한 신청서: 일회용 인증번호 입력 (결제대기)

실측(2026-12-30): 10건 처리. 아래 selector·문구는 실제로 확인한 값이다.

- 경로: 마이페이지 > `결제대기` 탭 > 신청서의 `[일회용 인증번호 입력]` 버튼(또는 목록의 `a.event-click-customs-otp-number`, href `/agency/customs-otp-number/cart/{CART_NO}/popup/1`).
- 팝업 URL: `https://joypost.co.kr/agency/customs-otp-number/cart/{CART_NO}/popup/1` (`{CART_NO}` = 신청서번호 `J...`)
- 폼: `form[name=form_agency_customs_otp_number]` → `POST /agency/customs-otp-number-ok` (target `iframe[name=actionFrame]`)

| 필드/버튼 | selector | 비고 |
|---|---|---|
| 전자상거래여부 | `input[name=ecommerceYN]` (Y/N) | **기본값 N. `Y` 를 선택해야 발급 가능** |
| 개인통관고유부호 | `input[name=takeInfo]` | 회원정보로 미리 채워짐. `[유효성검사]` `.event-click-customs-info-check` → POST `/agency/get-customs-info-check` → alert `유효합니다.` |
| 일회용 인증번호 | `input[name=customsOtpNo]` | 6자리. `[발급하기]` `.event-click-customs-generate-otp`, `[재조회]` `.event-click-pccc-revalidation` |
| 주문번호 | `input[name=ecommerceOrderNo]` | 발급 성공 시 `{CART_NO}` 로 자동 입력(readonly). 비어 있으면 `{CART_NO}` 로 채운다 |
| 주문완료일시 | `input[name=ecommerceOrderDate]` | 발급 성공 시 서버 시각 `YYYYMMDDHHMMSS` 로 자동 입력(readonly). 비어 있으면 신청일/발급 시각으로 채운다 |
| 저장하기 | `button[type=submit]` | 성공 시 `/agency/customs-otp-number-ok` 이동 → alert `정상적으로 처리되었습니다.` → 확인하면 팝업 탭이 닫힌다 |

- `[발급하기]` 는 `ecommerceYN=Y` 일 때만 동작한다. N 이면 alert `전자상거래여부가 에(Y)인 경우만 일회용 인증번호를 발급받을 수 있습니다.`
- 발급 성공 alert 예: `{마스킹 이메일}로 일회용 인증번호가 전송되었습니다.\n확인 후 일회용 인증번호를 입력해 주세요.\n개인통관고유부호 유효기간은 ... 까지 입니다.`
  - `otpType == '03'`(통관부호 미갱신)이면 `customsOtpNo` 가 자동 입력·readonly — 메일 확인 불필요.
  - 발급 후 `takeInfo` 도 readonly 가 된다.
- `[유효성검사]`·`[발급하기]` 클릭은 AJAX 뒤 alert 이 비동기로 뜬다. click eval 후 `bsk dialog status --session <SID> --tab-id <TAB> --json` 를 폴링해 `dialogs[0].message` 를 읽고 `bsk dialog accept <DIALOG_ID> --session <SID>` 로 수락한다. **`dialog accept` 는 `--tab-id` 를 받지 않는다**(unexpected argument 오류). `dialog status` 는 `--tab-id` 를 받는다.
- 이메일 확인(Gmail):
  - 발신 `관세청 <noreply@customs.go.kr>`, 제목 `[관세청] 개인통관고유부호 일회용 인증번호 안내`
  - 본문: `(주)한투한에서 {YYYY.MM.DD HH:MM:SS}에 요청하신 [주문번호 {CART_NO}] 개인통관고유부호 일회용 인증번호는 [{OTP}]입니다.`
  - **Gmail 은 같은 제목 메일을 한 스레드로 묶는다.** 받은편지함 행의 미리보기(`.y2`)는 이전 메시지를 보여줄 수 있다(실측: 행 날짜만 최신으로 바뀌고 미리보기는 이전 주문 OTP). 반드시 받은편지함 최상단 `관세청` 행을 열어 **스레드의 마지막 메시지**(`div.adn` 마지막 항목)에서 `[주문번호 {CART_NO}]` 와 요청 시각을 확인하고 OTP 를 읽는다.
  - 방금 누른 `[발급하기]` 시각 이후의 요청 시각인지 비교한다. 이전 발급분(다른 주문/이전 시각) OTP 를 재사용하지 않는다.
  - 목록: 받은편지함 행 `tr.zA` (보낸사람 `.yW`, 제목 `.bog`, 미리보기 `.y2`, 날짜 `.xW`). 스레드 메시지 `div.adn` (마지막이 최신).
  - Gmail SPA 에서 스레드 URL 을 reload 하면 새 메시지가 바로 안 보일 수 있다 — `location.hash = '#inbox'` 로 목록으로 간 뒤 최신 `관세청` 행을 클릭해 스레드를 연다.
  - 메일이 안 오면: 스팸함 확인 → 관세청 등록 수취인 정보·이메일 확인 → `ecos.customs.go.kr` 의 `[인증번호 발급 메시지 확인]`.
- 저장 후 검증: 목록의 `[일회용 인증번호 입력]` 버튼은 저장해도 그대로 남는다. 완료 판정은 팝업을 다시 열어 `ecommerceYN=Y`, `customsOtpNo` 6자리, `ecommerceOrderNo={CART_NO}`, `ecommerceOrderDate` 14자리인지로 확인한다.
- 페이지가 EUC-KR 이라 bsk VOM/eval 문자열이 깨질 수 있다. 한글 판독이 필요하면 eval 에서 `encodeURIComponent(...)` 로 받아 디코드한다.
