### React component
React lets you define components as classes or functions. Components defined as classes currently provide more features which are described in detail on this page. To define a React component class, you need to extend React.Component:
```
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```
The only method you must define in a React.Component subclass is called render(). All the other methods described on this page are optional.

### Where to place react component in CMS
All react components are placed under the Scripts folder in Northwind.Web project for CMS. Under Scripts folder you will find following folder structure
- Common
   > Under this folder generic react components are placed.
- Component
   > Under this folder react components are placed with folder structure.

### Registration of react component in CMS

> React components need to register in Index.tsx under Script folder
