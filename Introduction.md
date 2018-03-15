## Introduciton

                                                                                            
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