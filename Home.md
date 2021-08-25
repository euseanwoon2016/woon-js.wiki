# Welcome to the Woon.js wiki!

The features and wiki are currently work-in-progress. Consider contributing if you want, or don't. This project is more of a personal project to learn more about JavaScript frameworks.

## Features
### 1. Props
```javascript
// Props can be passed into the component constructor as an object.
class PropExampleComponent extends Component {
  // Init will run before build
  init() {
    console.log(this.props.hello);
  }

  build() {
    return w({
      tag: 'h1',
      text: this.props.hello,
    });
  }
}


const app = new Woon(document.body, new PropExampleComponent({ hello: 'Hello World' }));
```
The console output will be `Hello World`, and the body will have `Hello World` with the h1 tag.

### 2. State
```javascript
class StateExampleComponent extends Component {
  // Init will run before build
  init() {
    this.setState('counter', 0);
  }

  // Simple counter example
  build() {
    return w({
      tag: 'h1',
      text: `Counter: ${this.getState('counter')}`,
      children: [
        w({
          tag: 'button',
          text: '+1',
          events: { click: () => this.setState('counter', this.getState('counter') + 1) },
        }),
        w({
          tag: 'button',
          text: '-1',
          events: { click: () => this.setState('counter', this.getState('counter') - 1) },
        }),
      ],
    });
  }
}
```
1. To set a state, call `this.setState('stateName', initialValue)` preferably do it in the `init()` function.
2. To get a state, call `this.getState('stateName')`.