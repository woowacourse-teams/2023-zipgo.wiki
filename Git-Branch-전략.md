

브랜치 | 설명
-- | --
**main** | 운영 브랜치, 개발 서버에서 문제가 없을시 main 브랜치에 merge
**develop** | 개발 브랜치, 개발한 기능을 dev 브랜치에 merge
**feature** | dev 브랜치에서 생성. dev 브랜치에 머지하면 삭제
**hotfix** | main 브랜치에서 생성


- 운영: `main`
- 베타: `develop`
- 핫픽스 대응: `hotfix` 브랜치
- 롤백 대응: 브랜치 마다 머지 전략 적용
  - `develop` → `main` : rebase 또는 merge commit
    - merge commit: 내가 머지를 했다 기록을 남겨야 할 때(default)
    - rebase merge: 이외
  - `feature` → `develop` : squash merge