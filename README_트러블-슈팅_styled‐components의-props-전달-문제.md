# styled-components의 props 전달 문제
## Trouble 🫧 
* 문제 상황: styled-components를 사용할 때 컴포넌트로 부터 props를 받아오면 props가 DOM요소에 전달된다는 콘솔에러가 발생하였다. 
* 의도한 기능: props의 상태를 이용해서 style을 변경하고 싶었다.
<br/>

## 문제 분석 및 연구 🔬
### Styled-Components란?
Styled-Components는 JavaScript 코드 내에서 CSS를 선언하는 방식으로, 컴포넌트 기반의 스타일링을 가능하게 하는 CSS-in-JS 라이브러리이다. 이 도구는 스타일을 컴포넌트 수준에서 캡슐화하여 스타일 충돌을 방지하고, React 컴포넌트의 props를 기반으로 동적 스타일링을 쉽게 구현할 수 있게 해준다.

### unknown prop is being sent through to the DOM
![스타일 컴포넌트에서 props가 DOM에 전달되는 에러](https://github.com/goyomi/coin_tracker/assets/122963246/0de2bc2e-53ef-4b67-90f2-c1d067ee5c54)
<br/>

이 오류 메시지는 `styled-components`를 사용할 때, `isActive`라는 prop이 DOM 요소에 전달되고 있음을 나타낸다. 해결방법으로는 `<StyleSheetManager shouldForwardProp={...}>`를 사용하거나 props 앞에 `$`기호를 쓰라고 제시되어 있다. 오류에 대해 검색해보니 많은 사람들이 이 콘솔오류에 대해 이야기 하고 있었다. 이 오류는 스타일 컴포넌트로 prop를 받을 때 흔히 발생하는 것 같다. <br/><br/>🚀 [styled-components issues 4049](https://github.com/styled-components/styled-components/issues/4049)
<br/>

## 해결 방법 💡
### step 1: shouldForwardProp
*“shouldForwardProp더 이상 기본적으로 제공되지 않습니다. 임시 props( $prefix)를 사용하도록 스타일을 마이그레이션하지 않은 경우 v6에서 DOM을 통과하는 스타일링 prop에 대한 React 경고를 볼 수 있습니다. v5 동작을 복원하려면 다음을 사용하십시오 StyleSheetManager.”([공식문서](https://styled-components.com/docs/faqs#transient-props-since-51))* `shouldForwardProp`는 v6부터 기본적으로 제공되지 않는다는 의미다. 즉, 기본 설정에서는 이 기능을 사용할 수 없다. 하지만 `StyleSheetManager`를 사용하면 이 기능을 다시 활성화할 수 있다. 따라서 v6에서도 `shouldForwardProp`를 사용할 순 있지만, 추가 설정이 필요하다. 내 코드를 예시로 들면 이렇게 사용할 수 있다.
```tsx
import styled from 'styled-components';
import { Link } from 'react-router-dom';

const NavLink = styled(Link).withConfig({
  shouldForwardProp: (prop) => !["isAction"].includes(prop)
}).attrs<{ isAction?: boolean }>(({ theme, isAction }) => ({
  style: {
    color: isAction ? theme.onActiveColor : theme.mainFontColor,
  },
}))`
  display: inline-block;
  margin: 0 1rem;
  padding: 1rem;
  text-transform: capitalize;
  font-size: var(--font-size-web-small);
  background-color: ${(props) => props.theme.buttonColor};
  border-radius: 0.5rem;

  @media (max-width: 1024px) {
    font-size: var(--font-size-tablet-small);
    padding: 0.8rem;
  }

  @media (max-width: 768px) {
    font-size: var(--font-size-mobile-small);
    margin: 0.5rem;
    padding: 0.5rem;
  }
`;

export default NavLink;
```

### step 2: Transient Props 사용하기
v6부터는 `$` 접두사를 사용하는 Transient Props를 사용하면 된다. Transient Props는 `styled-components`에서 사용되는 특별한 형태의 props로, DOM 요소에는 전달되지 않고 `styled-components` 내부에서만 사용된다. Transient의 ‘일시적인’ 이라는 뜻처럼 props를 DOM에 전달하지 않기 위해서만 사용되는 임시 props같은 것이다. 이름 앞에 `$`기호를 붙여 정의하면, styled-components에서 자동으로 필터링되어 실제 DOM에는 전달되지 않는다. Transient Props를 사용하면 `shouldForwardProp`를 사용할 때보다 코드를 간결하게 유지하기도 좋다.
```tsx
const NavLink = styled(Link)<{ $isAction?: boolean }>`
  display: inline-block;
  margin: 0 1rem;
  padding: 1rem;
  text-transform: capitalize;
  font-size: var(--font-size-web-small);
  color: ${(props) => (props.$isAction ? props.theme.onActiveColor : props.theme.mainFontColor)};
  background-color: ${(props) => props.theme.buttonColor};
  border-radius: 0.5rem;
  @media (max-width: 1024px) {
    font-size: var(--font-size-tablet-small);
    padding: 0.8rem;
  }

  @media (max-width: 768px) {
    font-size: var(--font-size-mobile-small);
    margin: 0.5rem;
    padding: 0.5rem;
  }
`;
```
<br/>
<br/>