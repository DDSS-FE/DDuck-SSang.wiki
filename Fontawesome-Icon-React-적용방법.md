# Fontawesome Icon React 적용방법

출처 :
- [https://fontawesome.com/v5.15/how-to-use/on-the-web/using-with/react](https://fontawesome.com/v5.15/how-to-use/on-the-web/using-with/react)
- [https://dev.to/vuongddang/how-to-use-fontawesome-in-next-js-5bl5](https://dev.to/vuongddang/how-to-use-fontawesome-in-next-js-5bl5)

1. 패키지 설치

```bash
// NPM
npm i --save @fortawesome/fontawesome-svg-core
npm install --save @fortawesome/free-solid-svg-icons
npm install --save @fortawesome/react-fontawesome
```

```bash
// Yarn
yarn add @fortawesome/fontawesome-svg-core
  yarn add @fortawesome/free-solid-svg-icons
  yarn add @fortawesome/react-fontawesome
```

1. 사용 예시

```jsx
import { ReactElement } from 'react'
import { faCoffee } from '@fortawesome/free-solid-svg-icons'
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome'

export default function MyComponent(): ReactElement {
  return <FontAwesomeIcon icon={faCoffee} />
}
```

- 컴포넌트 방식으로 삽입

### 참고

- Font Awesome icon 검색해보면 카테고리에 Solid, regular, light, Duotone, Brands로 나뉘어져 있음
- 각 아이콘의 차이점에 대해서는 Doc 참조([https://fontawesome.com/v5.15/how-to-use/on-the-web/referencing-icons/basic-use](https://fontawesome.com/v5.15/how-to-use/on-the-web/referencing-icons/basic-use))