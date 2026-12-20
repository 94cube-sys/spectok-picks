# 스펙톡 — 추천 제품 모음 (spectok-picks)

스펙톡 YouTube 채널(@spectok_kr)의 공식 추천 제품 모음 페이지입니다.

- 라이브: https://94cube-sys.github.io/spectok-picks/
- 채널: https://www.youtube.com/@spectok_kr

이 페이지는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.
가격·평점·배송 정보는 확인 시점(2026-12-21) 기준이며 변동될 수 있습니다.

## 구성
- `index.html` — 인포크링크 스타일 링크인바이오 (검색창, 번호순 컴팩트 리스트, 쿠팡 파트너스 고지)
  - 제품 추가: `index.html` 하단 `ITEMS` 배열에 항목 하나만 추가하면 됩니다 (`no: 2`, `name`, `price`, `cat`, `img`, `url`, `keywords`).
- `assets/pick-01.jpg` — PICK 01 썸네일 (AI 생성 참고 이미지)
- `assets/pick-02.jpg` — PICK 02 썸네일 (AI 생성 참고 이미지)
- `assets/pick-03.jpg` — PICK 03 썸네일 (AI 생성 참고 이미지)
- `assets/og.jpg` — OG 공유 이미지
- `assets/logo.png` — 스펙톡 프로필 로고
- `assets/mouse-vertical.png` — 이전 테마용 일러스트 (현재 페이지에서는 미사용)
- `.nojekyll` — GitHub Pages Jekyll 비활성화
