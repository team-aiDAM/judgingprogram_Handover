# 천안시 심사 시스템 — 인수인계 문서

CheonAhn(천안시) 브레이킹 배틀 심사 시스템(`cheonAhn_judgement`)의 인수인계 문서를 공개하는 사이트입니다.

- 실제 문서 내용: [`content/`](./content) 폴더
- 정적 사이트 생성: [Quartz](https://quartz.jzhao.xyz/) (Obsidian vault → 웹사이트)
- 배포: GitHub Pages (`.github/workflows/deploy.yml`, `main` 브랜치에 푸시하면 자동 배포)

## 로컬에서 미리보기

```bash
npm install
npx quartz build --serve
```

## 문서 갱신 방법

`content/` 안의 `.md` 파일을 수정하고 커밋 → `main`에 푸시하면 GitHub Actions가 자동으로 다시 빌드해서 배포합니다.
