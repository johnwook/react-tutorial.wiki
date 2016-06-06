## render

render() method is **required.**

- 이 method 가 실행되면, this.props 와 this.state 를 참조하여 생성한 child element 를 반환한다.
- null 이나 false 를 return 할 수도 있다. 이 때는 어떤 것도 render 하지 않는다.
- 이 method 는 component 의 state 를 변경하지 않는 pure function 이어야 한다.
  - 따라서 같은 input 에 대하여 항상 같은 결과를 return 해야 한다.
  - DOM 을 읽거나 쓰지 말아야하며, setTimeout 등 browser 와의 interaction 도 없어야 한다.
  - 만약 browser 와의 interaction 이 필요하면 componentDidMount() 등의 다른 method 에서 필요한 작업을 수행해라.

## 