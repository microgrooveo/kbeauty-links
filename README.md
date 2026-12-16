# The K-Beauty Insider · Curated Picks (kbeauty-links)

인스타그램 **`@thekbeautyinsider`(미국)** · **`@thekbeautyinsider_jp`(일본)** 프로필 링크용
**K-뷰티 제품 링크 모음 페이지**입니다. GitHub Pages 정적 호스팅만으로 동작합니다.

- 배포 주소: <https://microgrooveo.github.io/kbeauty-links/>
- 일본어 보기: <https://microgrooveo.github.io/kbeauty-links/?lang=ja> (우측 상단 `日本語` 버튼과 동일)

## 구조

| 파일 | 역할 |
|---|---|
| `index.html` | 화면(카드 목록·검색·영/일 전환·대가성 고지) |
| `products.json` | 상품 데이터 — **여기만 고치면 페이지에 자동 반영** |
| `assets/p01.jpg…` | 상품 이미지 (브랜드 공식 팩샷) |

## 새 상품 추가 (최신이 1번)

`products.json`의 `products` 배열 맨 앞에 한 덩어리 추가 → `no`를 기존 번호+1로 다시 매기고 커밋.
페이지는 `no` 내림차순(최신 먼저)으로 정렬합니다.

```json
{
  "no": "02",
  "brand": "Brand name (official spelling)",
  "name_en": "Full product name in English",
  "name_ja": "日本語の商品名",
  "short_en": "One or two lines — English",
  "short_ja": "1〜2行 — 日本語",
  "price": 24500,
  "priceLabel": "₩24,500",
  "priceNote": "≈ $18 · ¥2,980",
  "platform": "Olive Young",
  "badges": ["1+1 SET", "SPF50+ PA++++", "OY #43"],
  "image": "assets/p02.jpg",
  "link": "https://oy.run/단축코드",
  "checked": "2026-12-17",
  "tags": ["검색", "동의어", "한국어", "日本語"]
}
```

- `platform`: `Olive Young`(→ `oy.run` 링크) 또는 `MUSINSA`(→ `musinsa.com/curator/...`). CTA 문구가 플랫폼에 맞게 바뀝니다.
- `price`는 **한국 판매가(원)**. `priceNote`는 참고용 환산(≈ 표기 유지).
- `badges`: `1+1`·`SET`이 들어가면 로즈, `Awards`·`SPF`·`ranking`이 들어가면 그린, 나머지는 그레이.
- `checked`: 가격·랭킹을 확인한 날짜.

## 대가성 고지 (필수)

- 올리브영: `이 포스팅은 올리브영 쇼핑 큐레이터 활동의 일환으로, 구매가 발생할 경우 일정액의 수수료를 제공받습니다.`
- 무신사: `본 링크는 무신사 큐레이터 활동의 일환으로, 링크를 통해 구매 시 일정 수수료를 제공받습니다.`
- 페이지 상단 고정 바(`AD`)와 본문·푸터에 영문·일문·국문으로 표기되어 있습니다. **이 문구는 지우지 않습니다.**

## 이미지

브랜드 공식 팩샷만 사용합니다(올리브영·무신사 상품 이미지, 브랜드 공식몰). 일반인 후기 사진·AI 생성 이미지는 쓰지 않습니다.
