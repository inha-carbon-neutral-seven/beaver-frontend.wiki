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
```js
const handleFileUpload = async () => {
    const finalDataInfo = dataInfo || selectedFile.name;
    setDataInfo(finalDataInfo);

    try {
      const formData = new FormData();
      formData.append("file", selectedFile);
      formData.append("description", finalDataInfo);

      dispatch(updateAppState("response_waiting"));

      // 1. 서버로 FormData 전송, 응답 요청
      let response = await fetch("http://165.246.75.159:10100/upload", {
        method: "POST",
        body: formData,
      })
        .then((res) => {
          if (!res.ok) throw new Error("서버 응답 오류");
          console.log("파일 업로드 성공", res.body);

          // appState 업데이트
          dispatch(updateAppState("analyzing"));
        })
        .catch((error) => {
          console.error("파일 업로드 서버 통신 오류:", error);
          throw error;
        });

      // 2. recap processing
      // "파일을 분석하고 있습니다 ..." 문구 표시
      response = await fetch("http://165.246.75.159:10100/process", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          type: "recap",
        }),
      })
        .then((res) => {
          return res.json();
        })
        .then((res) => {
          // appState 업데이트
          dispatch(updateAppState("recap_finish"));

          const mydata = res;
          const status = mydata.status; // (사용 안 해도 됨, 서버 내부 작업이 성공했는지 여부)
          const recap = mydata.output;
          if (recap) {
            dispatch(setRecap(recap));
          }

          // 대시보드 'recap' 부분이 생성되었다는 효과(flash)와 함께 펼쳐졌으면 좋겠음!
        })
        .catch((error) => {
          console.error("recap process 서버 통신 오류:", error);

          throw error;
        });

      // 3. chart processing
      // "데이터를 시각화하고 있습니다 ..." 문구 표시
      response = await fetch("http://165.246.75.159:10100/process", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          type: "chart",
        }),
      })
        .then((res) => {
          return res.json();
        })
        .then((res) => {
          const mydata = res;
          const status = mydata.status; // (사용 안 해도 됨, 서버 내부 작업이 성공했는지 여부)
          const chart = mydata.output;

          // 대시보드 'chart' 부분이 생성되었다는 효과(flash)와 있으면 좋겠음! (펼칠 지는 자유)
          // 문서 데이터는 'chart' 대시보드가 존재하지 않는데, 이걸 어떻게 사용자에게 전달할 지 고민해봐야 할듯?
          if (chart && chart.length > 0) {
            // appState 업데이트
            dispatch(updateAppState("chart_finish"));
            chart.forEach((chart) => {
              if (chart.type && chart.title && chart.labels && chart.series) {
                // 차트 데이터 저장
                dispatch(setChartdata(chart));
              } else {
                console.log("Invalid chart data");
              }
            });
          }
        })
        .catch((error) => {
          console.error("chart process 서버 통신 오류:", error);
          throw error;
        });

      // 4. recommendation processing
      // "파일 분석을 마무리하는 중입니다 ..." 문구 표시
      response = await fetch("http://165.246.75.159:10100/process", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          type: "recommendation",
        }),
      })
        .then((res) => {
          return res.json();
        })
        .then((res) => {
          // appState 업데이트
          dispatch(updateAppState("analyzed"));

          const mydata = res;
          const status = mydata.status; // (사용 안 해도 됨, 서버 내부 작업이 성공했는지 여부)
          const recommendations = mydata.output;

          // 추천 문구 clear
          dispatch(clearRecommendations());

          // 추천 문구 add
          recommendations.forEach((recommendation) => {
            dispatch(addRecommendations(recommendation));
          });
        })
        .catch((error) => {
          console.error("recommendation process 서버 통신 오류:", error);
          throw error;
        });

      // 5. 웹 통신 이후 작업

      // 분석 데이터 정보를 저장한다. (지금은 임시로 이름이나 크기같은 분석안해도 알수 있는거만 저장함.)
      const newAnalyzedFileData = {
        analyzedFileData_name: selectedFile.name,
        analyzedFileData_size: selectedFile.size, // Size in bytes
        analyzedFileData_type: selectedFile.type, // 타입 유형 : text/plain, text/csv , ...
        userCustomName: finalDataInfo, // 사용자가 지정한 데이터 이름도 같이 저장한다.
      };

      // 파일 업로드 후, 업로드된 파일들 보여주는 버튼의 visibility 상태 변수
      dispatch(setShowFileCards(true));

      // 분석 데이터를 리스트에 저장한다.
      dispatch(addAnalyzedFileData(newAnalyzedFileData));

      // 서버 응답 처리
      console.log("파일 처리 성공:", response);
    } catch (error) {
      dispatch(updateAppState("analyzed error"));
      dispatch(setShowFileCards(false));

      console.error("파일 업로드 오류:", error);
    }
  };
```