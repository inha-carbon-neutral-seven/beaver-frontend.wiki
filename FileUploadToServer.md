```bash
src/components/main/input/FileUploadToserver.js
```

## 개요
- FileUploadToServer 컴포넌트는 서버에 파일 업로드를 처리하도록 설계되었습니다. 사용자 상호 작용을 통해 파일 선택, 사용자 지정 이름 지정, 비동기 서버 요청을 통한 파일 처리 기능을 제공합니다.

## 기능
### 파일 선택 및 업로드
사용자는 업로드할 파일을 선택할 수 있습니다. 이 컴포넌트는 파일 정보를 읽고, 사용자가 제출하기 전에 선택적으로 파일 이름을 변경할 수 있도록 지원합니다. 이 과정은 다음과 같은 핵심 단계로 구성됩니다.

- 파일 선택: 사용자가 파일을 선택하면 애플리케이션은 파일의 유형 및 크기 등 메타데이터를 읽어 표시합니다.
- 사용자 지정 이름: 사용자는 파일에 대한 사용자 지정 이름을 제공할 수 있습니다. 이름을 제공하지 않으면 원래 파일 이름이 사용됩니다.
- 서버 업로드: 파일은 메타데이터와 함께 FormData 객체로 패키징되어 서버로 전송됩니다

## 구현 설명
```js
const finalDataInfo = dataInfo || selectedFile.name;
setDataInfo(finalDataInfo);

const formData = new FormData();
formData.append("file", selectedFile);
formData.append("description", finalDataInfo);

dispatch(updateAppState("response_waiting"));

```
- 업로드할 파일과 메타 데이터를 준비합니다. 사용자가 사용자 지정 이름을 제공했는지 확인하고, 그렇지 않은 경우 파일의 원래 이름을 사용합니다.

```js
let response = await fetch("http://165.246.75.159:10100/upload", {
  method: "POST",
  body: formData,
})
.then((res) => {
  if (!res.ok) throw new Error("서버 응답 오류");
  console.log("파일 업로드 성공", res.body);

  dispatch(updateAppState("analyzing"));
})
.catch((error) => {
  console.error("파일 업로드 서버 통신 오류:", error);
  throw error;
});
```
- 준비된 폼데이터를 서버로 전송하여 업로드합니다.
- fetch API를 사용하여 파일 데이터와 함께 서버에 비동기 POST 요청을 합니다.
- 서버에서 파일을 처리 중임을 반영하기 위해 애플리케이션의 상태를 ```analyzing```으로 업데이트 합니다.

```js
response = await fetch("http://165.246.75.159:10100/process", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    type: "recap",
  }),
})
```

- 업로드된 파일 콘텐츠의 요약이 필요하다는 것을 나타내는 POST요청을 서버에 요청합니다.
- 업로드된 파일에 대한 차트 데이터 처리를 시작합니다.
- 파일이 csv 파일일 경우 차트 데이터를 생성하도록 서버에 신호를 보냅니다.
- 파일 콘텐츠에 기반한 추천 질문을 제공하도록 서버에 요청합니다.

```js
const newAnalyzedFileData = {
  analyzedFileData_name: selectedFile.name,
  analyzedFileData_size: selectedFile.size,
  analyzedFileData_type: selectedFile.type,
  userCustomName: finalDataInfo,
};

dispatch(setShowFileCards(true));
dispatch(addAnalyzedFileData(newAnalyzedFileData));
```

- UI와 상태를 적절히 업데이트하여 서버의 응답을 처리합니다.