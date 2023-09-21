## 사용자 기준을 어떻게 잡아야 할까?

- 유사 서비스를 찾아보았습니다
반려동물 관련 업계 1위 : [펫프렌즈](https://n.news.naver.com/article/024/0000073685)

펫프렌즈의 MAU는 약 250만명입니다.
여기서, 1분당 실 사용자를 도출해보면,

<img width="568" alt="image" src="https://github.com/woowacourse-teams/2023-zipgo/assets/73161212/64df5d9c-1c7b-4c15-9472-6b0b38f97c81">

또한 선착순 기능과 같은 특정 시간에 트래픽이 몰릴법한 서비스도 아니고,
입

## 실험 환경

- SW: nGrinder
- HW: AWS EC2 t3.medium
- 초당 접속 사용자(vUser): 100명
- 대상 API: 반려동물 식품 조회 API

집사의고민 서비스가 인기가 많아져, 펫프렌즈의 약 1000배인 초당 100명의 사용자가 이용한다고 가정해보았습니다.
사용자의 인지시간은 1초며, 실험 대상 API는 메인 페이지에 있으며 서비스 핵심 기능인 반려동물 식품 조회 API입니다.

## 성능 테스트 결과
대상 API

톰캣 설정값은 기본값인 상태로 테스트를 진행하였습니다
<img width="1226" alt="image" src="https://github.com/woowacourse-teams/2023-zipgo/assets/73161212/00a9ea32-ce8d-4ea8-9984-8f9da730ccc3">

TPS(Transaction per Second)는 약 93 가량이 나왔습니다

먼저 쓰레드 풀 설정값을 변경해보았습니다.

쓰레드 풀을 300으로 증가시킨 후, 테스트를 진행하였습니다
<img width="1258" alt="image" src="https://github.com/woowacourse-teams/2023-zipgo/assets/73161212/5d3b43dd-6c67-42a3-b9e5-ddc8c2a09a2c">

TPS는 93.2가 나왔습니다.

다음으로, 쓰레드 풀을 10으로 설정한 후, 테스트를 진행하였습니다
<img width="1233" alt="image" src="https://github.com/woowacourse-teams/2023-zipgo/assets/73161212/681347a6-ecfa-4c2d-a9a0-f0216f55f7a2">

TPS는 93.7이 나왔습니다.

다음으로는 대기 큐의 사이즈를 조절해보겠습니다. (기본값은 100입니다)
먼저, 대기 큐의 사이즈를 200으로 설정한 후, 테스트를 진행하였습니다
<img width="1236" alt="image" src="https://github.com/woowacourse-teams/2023-zipgo/assets/73161212/9a293883-72e6-4b1c-b2fa-69a590bfc305">

TPS는 94.5가 나왔습니다.

다음으로, 대기큐의 사이즈를 기본값에서 줄여보았습니다.
<img width="1228" alt="image" src="https://github.com/woowacourse-teams/2023-zipgo/assets/73161212/aea22773-9ecd-4733-9907-fd137b7072dc">

TPS는 94.1이 나왔습니다.



## 
