<img src="https://user-images.githubusercontent.com/24777828/261219445-ae658369-229e-4c93-9a92-26c32e5f194a.gif" width="600px" alt="사용자 인터랙션 테스트 화면 예시"/>

## ✨ 테스트 도구
- Storybook
## ✨ 테스트 전략
- 재사용할 수 있는 컴포넌트(ex. Button, Input): Storybook을 통한 렌더링 테스트
- 조건(사용자 인터랙션)에 따라 UI가 변경되는 컴포넌트(ex. Form): Storybook, RTL을 통한 사용자 인터랙션 테스트
    - validation이 들어가는 부분
    - 사용자 인터랙션에 따라 UI가 변경되는 부분

