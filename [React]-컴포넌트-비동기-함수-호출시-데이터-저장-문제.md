# 1️⃣ 어쩌다 버그를 마주했는가

- axios를 사용해 data를 Fetch해 오고 fetch한 데이터를 랜더링 하려고 할 때 불러온 데이터가 제대로 렌더링 되지 않는 문제 발생


# 2️⃣ 원인은 무엇인가

- axios의 비동기 처리로 인해 값이 다 불러와 지지 않은 상태에서 렌더링하려고 했기 때문에 발생


# 3️⃣ 어떤 시도를 해보았나

- 2가지 방법으로 해결
1. 상위 컴포넌트에서 값을 다 불러오고 값을 담은 데이터가 존재할 경우메나 하위 컴포넌트에 props로 넘겨 랜더링 하는 방식
2. useEffect hook 내부에서 isLoading이라는 state를 사용해 현재 데이터가 불러오기 전까지는 true 값을 주고, 값이 다 불러와지면 false로 변경하며 isLoading이 false일 때만 그 데이터를 사용하는 로직을 렌더링 하도록 구현한다.


# 4️⃣ 최종 해결방법

```tsx
const getData = async () => {
    await axios.get('http://localhost:4000/stock/candle').then((response) => {
      const { data } = response;
      setStockData(data);
      setIsLoading(false);
    });
  };

useEffect(() => {
    setIsLoading(true);
    getData();

    const canvaRef = canvasRef.current;
    setCanvas(canvaRef);
}, []);
```