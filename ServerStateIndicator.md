```bash
src/components/top-side/ServerStateIndicator.js
```

## 개요
- 이 컴포넌트는 서버의 연결 상태에 대한 시각적 피드백을 제공하도록 설계되었습니다. 서버의 상태에 따라 업데이트되는 반응형 표시기를 생성합니다.

## 기능
- 가능한 상태는 ```full-connected```, ```half-connected```, ```disconnected``` 입니다.

### full-connected
- 서버와 서버의 모든 서비스가 작동 중. 녹색 원과 ```Beaver is connected :)``` 라는 메시지가 표시됨.

### half-connected
- 서버가 가동 중이지만, 일부 서비스가 제대로 작동하지 않을 수 있음. 주황색 원과 Beaver is not Connected:(``` 라는 메시지가 표시됨.

### disconnected
- 서버에 완전히 연결할 수 없음. 빨간색 원과 ```Server is Dead``` 라는 메시지가 표시됨.


## 구현 설명
### 서버 연결 검사
```js
useEffect(() => {
    const checkServerConnection = async () => {
      try {
        // 서버에 핑 보내기
        const response = await fetch("http://165.246.75.159:10100/ping");
        // console.log("현재 상태", response.status);
        // response.status === true : 웹, 모델 살아있음
        // response.status === false : 웹은 살고, 모델 죽음
        // 에러 404 : 웹 서버도 죽음.

        if (response.status) {
          // 서버로부터 응답이 오면 server state를 full-connected로 변경
          dispatch(updateServerState("full-connected"));
        } else {
          // 서버로부터 응답이 오지 않으면 server state를 half-connected로 변경
          dispatch(updateServerState("half-connected"));
        }
      } catch (error) {
        // 에러가 발생하면 server state를 disconneted로 변경
        dispatch(updateServerState("disconnected"));
      }
    };

    // 컴포넌트가 마운트되면 초기에 한 번 서버 상태를 확인
    checkServerConnection();

    // 일정 간격으로 서버 상태를 주기적으로 확인
    const intervalId = setInterval(checkServerConnection, 20000);

    // 컴포넌트가 언마운트되면 인터벌 클리어
    return () => clearInterval(intervalId);
  }, []);
```
- 컴포넌트가 마운트되면 지정된 서버 URL(핑 엔드포인트)로 request 요청을 하는 비동기 함수인 cherckServerConnection이 시작됩니다. 그 응답을 기반으로 server의 상태를 세 가지 상태 중 하나로 업데이트 합니다.

