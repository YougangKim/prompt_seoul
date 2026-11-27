# K-Food Lens

**서울을 방문한 외국인 관광객이 한국 간편식을 발견하고, 맛과 원재료를 확인해 자신의 취향과 비건·할랄·알레르기 조건에 맞춰 고르도록 돕는 모바일 웹입니다.**

2026 서울관광 프롬프톤 Track 1 · [포트폴리오 PDF](docs/K-Food-Lens_portfolio.pdf)

## 심사 요약

| 확인한 것 | 결과 | 설계에 반영한 점 |
| --- | --- | --- |
| 국내 편의점 진열대 사진 3장 | 4분할로 필수 상품의 **88~95%**를 찾았습니다. 이름과 위치가 맞은 예측은 **68~79%**였습니다. | 사진에서 후보를 찾고, 포장 글자와 공식 상품명·맛을 대조한 뒤 목록에 표시합니다. |
| 개별 상품 공식 조회 | **새우깡 180g 1종**의 바코드가 공식 원재료·알레르기 정보로 연결됐습니다. | 사진으로 상품이나 맛을 특정하기 어려우면 개별 바코드 확인을 안내합니다. |
| 식이 조건 대조 | 직접 표기된 제한 성분은 찾았지만, **‘원유’를 우유 성분으로 찾지 못했습니다.** | 성분 사전을 보완합니다. 제한 성분이 확인되거나 중요한 정보가 부족한 상품은 맞춤 추천에서 제외합니다. |

국내 사진은 **2020년 원주 매장 1곳**에서 촬영했고, 정답 상자는 한 사람이 대략 그렸습니다. 국내 3장 모두 계획한 정밀도 80% 기준에 미달했습니다. 전체 서비스 연동은 미실행입니다.

