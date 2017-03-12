# React 란?
페이스북에서 개발한 유저인터페이스 라이브러리로 재사용 가능한 UI를 생성할 수 있게 해줌  
Virtual DOM 이라는 개념을 사용하여 상태의 변함을 선택적으로 랜더링함

## Virtual DOM 은 어떻게 작동하지?

### DOM (Document Object Model)
- 객체를 통하여 구조화된 문서를 표현하는 방법
- 웹 브라우저는 DOM 을 활용해 객체에 JavaScript, CSS 를 적용함
- DOM 은 tree 형태로 되어 있고 특정 node 를 찾고 수정하고 제거하거나 삽일할 수 있음

### DOM 의 문제점
- 단점 : 동적 UI 에 최적화 되어 있지 않음, 즉 HTML 자체는 정적임
- DOM 자체가 느리다고 하는데 그건 정확한 사실이 아니며 DOM 자체를 읽고 쓸때 성능은 JavaScript 객체를 처리할 때 성능과 다를게 없으나 브라우저에서 DOM 의 변화가 일어나면 브라우저가 CSS 를 다시 연산하고 레이아웃을 구성하고 웹페이지를 리페인트 하는데 이과정에서 시간이 허비되는 것임

### 해결법
React 는 Virtual DOM 이라는 방식을 사용하여 DOM 업데이트를 추상화 하여 DOM 의 처리횟수를 최소화함  
DOM 조작을 묶어서 처리

### Virtural DOM
- 데이터가 업데이트 되면 전체 UI를 Virtual DOM 에 렌더링
- 이전 Virtual DOM 에 있던 내용과 현재 내용을 비교
- 바뀐 부분만 실제 DOM 에 적용
- 오해 : Virutual DOM 을 사용한다고 무조건 빠른 것은 아님
- Virtual DOM 매뉴얼 : 지속해서 데이터가 변화하는 대규모 어플리케이션 구축

