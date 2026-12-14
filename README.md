# KAMIS 장보기 가격경보

농림축산식품부·aT **KAMIS Open API**로 매일 농산물·수산물 가격을 받아
**"이번 주 사지 말아야 할 것"**과 **"지금 사면 싼 것"**을 알려주는 장보기 도구입니다.

- 공개 페이지: https://spacemit0.github.io/kamis-price-alert/
- 기준일: 매일 아침 자동 갱신 (KAMIS 일별 가격)
- 판정 규칙
  - 급등(SURGE, 사지 마세요): 최근 7일 평균 ÷ 직전 28일 평균 ≥ 1.08
  - 구매 적기(DIP): 같은 비율 ≤ 0.93
  - 계절·데이터 품질 가드로 채소·축산은 참고(예측 제외) 표기
- 과거 4년 백테스트(전방 21거래일 ±5%, `out/backtest.json` 실측):
  - 급등 신호 적중 66.8%(373회) / 구매 적기 68.7%(421회)
  - 무조건 기준선 53.6%(하락) / 53.5%(상승)

## 데이터 출처
농림축산식품부·한국농수산식품유통공사 KAMIS Open API
(`dailyPriceByCategoryList`, `periodRetailProductList`, `periodWholesaleProductList`)

## 만든 방법
AI 코딩 에이전트 Hermes Agent(LLM)와 함께 Python 파이프라인(수집·신호·백테스트·대시보드 렌더),
매일 아침 알림을 만들었습니다.

## 한계
- 전국 평균 소매가 기준 — 개별 마트·온라인 실제 가격과 다를 수 있음
- 통계적 연관 기반 참고 정보이며 투자 판단용이 아닙니다.
