### React Component Registration

### Registration of new react component in CMS

> New component needs to register in Index.tsx under Scripts folder

### Webpack configuration in webpack.config.js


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