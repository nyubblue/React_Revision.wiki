1: using onChange(e) method in class of component : property of state will use

onChange(e) {
 this.setState({[e.target.name] : e.target.value});
} 

2: onSubmit(e) : -> using e.preventDefault()to prevent default processes of the browser

3: the mean of super(props) : 
class Checkbox extends React.Component {
  constructor(props) {
    // 🔴 Can’t use `this` yet
    super(props);
    // ✅ Now it’s okay though
    this.state = { isOn: true };
  }
  // ...
}