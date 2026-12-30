# 건설사업관리 · 가치공학 포트폴리오 (김만민 건축사)

- 주소: https://manminkim-eng.github.io/26CM-VE-KIMMANMIN/
- 판: Ver 1.3.1 · 2026-12-30 (화면 하단 표기와 같게 관리)
- 화면: 메뉴마다 한 화면(홈피와 같은 방식). 구간 묶음은 `#mm-chapter` 의 `G` 와 `#mm-ch` CSS 를 함께 고친다. 인쇄는 전체 한 문서.
- 형태: 정적 단일 `index.html`(빌드 없음, GitHub Pages `main` 루트)
- 저작권: `LICENSE` 참고(모든 권리 보유)

## 구성

```
index.html      본문 · 스타일 · 스크립트 한 파일
assets/images/  CM 프로젝트 조감도 · 링크 미리보기 그림(og-cover.jpg)
assets/profile/logo-128.png  머리 로고 · 탭 그림
```

화면에서 쓰지 않는 파일: `03_CM_VE_Portfolio_with_images.html`(그림 분리 전 옛 판, 분리 경위는 `README-image-separation.md`) · 루트 `og-cover.jpg`(assets 사본과 같은 파일) · `poster.jpg` · `assets/advisory`(표창 2장 제외) · `assets/licenses` · `assets/profile`(logo-128.png 제외). 정리 여부는 따로 정한다.

## 화면 구역

`#intro` · `#quals` · `#cm` · `#ve` · `#why` · `#contact`

## 운영 규칙

- 경력 기간(○년 ○개월)은 홈페이지(manminkim-eng.github.io/KIMMANMIN)와 같은 자동 계산식을 쓴다(`BASE_DAYS` · `BASE_DATE`). 값을 바꿀 때는 홈페이지 · 건축 포트폴리오와 함께 바꾼다.
- 색 · 글꼴 · 줄 높이는 홈페이지와 같게 한다. 줄 높이는 CSS 변수 `--row`(48px) 한 곳, CM 표만 두 줄이라 64px.
- 출력: 맨 아래 「PDF 출력」에서 구간 · A4 세로/가로를 고른다. 구간은 스크립트의 `U` 배열에만 적는다. Ctrl+P 는 전체 세로.
- CM · VE 를 더하면 제목의 건수, 첫 화면 숫자, VE 구역의 「실적 분석」(발주자 · 지역 · 환경 분야)을 함께 고친다. CM 막대는 `.tl` 의 `left` · `width`(2008 ~ 2028 = 100%), 끝나는 날은 `data-e`.
- 경력 일수(`.mm-days`)와 연 · 월(`.mm-career`)은 한 식에서 자동 계산한다. 숫자를 직접 적지 않는다.
- 판을 올리면 하단 판 표기와 이 파일을 함께 고친다.
