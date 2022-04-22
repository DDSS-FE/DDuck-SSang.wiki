# RTL, Jest

## What’s Jest

- Facebook에서 만든 테스팅 프레임 워크
- 단위테스트를 위해 사용

## Jest 시작하기

1. Jest 설치 (react-create-app으로 앱을 생성했다면 설치X)
    
    ```bash
    npm install jest --save-dev
    ```
    
2. Test 스크립트 변경
    
    ```json
    "test" : "jest" or "jest --watchAll"
    ```
    
3. 테스트 작성할 폴더 및 파일 기본 구조 생성

## Jest가 Test 파일을 찾는 방법

1. {filename}.test.js
2. {filename}.spec.js
3. tests폴더안에 작성

---

# Jest 파일구조 & 사용법

## Jest 파일구조

![1](https://user-images.githubusercontent.com/65802921/164617680-f8dfd7ac-3506-418c-983b-c4a7c46ed1b2.png)


### describe

- 여러 관련 테스트를 그룹화 하는 블록을 만든다.

### it === test

- 개별 테스트를 수행하는곳

![2](https://user-images.githubusercontent.com/65802921/164617708-68699aaa-c4aa-43ec-9988-93eb8853a46a.png)

### expect

- expect함수는 값을 테스트할 때마다 사용됨
- expect함수 혼자서는 거의 사용X matcher와 함께 사용됨

### matcher

- 테스트마다 각각 다른방법으로 값을 테스트하도록 사용

```jsx
// pass
test('1더하기1은 2', () => {
	expect(1+1).toBe(2);
});

// pass
test('1더하기1은 귀요미가 아닙니다', () => {
	expect(1+1).not.toBe('귀요미');
});
```

---

# Render함수와 쿼리함수

## render 함수

- DOM에 컴포넌트를 렌더링하는 함수
- 인자로 렌더링 할 React컴포넌트가 들어간다.
- **RTL**에서 제공하는 쿼리 함수와 기타 유틸리티 함수를 담고있는 객체를 리턴
    - 소스코드가 복잡해지면 추천하지 않는다. → 사용할 쿼리가 많아질수록 코드가 복잡해짐
    - screen 객체를 사용하기

**테스트할 리액트 컴포넌트**

```html
function App() {
  return (
    <div className="App">
      <header className="App-header">
        <img src={logo} className="App-logo" alt="logo" />
        <p>
          Edit <code>src/App.js</code> and save to reload.
        </p>
        <a
          className="App-link"
          href="https://reactjs.org"
          target="_blank"
          rel="noopener noreferrer"
        >
          Learn React
        </a>
      </header>
    </div>
  );
}

export default App;
```

1. **리턴받은 쿼리함수 사용**

```jsx
test('renders learn react link', () => {
  const { getByTest } = render(<App />);
  const linkElement = getByText(/learnd react/i);
  expect(linkElement).toBeInTheDocument();
});
```

1. **screen 객체 사용**

```jsx
test('renders learn react link', () => {
  render(<App />);
  const linkElement = screen.getByText(/learnd react/i);
  expect(linkElement).toBeInTheDocument();
});
```

toBeInTheDocument() 매쳐 → linkElement가 Document안에 있는지 확인하는 매쳐

- 다른 커스텀 매쳐들을 확인하고싶으면 [https://github.com/testing-library/jest-dom](https://github.com/testing-library/jest-dom)

## 쿼리함수

### 쿼리 함수란?

- 쿼리는 페이지에서 요소를 찾기위해 테스트 라이브러리에서 제공하는 함수
- 여러 유형의 쿼리가 있다. (get, find, query)
    - 이들 간 차이점은 요소가 발견되지 않으면 쿼리에서 오류가 발생하는지 또는, Promise를 반환하고 다시 시도하는지 여부
    - 어떤 페이지 콘텐츠에 따라 적절한 쿼리를 사용해야한다.
- 위에서 사용한 쿼리 → `getByText` : get쿼리

### get, find, query 차이점

`getBy...`

- 쿼리에 대해 일치하는 노드를 반환
- 일치하는 요소가 없거나 둘 이상의 일치가 발견되면 오류를 발생 → `getAllBy...` 사용

`queryBy...`

- 쿼리에 대해 일치하는 노드를 반환하고, 일치하는 요소가 없으면 null을 반환
- 둘 이상의 일치가 발견되면 오류가 발생 → `queryAllBy...` 사용

`findBy...`

- 주어진 쿼리와 일치하는 요소가 발견되면 Promise를 반환
- 요소가 발견되지 않거나, 기본 제한시간 1000ms후에 둘 이상의 일치가 발견되면 거부됨.
- 둘 이상의 요소를 찾아야 한다면 → `findAllBy...` 사용

`waitFor`

- 일정기간동안 기다려야할 때 waitFor를 사용하여 통과할때까지 기다릴 수 있다.
- getBy + waitFor = findBy

![3](https://user-images.githubusercontent.com/65802921/164617793-a7baf2a6-63b7-4de0-b03a-142337c17b9d.png)


## 쿼리 우선순위

[https://testing-library.com/docs/queries/about/#priority](https://testing-library.com/docs/queries/about/#priority)

1. 접근성이 좋은 쿼리들
    1. getByRole → 이걸 최대한 사용하도록
    2. getByLabelText
    3. getByPlaceholderText
    4. getByText
    5. getByDisplayValue
2. 시멘틱 쿼리들
    1. getByAltText
    2. getByTitle
3. Test IDs
    1. getByTestId

---

# React Testing Library(RTL) vs Jest

RTL

- React컴포넌트를 테스트하기 위한 테스트 라이브러리 중 하나
- 테스트용 가상 DOM 제공 → 브라우저 없이 테스트 수행할 수 있게 만들어준다.
- RTL은 테스트 실행기가 아니다

Jest

- Javascript 테스트 라이브러리. Jest는 테스트 실행자

```jsx
test('renders learn react link', () => {
// RTL이 하는 일 -> render를 통해 가상 DOM 생성, screen 객체 사용가능하게 해줌
  render(<App />);
  const linkElement = screen.getByText(/learnd react/i);

// Jest가 하는 일 -> 실제 테스트하는 부분
  expect(linkElement).toBeInTheDocument();
});
```

RTL과 Jest는 함께 동작하는것. Jest가 RTL의 대체제가 되는것이 아니다.

---

# 사용자 인터렉션

## userEvent

- userEvent는 fireEvent를 사용하여 만들어짐
- 요소의 타입에 따라 Label, checkbox, radio 클릭했을 때 해당 요소에 맞는 적절한 반응을 보여줌
    - ex) fireEvent로 버튼 클릭 시, 버튼이 focus되지 않는다.  하지만 userEvent.click로 버튼 클릭시 버튼이 focus됨
    - 실제 버튼을 클릭하는 행위가 더 잘 표현되기 때문에 userEvent를 사용하자