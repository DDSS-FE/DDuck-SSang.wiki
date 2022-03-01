REF : [https://gist.github.com/heygrady/316bd69633ce816aee1ca24ab63535db](https://gist.github.com/heygrady/316bd69633ce816aee1ca24ab63535db)

---

1. **classnames를 사용하지 않을 때** 

```tsx
import styles from './Media.module.scss';

...

<div className={`${styles**.**bl_Media} ${styles**.**bl_Media__A}`}><div>
```

1. **classnames 사용**

```tsx
import styles from './Media.module.scss';
import cs from 'classnames';

...

<div className={cs(styles**.**bl_Media, styles**.**bl_Media__A)}><div>
```

1. **classnames/bind 사용**

```tsx
import styles from './Media.module.scss';
import cs from 'classnames/bind';

const **cx** = cs.bind(styles);
...

<div className={**cx**('bl_Media','bl_Media__A')}><div>
```

```jsx
import React, { Component } from 'react'
import classNames from 'classnames/bind'
import styles from './App.css'

const cx = classNames.bind(styles);

class App extends Component {
	render(){
		const isBlue = true;
    return (
        <div className = {cx('box', {blue : isBlue})}>// isBlue toggle
        </div>
    )
	}
}
```

## **Example 3: with `classnames.bind`**

In the above example, we're using the `styles` object every time we need to reference a local classname. This can be quite cumbersome. If you're converting an old component to use CSS modules you can actually increase the files size (and reduce the readability) quite a bit.

Thankfully, `classnames` ships with [an alternative bind method](https://github.com/JedWatson/classnames#alternate-bind-version-for-css-modules) that's designed specifically to make working with CSS modules much less cumbersome. It requires a small bit of extra set up (and has one important caveat) but it gets us closer to the less verbose syntax we enjoyed in the days before CSS Modules. Of course, there are numerous benefits of using CSS Modules. So, why not make it easy to work with?

위의 예에서는 **로컬 클래스 이름을 참조해야 할 때마다 styles 객체를 사용한**다. 이것은 꽤 번거로울 수 있다. 오래된 구성요소를 CSS 모듈을 사용하도록 변환하는 경우 실제로 파일 크기를 크게 늘리거나 가독성을 낮출 수 있다.

다행히 클래스 네임은 CSS 모듈 작업을 훨씬 덜 번거롭게 하기 위해 특별히 설계된 대체 바인드 방법을 제공한다. 약간의 추가 설정이 필요하지만(**중요한 주의사항이 하나** 있음) CSS Modules 이전 시대에 즐겼던 덜 장황한 구문에 더 가까워진다. 

*Bad things:*

- If you see `cx('something')` you will need to refer to the `styles.css` to be sure you're not accidentally referencing a global class (more on this below).

> cx('something')가 표시되면 **styles.css를 참조하여 글로벌 클래스를 실수로 참조하는 것이 아닌지 확인**해야 한다(아래에 자세히 설명되어 있음).
> 

*Good things:*

- More like using `classnames` without CSS Modules
- Using `cx('something')` is significantly fewer characters than `classnames(styles.something)`
- Using `cx({ selected })` is significantly less cumbersome/error prone than `classnames({ [styles.selected]: selected})`
- In situations where `styles` is undefined (some edge cases in tests and SSR), the bound `cx` function falls back silently to global classes.
- Using the bound `cx` version makes it less painful to use dash-cased strings, consider `cx('something-else')` versus `classnames(styles['something-else'])`. It essentially removes the pressure to use camelCased strings for classnames.

> - CSS 모듈 없이 클래스 이름을 사용하는 것과 더 유사하다
- cx('something')를 사용하는 것은 클래스 이름(스타일)보다 문자 수가 상당히 적다.
- cx({ selected })를 사용하는 것은 `classnames({ [styles.selected]: selected})`보다 훨씬 덜 번거롭고 오류가 발생하기 쉽다.
- 스타일이 정의되지 않은 상황(테스트 및 SSR의 일부 에지 사례)에서는 바인딩된 cx 함수가 전역 클래스로 자동으로 돌아간다.
- 클래스 이름에 camelCased 문자열을 사용해야 하는 부담을 없애준다.
> 

**Note:** Falling back to global styles is maybe a good thing or a bad thing... depending on *why* the styles object was undefined.

```tsx
import classnames from 'classnames/bind'; // <-- notice bind
import PropTypes from 'prop-types';
import React from 'react';

import **styles** from './styles.css';

const **cx** = classname.bind(**styles**); // <-- explicitly bind your styles

const Something = ({ selected }) => {
  return (
    <div className={**cx(**'something', { selected }**)**}> // .selected에 대한 selected 변수 
      Hello
      <span className={cx('global-style', 'something-else')}>
        World
      </span>
    </div>
  );
};

Something.propTypes = {
  selected: PropTypes.bool
};

export default Something;
```

### **Laying a trap**

Take a moment and refresh your memory on the trap we've been laying. As noted above, it's possible to find an edge case where the bound `cx` func will return an unexpected global class name.

Remember also, we're explicitly binding our styles object map to the `cx` function. The issue is not a matter of being explicit. Within your file, using `cx` or `classnames` are equally explicit. Consider `cx('something')` in the example above versus `classnames(styles.something)`. Both examples demonstrate where the class name comes from.

If you are going to be using the bound `cx` func, you will need to keep these traps in mind.

**Note:** Although the bound `cx` function exposes these edge cases, it's really a failing of the developer. You shouldn't be placing global classes in your CSS modules (unless you wrap them in `:global()`). And you shouldn't be referencing local classes in your component that aren't *actually* in your CSS module. Whoops!

위에서 언급한 바와 같이, **cx 함수가 예기치 않은 전역 클래스 이름을 반환하는 에지 케이스를 발견할 수 있다.**

또한 스타일 객체 맵을 cx 함수에 명시적으로 바인딩하고 있다. 그 이슈는 명시적인 것의 문제가 아니다. 파일 내에서 cx 또는 classnames을 사용하는 것은 동일하게 명시적이다. 두 예제 다 className이 어디서 왔는지 정의한다. 만약 당신이 cx 함수를 사용한다면, 당신은 이 트랩들을 명심할 필요가 있을 것이다.

참고: **비록 바인딩된 cx 함수가 이러한 엣지 케이스를 노출시키지만, 이는 사실 개발자의 실수다.** 

- **:global()로 감싸지 않는 한 CSS 모듈에 글로벌 클래스를 배치해서는 안된다.**
- **그리고 실제로 CSS 모듈에 없는 구성 요소의 로컬 클래스를 참조해서는 안된다.**