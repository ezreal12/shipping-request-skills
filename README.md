# shipping-request-skills

배송대행지(직싸 · 조이포스트) 배송대행 신청서 작성·검토를 위한 OpenCode 스킬 모음입니다.
각 스킬은 이미 로그인된 Chrome을 [`bsk`](https://www.npmjs.com/package/browser-skill) (browser-skill) CLI로 제어합니다.

이 저장소의 루트가 곧 프로젝트의 `<project>/.opencode/skills/` 디렉터리입니다. OpenCode v1은 `.opencode/skills/<name>/SKILL.md` 를 자동으로 찾습니다.

## 스킬 구성

| 스킬 폴더 | 대상 | 역할 |
|---|---|---|
| `jikssa-shipping-request` | 직싸 (jikssa.com) | 미등록 운송장·주문 대조 → 배송대행 신청서 작성·제출·검토 (단일 스킬) |
| `joypost-shipping-request` | 조이포스트 (joypost.co.kr) | 조이포스트 팩의 진입·공통 스킬 (규칙, 사이트 지도, bsk 메모, 공지 요약) |
| `joypost-order-matching` | 조이포스트 | 노데이타 목록·쇼핑몰 주문 조사 → 후보 확정 |
| `joypost-application-write` | 조이포스트 | 신청서 작성·제출 (상품 행, 품목분류, 이미지, 비용, 옵션) |
| `joypost-customs-otp` | 조이포스트 | 전자상거래 정보·일회용 인증번호 (신규 작성 + 결제대기 팝업) |
| `joypost-request-review` | 조이포스트 | 제출 후 검토(E10·신청서정보·수정 화면)와 보고 |

- 직싸는 스킬 1개(`jikssa-shipping-request`)로 동작합니다.
- 조이포스트는 1역할 1스킬로 나눈 팩입니다. 진입점은 `joypost-shipping-request` 이며, 작업에 맞는 역할 스킬을 함께 로드합니다.
- 스킬 문서가 상대 경로(`../joypost-shipping-request/...`)로 서로를 링크하므로 `joypost-*` 폴더들은 같은 부모(`.opencode/skills/`) 아래에 함께 있어야 합니다.

## 저장소 구조

```text
.opencode/skills/                          # 이 저장소의 루트 (git 저장소)
├── README.md
├── LICENSE
├── .gitignore
├── scripts/
│   └── scan-pii.ps1                       # 개인정보 패턴 검사 (커밋 전)
├── jikssa-shipping-request/
│   ├── SKILL.md
│   └── references/
│       ├── workflow-details.md
│       └── review-checklist.md
├── joypost-shipping-request/
│   ├── SKILL.md
│   └── references/
│       ├── site-map-details.md
│       ├── bsk-notes.md
│       └── notices/2026-12-29-electronic-commerce-otp.png
├── joypost-order-matching/
│   ├── SKILL.md
│   └── references/{matching-details.md, matching-checklist.md}
├── joypost-application-write/
│   ├── SKILL.md
│   └── references/{application-details.md, submit-checklist.md}
├── joypost-customs-otp/
│   ├── SKILL.md
│   └── references/{customs-otp-details.md, otp-checklist.md}
└── joypost-request-review/
    ├── SKILL.md
    └── references/{review-details.md, review-checklist.md}
```

## 설치

**프로젝트 스코프 전용**입니다. 전역(`~/.config/opencode/skills`, `~/.claude/skills`)에 두지 않습니다.

- 새 프로젝트에 클론:

  ```powershell
  git clone https://github.com/ezreal12/shipping-request-skills.git .opencode/skills
  ```

- 이미 `.opencode/skills/` 가 있는 프로젝트: 임시 폴더에 클론한 뒤 스킬 폴더들을 복사한다.

  ```powershell
  git clone https://github.com/ezreal12/shipping-request-skills.git <temp>
  Copy-Item <temp>\* .opencode\skills\ -Recurse
  ```

- `.opencode/skills/` 자체를 이 저장소로 관리하는 경우: `git -C .opencode/skills pull`

## 직싸 워크플로가 확인하는 것

1. 타오바오 주문 목록 — `https://buyertrade.taobao.com/trade/itemlist/list_bought_items.htm`
2. 직싸 해외 운송장 미등록 목록 — `https://www.jikssa.com/mp_not_request_order.html`
3. 직싸 배송대행 신청 내역 — `https://www.jikssa.com/mp_check.html?state=all`

- 신청 대상: (a) 미등록 목록의 미등록 행, (b) 배송중·배송완료 상태인데 신청 내역에 없는 타오바오 주문. 배송 전 주문·운송장 없는 주문·환불·补邮费 주문은 제외.
- 작성 전에 기존 모든 신청서의 상세를 읽어 중국 운송장·중국 주문번호 집합을 만들고, 후보가 겹치면 건너뛴다.
- 신청서 제출 URL: `https://www.jikssa.com/application_20220801.html`

자세한 절차는 `jikssa-shipping-request/SKILL.md` 참고.

## 조이포스트 워크플로가 확인하는 것

1. 노데이타 목록 — `https://joypost.co.kr/mypage/nodata-list` (`joypost-order-matching`)
2. 배송신청 내역 — `https://joypost.co.kr/mypage/index/status/E10` (`joypost-order-matching`, `joypost-request-review`)
3. 배송신청 게이트 — `https://joypost.co.kr/agency/gate` (`joypost-application-write`)
4. 주문 쇼핑몰의 주문 내역 — 노데이타 행의 일본 운송장 번호를 힌트로 찾는다 (`joypost-order-matching`)
5. 일회용 인증번호 입력 팝업 — `https://joypost.co.kr/agency/customs-otp-number/cart/{CART_NO}/popup/1` (`joypost-customs-otp`)

- 신청 대상: `매칭대기` 상태이면서 운송장 번호가 쇼핑몰 주문과 일치하는 노데이타 행.
- 신청서는 노데이타 행 링크 `/agency/write/nodataNo/{NODATA_CODE}` 로 연다(운송장 번호가 미리 채워짐).
- 제출 후 E10 목록·신청서정보 팝업·수정 화면으로 다시 확인한다.
- 2026-12-29 공지 「전자상거래 정보 및 일회용 인증번호 입력 안내」(`https://joypost.co.kr/article/view/code/notice/codeNo/171608`, 이미지 `joypost-shipping-request/references/notices/2026-12-29-electronic-commerce-otp.png`)로 추가된 `판매업체명`·전자상거래 정보·일회용 인증번호는 `joypost-application-write` 와 `joypost-customs-otp` 가 처리한다.

## 스킬에 내장된 하드 룰

1. **확인한 값만 쓴다** — 운송장 번호는 노데이타 행(또는 직싸 미등록 행)에서, 주문번호·상품·가격·수량·사이즈·판매업체명·주문일시·이미지는 쇼핑몰 주문/상품 페이지에서 확인한다. 추측하지 않는다.
2. **제출 전에 사용자 승인** — 후보 표와 비용을 보여주고 승인을 받은 뒤 신청서를 제출한다.
3. **보고 전에 전부 재검토** — 제출한 모든 신청서를 다시 확인하고, 문제가 있으면 고치거나 보고한다.
4. **개인정보를 남기지 않는다** — 수령인·전화·주소·개인통관부호·일회용 인증번호·주문자명·사서함번호·실제 운송장/주문번호를 파일·로그·답변·커밋에 남기지 않는다.
5. **중복 신청 금지** — 기존 신청 내역과 운송장 번호·주문번호를 비교한다.
6. **전자상거래 정보·일회용 인증번호** — 상품 행마다 `판매업체명` 이 필요하고, 제출 전 전자상거래 정보 섹션(`전자상거래여부=예`, `주문자명`, `일회용 인증번호`)을 채워야 한다. 인증번호는 사용자 이메일로만 가며 에이전트가 추측/기록하지 않는다. 제출 후 `결제대기` 건은 `[일회용 인증번호 입력]` 팝업으로 처리한다.

## 개인정보 / 보안

- 저장소의 모든 예시는 자리표시자(`{TRACKING_NO}`, `{ORDER_NO}`, `{OID}`, `{NODATA_CODE}`, `{CODE_NO}`, `{CART_NO}`, `{OTP}`, `{SELLER_NAME}`)만 쓴다.
- 커밋 전에 저장소 루트에서 검사한다:

  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File scripts/scan-pii.ps1
  ```

  전화번호·개인통관부호·사서함번호(JS/JOY) 패턴을 검사한다.
- 브라우저 스냅샷, 스크린샷, `.env`, HTML 저장본을 커밋하지 않는다.

## 사용 예

에이전트에게 이렇게 요청한다.

- 직싸: "직싸 배송대행 신청서 작성해줘", "미등록 운송장 처리해줘"
- 조이포스트: "조이포스트 배송대행 신청서 작성해줘", "조이포스트 노데이터 처리해줘", "조이포스트 결제대기 인증번호 입력해줘"

에이전트가 해당 `SKILL.md` 를 로드하고 절차를 따른다.

## License

MIT — [LICENSE](LICENSE)
