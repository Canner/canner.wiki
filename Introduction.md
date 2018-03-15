我們可以將整個 Canner CMS 的 workflow 大致上拆解成兩個步驟
1. 將 `canner.schema.js` compile 成 `jsonSchema` 和 `componentTree`。
2. 利用 `canner-cms` 渲染 CMS


                                                                             containers
                                      components                             endpoints   
                                       visitors                                hocs         
                                           │                                     │          
                                           │                                     │          
                                           ▼                                     ▼          
                                ┌─────────────────────┐                 ┌─────────────────┐ 
                                │canner-schema-loader │                 │   canner-cms    │ 
                                │ ┌─────────────────┐ │                 │                 │ 
                                │ │                 │ │                 │ ┌─────────────┐ │ 
                                │ │   qa-compiler   │ │                 │ │  Provider   │ │ 
       canner.schema.js ──────▶ │ │                 │ │────────────────▶│ │             │ │ 
                                │ ├─────────────────┤ │    jsonSchema   │ │ ┌─────────┐ │ │ 
                                │ │                 │ │  componentTree  │ │ │Generator│ │ │ 
                                │ │  canner-types   │ │                 │ │ │         │ │ │ 
                                │ │                 │ │                 │ │ └─────────┘ │ │ 
                                │ └─────────────────┘ │                 │ └─────────────┘ │ 
                                └─────────────────────┘                 └─────────────────┘ 
                                   (webpack loader)                      (react component)  



## [Canner Schema Loader](Canner-Schema-Loader)

Canner Schema Loader 是一個 webpack loader 由 `qa-compiler` 以及 `canner-types` 組成， 負責解析 `canner.schema.js` 並輸出成兩個 js object: `jsonSchmea` 以及 `componentTree` 作為 Canner CMS 的 properties。

相關資訊


## [Canner CMS](Canner-CMS)

Canner CMS 是一個 react component 由 `Provider` 以及 `Generator` 所組成, 負責渲染出相對應的 CMS

