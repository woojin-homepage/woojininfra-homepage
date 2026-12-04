# 우진인프라텍 홈페이지

(주)우진인프라텍 공식 홈페이지(https://woojininfra.co.kr) 소스입니다.

## 폴더 구성

| 경로 | 내용 |
|---|---|
| `site/index.html` | 페이지 뼈대, 검색엔진용 정보(제목·설명·대표 주소·네이버 인증) |
| `site/content.js` | 회사 정보, 기술·공법, 장비, 시공실적 등 **내용** |
| `site/app.js` | 화면을 그리는 코드 |
| `site/styles.css` | 디자인 |
| `site/assets/` | 사진, 도면, 로고 |
| `site/robots.txt`, `site/sitemap.xml` | 검색엔진 안내 파일 |
| `vercel.json` | Vercel 배포 설정 (`site` 폴더를 그대로 게시, 빌드 없음) — 2026-12 이후 게시 위치 |
| `netlify.toml` | 예전 Netlify 배포 설정 (이전 완료 후 정리 예정) |

## 수정 원칙

- 이 저장소는 공개 저장소입니다. 비밀번호·토큰, 개인정보, 공개 승인 전 자료는 올리지 않습니다.
- 내용 수정은 주로 `site/content.js`에서 합니다.
- 실제 홈페이지 반영은 미리보기 확인과 회사 승인 후에 합니다.
- `index.html`의 대표 주소(canonical), 네이버 인증 태그, `robots.txt`, `sitemap.xml`은 검색 노출과 연결되어 있으므로 함부로 바꾸지 않습니다.

## 컴퓨터에서 미리 보기

    python -m http.server 8000 --bind 127.0.0.1 --directory site

실행 후 http://127.0.0.1:8000 을 엽니다.
