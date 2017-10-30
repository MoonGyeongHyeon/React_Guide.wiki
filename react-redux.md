## React - React-Redux

react-redux를 이용하여 input box로 값을 입력받고 +, - 버튼으로 증감시키는 예제를 진행해보도록 하자.

디렉토리 구조는 아래와 같다.

```
src
├── actions
│        └── index.js
├── components
│        ├── App.js
│        ├── Buttons.js
│        ├── Counter.js
│        └── Option.js
├── index.js
└── reducers
    └── index.js
```



**actions/index.js**

```javascript
export const INCREMENT = 'INCREMENT';
export const DECREMENT = 'DECREMENT';
export const SET_DIFF = 'SET_DIFF';

export function increment() {
    return {
        type: INCREMENT
    };
}

export function decrement() {
    return {
        type: DECREMENT
    };
}

export function setDiff(value) {
    return {
        type: SET_DIFF,
        diff: value
    };
}
```

INCREMENT: 값을 증가시킨다.

DECREMENT: 값을 감소시킨다.

SET_DIFF: 버튼이 눌릴 때 더하거나 뺄 값을 설정한다.



**reducers/index.js**

```javascript
import { INCREMENT, DECREMENT, SET_DIFF } from '../actions';
import { combineReducers } from 'redux';

const counterInitialState = {
    value: 0,
    diff: 1
};

const counter = (state = counterInitialState, action) => {
    switch(action.type) {
        case INCREMENT:
            return Object.assign({}, state, {
                value: state.value + state.diff
            });
        case DECREMENT:
            return Object.assign({}, state, {
                value: state.value - state.diff
            });
        case SET_DIFF:
            return Object.assign({}, state, {
                diff: action.diff
            });
        default:
            return state;
    }
};


const extra = (state = { value: 'this_is_extra_reducer' }, action) => {
    switch(action.type) {
        default:
            return state;
    }
}

const counterApp = combineReducers({
    counter,
    extra
});

export default counterApp;
```

`combineReducers` 는 여러 개의 reducer를 하나로 합칠 때 사용되는 redux 내장 메소드이다. 인자로 reducer를 모아놓은 객체를 전달하면 된다.

내부 구현 코드는 아래와 같다.

```javascript
const counterApp = ( state = { }, action ) => {
    return {
        counter: counter(state.counter, action),
        extra: extra(state.extra, action)
    }
}
```



위 코드의 reducer를 사용하여 store를 만들 경우, store의 state 구조는 아래와 같다.

```javascript
{
    counter: { value: 0, diff: 1 }
    extra: { value: 'this_is_extra_reducer' }
}
```



reducer를 여러 개로 분리하여 작성할 땐, 서로 직접적인 관계가 없어야 한다. 예를 들어, INCREMENT와 DECREMENT에서 diff 값을 사용해야 하므로 SET_DIFF를 다른 reducer에 작성하지 않았다.



만약 combineReducers를 사용할 때, 각  reducer에 다른 key값을 주고자 한다면,

```javascript
const counterApp = combineReducers({
    a: counter,
    b: extra
});
```

위와 같이 표현하면 된다.



**components/Counter.js**

```javascript
import React from 'react';
import { connect } from 'react-redux';

class Counter extends React.Component {
    render() {
        return (
            <h1>VALUE: { this.props.value }</h1>
        );
    }
}

let mapStateToProps = (state) => {
    return {
        value: state.counter.value
    };
}

Counter = connect(mapStateToProps)(Counter);

export default Counter;
```

* **connect API**

  `connect([mapStateToProps], [mapDispatchToProps], [mergeProps], [options])`

  **connect**는 react-redux의 내장 API이다. 이 함수는 React Component를 Redux Store에 연결해준다.

  이 함수는 특정 컴포넌트 클래스의 props를 store의 데이터에 연결시켜주는 **또 다른 함수**를 리턴한다. 리턴된 함수에 컴포넌트를 인수로 넣어 실행하면, 기본 컴포넌트를 수정하는 게 아니라 새로운 컴포넌트를 반환한다.

  * **mapStateToProps(state, [ownProps])**: (Function) store의 state를 컴포넌트의 props로 매핑시켜준다. ownProps 인자가 명시될 경우, 이를 통해 함수 내부에서 컴포넌트의 props 값에 접근할 수 있다.

  * **mapDispatchToProps(dispatch, [ownProps])**: (Function or Object) 컴포넌트의 함수 props를 호출했을 때, 임의로 지정한 action을 dispatch하도록 설정한다.

    ​

