# 쿠템연구소 — 쇼츠 속 상품 번호 쇼룸

유튜브 쇼츠 **쿠템연구소** [@kutemlab](https://www.youtube.com/@kutemlab) 에 나온 상품을
**번호 하나로** 찾는 모바일 쇼룸입니다. 쿠팡 파트너스 대가성 고지를 상단·하단에 표시합니다.
정적 페이지라 운영 비용 **0원**이고, GitHub Pages(`main` 브랜치 루트)로 배포됩니다.

- 쇼룸(전체 목록): https://eraijeffkim-prog.github.io/sonhaetem-showroom/
- 상품 1개 직통: `https://eraijeffkim-prog.github.io/sonhaetem-showroom/?p=02`
- 카톡 선물하기 쇼룸(`/gift/`)은 별도 채널입니다. **이 문서의 규칙은 루트 쇼룸에만 적용됩니다.**

## 구성

`index.html` · `style.css` · `products.json` · `favicon.svg` · `images/{번호}.jpg`

## 화면 동작

| 주소 | 화면 |
|---|---|
| `/` | 상단 고정 검색바 + 카테고리 칩 + 사진 카드 목록 |
| `/?p=02` | **#02 상품 1개만** 큼직한 단독 카드 (검색·목록 숨김, 맨 아래 '전체 추천템 보기') |
| `/?q=02`, `/?id=02`, `/#02` | 위와 같은 단독 화면 (번호일 때) |
| `/?q=가습기` | 목록에서 상품명·브랜드·키워드 검색 |
| `/?c=식품` | 카테고리 칩 선택 상태 |

- 번호는 `02`, `#02`, `2` 모두 같은 상품입니다.
- 상품 사진만 봐도 무슨 상품인지 알 수 있게 카드마다 실제 상품 사진을 넣습니다.

## 상품 추가 / 링크 연결

**`products.json` 한 파일만** 고치면 됩니다. (코드 수정 불필요)

```json
{
  "num": "07",
  "title": "상품명",
  "brand": "BRAND",
  "category": "식품",
  "hook": "영상에서 말한 한 줄 소구점",
  "keywords": ["검색어", "별칭"],
  "url": "https://link.coupang.com/a/xxxxxx",
  "status": "live",
  "image": "images/07.jpg"
}
```

| 키 | 필수 | 설명 |
|---|---|---|
| `num` | O | 두 자리 번호(`"07"`). 검색·정렬·직통 주소(`?p=07`) 기준. 중복은 코드가 자동 제거 |
| `title` | O | 상품명 |
| `image` | O | 저장소 안 상품 사진 경로. **실제 상품 사진**을 넣고 눈으로 확인 |
| `url` | O | **쿠팡 파트너스 단축 링크**(`https://link.coupang.com/a/...`). 비우면 버튼이 "쿠팡 링크 준비중"으로 표시되어 잘못된 링크가 노출되지 않습니다 |
| `category` | 권장 | 카테고리 칩이 이 값으로 자동 생성됩니다 (`생활가전`, `주방·생활`, `식품`, `뷰티`, `패션·기타`, `디지털·기타`) |
| `status` | 권장 | `live` / `preparing` |
| `brand` `hook` `keywords` | 선택 | 카드 표시·검색용 |

### 링크 넣기 전 확인

- 링크를 **한 번 눌러서 우리가 소개한 상품 페이지로 가는지** 확인하고 넣습니다.
  `link.coupang.com/a/...` 는 상품이 아니라 **골드박스 랜딩**으로 가는 경우가 있어,
  반드시 상품명이 보이는지 확인해야 합니다.
- 쿠팡 파트너스 링크는 **본인 계정에서 발급한 단축 링크**만 씁니다. 주소를 직접 조립하지 않습니다.
- 가격·재고는 적지 않습니다(쿠팡에서 실시간 확인). 쇼룸은 안내용입니다.
- 대가성 고지 문구는 **지우지 마세요.**

## 네템연구소 쇼룸 (`/naver/`)

유튜브 쇼츠 **네템연구소** [@netemlab](https://www.youtube.com/@netemlab) 전용 **네이버 쇼핑 커넥트** 쇼룸입니다.
같은 저장소에서 폴더만 나뉘어 배포되며, 코드·규칙은 루트 쇼룸과 같습니다(화이트 + 네이버 그린 `#03C75A`).

- 목록: https://eraijeffkim-prog.github.io/sonhaetem-showroom/naver/
- 상품 1개 직통: `https://eraijeffkim-prog.github.io/sonhaetem-showroom/naver/?p=06`
- 파일: `naver/index.html` · `naver/style.css` · `naver/products.json` · `naver/img/{번호}.jpg`
- 숫자 번호는 쇼츠와 같은 번호를 씁니다(`#06`, `#13` …).

`naver/products.json`은 루트와 **같은 필드 구조**이고, `url`만 **네이버 쇼핑 커넥트 제휴 링크**입니다.

| 항목 | 값 |
|---|---|
| `url` | `https://naver.me/...` 또는 `https://brandconnect.naver.com/affiliates/...` (비우면 버튼이 "링크 연결 준비중") |
| `image` | `img/{번호}.jpg` (경로가 `/naver/` 기준) |
| `shop.disclosure` | "이 포스팅은 네이버 쇼핑 커넥트 활동의 일환으로, 판매 발생 시 수수료를 제공받습니다." — 지우지 않습니다 |
| `shop.updated` | 목록 상단 `YYYY.MM.DD 기준` 표시 |

링크를 넣기 전에 **실제로 눌러서 우리가 소개한 상품이 맞는지** 확인합니다(같은 상품이라도 용량·구성이 다를 수 있음).

## 카템연구소 쇼룸 (`/gift/`)

유튜브 쇼츠 **카템연구소** [@sunmulmemo](https://www.youtube.com/@sunmulmemo) 전용 **카톡 선물하기 큐레이터** 쇼룸입니다.
같은 저장소에서 폴더만 나뉘어 배포되며(카카오 옐로우 `#fee500`), 상품 스키마는 루트 쇼룸과 같고 `url`만 **카톡 선물하기 큐레이터 링크**입니다.

- 목록: https://eraijeffkim-prog.github.io/sonhaetem-showroom/gift/
- 상품 1개 직통: `https://eraijeffkim-prog.github.io/sonhaetem-showroom/gift/?p=13`
- 파일: `gift/index.html` · `gift/style.css` · `gift/products.json` · `gift/img/{번호}.jpg`

### 공식 오픈채팅방 (고정 링크 — 지우지 않음)

- `카템연구소` 공식 카카오톡 오픈채팅방: **https://open.kakao.com/o/g4SHB70i**
- `/gift/` 상단 배너 버튼 `#openchat`(`🎁 카톡 선물하기 핫딜 오픈채팅방 입장하기`, 새 창)과 하단 `#footChat`에 걸려 있습니다.
  상품 1개 직통 화면(`?p=`)에서도 상단에 그대로 보입니다.
- 이 링크는 **카톡 쇼룸(`/gift/`)에만** 넣습니다. 쿠템(`/`)·네템(`/naver/`)에는 넣지 않습니다.

## 로컬 확인

```bash
python3 -m http.server 8000
# http://localhost:8000        (전체 목록)
# http://localhost:8000/?p=02  (상품 1개 단독)
```
