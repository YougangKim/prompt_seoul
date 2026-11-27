# K-Food Lens

[포트폴리오 PDF](docs/K-Food-Lens_portfolio.pdf) | 2026 서울관광 프롬프톤 Track 1

K-Food Lens는 서울을 찾은 외국인 관광객이 편의점 진열대 사진으로 한국 간편식의 맛을 알아보고, 공식 원재료 정보와 비건·할랄·알레르기 조건을 대조해 먹을 것을 고르는 모바일 웹 기획입니다.

## 예선에서 확인한 것

국내 진열대 사진 3장을 Gemini 3.5 Flash-Lite로 4분할해 시험했습니다. 필수 상품의 88~95%를 찾았고, 전체 예측 중 이름과 위치가 맞은 비율은 68~79%였습니다. 세 장 모두 계획한 정밀도 80%에 미달했습니다. 사진은 2020년 원주 매장 한 곳에서 찍었고 라면 진열대는 포함되지 않았습니다. 정답 상자는 대략 그린 초벌 표기이며, 두 사람이 독립 검수하지 않았습니다.

| 검증 항목 | 상태 | 결과 |
| --- | --- | --- |
| V1 진열대 다중 상품 탐지 | 부분 | 상품 후보를 찾았습니다. 정확한 자동 목록화는 통과하지 못해 포장 글자와 공식 상품명·맛을 대조하는 단계를 설계에 넣었습니다. |
| V2 바코드 공식 조회 | 검증됨(1종) | 새우깡 180g의 바코드 `8801043026529`를 식품안전나라 I2570에서 제품보고번호에 연결했습니다. HACCP 자료에서 원재료와 알레르기 표시를 확인했습니다. |
| V3 쉬운 원재료 설명 | 부분 | 영어·일본어·중국어 간체·베트남어로 설명을 생성했습니다. 더 많은 상품을 대상으로 원문과 대조해야 합니다. |
| V4 식이 질문과 성분 대조 | 부분 | 합성 라벨에서 우유와 돼지고기를 찾았고, 할랄 인증을 확인하지 못한 육류 상품은 보류했습니다. 빙그레 바나나맛 우유의 공식 원재료에 적힌 ‘원유’를 우유 성분으로 잡지 못했습니다. |
| V5 맞춤 추천 | 부분 | 후보 30개를 필터링했습니다. 우유 알레르기 조건에서는 후보 2개, 제외 27개, 보류 1개였습니다. 비건 조건에서는 30개를 모두 제외했습니다. 우유 알레르기 조건에서 남은 두 후보는 최신 실물 포장을 확인해야 합니다. |
| V6 인기 상품 | 미실행 | 판매 순위와 집계 시점, 출시 정보의 실제 연동 시험이 남았습니다. |