`Counter = connect(mapStateToProps)(Counter);` 는 먼저, connect 함수의 인자로 mapStateToProps 함수를 전달했다. 즉, store에 존재하는 'counter' reducer의 value 속성의 값을 props로 참조하도록 해준다. 그리고 그 결과를 적용시킬 컴포넌트를 Counter로 설정했다. 기존의 존재하는 Counter를 수정하는 게 아닌, 새로운 Counter 컴포넌트를 반환하는 것이다.



**components/Buttons.js**

```javascript
import React from 'react';
import { connect } from 'react-redux';
import { increment, decrement } from '../actions';

class Buttons extends React.Component {
    render() {
        return (
            <div>
                <button type="button"
                        onClick={ this.props.onIncrement }>
                        +
                </button>
                <button type="button"
                        onClick={ this.props.onDecrement }>
                        -
                </button>
            </div>
        )
    }
}


let mapDispatchToProps = (dispatch) => {
    return {
        onIncrement: () => dispatch(increment()),
        onDecrement: () => dispatch(decrement())
    }
}

Buttons = connect(undefined, mapDispatchToProps)(Buttons);

export default Buttons;
```

`Buttons = connect(undefined, mapDispatchToProps)(Buttons);` 는, 인자로 mapDispatchToProps 함수를 넘겼다. 이 함수를 넘기는 의도는 특정 props(onIncrement, onDecrement) 를 함수로 호출했을 때, 임의의 action(increment(), decrement()) 을 dispatch(인자 dispatch)하기 위해서이다. 참고로, mapStateToProps 인자는 필요 없으므로 undefined를 넘겼다.



### components/Option.js

```javascript
import React from 'react';
import { connect } from 'react-redux';
import { setDiff } from '../actions';

class Option extends React.Component {
    constructor(props) {
        super(props);

        this.state = {
            diff: '1'
        }


        this.onChangeDiff = this.onChangeDiff.bind(this);
    }

    render() {
        return (
            <div>
                <input type="text" value={ this.state.diff } onChange={this.onChangeDiff}></input>
            </div>
        );
    }

    onChangeDiff(e) {

        if(isNaN(e.target.value))
            return;

        this.setState({ diff: e.target.value });

        if(e.target.value=='') {
            this.setState({ diff: '0' });
        }

        this.props.onUpdateDiff(parseInt(e.target.value));

    }
}

let mapDispatchToProps = (dispatch) => {
    return {
        onUpdateDiff: (value) => dispatch(setDiff(value))
    };
}

Option = connect(undefined, mapDispatchToProps)(Option);

export default Option;
```



**components/App.js**

```javascript
import React from 'react';
import Counter from './Counter';
import Buttons from './Buttons';
import Option from './Option';

class App extends React.Component {
    render(){
        return (
            <div style={ {textAlign: 'center'} }>
                <Counter/>
                <Option/>
                <Buttons/>
            </div>
        );
    }

}

export default App;
```



**index.js**

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { createStore } from 'redux';
import { Provider  } from 'react-redux';
import App from './components/App';
import counterApp from './reducers';

const store = createStore(counterApp);
const appElement = document.getElementById('app');



ReactDOM.render(
    <Provider store = {store}>
        <App />
    </Provider>,
    appElement
);
```

렌더링 시점에 Redux 내장 컴포넌트인 `<Provider>` 에 `store` 를 설정해주면 그 하위 컴포넌트에 별도로 parent-child 구조로 전달해주지 않아도 connect 될 때 store에 접근할 수 있도록 해준다.