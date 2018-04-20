## TOC

- [Introduction](#introduction)
- [From Data to Schema](#from-data-to-schema)
- [UI](#ui)
- [Modules](#modules)
- [Customized Schema](customized-schema)
- [Layouts](layouts)
- [Reference](#reference)

## Introduction

A `schema.js` is a `jsx` file that describess the schema of the CMS data.

```js
/** @jsx builder */
import builder from '@canner/canner-script';

export default <root></root>

```


## From Data to Schema

Assuming the data about the info of a person in JSON Object in the code below.
```js
{
  info: {
    firstname: 'BBB',
    lastname: 'AAA',
  }
}
```

Change the `json` to `jsx` with tag name is `type` and give it the **required** attribute `keyName`. For now, we supports 6 types, `string`, `number`, `boolean`, `array`, `object`, `relation`

```jsx
<object keyName="info">
  <string keyName="firstname" />
  <string keyName="lastname" />
</object>
```

All schema have to be wrapped in `<root>`

```jsx
/** @jsx builder */
import builder from '@canner/canner-script';

export default <root>
  <object keyName="info">
    <string keyName="firstname" />
    <string keyName="lastname" />
  </object>
</root>
```

## Select the ui

We provides serveral UI components for each type, use them with giving a attribute `ui`. See all [UIs]().

Each type has its own default ui.
```js
<string keyName="name" />
// same as 
<string keyName="name" ui="input"/>
```

Change ui
```js
// use`link` to display a string with <a />
<string keyName="url" ui="link"/>
```

In some UIs, they provides `uiParams` for more detail settings.

```js
const genders = [{
  text: 'Large',
  value: 'large'
}, {
  text: 'Small',
  value: 'small'
}];
<string keyName="size" ui="select" uiParams={{options}} />
```


## Modules

In real world, schema can't be simple as the example above, so you should seperate them to several files.

*info.schema.js*
```jsx
/** @jsx builder */
import builder from '@canner/canner-script';
export default <object keyName="info">
  <string keyName="firstname" />
  <string keyName="lastname" />
</object>
```

*canner.schema.js*
```jsx
/** @jsx builder */
import builder from '@canenr/canner-script';
import Info from './info.schema.js';

export default <root>
  <Info />
</root>

</root>
```

## Customized Tag

Customize your tag with a function, remember to pass the correct attributes with `attributes` and `children`. 

```jsx
const Img = ({attributes, children}) => (
  <object keyName={attributes.keyName}>
    <string keyName="imageName" title="imageName" />
    <file keyName={attributes.srcKey} title="imageSrc" contentType="images/*" />
  </object>
);

// so you can use it like
<Img keyName="myImage" srcKey="imageSrc"/>

// the data will be
{
  myImage: {
    imageName: string,
    imageSrc: string // imageUrl
  }
}
```

## Layouts



## Reference
- [All tags](canner-script.md)