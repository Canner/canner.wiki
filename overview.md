Canner is a React component which is used to build the [CMS](https://en.wikipedia.org/wiki/Content_management_system) with a [JSX](https://reactjs.org/docs/introducing-jsx.html) file which we call **schema** and an **Apollo client** which represents the data sources. Using Canner you don't have to manually connect the APIs yourself, just define the data structure in the schemas, and ensure the Apollo client follows [OpenCRUD](https://github.com/opencrud/opencrud).

The structure of the Canner packages is below:
[Imgur](https://i.imgur.com/7xgyYwl.png)

## schema
A schema is a JSX file whose pragma is [canner-script](https://github.com/Canner/canner/tree/canary/packages/canner-script). 
The entry schema is often called `canner.schema.js` which finally exports an object with several properties, such as `schema`, `pageSchema`, `visitors`, `imageServices`. These properties are used in Canner component. You can check out the [document](https://www.cannercms.com/docs/schema-overview) to know how a schema looks like.
