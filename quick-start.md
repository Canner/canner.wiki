## Installation

```
npm install --save @canner/react-cms-core @canner/react-cms-layouts @canner/react-cms-helpers @canner/canner-script
npm install --save-dev @canner/canner-schema-loader
```

## Create `canne.schema.js`

We use `@canner/canner-script` as the builder of `jsx`.

> More Info
> [transform jsx](https://babeljs.io/docs/plugins/transform-react-jsx/)
> [@canner/canner-script](canner-script)

*canner.schema.js*
```js
/** @jsx builder */

var builder = require('@canner/canner-script');
var contactInfo = [
  {
    key: 'phones',
    options: [{
      text: 'Home',
      value: 'HOME'
    }, {
      text: 'Company',
      value: 'COMPANY'
    }, {
      text: 'Mobile',
      value: 'MOBILE'
    }]
  },
  {
    key: 'addresses',
    options: [{
      text: 'Home',
      value: 'HOME'
    }, {
      text: 'Company',
      value: 'COMPANY'
    }]
  },
  {
    key: 'emails',
    options: []
  }
]

module.exports = <root>
  <object keyName="info" title="MyInfo">
    <file keyName="thumbnail" title="Thumbnail" contentType="image/*" ui="image"
    />
    <string keyName="name" title="Name"/>
    <string keyName="nickname" title="Nickname" />
    <object keyName="contactInfo" title="ContactInfo">
      {
        contactInfo.map(info => {
          <array ui="popup" keyName={info.key} uiParams={{
            columns: [{
              title: 'Type',
              dataIndex: 'type'
            }, {
              title: 'Value',
              dataIndex: 'value'
            }]
          }}>

            {
              info.options.length && <string ui="select" 
                uiParams={{options: info.options}}
                keyName="type"
              />
            }
            <string keyName="value"/>
          </array>
        })
      }
    </object>
  </object>
</root>
```

### Add `canner-schema-loader` in webpack

Canner schema loader is used to parse your `canner.schema.js` to `jsonSchema` and `componentTree`

> More Info
> - [@canner/canner-schema-loader]()

```js
// ...
rules: [{
  test: /canner\.schema\.js$/,
  use: [
    {loader: '@canner/canner-schema-loader'},
    {loader: 'babel-loader'}
  ],
}]
// ...
```
> In here, we use babel-loader to transform the jsx.

### Add `IMGUR_CLIENT_ID` in webpack

 Canner CMS uses Imgur as the default image storage, so you have to provide a available `IMGUR_CLIENT_ID` to make it works.

 > More Info
 > - [Imgur clinet id](https://api.imgur.com/#registerapp)
 > - [Use other image storage]()

```js
plugins: [
  new webpack.DefinePlugin({
    IMGUR_CLIENT_ID: JSON.stringify(process.env.IMGUR_CLIENT_ID)
  })
]
```


### Create your CMS

Canner CMS uses `localStorage` as the default data storage.

> More Info
> - [@canner/react-cms-core]()



```js
import React from 'react';
import ReactDOM from 'react-dom';
import CMS from '@canner/react-cms-core';
import layouts from '@canner/react-cms-layouts';
import schema from 'path/to/canner.schema.js';

//render it 
ReactDOM.render(<CMS
  layouts={layouts}
  schema={schema}
/>, document.querySelector('#root'));
```
