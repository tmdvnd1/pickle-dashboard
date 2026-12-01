# pickle-dashboard

매일 아침 갱신되는 모바일 현황판 (PWA). GitHub Pages로 배포됩니다.

https://tmdvnd1.github.io/pickle-dashboard/

## 구조

| 파일 | 역할 |
| --- | --- |
| `data.json` | 현황 데이터. **이 파일 하나만 갱신하면 화면 전체가 바뀝니다.** |
| `index.html` | 데이터를 읽어 렌더링하는 모바일 퍼스트 화면 |
| `manifest.webmanifest` | 홈 화면 추가용 앱 정보 (이름·아이콘·standalone·테마 컬러) |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | 앱 아이콘 |
| `sw.js` | 오프라인 캐시 (데이터는 항상 최신 우선) |

## 갱신 방법

1. `data.json`의 `updated_at`과 각 수치를 최신으로 고친다.
2. 커밋 후 `main` 브랜치에 푸시한다.
3. GitHub Pages 빌드가 끝나면 화면에 반영된다.

## 홈 화면에 추가

- 안드로이드 크롬: 우측 상단 ⋮ → **앱 설치** / **홈 화면에 추가**
- iOS 사파리: 공유 → **홈 화면에 추가**
