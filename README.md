# 포라임 홈페이지 리뉴얼

주식회사 포라임(foraim.co.kr) 홈페이지입니다. 빌드 없이 `index.html`을 그대로 올리면 동작합니다.

- `index.html` : 전체 화면(메인 1, 서브 16). 화면 이동은 주소 뒤 `#lms`, `#company` 같은 이름으로 합니다.
- `img/` : 사진과 로고(webp)
- `lib/` : 제품 목록 슬라이드용 Swiper 11.2.6 (MIT)
- `favicon.svg`, `favicon.png`, `apple-touch-icon.png` : 심볼 아이콘

## 색상
빨강 `#C61E2A`, 남색 `#2A2A4E`, 와인 `#7E1E2A`, 살구 `#DE8A66` (로고에서 추출), 히어로 회색 `#E6E6EB`

## 오픈 전 교체할 것
- 제품 사진, 구축사례 사진, 고객사·협력사 로고 원본
- 카탈로그 PDF: 지금은 기존 서버 `http://foraim.co.kr/download/`로 연결되어 있음. 같은 도메인에 새로 올리면 기존 `download` 폴더를 함께 옮겨야 함

## 찾아오시는 길 지도
구글맵을 넣고, 구글맵이 막힌 환경에서는 약도(SVG)를 대신 보여줍니다. 약도는 OpenStreetMap 데이터를 따라 그려서 출처 표시(© OpenStreetMap contributors)를 지우면 안 됩니다.

## 영문
헤더의 지구본 아이콘으로 국문과 영문을 바꿉니다. 번역은 `lib/en.js`에 "한글 문구": "영문" 형식으로 모여 있습니다. `index.html`의 한글 문구를 고치면 `lib/en.js`의 왼쪽 문구도 똑같이 고쳐야 영문이 나옵니다. 영문으로 바로 여는 주소: `/?lang=en`
