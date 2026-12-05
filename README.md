# 모르면 손해템 — 쇼츠 번호 쇼룸

유튜브 쇼츠 [@sonhaetem](https://www.youtube.com/@sonhaetem) 에 나온 상품을 **번호로 찾는** 모바일 쇼룸입니다.
정적 페이지라 운영 비용 **0원**이고, GitHub Pages(`main` 브랜치 루트)로 배포됩니다.

- 사이트: https://eraijeffkim-prog.github.io/sonhaetem-showroom/
- 구성: `index.html` · `style.css` · `products.json` · `favicon.svg`

## 번호 규칙

카드의 `#01`, `#02` … 번호는 **쇼츠 영상에 붙는 번호와 같아야 합니다.**
영상에서 "1번"이라고 말했으면 쇼룸의 `01`이 그 상품이어야 합니다. 번호를 바꾸면 시청자가 못 찾습니다.

## 상품 추가 / 링크 연결

**`products.json` 한 파일만** 고치면 됩니다. 코드는 손대지 마세요.
(`fetch`가 캐시를 무시하도록 되어 있어, `git push` 후 1분 안에 반영됩니다.)

```json
{
  "num": "07",
  "title": "상품명",
  "brand": "BRAND",
  "category": "카테고리",
  "hook": "영상에서 말한 한 줄 소구점",
  "keywords": ["검색어", "별칭", "영문명"],
  "url": "https://link.coupang.com/a/xxxxxx",
  "status": "live"
}
```

| 키 | 필수 | 설명 |
|---|---|---|
| `num` | O | 두 자리 번호(`"07"`). 검색·정렬 기준 |
| `title` | O | 상품명 |
| `url` | O | **쿠팡 파트너스 단축 링크**(`https://link.coupang.com/a/...`). 비워두면 버튼이 "링크 연결 준비중"으로 표시되고 잘못된 링크가 노출되지 않습니다 |
| `status` | 권장 | `live` / `preparing` (표시용) |
| `hook` `category` `brand` `keywords` | 선택 | 카드 표시·검색용 |

### 링크 넣기 전 확인

- 링크를 **한 번 눌러서 우리가 소개한 상품 페이지로 가는지** 확인하고 넣습니다. 다른 상품으로 가면 수수료도 안 잡히고 시청자 신뢰가 깨집니다.
- 쿠팡 파트너스 링크는 반드시 **본인 계정에서 발급한 단축 링크**를 씁니다. 주소를 직접 조립하지 않습니다.

### 주의

- JSON은 **쉼표** 규칙을 지키세요. 객체 사이 쉼표가 빠지거나 마지막 객체 뒤에 쉼표가 있으면 페이지에 "상품 정보를 불러오지 못했습니다"가 뜹니다.
- 가격·재고는 적지 않습니다(쿠팡에서 실시간 확인). 쇼룸은 안내용입니다.
- 상단 고지 문구(쿠팡 파트너스 수수료)는 **지우지 마세요.**

## 검색 동작

- `01`, `#01`, `1` 모두 같은 상품으로 찾아집니다.
- 상품명·카테고리·키워드 실시간 검색(여러 단어 AND).
- `?q=01` 처럼 URL로 바로 검색됩니다: `https://eraijeffkim-prog.github.io/sonhaetem-showroom/?q=01`

## 로컬 확인

```bash
python3 -m http.server 8000
# http://localhost:8000
```
