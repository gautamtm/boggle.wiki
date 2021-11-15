## Downloading and installing Node.js and npm
To publish and install packages to and from the public npm registry or a private npm registry, you must install Node.js and the npm command line interface using either a Node version manager or a Node installer. We strongly recommend using a Node version manager like nvm to install Node.js and npm. We do not recommend using a Node installer, since the Node installation process installs npm in a directory with local permissions and can cause permissions errors when you run npm packages globally.
Note: to download the latest version of npm, on the command line, run the following command:
npm install -g npm


## Checking your version of npm and Node.js
To see if you already have Node.js and npm installed and check the installed version, run the following commands:

node -v

npm -v

## Using a Node installer to install Node.js and npm
If you are unable to use a Node version manager, you can use a Node installer to install both Node.js and npm on your system.

[Node.js installer](https://nodejs.org/en/download/)

[NodeSource installer](https://github.com/nodesource/distributions)

# Webpack 
Webpack is a module bundler. Its main purpose is to bundle JavaScript files for usage in a browser, yet it is also capable of transforming, bundling, or packaging just about any resource or asset.

### Install with npm
npm install --save-dev webpack

#### Global Installation, use following command
npm install --global webpack

If you're using webpack v4 or later and want to call webpack from the command line, you'll also need to install the CLI.

npm install --save-dev webpack-cli