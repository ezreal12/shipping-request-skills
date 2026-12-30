---
name: joypost-shipping-request
description: 조이포스트(joypost.co.kr) 배송대행 신청 작업의 입구·공통 스킬. 조이포스트 작업을 역할별 스킬(주문 매칭, 신청서 작성, 전자상거래 정보·일회용 인증번호 입력, 제출 후 검토)로 안내하고 공통 규칙·사이트 지도·공지·bsk 메모를 제공한다. 사용자가 "조이포스트 배송대행 신청서 작성", "조이포스트 노데이터 처리", "joypost shipping request", "조이포스트 배송대행 요청서 써줘", "조이포스트 미신청 택배", "노데이터 트래킹번호로 신청서 작성", "조이포스트 일회용 인증번호 입력" 같은 말을 하면 이 스킬을 먼저 읽는다. bsk(browser-skill) 브라우저 자동화 CLI를 사용한다.
---

# 조이포스트 배송대행 신청 — 입구·공통

조이포스트(joypost.co.kr) "노데이타" 목록은 배송센터에 도착했지만 아직 어떤 주문인지 매칭되지 않은 택배다.
이 스킬은 조이포스트 작업의 공통 입구다. 업무에 맞는 역할별 스킬을 `skill` 도구로 불러 따른다.

## 역할별 스킬 (1역할 1스킬)

| 순서 | 역할 | 스킬 | 하는 일 |
|---|---|---|---|
| 1 | 후보 조사·매칭 | `joypost-order-matching` | 노데이타 목록의 트래킹번호로 쇼핑몰 주문을 찾고, 배송신청 내역과 중복 대조해 후보 표를 만들고 사용자 승인을 받는다 |
| 2 | 신청서 작성·제출 | `joypost-application-write` | 신청서의 상품 행(판매업체명 포함)·품목분류·이미지·비용을 채우고 `다음으로`→수령지→`신청하기`로 제출한다 |
| 3 | 전자상거래 정보·일회용 인증번호 | `joypost-customs-otp` | 2026-12-29 공지의 `판매업체명`·전자상거래 정보·일회용 인증번호를 입력한다(신규 작성 중 + 결제대기 기존 신청서) |
| 4 | 제출 후 검토·보고 | `joypost-request-review` | E10·신청서정보·수정 화면을 다시 확인하고 체크리스트로 검토한 뒤 보고한다 |

- 작업이 여러 단계면 1→2→3→4 순서로 해당 역할 스킬을 로드한다. 단독 작업(예: 기존 신청서 일회용 인증번호 입력)은 해당 역할 스킬만 로드한다.
- 각 역할 스킬의 SKILL.md 와 references 에 그 역할의 절차·selector·체크리스트가 있다.

## 공통 규칙 (모든 역할에 적용)

1. **확인한 값만 쓴다.**
   - 트래킹번호는 노데이타 목록, 주문번호·상품·단가·수량·사이즈·이미지·판매업체명·주문일시는 쇼핑몰 주문/상품 페이지에서 확인한 값만 쓴다.
   - 쇼핑몰 주문을 못 찾으면 추측하지 말고 그 건을 보류하고 사용자에게 알린다.
2. **제출 전에 사용자 승인을 받는다.**
   - 후보 표(트래킹·주문번호·상품·단가·수량·품목·비용·판매업체명·주문일시)를 사용자에게 보여주고 승인받은 뒤 `신청하기`를 누른다. (AGENTS.md)
   - 승인과 함께 제출 중 이메일로 오는 일회용 인증번호를 알려달라고 요청한다. (자동 입력될 수도 있다)
3. **보고하기 전에 모든 신청서를 다시 검토한다.**
   - 배송신청 내역·신청서정보·수정 화면을 다시 읽고 `joypost-request-review` 의 체크리스트를 한 항목씩 확인한다.
   - 문제가 있으면 고치고 다시 확인한다. 고칠 수 없는 문제는 숨기지 말고 보고한다.
4. **개인정보는 문서로 남기거나 git 커밋하지 않는다.** (공개 저장소 전제)
   - 수취인 이름, 전화번호, 주소, 개인통관부호, 일회용 인증번호, 사서함번호, 실제 트래킹·주문번호, 주문자명을 스킬 문서·예시·보고·커밋(스테이징 포함)에 넣지 않는다. 자리표시자(`{TRACKING_NO}`, `{ORDER_NO}`, `{NODATA_CODE}`, `{OTP}`, `{CART_NO}`, `{SELLER_NAME}`)만 쓴다.
   - 화면에서 본 개인정보는 출력·저장하지 않는다.

역할별 규칙(구매비용은 실제 결제액, 이미지 등록, 판매업체명·전자상거래 정보 등)은 각 역할 스킬에 있다.

## 공통 사이트

| # | 사이트 | URL |
|---|---|---|
| 1 | 조이포스트 노데이타 목록 | `https://joypost.co.kr/mypage/nodata-list` |
| 2 | 조이포스트 배송신청 내역 | `https://joypost.co.kr/mypage/index/status/E10` |
| 3 | 조이포스트 배송대행 신청 게이트 | `https://joypost.co.kr/agency/gate` |
| 4 | 조이포스트 신청서 작성(노데이터) | `https://joypost.co.kr/agency/write/nodataNo/{NODATA_CODE}` |
| 5 | 주문 쇼핑몰 주문내역 | 주문한 쇼핑몰의 마이페이지 (예: StarFolio `https://shop.starfolio.co.jp/mypage`) |
| 6 | 일회용 인증번호 입력(팝업) | `https://joypost.co.kr/agency/customs-otp-number/cart/{CART_NO}/popup/1` |
| 7 | 전자상거래 정보 공지 | `https://joypost.co.kr/article/view/code/notice/codeNo/171608` |

- 화면 구조·상세 selector: [references/site-map-details.md](references/site-map-details.md)
- bsk 운용 메모(대화상자 처리·한글 인코딩·탭 관리): [references/bsk-notes.md](references/bsk-notes.md)

## 전자상거래 정보 · 일회용 인증번호 (2026-12-29 공지)

조이포스트 공지 「전자상거래 정보 및 일회용 인증번호 입력 안내」(2026-12-29, `https://joypost.co.kr/article/view/code/notice/codeNo/171608`)로 `판매업체명`, `전자상거래여부`, `일회용 인증번호` 등이 추가됐다.
공지 이미지: [references/notices/2026-12-29-electronic-commerce-otp.png](references/notices/2026-12-29-electronic-commerce-otp.png).
절차·필드·실측 selector 는 `joypost-customs-otp` 스킬에 있다. 신청서 작성 중에는 그 스킬을 함께 로드한다.

## 사용 도구

- `bsk`(browser-skill CLI)로 이미 로그인된 Chrome 탭을 제어한다.
- 공통 상세: [references/site-map-details.md](references/site-map-details.md), [references/bsk-notes.md](references/bsk-notes.md)
- 개인정보 패턴 검사: `scripts/scan-pii.ps1`
- 역할별 문서는 각 스킬 폴더에 있다: `joypost-order-matching`, `joypost-application-write`, `joypost-customs-otp`, `joypost-request-review`.

## placeholder 예시

```
트래킹번호: {TRACKING_NO}
주문번호:   {ORDER_NO}
노데이터:   {NODATA_CODE}
신청서번호: J{CODE_NO}
일회용 인증번호: {OTP}
판매업체명: {SELLER_NAME}
```

실제 값은 화면에서만 읽고 문서에 적지 않는다.
