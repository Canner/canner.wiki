## Introduction

CannerCMS 是由 `Provider` 以及 `Generator` 兩個 react component 所組成的，用來渲染 CMS。

## Properties

<table>
  <tr>
   <th>name</th>
   <th>type</th>
   <th>description</th>
  </tr>
  <tr>
    <td>schema</td>
    <td><code>{jsonSchema: {[key: string}: CannerSchema, componentTree: {[key: string}: CannerNode}</code></td>
    <td>(required)</td>
  </tr>
  <tr>
    <td>endpoints</td>
    <td><code>{[key: string]: Endpoint}</code></td>
    <td>(required)</td>
  </tr>
  <tr>
    <td> goTo </td>
    <td><code>(string) => void</code></td>
    <td>(required) the method to change url</td>
  </tr>
  <tr>
    <td> baseUrl </td>
    <td><code>string</code></td>
    <td>(required) the prefix of url</td>
  </tr>
  <tr>
    <td>routes</td>
    <td><code>Array&lt;string&gt;</code></td>
    <td>(required) the routes of url</td>
  </tr>
  <tr>
    <td>params</td>
    <td><code>{[name: string]: string}</code></td>
    <td>(required) the params of url</td>
  </tr>
</table>