이 저장소에는 기획·설계와 사전 검증 그림·수치를 담았습니다. 서비스 코드와 실험 스크립트는 포함하지 않습니다. 핵심 기능과 코드는 2026년 12월 11~12일 본선 현장에서 개발합니다. [대회 공식 사이트](https://prompt2026.sto.or.kr/)

## 관광객이 쓰는 장면

한강에 가기 전, 관광객이 편의점 진열대를 찍습니다. 확인된 상품의 이름과 맛, 식이 경고를 자신이 고른 언어로 한 화면에서 봅니다. 처음 고른 상품에 제한 성분이 있으면, 맞춤 추천에서 조건에 맞는 근거가 있는 대안을 찾습니다. 식이 조건을 입력하지 않은 관광객도 처음 보는 간식의 맛을 살펴볼 수 있습니다.

**진열대 촬영 → 상품 후보 탐지 → 포장 글자와 상품명·맛 대조 → 공식 자료 조회 → 선택 언어로 맛과 식이 경고 표시**

- **사진으로 특정하기 어려우면** 재촬영이나 개별 바코드 확인을 안내합니다.
- **식이 판정의 근거가 부족하면** 정보 부족으로 표시하고 맞춤 추천에서 제외합니다. 할랄 인증은 공식 인증 자료로 확인합니다.
- **식이 상태는** 공식 자료와 규칙으로 정합니다. AI는 확인된 내용의 쉬운 설명과 번역을 맡습니다.

![K-Food Lens 아키텍처. 관광객 모바일 웹에서 상품 식별과 개인화 모듈을 거쳐 공식 데이터를 조회하고, 식이 조건과 맞춤 추천 결과를 다국어로 표시한다.](docs/images/architecture.png)

## 사전 검증 결과

| 항목 | 상태 | 실행 근거 |
| --- | --- | --- |
| V1 진열대 다중 상품 탐지 | **부분** | 국내 사진 3장에서 후보 생성 가능성을 확인했습니다. 정확한 자동 목록화는 검증을 통과하지 못했습니다. |
| V2 바코드 공식 조회 | **검증됨 · 1종** | 새우깡 바코드 `8801043026529`를 식품안전나라 I2570에서 제품보고번호로 연결해 HACCP 원재료·알레르기 정보를 찾았습니다. |
| V3 쉬운 원재료 설명 | **부분** | 영어·일본어·중국어 간체·베트남어 설명을 생성했습니다. 원문과 설명의 일치 여부는 더 많은 상품에서 확인해야 합니다. |
| V4 식이 질문·성분 대조 | **부분** | 합성 라벨의 우유·돼지고기를 찾았고 인증이 확인되지 않은 육류 상품은 보류했습니다. 공식 자료의 ‘원유’는 놓쳤습니다. |
| V5 맞춤 추천 | **부분** | 후보 30개를 필터링했습니다. 우유 알레르기 조건은 후보 2개·제외 27개·보류 1개였고, 비건 조건은 30개가 제외됐습니다. 후보 2개의 최신 실물 포장 검증은 남았습니다. |
| V6 인기 상품 | **미실행** | 판매 순위·집계 시점·출시 정보의 실제 연동 시험은 미실행입니다. |

### 대표 결과 · 간식·안주 진열대

| 사람이 표시한 정답 | Gemini 3.5 Flash-Lite 4분할 |
| --- | --- |
| <img src="docs/images/kr_snack_gt.jpg" alt="간식·안주 진열대에서 사람이 표시한 필수 상자와 선택 상자" width="420"> | <img src="docs/images/shelf_snack_gemini_tiles.jpg" alt="간식·안주 진열대의 4분할 탐지에서 일치와 오류를 표시한 상자" width="420"> |
| 초록은 필수, 주황은 선택입니다. | 초록은 일치, 주황은 이름 오류, 빨강은 정답에 없는 위치입니다. |

**필수 21개 중 20개를 찾았습니다.** 필수 재현율은 필수 상품 중 찾은 비율입니다. 정밀도는 전체 예측 중 이름과 위치가 모두 맞은 비율입니다.

| 4분할 시험 사진 | 필수 재현율 | 정밀도 |
| --- | ---: | ---: |
| 국내 간식·안주 | 95% | 76% |
| 국내 음료 | 88% | 79% |
| 국내 껌·캔디 | 94% | 68% |
| 중국 마트 라면 | 87% | 59% |

<details>
<summary>진열대 비교와 실패 사례 보기</summary>

| 사례 | 정답 또는 비교 결과 | 4분할 탐지 또는 비교 결과 |
| --- | --- | --- |
| 국내 음료 | <img src="docs/images/kr_drink_gt.jpg" alt="음료 진열대 정답 상자" width="320"> | <img src="docs/images/shelf_drink_gemini_tiles.jpg" alt="음료 진열대 4분할 탐지" width="320"> |
| 국내 껌·캔디 | <img src="docs/images/kr_gum_gt.jpg" alt="껌·캔디 진열대 정답 상자" width="320"> | <img src="docs/images/shelf_gum_gemini_tiles.jpg" alt="껌·캔디 진열대 4분할 탐지" width="320"> |
| 중국 마트 라면 | <img src="docs/images/shelf_gt.jpg" alt="중국 마트 라면 진열대 정답 상자" width="320"> | <img src="docs/images/shelf_gemini_tiles.jpg" alt="중국 마트 라면 진열대 4분할 탐지" width="320"> |
| 실패 사례 | <img src="docs/images/shelf_drink_codex_full.jpg" alt="Codex 음료 진열대 결과에서 세로로 밀린 상자" width="320"><br>Codex 전체 1회에서 상자가 세로로 한 칸가량 밀렸습니다. 이름만 비교하면 재현율 76%, 위치까지 보면 16%였습니다. | <img src="docs/images/shelf_gum_gvision_text.jpg" alt="Google Vision이 껌·캔디 포장 글자에 표시한 상자" width="320"><br>Google Vision은 글자 위치를 찾았습니다. 글자 상자는 상품 영역과 크기와 위치가 다릅니다. |

</details>

<details>
<summary>라벨 OCR과 개별 상품 위치 확인 그림 보기</summary>

| 흐리고 기울어진 합성 라벨 | |
| --- | --- |
| Codex | <img src="docs/images/ocr_label_blur_codex.jpg" alt="Codex 합성 라벨 OCR 출력" width="360"><br>‘마늘분말’을 원문에 없는 ‘이소말토올리고당’으로 출력했습니다. |
| Google Vision | <img src="docs/images/ocr_label_blur_google.jpg" alt="같은 합성 라벨의 Google Vision 출력" width="360"> |
| CLOVA OCR | <img src="docs/images/ocr_label_blur_clova.jpg" alt="같은 합성 라벨의 CLOVA OCR 출력" width="360"> |

| 사진 | Google Vision 글자 읽기 | Jev API 위치 찾기 |
| --- | --- | --- |
| 신라면 봉지 구성품 | <img src="docs/images/ocr_05_google.jpg" alt="신라면 봉지 구성품 글자 인식" width="260"> | <img src="docs/images/jev_05_shin_bag.jpg" alt="Jev가 찾은 분말스프 위치" width="260"> |
| 빙그레 가공유 | <img src="docs/images/ocr_07_google.jpg" alt="빙그레 가공유 글자 인식" width="260"> | <img src="docs/images/jev_07_bingrae.jpg" alt="Jev가 찾은 메론맛우유 위치" width="260"> |
| 라면 진열대 | — | <img src="docs/images/jev_00_shelf.jpg" alt="Jev가 찾은 신라면 컵 묶음 위치" width="260"> |

Jev 그림은 지정한 상품의 위치를 찾은 개별 사례입니다.

</details>

## 관광 근거와 본선 계획

2025년 방한 무슬림 관광객은 **약 122만 명으로 추정**됩니다. 수집 사례 35건 가운데 관광객 사례는 20건이며, 이 중 포장식품·편의점 원재료 관련 사례는 3건입니다. 식당 불편이 더 많았고, 검색으로 모은 사례여서 발생률을 계산할 수 없습니다. 성분 확인 설문은 보도 재인용이며, 식당과 포장식품을 구분했는지는 확인되지 않았습니다. [방한객 추정치 보도](https://www.hotelrestaurant.co.kr/news/articleView.html?idxno=22316) · [설문 재인용 보도](https://www.traveltimes.co.kr/news/articleView.html?idxno=500055)

| 방한 규모 | 음식 성분 확인의 어려움 | 수집 사례의 불편 유형 |
| --- | --- | --- |
| <img src="docs/images/chart_muslim_visitors.png" alt="방한 무슬림 관광객 추정치. 2023년 약 80만, 2024년 약 104만, 2025년 약 122만" width="290"> | <img src="docs/images/chart_ingredient_difficulty.png" alt="음식 성분 확인이 어려웠다는 응답. 말레이시아 78.4%, 인도네시아 68.5%, 사우디아라비아 63.9%" width="290"> | <img src="docs/images/chart_diet_complaints.png" alt="수집한 식이 제한 경험 35건의 복수 불편 유형" width="290"> |

- **차별점**은 진열대 사진 한 장에서 여러 상품의 맛과 식이 경고를 한 화면에 모아, 한강 간편식처럼 여행 상황에 맞는 선택으로 이어 주는 것입니다. 포장식품 성분 조회는 기존 서비스에서도 제공합니다. [오기](https://gapjigi.com/scan/en/) · [K-Food Label](https://kfoodlabel.com/about/)
- **다음 검증**은 서울 편의점 사진 최소 30장을 두 사람이 독립 판독하는 것입니다. 필수 재현율 80% 이상, 정밀도 80% 이상, 상품명·맛 정확도 90% 이상을 동시에 목표로 합니다. 바코드 조회 표본을 늘리고 ‘원유’ 등 동의어와 최신 포장 표시도 확인합니다.
- **본선 개발·인수**는 촬영부터 공식 조회·경고까지 이어지는 시연 흐름을 우선합니다. API 키는 서버에서 관리하고, 사진 속 글자는 외부 입력으로 처리합니다. 재단의 한강 미식 안내 연계를 제안하고, 재구축 매뉴얼과 외부 소프트웨어 목록(SBOM)을 준비할 계획입니다.

## 그림 출처와 라이선스

| 그림 | 원본과 라이선스 |
| --- | --- |
| 국내 간식·음료·껌 진열대 원본과 결과 | 위키미디어 공용 「CU 원주단구2차점」 사진 연작, 2020년. [원본 간식](https://commons.wikimedia.org/wiki/File:2020-03-25_21.07.56_CU_%EC%9B%90%EC%A3%BC%EB%8B%A8%EA%B5%AC2%EC%B0%A8%EC%A0%90_%EA%B0%84%EC%8B%9D%EB%A5%98.jpg) · [원본 음료](https://commons.wikimedia.org/wiki/File:2020-03-25_21.06.08_CU_%EC%9B%90%EC%A3%BC%EB%8B%A8%EA%B5%AC2%EC%B0%A8%EC%A0%90_%EC%9D%8C%EB%A3%8C%EC%88%98.jpg) · [원본 껌](https://commons.wikimedia.org/wiki/File:2020-03-10_19.59.12_CU_%EC%9B%90%EC%A3%BC%EB%8B%A8%EA%B5%AC2%EC%B0%A8%EC%A0%90_%EA%BB%8C.jpg) · [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| 중국 라면 진열대 정답·4분할·Jev | 위키미디어 공용 「Instant noodles on a shelf 03」. [원본](https://commons.wikimedia.org/wiki/File:Instant_noodles_on_a_shelf_03.jpg) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| 신라면 봉지 OCR·Jev | 위키미디어 공용 「신라면(봉지면) 구성품」, K-foodie. [원본](https://commons.wikimedia.org/wiki/File:%EC%8B%A0%EB%9D%BC%EB%A9%B4(%EB%B4%89%EC%A7%80%EB%A9%B4)_%EA%B5%AC%EC%84%B1%ED%92%88.jpg) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| 빙그레 가공유 OCR·Jev | 위키미디어 공용 「Binggrae Banana Flavored Milk 03」, KOREA.NET. [원본](https://commons.wikimedia.org/wiki/File:Binggrae_Banana_Flavored_Milk_03.jpg) · [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) |
| 합성 라벨, 아키텍처, 차트 | 합성 라벨과 아키텍처는 팀 제작입니다. 차트 3개는 팀이 공개 자료를 집계해 만들었으며 상세 출처는 각 그림 하단에 있습니다. |

원본 사진에 상자와 글자를 덧그렸습니다. 결과 그림은 각각의 원본 사진 라이선스를 따릅니다.
