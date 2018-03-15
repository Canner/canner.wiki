## Introduciton

                                                                             endpoints        
                                      components                            containers      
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

我們可以將整個 Canner CMS 的 workflow 大致上拆解成兩個步驟
1. 將 canner.schema.js compile 成 `jsonSchema` 和 `componentTree`。
2. 利用 canner-cms 的 react-component 渲染 CMS

