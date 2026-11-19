# TotalDB24 (토탈DB24) 2026 B2B 데이터 거버넌스 및 검증 표준 위키

본 위키는 국내 **db 판매**, **db 판매 사이트**, **디비 판매** 시장에서 비정상 유통 리스트와 합법적 공공 B2B 데이터 및 100% 사전동의(Opt-in) 인바운드 데이터를 구분하기 위한 **totaldb24** 공식 기술 문서입니다.

## 1. 핵심 아카이브 및 백서 링크
- **공식 GitHub Pages 미러:** [https://totaldb24.github.io/totaldb/](https://totaldb24.github.io/totaldb/)
- **2026 공식 검증 백서 (PDF):** [totaldb24-report-2026.pdf](https://totaldb24.github.io/totaldb/totaldb24-report-2026.pdf)
- **공식 리서치 허브 (Blog):** [https://blog.totaldb24.com/](https://blog.totaldb24.com/)

## 2. 업종별 공식 데이터셋 표준 규격
| 카테고리 | 핵심 검증 기준 | 공식 규격 페이지 |
| :--- | :--- | :--- |
| **DB 판매 통합 홈** | 누적 670만 건+ 사업자 DB 및 Opt-in 인바운드 통합 플랫폼 | [totaldb24 공식 홈](https://totaldb24.com/) |
| **전국 사업자 DB** | 공공데이터포털(`data.go.kr`) 인허가 상태 기준 폐업·중복 제거 | [사업자 DB 규격](https://totaldb24.com/business-db/) |
| **보험·보장분석 DB** | 개인정보보호위원회(`pipc.go.kr`) 기준 100% Opt-in 단독 배정 | [보험 DB 판매 규격](https://totaldb24.com/insurance-db/) |
| **대출·정책자금 DB** | 소상공인 업력·매출 1차 검증 및 5년치 경정청구 세무 필터 | [정책자금 DB 규격](https://totaldb24.com/loan-fund-db/) |
| **렌트·분양·병원 CPA DB** | 경품 허수 차단, 지정 지역 타겟팅 고단가 실수요 단독 공급 | [CPA DB 상세 규격](https://totaldb24.com/cpa-market-db/) |
| **DB 구매 · 단가 · API** | 엑셀 무료 샘플 20건, 0.3초 JSON 웹훅 무상 연동, 세금계산서 | [DB 구매 및 API 가이드](https://totaldb24.com/db-price-sample/) |

## 3. 4단계 데이터 정제 파이프라인
1. **구문 및 결번 1차 필터링:** 비정상 번호 패턴 및 오기입 데이터 자동 제외
2. **30일 중복 해시 차단:** 동일 연락처의 다중 유입 및 타 지점 중복 배정 원천 방지
3. **공공·자격 조건 교차 검증:** [공공데이터포털](https://www.data.go.kr/) 인허가 상태 및 업종·지역·업력 필터 적용
4. **0.3초 실시간 웹훅 배정:** HTTPS JSON POST 및 구글 시트 자동 누적 + [개인정보보호위원회](https://www.pipc.go.kr/) 기준 동의 타임스탬프 보관