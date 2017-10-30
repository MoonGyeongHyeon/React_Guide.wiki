## React - props, state

### Nested Elements

컴포넌트에서 여러 Element를 렌더링해야 할 때, 그 element들을 필수적으로 container element 안에 포함시켜야 한다.

```javascript
 return  (
            <h1> Hello Velopert</h1>
            <h2> Welcome </h2>
        );
```

위 코드는 

```
Module build failed: SyntaxError: /home/vlpt/node_tutorial/react/react-tutorials/03-jsx/src/App.js: Adjacent JSX elements must be wrapped in an enclosing tag (10:12)
```

와 같은 에러가 발생하므로 아래와 같이 수정한다.

```javascript
  return  (
            <div>
                <h1> Hello Velopert </h1>
                <h2> Welcome </h2>
            </div>
        );
```



### props

컴포넌트에서 사용할 데이터 중 변동되지 않는 데이터를 다룰 때 사용된다. parent 컴포넌트에서 child 컴포넌트로 데이터를 전할 때 'props'가 사용된다.

* **props 추가하기**

  컴포넌트에서 immutable(불변) 데이터가 필요할 땐, `render()` 함수의 내부에 `{this.props.propsName}` 형식으로 넣고, 컴포넌트를 사용할 때, `< >` 괄호 안에 `propsName="Value"` 를 넣어 값을 설정한다.

* **예제**

**index.js**

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import App from './components/App';

const rootElement = document.getElementById('root');
ReactDOM.render(<App headerTitle="Welcome!" 
                     contentTitle="Stranger"
                     contentBody="Welcome to example app"/>, rootElement);
```



**App.js**

```javascript
import React from 'react';
import Header from './Header';
import Content from './Content';

class App extends React.Component {
    render(){
        return  (
            <div>
                <Header title={this.props.headerTitle}/>
                <Content title={this.props.contentTitle} content={this.props.contentBody}/>
            </div>
        );
    }
}

export default App;
```



**Header.js**

```javascript
import React from 'react';

class Header extends React.Component {
    render(){
        return (
            <h1>{this.props.title}</h1>
        );
    }
}

export default Header;
```



**Content.js**

```javascript
import React from 'react';

class Content extends React.Component {
    render(){
        return (
            <div>
                <h2>{this.props.title}</h2>
                <p>{this.props.content}</p>
            </div>
        );
    }
}

export default Content;
```



### 기본값 설정

props 값을 임의로 지정하지 않았을 때 사용할 기본값을 설정할 수 있다. 기본값을 설정할 땐, 컴포넌트 클래스 하단에 `className.defaultProps={propName: value}` 를 삽입하면 된다.

* **예제**

  위 예제에서 App.js 에 약간의 코드만 추가해주면 된다.

**App.js**

```javascript
import React from 'react';
import Header from './Header';
import Content from './Content';

class App extends React.Component {
    render(){
        return  (
            <div>
                <Header title={this.props.headerTitle}/>
                <Content title={this.props.contentTitle} content={this.props.contentBody}/>
            </div>
        );
    }
}

/*
 * 아래와 같이 추가
 */
App.defaultProps = {
    headerTitle: 'Default header',
    contentTitle: 'Default contentTitle',
    contentBody: 'Default contentBody'
};

export default App;
```



### State

컴포넌트에서 유동적인 데이터를 다룰 때  `state` 를 사용한다. React.js 어플리케이션을 만들 땐 `state` 를 사용하는 컴포넌트의 개수를 최소화해야 한다. 예를 들어 10개의 컴포넌트에서 유동적인 데이터를 사용하게 될 땐, 각 데이터에 state를 사용할 게 아니라, `props` 를 사용하고 10개의 컴포넌트를 포함시키는 container 컴포넌트를 사용하는 것이 효율적이다.



* **예제**

**App.js**

```javascript
import React from 'react';
import StateExample from "./StateExample";

class App extends React.Component {
    render() {
        return (
            <div>
                <StateExample/>
            </div>
        );
    }
}

export default App;
```



**StateExample.js**

```javascript
import React from 'react';

class StateExample extends React.Component {
    constructor(props) {
        super(props);

        this.state = {
            header: "Header Initial state",
            content: "Content Initial State"
        };
    }

    updateHeader(text){
        this.setState({
            header: "Header has changed"
        });
    }

    render() {
        return (
            <div>
                <h1>{this.state.header}</h1>
                <h2>{this.state.content}</h2>
                <button onClick={this.updateHeader.bind(this)}>Update</button>
            </div>
        );
    }
}

export default StateExample;
```



1. state의 초기값을 설정할 때는 constructor(생성자) 함수에서 `this.state = { }` 를 통하여 설정한다.
2. state를 렌더링할 때는 `{this. state. stateName}` 을 사용한다.
3. state를 업데이트할 때는 this.setState() 함수를 사용한다. ES6(ES2015)에서는 'auto binding'이 되지 않으므로, setState 함수를 사용하게 될 함수를 bind 해주어야 한다. (bind하지 않으면 React Component가 가지고 있는 멤버 함수 및 객체에 접근할 수 없다.)



### props vs state

| 특성                             | props | state |
| ------------------------------ | ----- | ----- |
| parent 컴포넌트에 의해 값이 변경 될 수 있는가? | 예     | 아니오   |
| 컴포넌트 내부에서 변경 될 수 있는가?          | 아니오   | 예     |





