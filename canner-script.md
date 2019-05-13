To support a way for users to declare the schema easily. We take [JSX](https://facebook.github.io/jsx/) as the interface. And canner-script is the pragma of JSX. If you're not familiar with how JSX transform to Javascript, please check out [@babel/plugin-transform-react-jsx](https://babeljs.io/docs/en/babel-plugin-transform-react-jsx) first since this page only explain the concepts of canner-script.


## The Pragma

The default export function [builder](https://github.com/Canner/canner/blob/canary/packages/canner-script/src/index.js#L44) is the pragma of JSX. It finally returns a JSON.

## Model

Basically, a type tag generates a model instance, and the method `toJson` is called immediately to return the JSON object of the tag.

## Layout and Visitors

\<Layout> is the tag which is used to rearrange the Layout of fields in Canner. It doesn't represent any data.

To separate the \<Layout> information and data schema, we don't embed the layout information in the data schema. Instead, each \<Layout> tag creates a [Visitor](canner-compiler#visitor) that is used to change the component tree.
