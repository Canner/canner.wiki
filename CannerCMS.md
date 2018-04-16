## TOC

- [TOC](#toc)
- [Introduction](#introduction)
- [Provider](#provider)
  - [App](#app)
- [Generator](#generator)
  - [componentTree](#componenttree)
  - [prerender](#prerender)
  - [render](#render)


## Stages


There are four stages in a Canner CMS workflow. The previous two worked in `canner-schema-loader` which is a `webpack-loader` and the latter two worked at runtime.

- Transformation
- Compiliation
- Prerendering
- Rendering

### Stage 1: Transformation

A [canner.schema.js]() that describes the schema of data is written with the `jsx` language, so the first stage of the workflow is transforming `jsx` to a JSON object called [canner schema]().

*canner.schema.js*
```jsx
/** @jsx builder */
import builder from '@canner/canner-script';

module.exports = <root>
  <object keyName="info" title="Info">
    <string keyName="name" title="Name" />
  </object>
</root>
```

*canner schema*
```js
{
  info: {
    type: 'object',
    title: 'Info',
    keyName: 'info',
    items: {
      name: {
        type: 'string',
        title: 'Name',
        keyName: 'name'
      }
    }
  }
}
```

### Stage 2: Compiliation

In this stage, we use `canner schema` and [visitors]() to compile the `canner schema` and generate the [component tree]().

### Stage 3: Prerendering

Before rendering, we have to wrap all components with the necessary [HOCs](), these HOCs will deal with the most of arithmetic logic for components such as `routing`, `relation data`, and so on.

### Stage 4: Rendering

With component tree, the CMS will be rendered.

## Introduction

CannerCMS 分為兩個 React Components: `Provider` 以及 `Generator`。 `Provider` 負責處理資料的 `CRUD`，`Generator` 則是處理畫面的渲染。

```js

class CMS extends React.Component {
  render() {
    <Provider>
      <Generator />
    </Provider>
  }
}
```

## Provider

在 CannerCMS 中，我們利用 `App` 這個類別去處理所有對資料相關的動作（取得、修改、發布、刪除等等），而 `Provider` 所做的事情就是 `new` 了一個 `App Instance` 並將這個 Instance 的方法利用 `context` 傳遞到 `children`。

為了提供 `App` 足夠的資訊，Provider 會有必要的兩個 props, `schema` 和 `endpoints`。

**Schema**

Provider 所需要的 schema 是由 `CannerTypes` 轉換而成的 json schema，這個 schema 主要記載 CMS 的資料結構。 詳細請看：CannerSchema

```js
// types
{
 [key: string]: CannerSchema
}
// e.g.
{
  info: {
    type: 'object',
    items: {
      name: {
        type: 'name',
        ui: 'input'
      }
    }
  }
}
```

**Endpoints**

`endpoints` 是一個 EndpointMap，資料第一層的每個 key 都必須要有一個對應的 Endpoint Instance。
```js
// types
{
  [key: string]: Endpoint
}
// e.g.
{
  info: new MyEndpoint()
}
```

Endpoint 至少會有 `getArray`、`createArray`、`updateArray`、`deleteArray`、`updateObject`、`getObject` 六個方法，明確定義該如何抓取資料、以及修改資料。

例子:[localStorage endpoint](https://github.com/Canner/react-cms-core/blob/master/src/provider/endpoint/localstorage.js)

### App

## Generator

利用 `componenetTree` 渲染 CMS，可分為 `prerender` 以及 `render` 兩個階段。


### [componentTree](componentTree)

`componentTree` 是由 `canner schema` 經過 `qa-copmiler` 編譯而成，會將原本的 schema 按照 給予的 `visitors` 重新編排，並且加上其他需要的資訊。

### prerender

在 Generator construct 時，Generator 會先將 `componentTree` 進行 `prerender`，走訪所有在 componentTree 裡的 node，並按照 node 的資訊，增加需要的 HOC 在 component 上。這些 HOC 影響著整個 CMS 的運作，也會提供給 component 需要的 `props` 像是 `onChange` 或是 `value` 等等，目前共有以下幾種，詳細請看 [HOCs](HOCs)

- connectId
- routeMiniApp
- withQuery
- withRoute
- miniApp
- relation
- withRequest
- withTitleAndDescription

### render

渲染時， 除了原本在 node 上的資訊之外，generator 還會額外提供 4 個方法給 component。

<table>
  <tr>
    <th>Name</th>
    <th>Types</th>
    <th>Description</th>
  </tr>
  <tr>
    <th>transformData</th>
    <th><code>any => Immutaleble</code></th>
    <th>turn data to immutable</th>
  </tr>
  <tr>
    <th>createEmptyData</th>
    <th><code>cannerSchema => any</code></th>
    <th>this function will return an default data of the input schema</th>
  </tr>
  <tr>
    <th>renderChildren</th>
    <th><code>({id, routes, ...otherProps}) => React$Node</code></th>
    <th>for object, array plugins, they can use this method to render their children without knowing anything of their children</th>
  </tr>
</table>
