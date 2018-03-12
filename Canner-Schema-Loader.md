## Why do we need canner-schema-loader

`CannerCMS` 這個 component 是由 `Provider` 以及 `Generator` 兩個 component 所組合而成， `Provider` 負責處理資料的一切，包括儲存、快取、優化、發布、抓取資料等等，而 `Generator` 則負責渲染整個 CMS 的 UI，並利用 HOC 包裹著 CMS 中的 component，提供一些 method 以及 variable。

在 `Provider` 中需要 `jsonSchema` 去做資料處理，在 `Generator` 中需要 `componentTree` 去渲染畫面，但 jsonSchema 以及 componentTree 都是由 `CannerTypes` 語法去產生, 為了簡化開發流程以及避免在執行階段做過多的運算，我們將這些步驟在 webpack 打包過程中做完。參考以下例子:

```js
// webpack.config.js

loaders: [{
  test: 'canner.schema.js',
  loader: '@canner/canner.schema.js'
}]
```
**canner.schema.js**
```js
module.exports = {
  info: CannerTypes.object({
    name: CannerTypes.string().title('Name')
  }).title('Info')
}
```

**CMS**
```js
import {CMS} from '@canner/react-cms-core';
// we can get a object including the `jsonSchema` and `componentTree`
import {jsonSchema, componentTree} from 'canner.schema.js';

//return part
return <CMS
  {...OtherProps}
  schema={{jsonSchema, componentTree}}
/>
```
## How does it work?

### 需求
- developers can choose their components
- support dynamic import, to let bundle smaller

### implement

- choose component
`componentTree` 要能夠包含 component name 的資訊，在 canner-schema-loader 就可以將 component name 替換成 [requre.ensure()](https://github.com/airbnb/babel-plugin-dynamic-import-webpack/blob/master/src/index.js) 放置在 loader 之中。
```js
// the node of componentTree
{
  componentName: '@canner/antd-string-component-input'
}
// change to 
{
  loader: require.ensure()...
}
```


- dynamic import
`Generator` 可以從 componentTree 取得每個 component 的 loader 並在 prerender 階段作為 react-roadable component 的 loader property.
```js
// the node of componentTree
{
  loader: require.ensure([])...
}
```

