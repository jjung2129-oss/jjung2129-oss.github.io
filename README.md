# 생활비·여행비 아끼는 실전 노트

깃허브 페이지스(GitHub Pages)로 운영되는 무료 정적 블로그입니다.

- 저장소: https://github.com/jjung2129-oss/jjung2129-oss.github.io
- 사이트: https://jjung2129-oss.github.io/
- 배포: `main` 브랜치 루트 (`/`) → GitHub Pages 자동 배포 (`.nojekyll` 포함, 빌드 도구 없음)

## 폴더 구조

```
.
├── index.html                 # 홈: 카테고리 3개 + 최신 글 목록
├── about.html                 # 블로그 소개
├── privacy.html               # 개인정보처리방침 (쿠키·제3자 광고 안내 포함)
├── style.css                  # 공통 스타일 (모바일 우선, 외부 의존성 없음)
├── favicon.svg                # 파비콘
├── robots.txt                 # 크롤링 허용 + 사이트맵 위치
├── sitemap.xml                # 사이트맵 (글 추가 시 URL 추가)
├── .nojekyll                  # Jekyll 처리 비활성화
└── posts/
    ├── posts.json             # 글 목록 JSON 인덱스 (자동 발행용)
    ├── _template.html         # 새 글 작성용 템플릿 (noindex)
    └── YYYY-MM-DD-slug.html   # 개별 글 파일
```

## 카테고리

- `여행 특가·경유 팁`
- `생활 핫딜·혜택`
- `소비자 권리·지원금`

## 새 글 추가 방법 (일일 자동 발행용)

1. `posts/_template.html`을 복사해 `posts/{YYYY-MM-DD}-{slug}.html` 파일을 만듭니다.
   - `<title>`, `<meta name="description">`, `canonical`, Open Graph, JSON-LD, 본문을 사실에 맞게 채웁니다.
   - 카테고리 배지는 위 세 가지 중 하나를 그대로 사용합니다.
2. `posts/posts.json`의 `posts` 배열 맨 앞에 새 항목을 추가하고 `updated` 날짜를 갱신합니다.
   - 필드: `slug`, `title`, `date`, `category`, `summary` (배열은 최신 순 정렬 유지).
3. `index.html`에서 해당 카테고리 섹션의 글 목록 맨 위에 글 카드를 추가합니다.
   - 첫 글이 올라오는 카테고리의 "준비 중" 카드(`post-card--placeholder`)는 실제 글 카드로 교체합니다.
   - 카테고리 카드의 글 개수(`cat-count`)도 함께 갱신합니다.
4. `sitemap.xml`에 새 글 URL(`https://jjung2129-oss.github.io/posts/{slug}.html`)을 추가합니다.
5. `git add -A && git commit -m "post: ..." && git push origin main` → 1~2분 뒤 사이트에 반영됩니다.

## 작성 원칙

- 가격·수치에는 **조회 날짜와 기준**(예: 성인 1인, 이코노미 왕복 직항, 3박)을 반드시 함께 적습니다.
- 직접 확인하지 않은 숫자·링크는 넣지 않습니다. 숙소 가격처럼 조건에 따라 달라지는 값은 "1박 최저가, 세금·수수료·잔여 객실에 따라 달라질 수 있음"을 함께 명시합니다.
- 실명·이메일·전화번호·예약번호·계정 잔액 등 개인정보는 절대 적지 않습니다.
- 제휴 링크가 아직 없는 글에는 가짜 링크나 제휴 고지를 넣지 않고, 본문의 `<!-- 제휴링크 삽입 위치 -->` 주석 자리에만 나중에 추가합니다. 제휴 링크가 실제로 들어간 경우에만 본문 하단에 제휴 고지를 표시합니다.
- 광고는 Google AdSense 게시자 코드로 운영하며(사이트 검토·승인 후 게재), `privacy.html`과 `about.html`에 함께 안내합니다.

## 로컬 미리보기

```bash
python3 -m http.server 8000
# http://localhost:8000/
```
