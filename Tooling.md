
* PrettierJS   
  * We're using Prettier for code formatting. It takes the code you write, breaks it down into an abstract syntax 
    tree (AST). Throws away all your code style and prints it back out using a predefined style.   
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
