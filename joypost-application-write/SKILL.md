---
name: joypost-application-write
description: 조이포스트(joypost.co.kr) 배송대행 신청서를 작성·제출하는 스킬. 노데이터 행에서 신청서를 열어 상품 행(주문번호·영문상품명·수량·단가·상품URL·판매업체명·품목분류·사이즈·옵션·브랜드·이미지)과 비용을 입력하고 전자상거래 정보 입력 후 신청하기로 제출한다. "조이포스트 신청서 작성", "조이포스트 배송대행 신청서 제출", "joypost application write", "조이포스트 신청하기" 같은 말에 사용한다.
---

# 조이포스트 신청서 작성·제출

이 스킬은 노데이타 행에서 조이포스트 배송대행 신청서를 열어 상품 행과 비용을 채우고, 전자상거래 정보 입력 후 `신청하기` 로 제출하는 역할이다.
공통 규칙·사이트 지도·bsk 메모는 `joypost-shipping-request` 스킬을 따른다. 전자상거래 정보·일회용 인증번호의 상세 절차는 `joypost-customs-otp` 스킬을 함께 로드한다.

## 신청서 열기

- 노데이타 행의 `신청서 작성` 링크로 연다: `/agency/write/nodataNo/{N}`. (트래킹번호·운송사가 미리 채워진다.)
- 게이트(`/agency/gate`)에서 시작하려면: 동의 체크박스 체크 → 지역 라디오(일본=600, 뉴저지=100, 델라웨어=110, 중국=500, 독일=400, 영국=200) → `신청서 작성하기`.

## 상품 행 (`ul#goods > li`)

- 상품 행(`ul#goods > li`)마다: 주문번호, 영문상품명, 수량, 단가(JPY), 상품URL, 판매업체명, 품목분류(1차→2차), 사이즈, 옵션/색상, 브랜드, 이미지 등록.
- 상품이 2개 이상이면 `상품추가`(`addGoods()`)로 행을 늘리고 같은 방식으로 채운다.
- **판매업체명**: 상품 행마다 실제 구매한 쇼핑몰명을 넣는다(예: `애니메이트`). 미기재 시 신청할 수 없다.
- 상품명은 영문으로, 단가는 상품 1개당 가격으로 작성한다.

## 비용

- `Sales Tax`(보통 0), `Shipping (현지 배송비)`, `Discount`(보통 0) → `총 구매비용` 확인.
- **구매비용은 실제 결제액과 맞춘다.** `Sales Tax`, `Shipping (현지 배송비)`, `Discount` 를 입력하면 등록 시 상품 단가에 자동 반영된다. 예: 상품 2,580 + 현지 배송비 800 = 총 구매비용 3,380 → 저장 단가 합계 3,380.

## 이미지

- **이미지를 등록해야 상세검수가 진행된다.** 상품별 이미지 URL 을 `이미지등록` 팝업의 `이미지 링크 등록` 으로 넣는다.

## 전자상거래 정보 입력 (2026-12-29 공지)

- `전자상거래여부=예`(기본값 N이므로 선택 필요), `주문자명`(비우면 수취인명 처리)을 확인하고 `[발급하기]` → 사용자에게 메일로 받은 `일회용 인증번호`를 받아 입력한다.
- 직접 입력이면 `주문완료일시(YYYYMMDDHHMMSS)`·`주문번호`를 넣는다(주문번호는 비어 있어도 신청 가능). 자동 입력이면 재발급하지 않는다.
- `해외판매자부호`/`해외판매자상호`는 둘 중 하나, `구매대행업자 정보`는 해당 시에만 입력한다.
- 자세한 필드·selector·Gmail 최신 메시지 확인·실패 처리는 `joypost-customs-otp` 스킬과 그 `references/customs-otp-details.md` 를 따른다.

## 제출

- `다음으로` → 수령지 정보(수취인·개인통관부호·연락처·주소는 회원정보로 미리 채워짐) 확인 → `신청하기`.
- `confirm("신청하시겠습니까?")` → 수락 → `alert("신청이 정상적으로 접수되었습니다.")` → 수락 → 마이페이지로 이동.
- **제출 전에 사용자 승인을 받는다.** 후보 표를 승인받은 뒤 `신청하기`를 누른다. (AGENTS.md)
- 제출 전 [references/submit-checklist.md](references/submit-checklist.md) 를 한 항목씩 확인한다. (A15~A17 전자상거래/OTP 항목은 `joypost-customs-otp/references/otp-checklist.md` 도 함께 확인한다.)

## 상세 문서

- 필드·selector·품목분류·이미지 등록 JS·비용·옵션·`다음으로` 검증·수령지·제출: [references/application-details.md](references/application-details.md)
- 제출 전 셀프 체크리스트: [references/submit-checklist.md](references/submit-checklist.md)
- 공통 사이트 지도·화면 구조: [../joypost-shipping-request/references/site-map-details.md](../joypost-shipping-request/references/site-map-details.md)
- 공통 bsk 메모(대화상자 처리 포함): [../joypost-shipping-request/references/bsk-notes.md](../joypost-shipping-request/references/bsk-notes.md)

## 흔한 실패와 예방

- **주문번호 누락** → `주문번호` 는 행마다 필수다. 쇼핑몰 주문번호를 넣는다.
- **판매업체명 누락** → 상품 행마다 실제 구매 쇼핑몰명을 넣는다. 비우면 신청이 막힌다.
- **카테고리 2차 누락** → 1차(`select.category`)를 고르면 AJAX 로 2차(`select.category2`)가 생긴다. 로드될 때까지 기다린 뒤 고른다.
- **이미지 미등록** → `이미지등록` → `이미지 링크 등록` 에 상품 이미지 URL 을 넣고 저장한다. 상품별로 다른 이미지가 들어가야 한다.
- **현지 배송비 누락** → 총 구매비용이 결제액과 다르면 `Shipping` 을 확인한다.
- **confirm/alert 미처리** → `bsk dialog status` → `bsk dialog accept <id>`. 클릭 명령은 dialog 대기로 오류가 날 수 있다. 다시 클릭하지 말고 dialog 를 처리한 뒤 `bsk operation await <operation-id>` 로 결과를 받는다.
- **인증번호를 입력하지 않고 신청** → `[발급하기]`만으로는 완료가 아니다. 메일 인증번호를 입력해야 한다. 자동 입력이면 재발급하지 않는다.
- **게이트에서 트래킹번호가 비어 있음** → 게이트(`/agency/gate`)에서 신청서를 열면 트래킹번호가 비어 있다. 노데이터 행의 `신청서 작성` 링크로 열면 미리 채워진다.
