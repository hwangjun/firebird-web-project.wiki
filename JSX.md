# react-app <프로젝트명> - index.js

```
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
```

npm 기준 react-app <프로젝트명> 으로 리액트 프로젝트를 생성할 경우 자동으로 생성되는 index.js 이다.
이 코드는 App이라는 컴포넌트이고, function 키워드를 사용하여 함수형 컴포넌트라고 한다.
해당 내용을 보면 마치 HTML 코드같지만, 실제 JSX 라고 하는 코드이다.

# JSX 란?
JSX는 자바스크립트의 확장문법이며, XML과 비슷하게 생겼다.
이러한 형식으로 작성된 코드는 브라우저에서 실행되기 전에 코드가 번들링되는 과정에서 바벨(ES6이상의 자바스크립트 코드를 ES5문법으로 변환해주는 도구)을 사용하여 일반 자바스크립트 형태의 코드로 변환한다.

```
function App() {
  return (
    <div>
      Hello <b>react</b>
    </div>
  );
}
```
이렇게 작성 된 코드는 다음과 같이 변환된다.

```
function App() {
  return React.createElement("div", null, "Hello ", React.createElement("b", null, "react"));
}
```

만약 컴포넌트를 렌더링할 때마다 JSX 코드로 작성하는 것이 아니라, React.createElement를 사용한다면 불편하기 때문에 JSX 코드를 사용한다.   
참고로, JSX 코드는 자바스크립트 공식적인 문법이 아닌 바벨을 통해 개발자들이 임의로 만든 문법이다.

#  JSX의 장점
### 보기 쉽고 익숙하다.
일반 자바스크립트만 사용한 코드와 JSX로 작성한 코드를 비교할 경우 JSX를 사용하는 편이 더 가독성이 뛰어나고 작성하기 간단하다.

### 더욱 높은 활용도
```
import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import App from './App';
import * as serviceWorker from './serviceWorker';

// ReactDOM.render는 컴포넌트를 페이지에 렌더링하는 역할을 수행
// react-dom 모듈을 불러와 사용
// ReactDOM.render(렌더링할 내용을 JSX 형태로 작성된 컴포넌트, JSX를 렌더링 할 document 내부 요소)
ReactDOM.render(<App />, document.getElementById('root'));

serviceWorker.unregister();
```
JSX 코드는 우리가 알고있는 div나 span 같은 HTML 태그를 사용할 수 있을 뿐만 아니라, 생성한 컴포넌트들은 JSX 코드 안에서 작성할 수 있다.  
기존에 생성한 함수형 App 컴포넌트를 마치 HTML 태그 쓰듯이 그냥 작성 가능하다.   

# JSX문법
### 감싸인 요소
컴포넌트에 여러 요소가 있다면 반드시 부모 요소 하나로 감싸야 한다.