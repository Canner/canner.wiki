## Installation

```
npm install --save @canner/react-cms-core @canner/react-cms-layouts @canner/react-cms-helpers @canner/canner-script
npm install --save-dev @canner/canner-schema-loader
```

## Create `canne.schema.js`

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

```js
// ...
rules: [{
  test: /canner\.schema\.js$/
}]
// ...
```

### Add `IMGUR_CLIENT_ID` in webpack

```js
plugins: [
  new webpack.DefinePlugin({
    IMGUR_CLIENT_ID: JSON.stringify(process.env.IMGUR_CLIENT_ID)
  })
]
```


### Create your CMS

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