# 성아영 프론트엔드 포트폴리오 — GitHub Pages 배포

이 폴더의 파일을 그대로 올리면 **https://ayeong333-boop.github.io/** 에서 열립니다.
(PDF 안의 웹포트폴리오 링크도 이 주소로 되어 있습니다.)

## 1. 저장소 만들기
1. GitHub 로그인 → 오른쪽 위 **+ → New repository**
2. Repository name: **`ayeong333-boop.github.io`** (정확히 이 이름이어야 위 주소가 됩니다)
3. **Public** 선택 → Create repository

## 2. 파일 올리기
1. 저장소 화면에서 **uploading an existing file** 클릭
2. zip을 푼 폴더 안의 파일을 전부 끌어다 놓기
   - `index.html`, `portfolio.pdf`, `assets/` 폴더(architecture.jpg, erd.png)
   - `portfolio_pdf_source.html`, `README.md`는 올려도 되고 안 올려도 됩니다
3. 아래 **Commit changes** 클릭

## 3. Pages 켜기
1. 저장소 **Settings → Pages**
2. Source: **Deploy from a branch**, Branch: **main / (root)** → Save
3. 1~2분 뒤 https://ayeong333-boop.github.io/ 접속 확인

## 4. 제출 전 확인
- [ ] 시크릿 창에서 사이트가 열린다
- [ ] 첫 화면 "PDF 포트폴리오" 버튼을 누르면 PDF가 열린다
- [ ] "대표 프로젝트 보기"를 누르면 Case Study가 열린다 (아키텍처·ERD 그림 보임)
- [ ] PDF 표지의 WEB PORTFOLIO 링크를 누르면 사이트가 열린다

※ 저장소 이름을 다르게(예: `portfolio`) 만들면 주소가 https://ayeong333-boop.github.io/portfolio/ 로 바뀌니,
  그 경우 PDF 속 링크도 바꿔야 합니다.
