## TOC

- [Introduction](#introduction)
- [From Data to Schema](#from-data-to-schema)
- [Modules](#modules)
- [Reference](#reference)

## Introduction

A `schema.js` is a `jsx` file that describess the schema of the CMS data.

```js
/** @jsx builder */
import builder from '@canner/canner-script';

export default <root></root>

```


## From Data to Schema

Assuming the data about the info of a person represented by a JSON object
```js
{
  info: {
    firstname: 'BBB',
    lastname: 'AAA',
  }
}
```

can be represented by `@canner/canner-script`:

```jsx
<object keyName="info">
  <string keyName="firstname" />
  <string keyName="lastname" />
</object>
```

Of course, all schema have to be wrapped in \<root>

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

## Reference
- [All tags](canner-script.md)