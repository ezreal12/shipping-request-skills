# 조이포스트 사이트 지도 · 화면 구조 (공통)

예시의 `{TRACKING_NO}`, `{ORDER_NO}`, `{NODATA_CODE}`, `{CODE_NO}`, `{CART_NO}`, `{OTP}`, `{SELLER_NAME}` 는 자리표시자다. 실제 값을 문서에 적지 않는다.

## 1. 사이트 지도

| 용도 | URL |
|---|---|
| 마이페이지 | `https://joypost.co.kr/mypage/index` |
| 노데이타 목록 | `https://joypost.co.kr/mypage/nodata-list` |
| 노데이타 상세(팝업) | `https://joypost.co.kr/mypage/nodata-view/codeNo/{NODATA_CODE}/popup/1` |
| 배송신청 내역 | `https://joypost.co.kr/mypage/index/status/E10` |
| 신청서정보(팝업) | `https://joypost.co.kr/mypage/agency-view/agency/600/status/E10/codeNo/{CODE_NO}/popup/1/targetUrl/{BASE64}` |
| 신청서 수정 | `https://joypost.co.kr/agency/modify/codeNo/{CODE_NO}` |
| 배송대행 신청 게이트 | `https://joypost.co.kr/agency/gate` |
| 신청서 작성(노데이터) | `https://joypost.co.kr/agency/write/nodataNo/{NODATA_CODE}` |
| 제출 후 | `https://joypost.co.kr/agency/write-ok` → `/mypage/index` |
| 마이페이지 결제대기 탭 | `/mypage/index` 의 `결제대기` 탭 (URL·selector 는 실측 필요) |
| 일회용 인증번호 입력(팝업) | `https://joypost.co.kr/agency/customs-otp-number/cart/{CART_NO}/popup/1` |
| 전자상거래 정보 공지 | `https://joypost.co.kr/article/view/code/notice/codeNo/171608` |

### 노데이타 목록 (`/mypage/nodata-list`)

- 표 열: 체크박스(`value` = codeNo), `상태`, `아이템번호`, `노데이터 정보`, `상세정보` / `신청서 작성`.
- `노데이터 정보` 형식: `센터 : 일본 트래킹넘버 : {TRACKING_NO} 주문번호 : - 등록일 : YYYY-MM-DD HH:mm`
- 행 상태는 보통 `매칭대기`.
- 링크:
  - `상세정보` → `/mypage/nodata-view/codeNo/{N}/popup/1`
  - `신청서 작성` → `/agency/write/nodataNo/{N}` (트래킹번호가 미리 채워진다)
- 상세 팝업은 `센터 / 트래킹넘버 / 주문번호 / 메모 / 등록일` 만 보여준다.
- 페이지가 여럿이면 페이지네이션 링크(`처음/끝`)를 확인한다.

### 배송신청 내역 (`/mypage/index/status/E10`)

- 검색 select: `주문번호`, `고객사주문번호`, `트래킹넘버`, `상품명`, `신청서번호`, `아이템번호`, `사서함`, `수취인명`, `수취인주소`, `수취인연락처`.
- 신청서마다 표 1개:
  - 헤더: `신청서번호 : J{CODE_NO} ...` + 링크 `신청서정보`, `문의`, `수정`, `합배송`, `출고보류`.
  - 행: `구매 아이템번호 : N` / `배송 아이템번호 : N`, 상품명, `주문번호: ...`, `트래킹넘버: [야마토] {TRACKING_NO}`, `브랜드/셀러`, `색상`, `사이즈`, `신청일 : MM-DD / 수량 : N 단가 : X,XXX JPY`.
- 신청서 1개에 상품 행이 여러 개일 수 있다(예: 같은 주문번호의 상품 2개).

### 신청서정보 팝업

- 목록의 `신청서정보` 링크 `href` 를 그대로 fetch 해서 텍스트를 읽는다.
- 표시 항목: `신청서 번호`, `신고금액합계`, `제거옵션`, `부가서비스`, `입고담당자요청메세지`, `수령지 정보`(수취인명·개인통관부호·연락처·주소·택배사요청메세지).
- `신고금액합계` 는 저장된 상품 단가 합계다(현지 배송비가 단가에 반영된 뒤의 값).

### 신청서 수정 화면 (`/agency/modify/codeNo/{CODE_NO}`)

- `#form2 ul#goods > li` 각 행에 저장된 필드값이 들어 있다.
- hidden: `input.category`, `input.category2`, `input.thumbnailFilePath`, `input.codeNo`.
- 텍스트: `input.orderNo`, `input.goodsName`, `input.seller`, `input.color`, `input.size`, `input.quantity`, `input.price`, `input.url`, `input.trackingNo`.
- select: `select.localDeliveryCode`.
- 신청서정보 팝업에는 상품 상세가 없으므로, 상품 저장값 검증은 이 수정 화면이나 E10 목록으로 한다.