전체 서비스 연동은 미실행입니다. 이 저장소에는 기획·설계와 사전 검증 자료를 담았습니다. 서비스 코드와 실험 스크립트는 미포함입니다. 핵심 기능과 코드는 2026년 12월 11~12일 본선 현장에서 개발할 계획입니다. [대회 공식 사이트](https://prompt2026.sto.or.kr/)

## 한강에 가기 전 편의점에서

관광객이 한강에서 먹을 것을 고르려고 편의점 진열대를 찍습니다. 상품명과 맛이 확인되면 목록에서 한 번도 먹어 보지 않은 과자가 와사비 맛인지 살펴볼 수 있습니다. 식이 조건을 입력한 관광객은 같은 목록에서 경고도 봅니다. 처음 고른 상품에 제한 성분이 있으면 맞춤 추천에서 근거를 확인할 수 있는 다른 간편식을 찾아봅니다.

1. 사진에서 상품 영역을 찾고, 포장 이미지로 후보를 좁힙니다. 포장 글자를 공식 상품명과 맛 정보에 대조합니다. 상품이나 맛을 특정하기 어려우면 다시 찍거나 개별 바코드를 확인하도록 안내합니다.
2. HACCP 포장지표기정보를 먼저 조회합니다. 필요한 항목이 비어 있으면 제조사 공식 자료나 실물 포장을 확인합니다. 할랄 인증은 공식 인증 자료에서 확인합니다. [HACCP 포장지표기정보 API](https://www.data.go.kr/data/15033307/openapi.do)
3. 공식 자료에 규칙을 적용해 식이 상태를 정합니다. 사진 목록에는 제한 성분과 정보 부족을 구분해 표시하고, 두 경우 모두 맞춤 추천에서 제외합니다. 포장에 혼입 가능성이 명시된 경우에는 그 내용도 따로 표시합니다. AI는 확인한 정보의 쉬운 설명과 번역을 맡습니다.

![관광객 모바일 웹에서 상품 식별과 개인화 모듈을 거쳐 공식 데이터를 조회하고, 식이 확인과 추천 결과를 다국어로 표시하는 구조](docs/images/architecture.png)

## 사용자 동작 흐름과 화면 시안

영어를 선택한 390px 모바일 시안입니다. 화면에 ‘Sample data’로 표시한 상품·원재료·순위·날짜·판정 근거는 모두 예시입니다. 실제 촬영, 상품 식별, 번역, 바코드 조회, 서버, API 호출은 구현 범위에서 제외했습니다. 저장소에는 화면 캡처만 포함합니다.

### 언어 선택부터 맞춤 추천까지

| 1. 영어 선택 | 2. 둘러보기 |
| --- | --- |
| <img src="docs/images/ui_01_language.png" alt="English와 한국어를 고를 수 있는 첫 실행 언어 선택 화면" width="240"> | <img src="docs/images/ui_02_explore.png" alt="한강 피크닉 테마, 맞춤 추천 안내, 예시 인기 상품이 있는 둘러보기 화면" width="240"> |
| English를 고릅니다. 한국어도 선택할 수 있고, 다른 언어는 준비 중으로 표시됩니다. | ‘A Han River picnic’ 테마와 예시 판매 순위·집계일을 살펴보고 맞춤 추천으로 이동합니다. |

| 3. 우유 알레르기 선택 | 4. 추천 근거 확인 |
| --- | --- |
| <img src="docs/images/ui_03_tailored.png" alt="맞춤 추천 질문에서 알레르기와 우유를 선택한 화면" width="240"> | <img src="docs/images/ui_04_recommendations.png" alt="우유 알레르기 조건의 예시 추천 두 개와 근거 펼치기 화면" width="240"> |
| 방문 장소와 피할 맛은 건너뛸 수 있습니다. 알레르기를 고른 뒤 우유를 선택합니다. | 예시 추천 두 개를 보고 각 후보의 근거를 펼칩니다. |

### 진열대 결과와 다음 행동

| 5. 진열대 장면 선택 | 6. 결과에서 경고 확인 | 7. 대안 보기 |
| --- | --- | --- |
| <img src="docs/images/ui_05_scan.png" alt="정상, 원재료 부족, 일치 없음 장면을 고르는 진열대 촬영 시안" width="230"> | <img src="docs/images/ui_06_results.png" alt="일치 상품 네 개의 우유 성분, 정보 부족, 혼입 가능성 및 경고 없는 표시를 보여 주는 결과" width="230"> | <img src="docs/images/ui_07_alternatives.png" alt="진열대 결과에서 대안 보기로 이동한 화면" width="230"> |
| 정상 예시를 고릅니다. 원재료 부족과 일치 없음도 선택할 수 있으며, 바코드 안내를 바로 열 수 있습니다. | 일치 상품 4개를 봅니다. 바나나우유는 우유 성분, 라면은 정보 부족, 와사비 완두는 우유 혼입 가능성을 표시합니다. 주먹밥에는 경고가 표시되지 않습니다. | 결과에서 대안 보기를 눌러 예시 추천을 확인합니다. |

| 8. 원재료 정보가 부족하면 직원에게 확인 | 9. 일치 상품이 없으면 재촬영 또는 바코드 안내 | 10. 개별 바코드 촬영 안내 확인 |
| --- | --- | --- |
| <img src="docs/images/ui_08_results_held.png" alt="분말스프 원재료 정보가 부족해 직원 확인을 안내하는 결과" width="230"> | <img src="docs/images/ui_09_results_empty.png" alt="일치 상품 없이 재촬영과 바코드 안내 버튼이 표시된 결과" width="230"> | <img src="docs/images/ui_10_barcode.png" alt="개별 상품의 바코드를 찍는 방법을 보여 주는 안내 화면" width="230"> |
| 촬영 화면에서 원재료 부족 예시를 고르면 분말스프 원재료를 직원에게 확인하라는 안내가 나옵니다. | 일치 없음 예시에서는 다시 찍거나 바코드 안내를 열 수 있습니다. | 촬영 화면이나 결과 화면에서 바코드 안내를 열고 개별 상품의 바코드 촬영 방법을 확인합니다. |

## 진열대 사진 시험

간식·안주 진열대에서는 필수 상품 21개 중 20개를 찾았습니다. 상품명 핵심 글자가 맞고 예측 상자 중심이 정답 상자 안에 들면 일치로 셌습니다. 필수 재현율은 필수 상품 중에서 찾은 비율이고, 정밀도는 전체 예측 중에서 이름과 위치가 맞은 비율입니다.

| 정답 상자 | Gemini 3.5 Flash-Lite 4분할 |
| --- | --- |
| <img src="docs/images/kr_snack_gt.jpg" alt="간식·안주 진열대의 필수 및 선택 정답 상자" width="420"> | <img src="docs/images/shelf_snack_gemini_tiles.jpg" alt="간식·안주 진열대 4분할 탐지에서 일치와 오류를 표시한 상자" width="420"> |
| 초록은 필수, 주황은 선택입니다. | 초록은 일치, 주황은 이름 오류, 빨강은 정답에 없는 위치입니다. |

| 4분할 시험 사진 | 필수 상품 수 | 필수 재현율 | 정밀도 |
| --- | ---: | ---: | ---: |
| 국내 간식·안주 | 21 | 95% | 76% |
| 국내 음료 | 51 | 88% | 79% |
| 국내 껌·캔디 | 32 | 94% | 68% |
| 중국 마트 라면 | 15 | 87% | 59% |

음료 진열대에서 Gemini로 전체 사진을 한 번에 처리했을 때 필수 재현율은 57%였고, 4분할에서는 88%였습니다. 간식·안주 사진은 전체 1회 처리에서 정밀도가 91%, 4분할에서 76%였습니다. 어느 방식을 쓸지는 서울 매장 사진에서 다시 확인할 계획입니다.

<details>
<summary>다른 진열대의 정답과 탐지 결과</summary>

| 사진 | 정답 상자 | Gemini 4분할 |
| --- | --- | --- |
| 국내 음료 | <img src="docs/images/kr_drink_gt.jpg" alt="음료 진열대 정답 상자" width="320"> | <img src="docs/images/shelf_drink_gemini_tiles.jpg" alt="음료 진열대 4분할 탐지 결과" width="320"> |
| 국내 껌·캔디 | <img src="docs/images/kr_gum_gt.jpg" alt="껌·캔디 진열대 정답 상자" width="320"> | <img src="docs/images/shelf_gum_gemini_tiles.jpg" alt="껌·캔디 진열대 4분할 탐지 결과" width="320"> |
| 중국 마트 라면 | <img src="docs/images/shelf_gt.jpg" alt="중국 마트 라면 진열대 정답 상자" width="320"> | <img src="docs/images/shelf_gemini_tiles.jpg" alt="중국 마트 라면 진열대 4분할 탐지 결과" width="320"> |

| 위치와 글자 인식에서 생긴 오류 | 결과 그림 |
| --- | --- |
| Codex로 음료 사진 전체를 한 번 처리했을 때 상자가 세로로 한 칸가량 밀렸습니다. 이름 기준 재현율은 76%, 위치까지 채점한 필수 재현율은 16%였습니다. | <img src="docs/images/shelf_drink_codex_full.jpg" alt="Codex 음료 진열대 결과에서 세로로 밀린 상자" width="320"> |
| Google Vision은 껌·캔디 포장의 글자 위치를 찾았습니다. 글자 상자는 상품 전체 영역과 크기와 위치가 다릅니다. | <img src="docs/images/shelf_gum_gvision_text.jpg" alt="Google Vision이 껌·캔디 포장 글자에 표시한 상자" width="320"> |

</details>

<details>
<summary>라벨 OCR과 Jev 개별 위치 탐지 결과</summary>

흐리고 기울어진 합성 라벨에서 Codex는 ‘마늘분말’을 원문에 없는 ‘이소말토올리고당’으로 출력했습니다.

| Codex | Google Vision | CLOVA OCR |
| --- | --- | --- |
| <img src="docs/images/ocr_label_blur_codex.jpg" alt="Codex의 합성 라벨 OCR 결과" width="280"> | <img src="docs/images/ocr_label_blur_google.jpg" alt="Google Vision의 동일 합성 라벨 OCR 결과" width="280"> | <img src="docs/images/ocr_label_blur_clova.jpg" alt="CLOVA OCR의 동일 합성 라벨 OCR 결과" width="280"> |

| 사진 | Google Vision 글자 읽기 | Jev API 위치 찾기 |
| --- | --- | --- |
| 신라면 봉지 구성품 | <img src="docs/images/ocr_05_google.jpg" alt="신라면 봉지 구성품의 글자 인식 결과" width="260"> | <img src="docs/images/jev_05_shin_bag.jpg" alt="Jev가 찾은 분말스프 위치" width="260"> |
| 빙그레 가공유 | <img src="docs/images/ocr_07_google.jpg" alt="빙그레 가공유 포장의 글자 인식 결과" width="260"> | <img src="docs/images/jev_07_bingrae.jpg" alt="Jev가 찾은 메론맛우유 위치" width="260"> |
| 중국 마트 라면 진열대 |  | <img src="docs/images/jev_00_shelf.jpg" alt="Jev가 찾은 신라면 컵 묶음 위치" width="260"> |

Jev 결과는 찾을 대상을 지정한 개별 시험입니다.

</details>

## 서울 관광에서의 쓰임

검색으로 모은 식이 제한 경험 35건 중 관광객 사례는 20건이었습니다. 이 중 3건이 포장식품·편의점 원재료에 관한 사례였습니다. 식당에서 겪은 불편이 더 많았으며, 검색으로 모은 사례로는 불편의 발생률을 계산할 수 없습니다.

2025년 방한 무슬림 관광객은 약 122만 명으로 추정됩니다. 음식 성분을 정확히 알기 어려웠다는 응답은 2025년 잠재 방한여행객 조사에 관한 보도에서 재인용했습니다. 설문 원문과 식당·포장식품 구분 여부는 미확인입니다. [방한객 추정치 보도](https://www.hotelrestaurant.co.kr/news/articleView.html?idxno=22316), [설문 재인용 보도](https://www.traveltimes.co.kr/news/articleView.html?idxno=500055)

| 방한 무슬림 관광객 추정치 | 음식 성분 확인의 어려움 | 수집 사례의 불편 유형 |
| --- | --- | --- |
| <img src="docs/images/chart_muslim_visitors.png" alt="2023년 약 80만, 2024년 약 104만, 2025년 약 122만 명" width="290"> | <img src="docs/images/chart_ingredient_difficulty.png" alt="음식 성분 확인이 어려웠다는 응답. 말레이시아 78.4%, 인도네시아 68.5%, 사우디아라비아 63.9%" width="290"> | <img src="docs/images/chart_diet_complaints.png" alt="식이 제한 경험 35건의 유형별 집계. 복수 유형 포함 가능" width="290"> |

오기와 K-Food Label도 포장식품 성분을 보여 줍니다. K-Food Lens는 진열대 사진 한 장에서 여러 상품의 맛과 경고를 함께 살펴보고, 한강 피크닉 같은 여행 상황에 맞춰 고르는 흐름을 제안합니다. 서울관광재단의 한강 미식 안내에서 발견한 간편식을 매장에서 확인하는 데 이 흐름을 연결할 수 있습니다. [오기](https://gapjigi.com/scan/en/), [K-Food Label](https://kfoodlabel.com/about/)

## 다음 검증과 본선 개발

- 라면을 포함한 서울 편의점 진열대 사진 최소 30장을 두 사람이 독립 판독합니다. 필수 재현율 80% 이상, 정밀도 80% 이상, 상품명·맛 정확도 90% 이상을 같은 시험에서 충족하는 것이 목표입니다.
- 상품군별 바코드 표본을 늘려 조회 성공률과 필드 누락률을 확인합니다. ‘원유’ 같은 성분 동의어를 보완하고, 추천 후보는 최신 실물 포장과 대조합니다.
- 본선에서는 촬영부터 공식 자료 조회와 식이 경고까지 이어지는 시연을 먼저 구현합니다. 판매 순위 출처와 집계 시점을 확인할 수 있는 상품에 인기 표시를 붙입니다.
- API 키는 서버에서 관리하고 사진 속 글자는 외부 입력으로 처리합니다. 재단이 자체 계정으로 재구축할 수 있도록 실행 매뉴얼과 외부 소프트웨어 목록(SBOM)을 준비합니다.

## 그림 출처와 라이선스

| 그림 | 원본과 라이선스 |
| --- | --- |
| 국내 간식·음료·껌 진열대의 정답·탐지·OCR | 위키미디어 공용 「CU 원주단구2차점」 사진 연작(2020년). [원본 간식](https://commons.wikimedia.org/wiki/File:2020-03-25_21.07.56_CU_%EC%9B%90%EC%A3%BC%EB%8B%A8%EA%B5%AC2%EC%B0%A8%EC%A0%90_%EA%B0%84%EC%8B%9D%EB%A5%98.jpg), [원본 음료](https://commons.wikimedia.org/wiki/File:2020-03-25_21.06.08_CU_%EC%9B%90%EC%A3%BC%EB%8B%A8%EA%B5%AC2%EC%B0%A8%EC%A0%90_%EC%9D%8C%EB%A3%8C%EC%88%98.jpg), [원본 껌](https://commons.wikimedia.org/wiki/File:2020-03-10_19.59.12_CU_%EC%9B%90%EC%A3%BC%EB%8B%A8%EA%B5%AC2%EC%B0%A8%EC%A0%90_%EA%BB%8C.jpg), [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| 중국 마트 라면 진열대의 정답·4분할·Jev | 위키미디어 공용 「Instant noodles on a shelf 03」. [원본](https://commons.wikimedia.org/wiki/File:Instant_noodles_on_a_shelf_03.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| 신라면 봉지 구성품 OCR·Jev | 위키미디어 공용 K-foodie의 「신라면(봉지면) 구성품」. [원본](https://commons.wikimedia.org/wiki/File:%EC%8B%A0%EB%9D%BC%EB%A9%B4(%EB%B4%89%EC%A7%80%EB%A9%B4)_%EA%B5%AC%EC%84%B1%ED%92%88.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| 빙그레 가공유 OCR·Jev | 위키미디어 공용 KOREA.NET의 「Binggrae Banana Flavored Milk 03」. [원본](https://commons.wikimedia.org/wiki/File:Binggrae_Banana_Flavored_Milk_03.jpg), [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) |
| 합성 라벨·아키텍처·차트 | 팀이 합성 라벨과 아키텍처를 제작했습니다. 차트 3개는 공개 자료를 집계해 만들었으며 상세 출처는 각 그림 하단에 있습니다. |

사진에 상자와 글자를 덧그렸습니다. 결과 그림은 각 원본 사진의 라이선스를 따릅니다.
