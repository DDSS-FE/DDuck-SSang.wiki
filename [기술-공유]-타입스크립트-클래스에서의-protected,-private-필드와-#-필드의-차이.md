#을 붙이는 방식

[Private class fields - JavaScript | MDN](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Classes/Private_class_fields)

[[Typescript] Typescript는 private을 js로 어떻게 구현할까? feat. 클로저](https://ooeunz.tistory.com/105)

내부 인터페이스를 숨기려면 protected나 private 프로퍼티를 사용하면 됩니다.

- protected 필드는 `_`로 시작합니다. `_`은 자바스크립트에서 지원하는 문법은 아니지만, protected 필드를 나타낼 때 관습처럼 사용됩니다. 개발자는 protected 프로퍼티가 정의된 클래스와 해당 클래스를 상속받는 클래스에서만 `_`가 붙은 필드에 접근해야 합니다.
- private 필드는 `#`로 시작하며, 자바스크립트에서 지원하는 문법입니다. `#`로 시작하는 필드는 해당 필드가 정의된 클래스 내부에서만 접근 가능합니다.

[JavaScript private class fields and the TypeScript private modifier](https://www.valentinog.com/blog/private/)
---
기본적으로 자바스크립트는 접근 제한자를 지원하지 않지만 타입스크립트를 사용하면 private을 명시적으로 선언해주면 된다.
하지만 자바스크립트에도 최근 추가된 private 프로퍼티가 있다. 스펙에 추가된 지 얼마 안 되었으므로 지원하지 않거나 부분적으로만 지원하는 엔진을 사용 중이라면 폴리필을 구현해야 한다.
---
# 
https://www.amitmerchant.com/typescript-private-modifier-vs-ecmascript-hash-private-fields/
<img width="675" alt="image" src="https://user-images.githubusercontent.com/59217352/157434513-9921277c-1d86-4db6-b87e-17ae8102010f.png">
<img width="684" alt="image" src="https://user-images.githubusercontent.com/59217352/157434551-7a41ccf7-2752-4fa5-818c-c3c0cee54a1e.png">
<img width="675" alt="image" src="https://user-images.githubusercontent.com/59217352/157434577-603d2910-b5c8-400d-848f-39c0aaa1f84a.png">
<img width="681" alt="image" src="https://user-images.githubusercontent.com/59217352/157434599-3d5cc8fe-84a1-4e3b-b920-576b91736007.png">

# 결론
위 저자에 따르면 만약 컴파일/디자인하는 때에만 privacy를 보장하고 싶다면 TypeScript의 private modifier를 사용하고,
다른 모든 경우에 ECMAScript의 hash(#) private fields가 가장 적합하다고 합니다.