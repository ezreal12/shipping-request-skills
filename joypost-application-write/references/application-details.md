# 신청서 작성 상세 (`/agency/write/nodataNo/{N}`)

노데이타 행의 `신청서 작성` 링크로 연다. 트래킹번호(`input.trackingNo`)와 운송사(`select.localDeliveryCode`)가 미리 채워진다.
게이트(`/agency/gate`)에서 시작하려면: 동의 체크박스 체크 → 지역 라디오(일본=600, 뉴저지=100, 델라웨어=110, 중국=500, 독일=400, 영국=200) → `신청서 작성하기`.

판매업체명·전자상거래 정보·일회용 인증번호(2026-12-29 공지)의 상세는 `joypost-customs-otp` 스킬의 `references/customs-otp-details.md` 에 있다.

## 상품 행 (`ul#goods > li`) 필드

| 의미 | 선택자 | 비고 |
|---|---|---|
| 주문번호 | `input.orderNo` | 필수 |
| 브랜드 | `input.seller` | 선택 |
| 옵션/색상 | `input.color` | 선택 |
| 사이즈 | `input.size` | 선택 |
| 수량 | `input.quantity` | 필수, 양의 정수 |
| 단가(JPY) | `input.price` | 필수, 0 초과 |
| 영문상품명 | `input.goodsName` | 필수 |
| 상품URL | `input.url` | 필수 |
| 판매업체명 | (selector 실측 필요) | 필수. 상품URL 옆 칸. 실제 구매 쇼핑몰명(예: 애니메이트). 미기재 시 신청 불가 |
| 송장번호 | `input.trackingNo` | 노데이터 진입 시 미리 채워짐 |
| 운송사 | `select.localDeliveryCode` | `jpyamato` 야마토, `jpsagawa` 사가와, `jpepost` 우체국(유팍), `jpscatch` 스케치, `jppickgo` 픽고, `jpetc` 기타 |
| 품목분류 1차 | `select.category` | 아래 참고 |
| 품목분류 2차 | `select.category2` | 1차 선택 후 AJAX 로 생성 |
| 이미지 경로 | `input.thumbnailFilePath` (hidden) | 이미지 등록 성공 시 채워짐 |
| 카테고리 hidden | `input.category`, `input.category2` | 저장 값 |

- 행 추가: `상품추가` 링크(`addGoods()`). 빈 행이 추가된다.
- 행 복사/삭제: `복사`, `삭제` 링크.
- 조회 버튼: `input.globalTracking`("조회").

### 품목분류 (1차 → 2차)

`select.category` 의 onchange `changeAgencyCategory(this, false)` 가 `/tool/agencyCategory.php?category={1차}` 를 호출해 `select.category2` 를 만든다.
fetch 로 직접 볼 때는 `X-Requested-With: XMLHttpRequest` 헤더가 필요하다(없으면 빈 응답).

- 1차 예: `204` 케릭터굿즈 및 기타잡화, `3` 패션/의류/잡화, `29` 유아용품, `39` 레저/스포츠 용품, `62` 전자제품, `83` 컴퓨터관련, `92` 영상/음향, `100` 도서/CD/출판물, `108` 바디케어/목욕용품/화장품, `122` 의약품/측정기, `129` 악기류, `132` 예술품/수집품, `140` 담배/흡연용품, `145` 식품/음식/음료, `158` 건강보조식품/비타민, `163` 침구류/커튼, `170` 장난감/완구류, `177` 주방용품, `184` 애완용품, `188` 자동차/자동차용품, `194` 공구/가구/소품/캔들, `206` 무기류, `231` 식물
- `204` 하위 예: `205` 아크릴스탠드, `215` 키홀더, `217` 뱃지, `216` 스트랩, `209` 스티커, `210` 브로마이드, `263` 포스터, `211` 타페스트리, `257` 색지, `222` 사진, `258` 카드종류, `225` 종이 인쇄물, `212` 클리어파일, `298` 캔버스 보드, `213` 쿠션커버, `241` 마우스패드, `293` 책상 매트 / 플레이 매트, `220` 펜 잉크, `223` 펜, `295` 머그컵, `226` 부채, `228` 사포, `230` 마스킹 테이프, `265` 카드 슬리브, `267` 페이퍼 나이프, `275` 지우개, `276` 스탬프, `279` 활,화살, `280` 포장지, `285` 자석-중국불가, `299` 물감, `301` 플라스틱 제품 및 기타 재료, `302` 뜨개실/자수용실
- 1차를 바꾸면 2차는 초기화된다. `change` 이벤트를 보내고, `select.category2` 옵션이 생길 때까지 기다린 뒤 고른다.

### 이미지 등록

- 행의 `a[title="이미지등록"]` 클릭 → fancybox iframe `/agency/image/index/{ROW_INDEX}/popup/1` (`ROW_INDEX` = `ul#goods > li` 의 0-based 인덱스).
- 팝업 안: 라디오 `#type1`(`이미지 링크 등록`, 기본 선택), `#url` 텍스트 입력, `form#form_agency_image` → `POST /agency/image-ok` (multipart).
- 저장 성공 시 부모 페이지의 해당 `input.thumbnailFilePath` 가 URL 로 채워지고 팝업이 닫힌다.
- 검증: 등록 후 `input.thumbnailFilePath` 가 비어 있지 않은지 확인한다.

예시 JS (한 행 이미지 등록):

