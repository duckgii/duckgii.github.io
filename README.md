<div align="center">

# duckgii 데일리 IT 브리핑

**매일 아침 AI 비서가 모으고, 나는 읽고 생각하는 IT 뉴스 블로그**

[![Blog](https://img.shields.io/badge/Blog-duckgii.github.io-2F81F7?style=flat-square&logo=githubpages&logoColor=white)](https://duckgii.github.io)
[![Deploy](https://img.shields.io/github/actions/workflow/status/duckgii/duckgii.github.io/pages-deploy.yml?style=flat-square&label=deploy)](https://github.com/duckgii/duckgii.github.io/actions)
[![Last post](https://img.shields.io/github/last-commit/duckgii/duckgii.github.io?style=flat-square&label=last%20post)](https://github.com/duckgii/duckgii.github.io/commits/main)
![Jekyll](https://img.shields.io/badge/Jekyll-Chirpy-CC0000?style=flat-square&logo=jekyll&logoColor=white)
![AI](https://img.shields.io/badge/Written%20by-Aside%20AI-6E56CF?style=flat-square)

</div>

---

## 소개

IT와 AI 중심의 **데일리 시사 브리핑 블로그**입니다. 매일 07:30, AI 비서(Aside) 루틴이 지난 24시간의 뉴스를 수집하고 요약해서 글로 올립니다.

- 기사 제목은 모두 **원문 링크**로 연결됩니다.
- IT 기사에는 **면접 포인트**(문제, 해결 기술, 리스크)를 붙입니다.
- 오늘의 키워드는 **태그**로 달아 키워드별로 모아 볼 수 있습니다.

## AI 사용 원칙

| | 담당 |
|---|---|
| 뉴스 수집, 요약, 게시 | AI 비서 (봇 계정 [@shinyeonggi](https://github.com/shinyeonggi)으로 커밋) |
| 읽고 생각 정리, 백준 풀이 | 나 ([@duckgii](https://github.com/duckgii)) |

> AI가 만든 커밋은 봇 계정으로 분리합니다. 그래서 제 GitHub 잔디에는 제가 직접 한 작업만 남습니다.

## 구조

```text
_posts/      날짜별 브리핑 글 (YYYY-MM-DD-briefing-YYYY-MM-DD.md)
_tabs/       소개, 카테고리, 태그, 아카이브
_config.yml  사이트 설정 (Chirpy 테마)
```

## 기술

- [Jekyll](https://jekyllrb.com) + [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) 테마
- GitHub Actions로 빌드, GitHub Pages로 배포
- 글 작성 자동화: Aside 루틴 + GitHub MCP

## 실제 화면

| 홈 | 글 |
|:--:|:--:|
| <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/duckgii.github.io/10-site-home.png" width="420" alt="홈"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/duckgii.github.io/11-site-post.png" width="420" alt="글"> |

| 태그 | 아카이브 | 소개 |
|:--:|:--:|:--:|
| <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/duckgii.github.io/13-site-tags.png" width="280" alt="태그"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/duckgii.github.io/14-site-archives.png" width="280" alt="아카이브"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/duckgii.github.io/12-site-about.png" width="280" alt="소개"> |

## 실행 가이드

내 컴퓨터에서 블로그를 띄워 보고, 글을 추가해 배포하는 순서입니다.

### 준비물

| 필요한 것 | 설치 | 확인 |
|:--|:--|:--|
| Git | macOS `xcode-select --install`, Ubuntu `sudo apt install git` | `git --version` |
| Ruby 3.x와 Bundler | macOS `brew install ruby`, Ubuntu `sudo apt install ruby-full build-essential` | `ruby -v`, `bundle -v` |

아래 화면은 Ruby 3.3, Bundler 2.5에서 찍었습니다.

### 1단계. 코드 받기

```bash
git clone https://github.com/duckgii/duckgii.github.io.git
cd duckgii.github.io
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/duckgii.github.io/01-clone.png" width="720" alt="1단계: 코드 받기">

`_config.yml`, `_posts`, `_tabs`, `Gemfile`이 보이면 됩니다.

### 2단계. Ruby 버전 확인

```bash
ruby -v && bundle -v
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/duckgii.github.io/02-ruby.png" width="720" alt="2단계: Ruby 버전">

### 3단계. 의존성 설치

```bash
bundle install
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/duckgii.github.io/03-bundle.png" width="720" alt="3단계: bundle install">

마지막에 `Bundle complete!`가 나오면 끝입니다. 처음에는 gem 60여 개를 받아서 시간이 조금 걸립니다.

### 4단계. 빌드

```bash
bundle exec jekyll build
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/duckgii.github.io/04-build.png" width="720" alt="4단계: jekyll build">

결과물은 `_site/` 폴더에 생깁니다.

### 5단계. 로컬 서버 실행

```bash
bundle exec jekyll serve
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/duckgii.github.io/05-serve.png" width="720" alt="5단계: jekyll serve">

`Server address: http://127.0.0.1:4000/`이 나오면 브라우저로 그 주소를 엽니다. 위 화면은 `--detach`로 띄운 것이라 터미널이 바로 돌아왔고, 이때는 `pkill -f jekyll`로 서버를 끕니다. `--detach` 없이 띄웠다면 `Ctrl + C`로 끕니다.

### 6단계. 브라우저에서 확인

| `http://127.0.0.1:4000/` | 글 페이지 | 태그 |
|:--:|:--:|:--:|
| <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/duckgii.github.io/06-local-home.png" width="280" alt="로컬 홈"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/duckgii.github.io/07-local-post.png" width="280" alt="로컬 글"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/duckgii.github.io/09-local-tags.png" width="280" alt="로컬 태그"> |

### 7단계. 글 추가하기

`_posts/` 폴더에 `YYYY-MM-DD-제목.md` 파일을 만들고, 맨 위에 제목, 날짜, 카테고리, 태그를 적은 머리말(front matter)을 둡니다. 실제 글은 이렇게 시작합니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/duckgii.github.io/08-post-file.png" width="720" alt="7단계: 글 파일 머리말">

저장하고 `bundle exec jekyll serve`를 다시 띄우면 새 글이 홈에 나옵니다.

### 8단계. 배포

`main`에 push하면 GitHub Actions의 `Build and Deploy` 워크플로가 빌드해서 GitHub Pages에 올립니다. 실행 기록은 Actions 탭에서 볼 수 있고, 1분 안팎이면 끝납니다.

```bash
git add _posts/2026-12-03-새-글.md
git commit -m "새 글"
git push
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/duckgii.github.io/15-deploy-actions.png" width="720" alt="8단계: 배포 기록">

새 저장소에서 처음 배포한다면 Settings > Pages의 Source를 `GitHub Actions`로 바꿔야 배포가 됩니다.

### 자주 나는 문제

| 증상 | 해결 |
|:--|:--|
| 배포 워크플로가 빨간 X로 실패 | 위 배포 기록의 두 번째 줄(#3)이 그런 경우입니다. 글 안 기사 링크가 `http://`라서 빌드 뒤 링크 검사(html-proofer)에서 걸렸고, 링크를 `https://`로 바꾼 #4에서 통과했습니다. |
| push했는데 사이트가 그대로 | 배포가 끝나도 브라우저 캐시 때문에 예전 홈이 보일 수 있습니다. 새로고침하거나 주소 뒤에 `?v=1`처럼 아무 값을 붙여 엽니다. |

<div align="center">

[블로그 보러 가기](https://duckgii.github.io) · [소개](https://duckgii.github.io/about/)

</div>
