```shell
src/components/main/input/UserInput.js
```

## 개요
- UserInput 컴포넌트는 채팅 구현의 핵심이며, 입력 필드와 버튼을 사용해 사용자 상호작용을 관리하도록 설계되었습니다.

## 기능

- 메시지 입력: 사용자가 채팅 서비스에 보낼 메시지를 입력할 수 있습니다.
- 파일 업로드: FileInputButton.js와 같은 파일 입력 버튼을 통합하여 사용자가 메시지의 일부로 파일을 업로드할 수 있도록 지원합니다.
- 전송 버튼: 사용자의 메시지 전송을 트리거하는 버튼입니다. 메시지 입력 필드에 텍스트가 입력되어야만 활성화됩니다.

## 상태 변수

```js
  const currentState = useSelector((state) => state.appState.currentState);
  const isConnected = useSelector((state) => state.connected.isConnected);

  // 이 컴포넌트에서 사용할 상태변수들
  const loading = useSelector((state) => state.chatVar.loading);
  const message = useSelector((state) => state.chatVar.message);
```

### message: 사용자 입력 메시지
- 사용자가 입력 필드에 입력하는 메시지를 저장합니다.
- React의 useState 훅을 사용하여 이 상태를 초기화하고 업데이트합니다. 사용자가 입력 필드에 텍스트를 입력할 때마다, setMessage 함수를 호출하여 message 상태를 해당 텍스트 값으로 업데이트합니다.
- message 상태는 실시간으로 사용자 입력을 반영하며, 이는 다른 전송 버튼의 활성화을 결정하는 데 사용됩니다.

### loading: 메시지 전송 로딩 상태
- 메시지 전송 프로세스의 로딩 상태를 추적합니다. 사용자가 메시지 전송을 시도할 때 시작되며, 전송 완료 후에 종료됩니다.
- 메시지 전송을 시작할 때 loading 상태를 ```true```로 설정합니다. 전송이 완료되면, 다시 ```false```로 설정하여 사용자에게 전송 프로세스가 완료되었음을 알립니다.
- 로딩 상태에 따라 UI에 로딩 인디케이터를 표시하거나 전송 버튼을 비활성화하여 사용자가 전송 프로세스가 진행 중임을 인지할 수 있도록 합니다.

### isButtonActive: 전송 버튼 활성화 여부
- 전송 버튼의 활성화 상태를 결정합니다. 이는 message 상태가 비어있지 않은 경우에만 true가 됩니다.
- useEffect 훅을 사용하여 message 상태가 변경될 때마다 isButtonActive 상태를 업데이트합니다. 메시지 입력 필드에 텍스트가 있을 때만 버튼을 활성화하여 사용자가 메시지를 전송할 수 있도록 합니다.
- 사용자에게 입력 필드에 메시지를 입력해야 전송 버튼을 사용할 수 있음을 명확하게 하여, 더 직관적인 인터페이스를 제공합니다.