### React Component  
```
class Greeting extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

### Lifecycle
**Mounting**  
These methods are called when an instance of a component is being created and inserted into the DOM:  
`constructor()`  
`componentWillMount()`  
`render()`
`componentDidMount()`

**Updating**  
An update can be caused by changes to props or state. These methods are called when a component is being re-rendered:  
`componentWillReceiveProps()`  
`shouldComponentUpdate()`  
`componentWillUpdate()`  
`render()`  
`componentDidUpdate()`  

**Unmounting**  
This method is called when a component is being removed from the DOM:  
`componentWillUnmount()`  

**Error Handling**  
This method is called when there is an error during rendering, in a lifecycle method, or in the constructor of any child component.  
`componentDidCatch()`  