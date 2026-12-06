# 명품 리셀 20 보드 (Luxury resale 20 board)

편집샵·직구 사이트 매입가와 크림·당근 시세를 비교해 예상 순익이 큰 명품 20개를 보여 주는 정적 보드입니다.

- 페이지: `index.html` (GitHub Pages, `./data.json`을 읽어 렌더링)
- 데이터: `data.json` — 매일 10:00·16:00(KST) 자동 갱신, 갱신 시 이 파일만 커밋·푸시됩니다.
- 데이터 필드: `updated_at`, `schedule_note`, `fee_rule`, `items[]` (rank, brand, brand_kr, model, code, size,
  buy_source, buy_price, buy_url, sell_source, sell_price, sell_url, profit, margin_pct, trades, liquidity, note)

손익 기준: 크림 판매 시 `판매가 − 실매입가 − (판매가 × 6.6% + 2,750원 + 택배 3,500원)`.
