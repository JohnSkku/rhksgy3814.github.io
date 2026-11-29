# 김관효의 홈페이지

HTML과 CSS로 만든 개인 홈페이지입니다.

- 사이트: https://rhksgy3814.github.io

## 파일 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 홈페이지 내용 |
| `style.css` | 디자인 (다크 모드 지원) |
| `404.html` | 없는 주소에 접속했을 때의 페이지 |
| `favicon.svg` | 브라우저 탭 아이콘 |

## 로컬에서 실행

```bash
git clone https://github.com/rhksgy3814/rhksgy3814.github.io.git
cd rhksgy3814.github.io
python3 -m http.server 8000
```

브라우저에서 http://localhost:8000 에 접속합니다. 종료할 때는 `Ctrl+C`를 누릅니다.

## 수정 방법

- 내용은 `index.html`, 디자인은 `style.css`에서 수정합니다.
- 섹션을 추가하면 `index.html`의 `<nav>`에도 링크를 추가합니다.
- `main` 브랜치에 반영하면 GitHub Pages가 자동으로 배포합니다.