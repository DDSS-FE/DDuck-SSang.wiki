[What are your opinions on local state vs global state in React?](https://dev.to/jess/what-are-your-opinions-on-local-state-vs-global-state-in-react-201)

There is no “right” answer for this. Some users prefer to keep every single piece of data in Redux, to maintain a fully serializable and controlled version of their application at all times. Others prefer to keep non-critical or UI state, such as “is this dropdown currently open”, inside a component's internal state.

**Using local component state is fine**. As a developer, it is your job to determine what kinds of state make up your application, and where each piece of state should live. Find a balance that works for you, and go with it.

Some common rules of thumb for determining what kind of data should be put into Redux:

- Do other parts of the application care about this data?
- Do you need to be able to create further derived data based on this original data?
- Is the same data being used to drive multiple components?
- Is there value to you in being able to restore this state to a given point in time (ie, time travel debugging)?
- Do you want to cache the data (ie, use what's in state if it's already there instead of re-requesting it)?
- 애플리케이션의 다른 부분은 이 데이터에 신경을 쓰나요?
- 이 원본 데이터를 기반으로 파생 데이터를 추가로 생성할 수 있어야 합니까?
- 동일한 데이터를 사용하여 여러 구성 요소를 사용하고 있습니까?
- 주어진 시점으로 이 상태를 복원할 수 있는 가치가 있습니까(즉, 시간 여행 디버깅)?
- 데이터를 캐시하시겠습니까(즉, 데이터를 재요청하는 대신 이미 있는 상태 그대로 사용)?

I've talked to people who chose to put literally everything into Redux. You *can* do that, and I can understand why you *might* want to do that, but I personally think that's way too dogmatic.

Part of the issue is that Redux's principle of "a single source of truth" gets over-interpreted to mean that you *must* put everything in Redux, which isn't the case. It's really more like "a single source of truth, for the data that *you* decide is worth keeping in Redux".

I think much of the confusion around using Redux is because people don't understand some of the background behind it. I wrote a two-part post, [The Tao of Redux, Part 1 - Implementation and Intent](http://blog.isquaredsoftware.com/2017/05/idiomatic-redux-tao-of-redux-part-1/) and [The Tao of Redux, Part 2 - Practice and Philosophy](http://blog.isquaredsoftware.com/2017/05/idiomatic-redux-tao-of-redux-part-2/), which tries to explain that background and add context. These two posts look at the history and intent behind Redux's design, how it's *meant* to be used, why common usage patterns exist, and some of the other ways that you *can* use Redux.

If anyone's interested, my [React/Redux links list](https://github.com/markerikson/react-redux-links) has sections on [React State Management](https://github.com/markerikson/react-redux-links/blob/master/react-state-management.md) and [Redux Architecture](https://github.com/markerikson/react-redux-links/blob/master/redux-architecture.md), which point to a lot of additional info on this kind of question.

# 리덕스와 전역 상태, 지역 상태의 차이는 무엇인가?
https://huns.me/development/1953

전역 상태는 `영속성을 가져야 하는 도메인 데이터나 서로 다른 컴포넌트 간에 공유해야 하는 상태`다.
예를 들어 에디터 문서 정보가 그렇다. 한 장소에서 일관성을 가지고 관리해야 한다.
개별 UI 상태지만 여러 컴포넌트에서 공유해야 하는 상태도 있다.

지역 상태는 `컴포넌트가 시스템에 상관 없이 독립성을 갖고 표현 로직을 처리하는 데 필요한 컴포넌트 내부에 캡슐화할 수 있는 상태`다.
개발할 때 전역 상태로 둘지, 지역 상태로 둘지 모호한 경우가 많다.
이럴 때 우선 지역 상태로 분류해야 처리 과정이 덜 복잡하고 수정 비용이 더 적게 들어간다.

# 결론
리덕스에 넣을 전역 상태라고 판단하는 것 중에 서버의 응답값도 있었는데, 현재 애플리케이션에서 리덕스로 관리하고 있지만 추후 캐싱해둘 수 있는 React-query나 swr을 사용해서 서버의 데이터 상태를 컴포넌트에서 받아와 바로 사용할 수 있을 것이다. 
상태값 중 UI 상태나 서버의 응답값을 제외한다면 테마, 다국어 처리(i18n)가 있다. 이는 그 값이 변경되면 모든 컴포넌트 렌더링에 영향을 줘야하는 값이다.
즉, 일반적으로 전역에서 관리해야 할 상태는 거의 없다는 것이다. 만약 여러 컴포넌트에서 상태를 공유해야 하는 상황이라면 Redux, jotai, Recoil 등을 도입할 수 있을 것이다.

jbee님의 블로그에서 잘 정리된 요약을 찾았다.


> 일반적으로 `외부에서 주입되는 동적인 데이터`는 캐싱에 기반하여 단일 원천인 `서버 API를 바라보도록` 하고, `UI 상태들은 필요한 컴포넌트에서 가장 가까운 곳에 정의`되어 있어야 한다. 
> `재사용가능함`은 생산성에 큰 영향을 미친다. 
> 애플리케이션에서 존재할 수 있는 상태를 최대한 고립시켜야 `응집도가 높고 재사용성이 높은 hooks와 컴포넌트`가 만들어진다고 생각한다.
> (https://jbee.io/react/thinking-about-global-state/) 
