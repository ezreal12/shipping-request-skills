---
name: joypost-request-review
description: 조이포스트(joypost.co.kr) 배송대행 신청서를 제출한 뒤 E10 목록·신청서정보 팝업·수정 화면으로 다시 검토하고 체크리스트로 확인해 보고하는 스킬. "조이포스트 신청서 검토", "조이포스트 제출 후 확인", "joypost request review", "조이포스트 배송신청 내역 확인" 같은 말에 사용한다.
---

# 조이포스트 제출 후 검토·보고

이 스킬은 제출한 배송대행 신청서를 다시 읽어 확인하고, 체크리스트를 통과한 뒤 보고하는 역할이다.
공통 규칙·사이트 지도·bsk 메모는 `joypost-shipping-request` 스킬을 따른다.
결제대기에서 일회용 인증번호를 입력해야 하면 `joypost-customs-otp` 스킬을 로드한다.

## 제출 후 검토

- 배송신청 내역(`E10`)에 새 신청서번호(`J...`)와 아이템번호가 보이는지 확인한다.
- `신청서정보` 팝업에서 `신고금액합계`·`부가서비스`·`제거옵션` 을 확인한다.
- `수정` 화면(`/agency/modify/codeNo/{codeNo}`)에서 저장된 상품 필드·카테고리·이미지(`thumbnailFilePath`)를 확인한다.
- [references/review-checklist.md](references/review-checklist.md) 를 한 항목씩 확인한다.
- 노데이타 목록을 새로고침한다. 접수 직후에는 `매칭대기` 로 남을 수 있다.
- `결제대기` 탭에서 새 신청서에 `[일회용 인증번호 입력]` 이 남아 있는지 확인한다. 남아 있으면 팝업(개인통관고유부호 → `[유효성검사]` → `[발급하기]` → 이메일 인증번호 → `[저장하기]`)으로 처리하고 다시 확인한다. (상세 절차: `joypost-customs-otp`)
- **보고하기 전에 모든 신청서를 다시 검토한다.** 문제가 있으면 고치고 다시 확인한다. 고칠 수 없는 문제는 숨기지 말고 보고한다.

## 보고

- 표로 보고한다: 신청서번호, 아이템번호, 주문번호, 트래킹번호, 상품 수, JPY, 전자상거래(OTP), 판정.
- 전자상거래(OTP) 값: `등록 완료` / `자동 입력` / `미등록(결제대기)`.
- 보류 건과 사용자가 정해야 할 것(예: 현지 배송비 합산 여부)을 따로 적는다.

## 상세 문서

- 제출 후 재검토 체크리스트(B) + 보고 형식(C) + 검토 관련 실패 메모: [references/review-checklist.md](references/review-checklist.md)
- 검토 상세 절차: [references/review-details.md](references/review-details.md)
- 공통 사이트 지도·화면 구조(신청서정보 팝업·수정 화면·E10): [../joypost-shipping-request/references/site-map-details.md](../joypost-shipping-request/references/site-map-details.md)
- 공통 bsk 메모: [../joypost-shipping-request/references/bsk-notes.md](../joypost-shipping-request/references/bsk-notes.md)

## 흔한 실패와 예방

- **접수 직후 `매칭대기`** → 접수 직후 노데이터 목록 상태는 `매칭대기` 로 남을 수 있다. 신청 성공 여부는 `E10` 목록의 신청서번호로 판단한다.
- **버튼 유무로 OTP 완료 판단** → `[일회용 인증번호 입력]` 버튼은 저장 후에도 남는다. 완료는 팝업 재오픈 값으로 확인한다.
- **문서에 개인정보** → 커밋 전에 저장소 루트의 `scripts/scan-pii.ps1` 로 저장소를 훑는다.
