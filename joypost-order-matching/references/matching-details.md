# 주문 쇼핑몰에서 찾기 — 상세 (예: StarFolio)

조이포스트 노데이타의 트래킹번호는 쇼핑몰 주문의 일본 운송장 번호다. 쇼핑몰마다 화면이 다르므로 아래는 StarFolio 실측 예다.

## StarFolio (`https://shop.starfolio.co.jp/mypage`)

- `マイページ/ご注文履歴`: 주문 카드(`.order-item`) 목록, 페이지 버튼(`1`,`2`,`3`...), `N件の履歴があります`.
- 카드 구조: 상품 `.list-item` (`.list-item-title`, `.list-item-price`), `.info-date`(ご注文日時), `.info-number`(ご注文番号, ご注文状況), `.info-state`(合計金額), 버튼 `.more-info-btn`("詳細を見る").
- `詳細を見る` 클릭 → 주문 상세 `/mypage/history/{HISTORY_ID}`.
- 주문 상세의 `メール配信履歴` 에 `[StarFolio SHOP] 商品出荷のお知らせ` 메일이 있고, 본문 `配送情報` 에 `伝票番号：{TRACKING_NO}` 가 있다. **운송장 번호는 여기서 찾는다.**
- 주문 상세의 `配送情報` 에는 수취인·주소(사서함 포함)·`配送業者`(예: `ヤマト宅急便`)·お届け日·お届け時間 이 있다.
- 상품 링크 `a[href*="/products/detail/"]` 로 상품 페이지 URL 을 얻는다.
- 상품 페이지는 SPA 다. **서버 fetch 로는 내용이 비어 있다.** 탭으로 열어 렌더된 뒤 `main.innerText` 와 `main img` 를 읽는다.
  - 상품 페이지에서: 이름, 가격(税込), `【サイズ】`, `【素材】`, 이미지 URL(og/상품 이미지), 관련 카테고리(`タイトル`/`カテゴリ`/`イベント`).
- 주문 상세 하단 결제 요약: `小計`, `手数料`, `送料`, `合計`, `税込` → `Shipping` 입력값 근거.

예시 JS (주문 카드 탐색):

```js
(() => [...document.querySelectorAll('.order-item')].map(o => ({
  no: (o.querySelector('.info-number span') || {}).textContent,
  text: o.innerText.replace(/\s+/g, ' ').slice(0, 200)
})))()
```
