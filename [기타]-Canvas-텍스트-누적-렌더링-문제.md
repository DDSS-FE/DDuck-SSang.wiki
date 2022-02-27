# 1️⃣ 어쩌다 버그를 마주했는가

- Canvas 차트에 다른 데이터로 차트를 새롭게 렌더링 했을 때 기존에 그렸던 축 혹은 텍스트 데이터가 남아있어 중첩해서 보이는 현상 발견 

# 2️⃣ 원인은 무엇인가

- Canvas 차트를 렌더링하는 시점에, Canvas 요소를 초기화하는 로직이 제대로 처리되지 않고 있었다.
- Canvas를 Class 형태로 만들었기 때문에 인스턴스가 중첩되어 발생하는 현상이라고 인식함.


# 3️⃣ 어떤 시도를 해보았나

- 비슷한 현상의 사례를 찾아본 결과 2가지 방법으로 요약할 수 있었다.

### 방법 1. canvas width 덮어쓰기
```tsx
this.ctx.canvas.width = this.ctx.canvas.width;
```

### 방법 2. clearRect 메서드 사용
```tsx
useEffect(() => {
    const ctx = canvasRef.current?.getContext('2d');

    if (!!ctx && canvasRef.current) {
      ctx.clearRect(0, 0, canvasRef.current.width, canvasRef.current.height);
      new Chart(ctx, {
        type, //'candle',
        data,
        // option: {
        //   candleColorB: 'rgb(93,200,135)',
        //   candleColorS: 'rgb(225,84,96)',
        // },
      });
    }
  }, [type, data]);
```

# 4️⃣ 최종 해결방법

- 1번 방법은 처음에 잘 작동했지만, canvas 요소 자체의 속성값을 다 변경해버리기 때문에 권장되지 않는 방식이었다.
- 2번 방법은 처음에는 렌더링 메서드 내부에 작성하였으나 제대로 작동하지 않아 어려움을 겪었지만, instance를 생성하는 시점에 추가함으로써 중첩되는 현상을 해결할 수 있었다.