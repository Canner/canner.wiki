## TOC
  - [Props](#props)
    - [Basic](#basic)
    - [Advanced](#advanced)
  - [@canner/react-cms-helpers](#cannerreact-cms-helpers)
    - [Components](#components)
      - [Item](#item)
      - [LiteCMS](#litecms)
      - [Buttons](#buttons)
    - [Methods](#methods)
      - [createEmptyData](#createemptydata)
      - [transformData](#transformdata)

## Props

### Basic

<table>
  <tr>
    <th>name</th>
    <th>type</th>
    <th>description</th>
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
    <td>uiParams</td>
    <td>object</td>
    <td>
      The configuration of ui.
    </td>
  </tr>
  <tr>
    <td>disabled</td>
    <td>boolean | {create: boolean, update: boolean, delete: boolean}</td>
    <td>Only the array type components will get the disabled Object</td>
  </tr>
  <tr>
    <td>imageServiceConfig</td>
    <td>ImageServiceConfig</td>
    <td>The configuration for antd upload. See <a href="#imageserviceconfig">imageServiceConfig</a> for details.</td>
  </tr>
  <tr>
    <td>onChange</td>
    <td>(refId, changeType, value) => Promise<*></td>
    <td>See <a href="#onchange">onChange</a> for details</td>
  </tr>
  <tr>
    <td>goTo</td>
    <td>string => void</td>
    <td>the method direct to other page</td>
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


## @canner/react-cms-helpers 

React CMS Helpers is a utility library for CMS Component. It contains useful components for rendering, methods for dealing with data.

### Components

#### Item

Parents components can simply render their children with this component.

*object component*
> `refId` are required for array components to choose which index , for correct data and routing feature

```jsx
import {Item} from '@canner/react-cms-helpers';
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
    return (
      <div>
        <Item />
      </div>
    )
  }
}
```

*array component*

> You have to pass refId to let children get the correct data of array.
```jsx
import {Item} from '@canner/react-cms-helpers';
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
    const {refId, value} = this.props;
    return (
      <div>
        {
          value.map((v, i) => (
            <Item key={i} refId={refId.child(i)} />
          ))
        }
      </div>
    )
  }
}
```

*Hide children*

You can pass the hidden prop to decide whether or not the child should be rendered.

```jsx
import {Item} from '@canner/react-cms-helpers';

class extends ObjectComponent extends React.Component {
  render() {
    const {uiParams} = this.props;
    const {defaultKey} = uiParams;
    return (
      <div>
        <Item
          uiParams={uiParams}
          filter={child => defaultKey === child.keyName}
        />
      </div>
    );
  }
}
```

#### LiteCMS

Use this method to render the component you want.

> You should NOT use this component to render your children because this component will traverse the componentTree to find the component which refId correspond and it will spend more effort.


```jsx
import {LiteCMS} from '@canner/react-cms-helpers';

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
              <LiteCMS refId={refId.child(`variants/${i}`)}/>
            </TabPane>
          ))}
        </Tabs>
      </div>
    );
  }
}
```

#### Buttons

You can use these component to render confirm or cancel button, their default onClick prop are deploy and reset method. These buttons are used in Modal in your component.

<table>
  <tr>
    <th>name</th>
    <th>type</th>
    <th>default</th>
    <th>description</th>
  </tr>
  <tr>
    <td>refId</td>
    <td>RefId</td>
    <td><code>this.props.refId</code></td>
    <td>Give a refId to decide the action will deploy or reset which one entryKey.</td>
  </tr>
  <tr>
    <td>disabled</td>
    <td>boolean</td>
    <td>false</td>
    <td>readOnly</td>
  </td>
  <tr>
    <td>style</td>
    <td><code>{[string]: any}</code></td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>onClick</td>
    <td><code>(refId: RefId, callback?: Function) => Promise<*></code></td>
    <td>deploy/reset</td>
    <td>-</td>
  </tr>
  <tr>
    <td>callback</td>
    <td><code>Function</code></td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>text</td>
    <td><code>React.Node | string</code></td>
    <td>-</td>
    <td>Enter/Cancel</td>
  </tr>
  <tr>
    <td>component</td>
    <td><code>React.ComponentType<*></code></td>
    <td>antd.Button</td>
    <td>-</td>
  </tr>
  <tr>
    <td>filter</td>
    <td><code>Node => boolean</code></td>
    <td>-</td>
    <td>Decide which children will be rendered</td>
  </tr>
</table>

*examples*
```jsx
import {Item, ConfirmButton, CancelButton} from '@canner/react-cms-helpers';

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
          <Item refId={refId.child(openedIndex)} />
          <ConfirmButton refId={refId.child(openedIndex)}
            callback={this.close}
          />
          <CancelButton refId={refId.child(openedIndex)}
            callback={this.close}
          />
        </CreateModal>
      </div>
    );
  }
}
```

### Methods

#### createEmptyData
```js
type createEmptyData = CannerSchema => ImmutableData
```

```js
import {createEmptyData} from '@canner/react-cms-helpers';
const test1 = {
  type: 'string',
}
const test2 = {
  type: 'object',
  items: {
    name: {
      type: 'string'
    }
  }
}
console.log(createEmptyData(test1), createEmptyData(test2));
// '', {name: ''}

```

#### transformData
```js
type transformData = * => ImmutableData
```

```js
import {transformData} from '@canner/react-cms-helpers';
const test1 = 'test1';
const test2 = {
  test2: ['test2']
}
console.log(transformData(test1), transformData(test2));
// 'test1', Immutable.Map[1]

```

## Test(Draft)

### @canner/react-cms-simulator


#### Situation
- simple (string, boolean, ...)

  ```js
  import {store, wrap} from '@canner/react-cms-simulator';
  store.setValue={info: {test: 123}};
  const MockComponent = wrap(Input);
  expect(<MockComponent } refId={new RefId('info/test')} />).toMatchSnapShot();
  ```
- hasItem (object, array)

  ```js
  const MockComponent = Simulator(Fieldset);
  expect(<MockComponent
    initValue={{
      test: {
        test: 123
      }
    }}
    refId={new RefId('test').child('test')}
  >
    <Input />
  </MockComponent>).toMatchSnapShot();
  ```

- hasLiteCMS (variants)

  ```js
  const MockComponent = Simulator(Variants);
  expect(<MockComponent
    initValue={{
      test: {
        test: 123
      }
    }}
    LiteCMS={Input}
    refId={new RefId('test').child('test')}
  />).toMatchSnapShot();
  ```

- hasPopup (popup, gallery)
- relation 
- nested
