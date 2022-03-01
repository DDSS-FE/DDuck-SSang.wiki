#을 붙이는 방식

[Private class fields - JavaScript | MDN](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Classes/Private_class_fields)

[[Typescript] Typescript는 private을 js로 어떻게 구현할까? feat. 클로저](https://ooeunz.tistory.com/105)

내부 인터페이스를 숨기려면 protected나 private 프로퍼티를 사용하면 됩니다.

- protected 필드는 `_`로 시작합니다. `_`은 자바스크립트에서 지원하는 문법은 아니지만, protected 필드를 나타낼 때 관습처럼 사용됩니다. 개발자는 protected 프로퍼티가 정의된 클래스와 해당 클래스를 상속받는 클래스에서만 `_`가 붙은 필드에 접근해야 합니다.
- private 필드는 `#`로 시작하며, 자바스크립트에서 지원하는 문법입니다. `#`로 시작하는 필드는 해당 필드가 정의된 클래스 내부에서만 접근 가능합니다.

[JavaScript private class fields and the TypeScript private modifier](https://www.valentinog.com/blog/private/)