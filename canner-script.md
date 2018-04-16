## Canner Script(JSX for Canner)

### TOC

- [Why](#why)
- [How](#how)
- [Correct schema](#correct-schema)
  - [Tags](#tags)
  - [Wrapped in \<root>](#wrapped-in-root)
- [Type-tags](#type-tags)
  - [Properties](#properties)
  - [\<string/>](#string)
  - [\<boolean/>](#boolean)
  - [\<number/>](#number)
  - [\<date/>](#date)
  - [\<mapPoint/>](#mappoint)
  - [\<file/>](#file)
  - [\<relation/>](#relation)
  - [\<array>](#array)
  - [\<object>](#object)
- [Layout-tags](#layout-tags)
  - [Basic Layout](#basic-layout)
    - [\<Body>](#body)
    - [\<Collapse>](#collapse)
    - [\<Tabs>](#tabs)
    - [\<Block>](#block)
    - [\<Compilcated>](#compilcated)
  - [Default Layout](#default-layout)
  - [Customized Layout](#customized-layout)
  - [How](#how)

### Why
To describe the schema of cms data easier, we create `canner-script` to let developers be able to wrtie `jsx` instead of `json schema`.

```jsx
// json schema
{
  info: {
    type: 'object',
    items: {
      name: {
        type: 'string',
      }
    }
  }
}
// jsx
<root>
  <object name="info">
    <string name="name">
  </object>
</root>
```

### How

To parse the `jsx`, we use `babel` with `bable-plugin-transform-react-jsx`, and choose the `canner-script` as the builder of `jsx`.

**in**
> notice the comment on the top, it declares canner-script as the builder
```jsx
/** @jsx c */
import c from 'canner-script';

<root>
  <object name="info">
    <string name="name">
  </object>
</root>
```
**out**
```jsx
c('root', null, 
  c('object', {name: 'info'}, 
    c('string', {name: 'name'})
  )
)
// canner-script will actually create json schema and visitors below:

{
  schema: info: {
    name: 'info',
    type: 'object',
    items: {
      name: {
        name: 'name',
        type: 'string'
      }
    }
  },
  visitors: []
}
```

### Correct schema

#### Tags
There are serveral available tags, most of them represent the types of cms data, and the others are for specific feature.

- types
  - string
  - boolean
  - number
  - date
  - mapPoint
  - file
  - relation
  - array
  - object
- layouts
  - Collapse
  - Block
- others
  - root (outermost tag)
  - toolbar (filter, sorter configuration for array)


#### Wrapped in \<root>

The jsx schema must be wrap in `root` tag. Because `root` will return an object with two key `schema` and `visitors`. `Schema` is the data structure and `visitors` is the input of our `compiler` which help us to build the `componentTree`.


*incorrect*

```jsx
module.exports = <object name="test">
  {
    /* other schema */
  }
</object>

// which means
// {
//   type: 'object',
//   name: 'test',
//   items: ...
// }
```

*correct*
```jsx
module.exports = <root>
  <object name="test">
    {
      /* other schema */
    }
  </object>
</root>

// which means
// {
//   schema: {
//     test: {
//       type: 'object',
//       name: 'test',
//       items: ...
//     }
//   },
//   visitors: []
// }
```

### Type-tags

#### Properties

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>keyName</td>
    <td>string</td>
    <td><b>Required</b></td>
  </tr>
  <tr>
    <td>ui</td>
    <td>string</td>
    <td><b>Optional</b>, choose component to display this data. </td>
  </tr>
  <tr>
    <td>packageName</td>
    <td>string</td>
    <td><b>Optional</b>, the packageName of your own component.</td>
  </tr>
  <tr>
    <td>uiParams</td>
    <td>Object</td>
    <td><b>Optional</b>, the parameters of component.</td>
  </tr>
</table>

#### \<string/>
#### \<boolean/>
#### \<number/>
#### \<date/>
#### \<mapPoint/>
#### \<file/>
#### \<relation/>
#### \<array>
#### \<object>


### Layout-tags

Use layout-type tags to simply and directly arrange the field in object. Every layout tag will generate a `visitor` and push this `visitor` into the array `visitors` which is returned by `root`.

For examples, there are three fields `name`, `nickname`, and `note` in the `info` object, and we can use `block` tag to seperate the three fields into two block without messing the data schema.

 *without block*
  ```jsx
  /** @jsx c */
  import c from '@canner/canner-script';

  module.exports = <root>
    <object name="info">
      <string name="note" />
      <string name="note" />
      <string name="note" />
    </object>
  </root>
  ```

  *with block*
  ```jsx
  /** @jsx c */
  import c, {Block} from '@canner/canner-script';
  
  module.exports = <root>
    <object name="info">
      <Block>
        <string name="name" />
        <string name="nickname" />
      </Block>
      <Block>
        <string name="note" />
      </Block>
    </object>
  </root>
  ```

#### Basic Layout

Canner support serveral basic layouts. Remember to import them before using them.

```jsx
/** @jsx c */
import c, {Body, Collapse, Panel, Block, Tabs, TabPane, Left, Right } from '@canner/canner-script';
```

**examples**

##### \<Body>
```jsx
<root>
  <Body>
    <object name="info">
      <string name="name" />
    </object>
  </Body>
</root>
```

##### \<Collapse>
```jsx
<root>
  <Body>
    <object name="info">
      <Collapse>
        <Panel>
          <string name="name" />
          <string name="nickname" />
        </Panel>
        <Panel>
          <object name="phones">
            <string name="phone1" />
            <string name="phone2" />
          </object>
        </Panel>
      </Collapse>
    </object>
  </Body>
</root>
```
##### \<Tabs>
```jsx
<root>
  <Body>
    <object name="info">
      <Tabs>
        <TabPane>
          <string name="name" />
          <string name="nickname" />
        </TabPane>
        <TabPane>
          <object name="phones">
            <string name="phone1" />
            <string name="phone2" />
          </object>
        </TabPane>
      </Tabs>
    </object>
  </Body>
</root>
```

##### \<Block>
```jsx
<root>
  <Body>
    <object name="info">
      <Block>
        <Left>
          <string name="name" />
        </Left>
        <Right>
          <string name="nickname" />
        </Right>
      </Block>
      <Block>
        <object name="phones">
          <string name="phone1" />
          <string name="phone2" />
        </object>
      </Block>
    </object>
  </Body>
</root>
```

##### \<Compilcated>
```jsx
<root>
  <Body>
    <object name="info">
      <Tabs>
        <TabPane>
          <Left>
            <string name="name" />
          </Left>
          <Right>
            <string name="nickname" />
          </Right>
        </TabPane>
        <TabPane>
          <Collapse>
            <Panel>
              <object name="phones">
                <string name="phone1" />
                <string name="phone2" />
              </object>
            </Panel>
            <Panel>
              <object name="address">
                <string name="address1" />
                <string name="address2" />
              </object>
            </Panel>
            <Panel>
              <object name="emails">
                <string name="email1" />
                <string name="email2" />
              </object>
            </Panel>
          </Collapse>
        </TabPane>
      </Tabs>
    </object>
  </Body>
</root>
```


#### Default Layout

For a good developing experience, Canner supports the default layout.

#### Customized Layout

You can use your own layout components with name which corresponds to the key in layout props of <code>&lt;CannerCMS /&gt;</code>

```jsx
// canner.schema.js
const Card = props => <Layout name="card" {...props} />;

module.exports = <root>
  <object>
    <Card>
      <string name="name" />
      <srting name="nickname" />
    </Card>
    <Card>
      <string name="note" />
    </Card>
  </object>
</root>
```

```js
// cms.js
import {CMS} from '@canner/react-cms-core';
import MyCardLayout from 'path/to/card';

class Example extends React.Component {
  render() {
    return (
      <CMS
        {...otherProps}
        layout={{
          Card: MyCardLayout
        }}
      />
    )
  }
}

```

*Props*
<table>
  <tr>
    <th>name</th>
    <th>type</th>
    <th>description</th>
  </tr>
  <tr>
    <th></th>
    <th></th>
    <th></th>
  </tr>
</table>
 
#### How

Layout tags actually create visitors, and exported to let `canner-schema-loader` to transform the component tree.


