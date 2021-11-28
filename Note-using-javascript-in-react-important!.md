1. Using {} :
🔢 when state = {error: source.errs}
then using : const {errors} = this.state; will get errors value 
2. Using react-dom
class MyComponent extends Component {... }

**Using PropTypes to require props and map state to props
MyComponent.propTypes = { 
createFunc: PropTypes.func.isRequired, /* if function is used for required */
myObject : PropTypes.object.isRequired
}

const mapStateToProps = state => ({ myObject : state.myObject })

export default connect(mapStateToProps, {createFunc}) (MyComponent)