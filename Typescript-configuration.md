### Typescript configuration
In order to store the resultant .js files in a separate folder, we need to configure TypeScript compiler in tsconfig.js
```
{
  "awesomeTypescriptLoaderOptions": {
    "useBabel": true
  },
  "compilerOptions": {
    "noImplicitAny": true,
    "noEmitOnError": true,
    "removeComments": false,
    "sourceMap": true,
    "target": "es6",
    "outDir": "./wwwroot/js/",
    "module": "commonjs",
    "jsx": "react"
  },
  "include": [
    "./scripts/index.d.ts","../Northwind.Web.CDN/wwwroot/lib/react-dom.production-1.min.js" // declaration file path
  ],
  "exclude": [
    "node_modules",
    "wwwroot"
  ]
}
```
### Babel
Babel is a toolchain that is mainly used to convert ECMAScript 2015+ code into a backward-compatible version of JavaScript in current and older browsers or environments. Babel is a JavaScript compiler that includes the ability to compile JSX into regular JavaScript. Here are the main things Babel can do for you.
* Transform syntax
* Polyfill features that are missing in your target environment (through a third-party polyfill such as core-js)
* Source code transformations (codemods)