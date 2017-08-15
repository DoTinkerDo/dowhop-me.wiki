### Documentation for the DoWhop FIRE stack application   


#### Stack
Firebase: Real-time Database and Storage   
Interface: ReactJS   
Reactors: Firebase Cloud Functions   

The goal is to provide a brief outline of the tooling used in order to get you up to speed and help out with configuring your local environment.   

* NVM - You want to use a Node version manager. The one I know is NVM but anyone will do. 
* Install using -- 
* `$ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash`  
  * At the time of this writing Firebase Cloud functions uses node@v6.9.1
  * NVM commands I find useful
    * `$ nvm ls`
    * `$ nvm install [current/stable/latest/version-number]`
    * `$ nvm use v6.9.1`
    * `$ nvm alias default 6.11.0`
    * `$ nvm use default`
* Yarn
  * [Yarn installation instructions](https://yarnpkg.com/lang/en/docs/install/#alternatives-tab)
  * `$ npm install -g yarn`
  * `$ yarn --version`
  *  Within your project root
      * `$ yarn` (same as npm install)  
      * `$ yarn add <package>`  
      * `$ yarn add <package> -D` (-D flag adds package to devDependencies)  
      * `$ yarn remove <package>`   
* PrettierJS   
  * We're using Prettier for code formatting. It takes the code you write, breaks it down into an abstract syntax 
    tree (AST). Then throws away all your code styles and prints it back out using a predefined style.   
  * You can also install PrettierJS in your text editor such as Sublime using package control.
  * `$ yarn global add prettier`   
  * `$ yarn format`
  * Add the following config file to your editor.   
  * [Prettier editor integration](https://github.com/prettier/prettier#editor-integration)
```
{  
    "prettier_cli_path": "/Users/current_user/.nvm/versions/node/v6.9.1/bin/prettier",  
    "node_path": "/Users/current_user/.nvm/versions/node/v6.9.1/bin/node",  
    "auto_format_on_save": true,  
    "prettier_options": {  
      "singleQuote": true,  
      "printWidth": 120,  
      "tabWidth": 2,  
      "trailingComma": "none",  
      "bracketSpacing": true,  
      "jsxBracketSameLine": false,  
      "parser": "flow",  
      "semi": true,  
      "tabs": false  
    }  
}
```
* ESLint - Enforces code styles
  * Using AirBnB config
  * `.eslintrc.json`
  * `$ yarn lint`
  * To disable a rule use  
    * `// eslint-disable-line react/no-unused-prop-types`
  * Sublime integration  
    * <http://sublimelinter.readthedocs.io/en/latest/>
    * <https://github.com/roadhump/SublimeLinter-eslint>
      * Need both these packages for linting in editor
        * SublimeLinter
        * SublimeLinter-contrib-eslint
* Babel 6 - Transformation of files
  * Preset plugins used
    * "react" -> Understands JSX, transforms JSX, removes flow annotations.
    * "es2015" -> Transpiles ES6 to ES5.
    * "env" -> Auto pre-fixer for JavaScript -> targets latest 2 browser versions.
      * As browsers improve, move target forward. This is amazing!
    * "loose": true -> Don't include huge amount of code for edge cases
    * "modules": false -> Babel don't transpile modules
      * No longer needed for Webpack v2 and v3. Webpack will now deal with modules
      * Allows live code inclusion and tree shaking
  * Plugins
    * By using the __transform-class-properties__ plugin we no longer have to write a bunch of boiler plate code 
      to bind the context for functions or write the constructor code!  
      * <https://babeljs.io/docs/plugins/transform-class-properties/>
      * `transform-class-properties`
      * [Future codemod discussion on Twitter](https://twitter.com/thejameskyle/status/854725850826063872)
      * __No longer need Class constructor__
        * Simply add state as `state = { searchTerm: ‘ ’}`
      * __Write functions as an ES6 arrow functions__
        * `handleSearchTermChange = (e) => { this.setState({ searchTerm: e.target.value }}`
* Webpack v3 
  * Combine, minify, code splitting
  *  `$ yarn start`   
     * Starts the webpack-dev-server with Hot Module Reload and watches for any changes.
  * `$ yarn build`
    * creates the production bundle
 * Flow - Static type checker
   * `$ yarn global add flow-typed` or `$ npm install --global flow-typed`
     * flow-typed is a repo of pre-typed common libraries
     * `$ flow-typed install` or `$ flow-typed install <type-package-name>`
   * To opt-in your file
     * Add `// @flow` to opt-in your file into flow type checking
     * Use `// $FlowFixMe` to ignore the next line
       * Try not to use unless your life coding and get stuck!
   * `$ yarn flow` this command will analyze your files
   * Add any custom Types to `./flow-typed/types.js`
   * <https://flow.org/en/docs/frameworks/react/>  
 * JSX
   * Add a JSX syntax highlighter to your code editor.
    * For Sublime use the Babel package!
* React-Router V4
  * [Read the tutorial](https://reacttraining.com/react-router/web/guides/philosophy)
  * `react-router-dom v4.1.1`
* Styling
  * [SCSS 7-1 Pattern](https://sass-guidelin.es/#the-7-1-pattern)
  * [Bootstrap V3 CSS classes](http://getbootstrap.com/css/)
    * [Bootstrap-Sass Package](https://github.com/twbs/bootstra)
    * Get familiar with the grid and the helper classes
    * [Glyphicon Cheat sheet!](http://glyphicons.bootstrapcheatsheets.com/)
  * [React-Bootsrap](https://react-bootstrap.github.io/)
    * Most popular Bootstrap components build for React!
  * FontAwesome - Scalable vector graphics that can be instantly customized with CSS!
    * [Check out the selection!](http://fontawesome.io/icons/)
    * You can include them directly from your CSS
      * `font-family: 'FontAwesome';`   
      * ` content: "\f10d";`   
* Lodash
  * All data in the Firebase database is stored as giant object. Lodash is helpful anytime you have to iterate or 
   work with these objects.
    * <https://lodash.com/docs/4.17.4#map>
  
   
      
  
