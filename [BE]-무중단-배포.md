사용한 스크립트는 다음과 같습니다

```shell
#!/bin/sh
echo "> 현재 구동중인 서버 포트 확인"
RESPONSE_8080=$(curl -s http://localhost:8080/actuator/health)
echo "> $RESPONSE_8080"

UP_COUNT=$(echo $RESPONSE_8080 | grep 'UP' | wc -l)
if [ $UP_COUNT -ge 1 ]
then # $UP_COUNT >= 1 ("UP" 문자열이 있는지 검증)
  IDLE_PROFILE=dev2
  IDLE_PORT=8081
else
  IDLE_PROFILE=dev1
  IDLE_PORT=8080
fi

echo "> $IDLE_PROFILE 에서 구동중인 애플리케이션 pid 확인"
IDLE_PID=$(pgrep -f ${IDLE_PORT}-zipgo-backend-0.0.1-SNAPSHOT.jar)
echo "> pid: $IDLE_PID"

if [ -z "$IDLE_PID" ]
then
  echo "> 구동중인 서버가 없습니다"
else
  echo "> kill -9 $IDLE_PID"
  sudo kill -9 $IDLE_PID
  sleep 5
fi

echo "> 신버전을 배포합니다"
echo "> 배포할 프로필 $IDLE_PROFILE"
echo "> 배포할 포트 $IDLE_PORT"
sudo chmod +x ~/${IDLE_PORT}-zipgo-backend-0.0.1-SNAPSHOT.jar
sudo nohup java \
-Dspring.profiles.active=$IDLE_PROFILE \
-Dspring.config.import=file:/home/ubuntu/env.properties \
~/${IDLE_PORT}-zipgo-backend-0.0.1-SNAPSHOT.jar > ~/application.log 2>&1 &

echo "> $IDLE_PROFILE 30초 후 Health check 시작"
echo "> curl -s http://localhost:$IDLE_PORT/actuator/health "
sleep 30

for retry_count in {1..5}
do
  RESPONE=$(curl -s http://localhost:$IDLE_PORT/actuator/health)
  up_count=$(echo $RESPONE | grep 'UP' | wc -l)

  if [ $up_count -ge 1 ]
  then # $up_count >= 1 ("UP" 문자열이 있는지 검증)
      echo "> Health check 성공"
      break
  else
      echo "> Health check의 응답을 알 수 없거나 혹은 status가 UP이 아닙니다 "
      echo "> Health check: ${RESPONE}"
  fi

  if [ $retry_count -eq 10 ]
  then
    echo "> Health check 실패 "
    echo "> 배포를 종료합니다"
    exit 1
  fi

  echo "> Health check 실패 재시도..."
  sleep 10
done

echo "> 리버스 프록시 대상 포트를 변경합니다"
sleep 1

echo "> 전환할 포트: $IDLE_PORT"
echo "set \$service_url http://127.0.0.1:${IDLE_PORT};" |sudo tee /etc/nginx/conf.d/service-url.inc
echo "> Nginx Reload"
sudo service nginx reload

if [ $IDLE_PORT -eq 8081 ]
then
    FORMER_PID=$(sudo netstat -lntp | grep 8080 | awk '{print $7}' | cut -d'/' -f1)
else
    FORMER_PID=$(sudo netstat -lntp | grep 8081 | awk '{print $7}' | cut -d'/' -f1)
fi

echo "> 이전 서버를 종료합니다"
sudo kill -15 $FORMER_PID

echo "> 완료"
```