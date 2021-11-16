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
