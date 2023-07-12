
## Git Branch 전략
브랜치 | 설명
-- | --
**main** | 운영 브랜치, 개발 서버에서 문제가 없을시 main 브랜치에 merge
**develop** | 개발 브랜치, 개발한 기능을 dev 브랜치에 merge
**feature** | dev 브랜치에서 기능 구현을 위해 생성하는 브랜치(issue별 생성), dev 브랜치에 merge 후 삭제
**hotfix** | main 브랜치에서 급히 버그 픽스를 해야 할 때 생성하는 브랜치, main & dev 브랜치에 merge 후 삭제

## 상황별 Branch 관리 규칙
상황 | 브랜치
-- | --
**운영** | `main`
**베타** | `develop`
**핫픽스 대응** | `hotfix`
**롤백 대응** | 브랜치 마다 `merge` 전략 적용<br>- `develop` → `main` : merge commit 생성 또는 rebase<br>&ensp;- merge commit: 내가 머지를 했다 기록을 남겨야 할 때(default)<br>&ensp;- rebase merge: 이외<br>- `feature` → `develop` : squash merge