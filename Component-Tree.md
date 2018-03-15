## Introduction

Generator 會利用 componentTree 去渲染正確的 CMS，其產生的方式是將 `CannerSchema` 利用 `qa-compiler` compile，是為了解決單純利用 CannerSchema 產生 CMS 會造成 UI 上的限制。給予 `qa-compiler` 不同的 `visitor` 就可以產生不同的 ComponenTree。

ComponentTree 是由一堆 CannerNode 所組成，每個 Node 皆有一個 react component，並包含了一些基本的資訊，例如：`type`, `ui`, `name` 等等，這些資訊都會傳遞給 `component`。

### CannerNode
```js
{
  type: string,
  ui: string,
  name: string,
  nodeType: string, // eg: 'plugins.string.input', 'containers.block' 
  pattern?: string, // eg: 'array', 'array.input'(a input in an array)
  component: React$Component,
  hocs: Array<string>
}
```