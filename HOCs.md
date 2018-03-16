## TOC

  - [Introduction](#introduction)
  - [hocs](#hocs)
    - [connectId](#connectid)
    - [routeMiniApp](#routeminiapp)
    - [withQuery](#withquery)
    - [withRoute](#withroute)
    - [miniApp](#miniapp)
    - [relation](#relation)
    - [withRequest](#withrequest)
    - [withTitleAndDescription](#withtitleanddescription)

## Introduction
為了保持 CMS component 的乾淨以及開發上的簡易度，我們將許多的資料處理邏輯都放置在 HOC 處理，這些 HOC 會在 generator prerender 時，被加入到原本的 `component` 之中，同時也會提供給 component 需要的 `props` 像是 `onChange` 或是 `value` 等等，目前共有以下幾種。

[source](https://github.com/Canner/react-cms-core/tree/master/src/hocs)
- connectId
- routeMiniApp
- withQuery
- withRoute
- miniApp
- relation
- withRequest
- withTitleAndDescription

這些 HOC 並不是每個 component 都會擁有，舉例來說， relation 就是在 relation type 的 plugin 才會需要處理的，而決定 component 要有哪些 HOC 則是利用 **visitor**，以 CannerCMS 的 default [hoc visitors](https://github.com/Canner/react-cms-core/blob/master/src/visitors/hocs.js) 為例，就會依照 `type`, `ui` 去決定要怎麼給予 `node.hocs` 的值。

>要注意到的是這些 HOCs 是具有相依關係的，順序不可隨意變更。
## hocs

### connectId
利用 parent 傳遞下來的 id 以及 component 本身的 name 組合成 id。

get props:
```js
{
  id: string,
  name: string
}
```
pass props
```js
{
  id: string
}
```

eg: 
```js
{
  name: 'name', // the name of this node(component)
  id: 'info' // the id from parent
}
// so the id of this component is
id: `info/name`
```

### routeMiniApp
在 CannerCMS 中，我們利用 `App` 去管理資料以及所有修改的動作， CMS 最外層的 Provider 就是掌管著直接與 server 端溝通的 App，而為了支援 routing 功能，我們必須確保每一個頁面之間都是不相干的，所以`routeMiniApp` 利用 `routes` 以及 `params` 去判斷是否在這一頁面的 component 中會需要 new 一個 App instance 來處理這目前頁面的動作，而不直接與 Provider 的 App 接觸，並且會有發佈按鈕在右下方，而也會提供 `deploy`,` renderButton` 兩個方法給 component 使用。

get props
```js
routes: Array<string>
params: {
  op?: string,
  payload?: string,
  backUrl?: string
}
type: string
```

pass props
```js
{
  deploy: () => void,
  renderButton: ({
    disabled: boolean,
    style: object,
    buttonType = 'CREATE' | 'UPDATE',
    key: string,
    id: string,
    callback: Function
  }) => React$Node
}
```
### withQuery

負責取得以及訂閱資料。每個 components 都會從這個 HOC 自行取得資料，而不仰賴於 parent component 的向下傳遞，可以讓每個 component 的邏輯都變得更簡單，parent 不必理會要傳遞給 children 的資料是什麼，也降低了 CMS 的介面和資料結構之間的相關性。另外在這裡也會向 app 訂閱事件，當資料修改時就會造成這個 component 的重新渲染。

get context
```js
fetch: Function,
subscribe: Function,
query: queryType,
componentId: string
```
get props
```js
{
  id: string
}
```
pass context
```js
{
  componentId: string
}
```
pass props
```js
{
  rootValue: List<*> | Map<string, *>,
  value: any
}
```

### withRoute

為了實作 routing 功能，**withRoute** 利用 `params`, `routes` 判斷這個 component 是:
1. 正常顯示
2. 只顯示 children 
3. 不顯示

get props
```
{
  routes: Array<string>,
  rootValue: List<any>,
  name: string,
  id: string,
  params: any,
  renderChildren: props => React$Node
}
```

### miniApp

在 CannerCMS 中，我們利用 `App` 去管理資料以及所有修改的動作， CMS 最外層的 Provider 就是掌管著直接與 server 端溝通的 App，而在彈出視窗這類形的元件，我們會希望在使用者確認後才真的將 `actions` 都發送到最上層的 App。

get contexts
```js
{
  fetch: Function,
  subscribe: Function,
  request: Function,
  deploy: Function,

}
```
get props
```js
{
  id: string
}
```
pass contexts
```js
{
  fetch: Function,
  subscribe: Function,
  request: Function,
  deploy: Function,
  reset: Function
}
```

### relation

利用 relation 的資訊，取得真實的資料，讓 component 拿到的不只是 relation 的 id 而已，而是真實的資料。

get contexts
```js
fetch: Function,
subscribe: Function
```

get props
```js
relation: {
  relationTo: string,
  foreignKey?: string,
  relationship: string,
  pickOne?: string
},
value: any,
rootValue: List<*> | Map<string, *>
```

pass props
```js
{
  fetchRelation: Function, // fetch relation data
  value: any // with the relation value
}
```

### withRequest

處理 component 發送的 `onChange` 事件。

get contexts
```js
{
  request: Function
}
```
pass props
```js
{
  onChange: Function
}
```

### withTitleAndDescription
顯示 title 和 description

get props
```
{
  title: string,
  description: string
}
```
