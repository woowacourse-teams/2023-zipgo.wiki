![집사의고민팀 프론트엔드 인프라 구성도](https://github.com/woowacourse-teams/2023-zipgo/assets/24777828/e52cba5f-6b22-4938-b59a-02ab6d08ff73)

### CI/CD
`Jenkins` `Github Webhook`

### Deploy with
`Docker` `Nginx`

전체적인 워크플로우는, 깃허브에서 dev 또는 main 브랜치로 머지를 하게 되면 
1. Github Webhook이 동작하여 Zipgo Infra server의 Jenkins에서 트리거가 됩니다.
2. Jenkins pipeline이 돌아갑니다.
    1. Clone Repo, 브랜치에 머지 된 내용을 기반으로 브랜치를 클론해옵니다.
    2. Dockerfile build, 도커파일을 빌드하여 도커 이미지를 생성합니다.
    3. Dockerhub push, 저희는 현재 가장 기본적인 Docker registry, Dockerhub를 사용해 이미지를 저장하고 있습니다.
    4. Deploy sshagent를 통해 Zipgo prod server에 접속하여 Dockerhub로 부터 이미지를 내려받고 도커 컨테이너를 구동합니다.
    5. 배포가 성공하면 Slack으로 배포 성공 / 실패 알림이 옵니다.

기본적으로 리액트 빌드 결과물은 배포 서버의 도커로 구동되어있는 nginx 컨테이너에 감싸져서 배포됩니다.

해당 컨테이너 내부에서 3000 포트로 바인딩되며, 프로덕션 서버에서는 리버스 프록시를 통해 80포트 또는 443포트(zipgo.pet)으로 포워딩됩니다.

> 2023년 8월 17일 기준
