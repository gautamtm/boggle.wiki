### Where to place react component
All react components are placed under the Scripts folder in Northwind.Web project for CMS. Under Scripts folder you will find following folder structure
- Common
   > Under this folder generic react components are placed.
- Component
   > Under this folder react components are placed with folder structure.
### Registration of react component in CMS

> React components need to register in Index.tsx under Script folder

### Webpack configuration


| Section               | Property | Value | Remarks |
|----------------|-----------------|------------------|------------|
| exports | || Configuration for compilation with webpack |
|| mode          | production           | Type of mode i.e developmet/production |
| entry | compiledScript | "./Scripts/index.tsx" | Root index file of react |
|| northwind | "./wwwroot/scss/custom/northwind.scss" | Sass file location |
|| kendoThemeBootstrap | "./wwwroot/scss/vendor/kendo-theme-bootstrap.scss" | Sass file location on kendo bootstrap theme |
| output | filename | "[name].js" ||
|  | path | path.resolve(__dirname, "../Northwind.Web.CDN/wwwroot/js/dist") |  |
| | devtool  | "source-map" |  Enable sourcemaps for debugging webpack's output. |
| resolve | extensions | [".ts", ".tsx", ".js", ".json"] |  Add '.ts' and '.tsx' as resolvable extensions. |