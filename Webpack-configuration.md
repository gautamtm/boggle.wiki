### What is webpack?
At its core, webpack is a static module bundler for modern JavaScript applications. When webpack processes your application, it internally builds a dependency graph from one or more entry points and then combines every module your project needs into one or more bundles, which are static assets to serve your content from.

Following are core concepts:
* Entry
  > Through entry property we can load file to compile
  ```
  entry: {
        //script.
        compiledScript: "./Scripts/index.tsx",
        //scss.
        northwind: "./wwwroot/scss/custom/northwind.scss",
        kendoThemeBootstrap: "./wwwroot/scss/vendor/kendo-theme-bootstrap.scss",
  }
  ```
* Output
  > Configuring the output configuration options tells webpack how to write the compiled files to disk. Note that, while there can be multiple entry points, only one output configuration is specified.
  ```
   output: {
        filename: "[name].js",
        path: path.resolve(__dirname, "../Northwind.Web.CDN/wwwroot/js/dist")
    },
  ```
* Plugins
  > Plugins are the backbone of webpack. Webpack itself is built on the same plugin system that you use in your webpack configuration!
    ```
     plugins: [new MiniCssExtractPlugin({
        filename: "../../css/[name].css"
    })],
    ```
* Mode
  > Providing the mode configuration option tells webpack to use its built-in optimizations accordingly. The mode may be production, none or development
  ```
   mode: "production",
  ```
* DevTool
  > This option controls if and how source maps are generated.
  ```
  // Enable sourcemaps for debugging webpack's output.
    devtool: "source-map",
  ```
* Resolve
  > These options change how modules are resolved. Webpack provides reasonable defaults, but it is possible to change the resolving in detail.
  ```
  resolve: {
        // Add '.ts' and '.tsx' as resolvable extensions.
        extensions: [".ts", ".tsx", ".js", ".json"]
    },
  ```
* Externals
  > The externals configuration option provides a way of excluding dependencies from the output bundles. Instead, the created bundle relies on that dependency to be present in the consumer's (any end-user application) environment. This feature is typically most useful to library developers, however there are a variety of applications for it.
  ```
  externals: {
        "react": "React",
        "react-dom": "ReactDOM"
    }
  ```
* Module
  > These options determine how the different types of modules within a project will be treated.
  ```
  module: {
        rules: [
            // All files with a '.ts' or '.tsx' extension will be handled by 'awesome-typescript-loader'.
            {
                test: /\.tsx?$/,
                loader: "awesome-typescript-loader"
            },

            {
                test: [/\.css$/, /\.scss$/],
                // use: ['style-loader', 'css-loader', 'sass-loader']
                use: [
                    MiniCssExtractPlugin.loader,
                    {
                        loader: 'css-loader',
                        options: {
                            sourceMap: true
                        }
                    },
                    {
                        loader: 'sass-loader',
                        options: {
                            sourceMap: true
                        }
                    }
                ]
            },
            // All output '.js' files will have any sourcemaps re-processed by 'source-map-loader'.
            {
                enforce: "pre",
                test: /\.js$/,
                loader: "source-map-loader"
            },
            {
                test: /\.(png|jpg|gif|svg)$/,
                use: [{
                    loader: 'file-loader',
                    options: {
                        name: '[path][name].[ext]',
                        // context: path.resolve(__dirname, "../Northwind.Web.CDN/"),
                        outputPath: 'img/',
                        publicPath: 'img/',
                        // useRelativePaths: true
                    }
                }]
            },
        ]
    },
  ```
### Webpack configuration of webpack.config.js in CMS
```
const path = require('path');
const MiniCssExtractPlugin = require("mini-css-extract-plugin");
module.exports = {
    mode: "production",
    //mode: "development",
    entry: {
        //script.
        compiledScript: "./Scripts/index.tsx",

        //scss.
        northwind: "./wwwroot/scss/custom/northwind.scss",
        kendoThemeBootstrap: "./wwwroot/scss/vendor/kendo-theme-bootstrap.scss",
    },
    output: {
        filename: "[name].js",
        path: path.resolve(__dirname, "../Northwind.Web.CDN/wwwroot/js/dist")
    },

    // Enable sourcemaps for debugging webpack's output.
    devtool: "source-map",

    resolve: {
        // Add '.ts' and '.tsx' as resolvable extensions.
        extensions: [".ts", ".tsx", ".js", ".json"]
    },

    module: {
        rules: [
            // All files with a '.ts' or '.tsx' extension will be handled by 'awesome-typescript-loader'.
            {
                test: /\.tsx?$/,
                loader: "awesome-typescript-loader"
            },

            {
                test: [/\.css$/, /\.scss$/],
                // use: ['style-loader', 'css-loader', 'sass-loader']
                use: [
                    MiniCssExtractPlugin.loader,
                    {
                        loader: 'css-loader',
                        options: {
                            sourceMap: true
                        }
                    },
                    {
                        loader: 'sass-loader',
                        options: {
                            sourceMap: true
                        }
                    }
                ]
            },
            // All output '.js' files will have any sourcemaps re-processed by 'source-map-loader'.
            {
                enforce: "pre",
                test: /\.js$/,
                loader: "source-map-loader"
            },
            {
                test: /\.(png|jpg|gif|svg)$/,
                use: [{
                    loader: 'file-loader',
                    options: {
                        name: '[path][name].[ext]',
                        // context: path.resolve(__dirname, "../Northwind.Web.CDN/"),
                        outputPath: 'img/',
                        publicPath: 'img/',
                        // useRelativePaths: true
                    }
                }]
            },
        ]
    },
    plugins: [new MiniCssExtractPlugin({
        filename: "../../css/[name].css"
    })],

    // When importing a module whose path matches one of the following, just
    // assume a corresponding global variable exists and use that instead.
    // This is important because it allows us to avoid bundling all of our
    // dependencies, which allows browsers to cache those libraries between builds.
    externals: {
        "react": "React",
        "react-dom": "ReactDOM"
    }
};
```
### Property of webpack config with detail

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