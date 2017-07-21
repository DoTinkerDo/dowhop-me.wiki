### Documentation for the DoWhop FIRE stack application   


#### Stack
Firebase: Real-time Database and Storage   
Interface: ReactJS   
Reactors: Firebase Cloud Functions   

The goal is to provide a brief outline of the tooling used in order to get you up to speed and help out with configuring your local environment.   

* NVM - You want to use a Node version manager. The one I know is NVM but anyone will do.   
  * At the time of this writing Firebase Cloud functions uses node@v6.9.1
  * NVM commands I find useful
    * `$ nvm ls`
    * `$ nvm install [current/stable/latest/version-number]`
    * `$ nvm use v6.9.1`
    * `$ nvm alias default 6.9.1`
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


