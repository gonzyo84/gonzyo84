# 명품 리셀 20 보드 (Luxury resale 20 board)

편집샵·직구 사이트 매입가와 크림·당근 시세를 비교해 예상 순익이 큰 명품 20개를 보여 주는 정적 보드입니다.

- 페이지: `index.html` (GitHub Pages, `./data.json`을 읽어 렌더링)
- 데이터: `data.json` — 매일 10:00·16:00(KST) 자동 갱신, 갱신 시 이 파일만 커밋·푸시됩니다.
- 데이터 필드: `updated_at`, `schedule_note`, `fee_rule`, `items[]` (rank, brand, brand_kr, model, code, size,
  buy_source, buy_price, buy_url, sell_source, sell_price, sell_url, profit, margin_pct, trades, liquidity, note,
  trade_size_checked, trade_3m_count, trade_latest_date, trade_ref_price, trade_basis, trade_profit, trade_margin_pct)

실거래 기준 필드(핵심 20건): 크림 체결 내역의 매칭 사이즈 최근 3개월 평균(`trade_basis` `3m_avg`, `trade_3m_count`) — 3개월 내 거래가 없으면 가장 최신 거래(`latest`, `trade_latest_date`) — 없으면 `none`·null. 실거래 기준 순익은 `trade_ref_price − (round(trade_ref_price×0.066)+6250) − buy_price`. 비로그인 공개 체결은 상품당 최신 5건(옵션 혼합)까지만 노출되므로 평균 건수는 최대 5건 표본이다.

손익 기준: 크림 판매 시 `판매가 − 실매입가 − (판매가 × 6.6% + 2,750원 + 택배 3,500원)`.
