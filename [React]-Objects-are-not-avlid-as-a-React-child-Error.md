# 1️⃣ 어쩌다 버그를 마주했는가

- React 컴포넌트내에 Object 타입 값을 직접 랜더링 하려고 할 때 발생

- 에러메시지
  - Uncaught Error: Objects are not valid as a React child


# 2️⃣ 원인은 무엇인가

- React는 컴포넌트 내부에서 Object 값 자체를 렌더링하려고 하면 오류가 발생한다. Array 혹은 Object 등의 콜렉션을 사용할 경우 반복문 혹은 구조 분해 할당을 통해 값을 꺼내온 후 렌더링 해줘야 한다.


# 3️⃣ 어떤 시도를 해보았나

- Array 값을 반복문을 사용하여 렌더링 하는 방식으로 수정하여 해결


# 4️⃣ 최종 해결방법

- 3번과 동일