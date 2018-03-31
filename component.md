## Intro

## Props

### Basic

<table>
  <tr>
    <th>name</th>
    <th>type</th>
    <th>description</th>
  </tr>
  <tr>
    <td>title</td>
    <td>string</td>
    <td>the label of this field</td>
  </tr>
  <tr>
    <td>description</td>
    <td>string</td>
    <td>the descript of this field</td>
  </tr>
  <tr>
    <td>keyName</td>
    <td>string</td>
    <td>the key</td>
  </tr>
  <tr>
    <td>refId</td>
    <td>RefId</td>
    <td>To get the right data, every component has its unique RefId. See <a href="#refid">refId</a> for details</td>
  </tr>
  <tr>
    <td>items</td>
    <td>object</td>
    <td>The items in schema. For examples, an object schema:
      <pre><code>{type: 'object', items: {name: {type: 'string'}}}</code></pre>
    </td>
  </tr>
  <tr>
    <td>renderChildren</td>
    <td><code>(childrenProps | (ComponentNode => childrenProps)) => React.Node</code></td>
    <td>In parent-type components such as <em>object components</em> or some <em>array components</em>, they use this method to render their children without concerning what value should pass or what components should render. See <a href="#renderchildren">renderChildren</a> for details.</td>
  </tr>
  <tr>
    <td>renderComponent</td>
    <td><code>(refId: RefId) => React.Node</code></td>
    <td>In some cases, a component may want render the node which is not its child, so this method let it happens. See <a href="#rendercomponent">renderComponent</a> for details.</td>
  </tr>
  <tr>
    <td>renderConfirmButton</td>
    <td><code>(btnProps) => React.Node</code></td>
    <td>Render confirm button. See <a href="#renderbutton">renderButton</a> for details</td>
  </tr>
  <tr>
    <td>renderCancelButton</td>
    <td><code>(btnProps) => React.Node</code></td>
    <td>Render cancel button. See <a href="#renderbutton">renderButton</a> for details</td>
  </tr>
  <tr>
    <td>createEmptyData</td>
    <td>CannerSchema => any</td>
    <td>Get a canner schema and return the corresponding empty data.</td>
  </tr>
  <tr>
    <td>transformData</td>
    <td><code>any => any</code></td>
    <td>Change data to be immtuable</td>
  </tr>
  <tr>
    <td>onChange</td>
    <td>(refId, changeType, value) => Promise<*></td>
    <td>See <a href="#onchange">onChange</a> for details</td>
  </tr>
</table>

### Advanced

<table>
  <tr>
    <td>name</td>
    <td>type</td>
    <td>description</td>
  </tr>
  <tr>
    <td>query</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>onChange</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>fetch</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>subscribe</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>request</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>deploy</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>reset</td>
    <td></td>
    <td></td>
  </tr>
</table>

### Details
#### refId

#### renderChildren

Parents components can simply render their children with this method.

```js
type childrenProps = {
  refId?: RefId,
  hidden?: boolean,
  ...othersPropsYouWantToChildren
}
type renderChildren = (childrenProps | (Node => childrenProps)) => React.Node
```

*object component*
> `refId` are required for array components to choose which index , for correct data and route feature

```jsx
// assuming the schema:
// {
//   info: {
//     type: 'object',
//     items: {
//       name: {
//         type: 'string',
//         ui: 'textarea'
//       }
//     }
//   }
// }
// 
// we simply create a dump object component to render the `info` data
class extends ObjectComponent extends React.Component {
  render() {
    const {renderChildren} = this.props;
    return (
      <div>
        {
          // just call renderChildren
          renderChildren()
        }
      </div>
    )
  }
}
```

*array component*
> You have to pass `refId` to let children get the correct data of array.
```jsx
// assuming the schema:
// {
//   posts: {
//     type: 'array',
//     items: {
//       title: {
//         type: 'string',
//         ui: 'textarea'
//       }
//     }
//   }
// }
// 
// render all children
class extends ArrayComponent extends React.Component {
  render() {
    const {renderChildren, refId, value} = this.props;
    return (
      <div>
        {
          value.map((v, i) => {
            return renderChildren({
              refId: refId.child(i)
            })    
          })
        }
      </div>
    )
  }
}
```

*Hide children*

You can pass the `hidden` prop to decide whether or not the child should be rendered.

```jsx
class extends ObjectComponent extends React.Component {
  render() {
    const {renderChildren, uiParams} = this.props;
    const {defaultKey} = uiParams;
    return (
      <div>
        {
          // only render the child that has keyName === defaultKey
          renderChildren(child => ({
            hidden: defaultKey !== child.keyName
          }))
        }
      </div>
    )
  }
}
```

### renderComponent

Use this method to render the component you want.

> You should NOT use this method to render your children because this method will traverse the componentTree to find the component which `refId` correspond and it will spend more effort.

```js
type renderComponent = RefId => React.Node
```

```jsx
// assuming the schema of this component
// {
//   type: 'object',
//   items: {
//     options: {
//       type: 'array',
//       items: {
//         type: 'string',
//       }
//     },
//     variants: {
//       type: 'array',
//       items: {
//         ...
//       }
//     }
//   }
// }
class VairantsObject extends React.Component {
  handleOptions = () => {
    // ...
    this.props.onChange(...);
  }

  handleTabs = () => {
    // ...
    this.props.onChange(...);
  }

  render() {
    const {renderComponent, items, value} = this.props;
    return (
      <div>
        {/* component deals with the options */}
        <Options onChange={this.handleOptions} value={value.get('options').toJS()}/>

        {/* component deals with the variants */}
        <Tabs onChange={this.handleTabs}>
          {value.map((v, i) => (
            <TabPane key={i}>
              {renderComponent(refId.child(`variants/${i}`))}
            </TabPane>
          ))}
        </Tabs>
      </div>
    );
  }
}
```

#### renderButton

You can use these methods to render `confirm` or `cancel` button, their default `onClick` prop are `deploy` and `reset` method. These buttons are used in `Modal` in your component.

```jsx
type buttonProps = {
  refId: RefId,
  disabled?: boolean,
  style?: Object,
  onClick?: (entryKey?: string, recordId?: string, callback?: Function) => Promise<*>,
  callback?: Function,
  text?: React.Node | string,
  hidden?: boolean
}
type renderConfirmButton = buttonProps => React.Node;
type renderCancelButton = buttonProps => React.Node;
```

*examples*

```jsx
class MyArrayComponent extends React.Component {
  state = {
    openedIndex: 0,
    modalVisible: false
  }

  open = index => {
    this.setState({
      openedIndex: index,
      visible: true
    });
  }

  close = () => {
    this.setState({
      visible: false
    });
  }

  render() {
    const {renderConfirm, refId, value} = this.props;
    const {visible, openedIndex} = this.state;
    return (
      <div>
        
        {
          value.map((v, i) => <button key={i} onClick={() => this.open(i)}>EDIT</button>)
        }

        <CreateModal visible={visible}>
          {renderChildren({
            refId: refId.child(openedIndex)
          })}
          {renderConfirmButton({
            refId: refId.child(openedIndex),
            callback: this.close
          })}
          {renderCancelButton({
            refId: refId.child(openedIndex),
            callback: this.close
          })}
        </CreateModal>
      </div>
    );
  }
}
```
#### onChange