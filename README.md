# son9ih.github.io

Inhyuck Song의 개인 홈페이지입니다. [AcadHomepage](https://github.com/RayeRen/acad-homepage.github.io) 템플릿(MIT License) 기반의 Jekyll 사이트이며, GitHub Pages가 자동으로 빌드합니다.

## 내용 수정

| 무엇을 | 어디서 |
| --- | --- |
| 본문 (소개, News, Educations, Publications, Experiences) | `_pages/about.md` |
| 이름, 한 줄 소개, 이메일, GitHub / Google Scholar / LinkedIn 링크 | `_config.yml` 의 `author` 항목 |
| 프로필 사진 | `images/profile.jpg` 파일 교체 |
| 상단 메뉴 | `_data/navigation.yml` |
| CV | PDF를 `assets/` 에 넣고 `_pages/about.md` 의 주석 처리된 문장 사용 |

## 로컬 미리보기

```bash
bundle install
bash run_server.sh   # http://localhost:4000
```

## 배포

`son9ih/son9ih.github.io` 이름의 공개 저장소 `main` 브랜치에 push하면 https://son9ih.github.io 로 배포됩니다.