```js
(async () => {
  const li = document.querySelectorAll('ul#goods > li')[0];
  li.querySelector('a[title="이미지등록"]').click();
  let f = null;
  for (let k = 0; k < 30 && !f; k++) {
    await new Promise(r => setTimeout(r, 200));
    f = document.querySelector('iframe.fancybox-iframe');
  }
  const doc = f.contentDocument;
  doc.querySelector('#url').value = '{IMAGE_URL}';
  doc.querySelector('#type1').checked = true;
  doc.querySelector('#form_agency_image input[type=submit]').click();
  for (let k = 0; k < 40; k++) {
    await new Promise(r => setTimeout(r, 250));
    if (li.querySelector('input.thumbnailFilePath').value) break;
    if (!document.querySelector('iframe.fancybox-iframe')) break;
  }
  return li.querySelector('input.thumbnailFilePath').value;
})()
```

### 비용 필드

| 필드 | 선택자 |
|---|---|
| 현지 세금 | `input[name=salesTax]` |
| 현지 배송비 | `input[name=shipping]` |
| 할인 | `input[name=discount]` |

- 화면 표시: `= 총 구매비용 ¥N`.
- "구매비용은 세관에 신고되는 상품가격이기 때문에 고객님께서 결제하신 금액과 일치 해야 합니다."
- "현지 세금, 현지 배송비, 할인 금액을 입력하는 경우 등록시에 상품단가에 자동적으로 반영되어 단가변동이 일어납니다."
- 실측: 단가 1,980 + 600, `Shipping` 800 입력 → 제출 후 저장 단가 2,593 + 787 = 3,380. (결제 합계와 일치)

### 옵션 / 부가서비스 선택자

| id | 의미 | 기본 |
|---|---|---|
| `isOption5` | 자동결제 | 꺼짐 |
| `boxOption_untouch_box` | 배송 온 그대로 포장 | 꺼짐 |
| `boxOption_delivery_box_remove` | 겉박스제거 | 꺼짐 |
| `boxOption_shoes_box_remove` | 모든 박스 제거 | 꺼짐 |
| `isOption3` | 안심보험 (물품가액 4%, 최소 $5) | 꺼짐 |
| `isOption4_1` / `isOption4_3` | 기본검수 / 정밀검수(아이템 당 ¥300) | 기본검수 선택 |
| `isOption` | 포장보완 (신청서 당 ¥300) | 꺼짐 |
| `isOption8` | 사진촬영 (아이템 당 ¥100) | 꺼짐 |
| `isOption7` | 사업자통관 | 꺼짐 |
| `message` | 입고담당자 요청메세지 | 빈 값 |

- "일본은 모든 제거 옵션이 적용되지 않습니다."
- "일본 신청서 작성 시 샘플,사은품은 최소 100엔으로 작성해 주셔야 하며 본상품가에서 100엔 차감해서 진행하시면 됩니다."
- "일본의 경우 향수는 해운으로만 진행 가능하며, 반드시 상품명 맨 뒤에 용량을 기재해 주셔야 합니다."
- "이미지 등록시에만 상세 검수가 진행 됩니다." / "상품검수를 위해서 이미지, 색상, 사이즈 등 상세정보를 입력해주세요. (이미지 미등록 시 상세검수 및 보상불가)"
- "샘플, 사은품, 기프트 카드도 신청서에 기재해 주셔야 합니다. (단 본품 패키지에 동봉시 별도 기재하지 않아도 됩니다.)"

### `다음으로` 검증 (`checkFormStep2` → `setGoodsData`)

`a.form_step2` 클릭 → 행별 검사. 실패 메시지:

- `N번 상품의 주문번호를 입력해 주세요.`
- `N번 상품의 상품명을 입력해 주세요.`
- `N번 상품명에 입력 불가한 문자가 포함되어 있습니다.` (agency 600 은 가나·한자 허용 정규식, 그 외는 ASCII)
- `N번 상품의 품목분류를 선택해 주세요.`
- `N번 상품의 2차 품목분류를 선택해 주세요.`
- `N번 상품의 단가를 입력해 주세요.` (0 이하 불가)
- `N번 상품의 수량을 입력해 주세요.` (0 이하 불가)
- `N번 상품의 상품상세url을 입력해 주세요.`
- 상품이 없으면 `등록할 상품이 없습니다.`

통과하면 `contentData` hidden 에 행 데이터를 넣고 form3(수령지 정보)으로 넘어간다.

## 수령지 정보 (`fieldset#form3`) 와 제출

- 필드: `personType` 라디오(`1` 개인 기본, `2` 사업자), `realname`(필수), `takeInfo`(개인통관부호, 필수), `tel`(필수), `zipcode`(+ `검색하기`), `address1`, `address2`, `message2`(택배사 요청메세지).
- 회원 정보로 미리 채워진다: `realname`, `takeInfo`, `tel`, `zipcode`, `address1`, `address2`.
- `a.form_prev` = 이전, `a.form_step3` = 신청하기.
- `신청하기` 클릭 → `checkFormStep3`: `fieldset.form3` 검사 → `address1` 비어 있으면 `주소를 입력하세요.` → `confirm("신청하시겠습니까?")` → `$('#form_agency_write').submit()`.
- 성공 시 `alert("신청이 정상적으로 접수되었습니다.")` → `/agency/write-ok` → `/mypage/index`.
- 대화상자(alert/confirm) 처리 절차는 공통 bsk 메모(`joypost-shipping-request` 스킬 `references/bsk-notes.md`)를 따른다.
