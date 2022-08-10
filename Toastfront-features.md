# Toastfront features

#### A.K.A How to write code for a toastfront project

## HTML

### Imports
Toastfront will search for `<!--#import file-->` in your *html_directory* and replace it with the content of the file
- Imports are handled relative to the *html_directory* folder (with the default configuration /includes/head.html will load src/html/includes/head.html) 

### Vars 
#### User defined
- Vars are first loaded from the common global vars file *vars_folder*/common.json
- Each root key will be overridden by the global lang file in *vars_folder*/lang-*LG*.json 
- Each root key will be overridden by the var file specific to the current html file *vars_folder*/*html_file_key*/common.json
- Each root key will be overridden by the var file specific to the current html file *vars_folder*/*html_file_key*/lang-*LG*.json

- `html_file_key` is the path of the html file without the extension
    - Building /src/html/index.html in *en* will load
        - /src/html/vars/common.json
        - /src/html/vars/lang-en.json
        - /src/html/vars/index/common.json
        - /src/html/vars/index/lang-en.json

    - Building /src/html/tests/first/index.html in *en* will load
        - /src/html/vars/common.json
        - /src/html/vars/lang-en.json
        - /src/html/vars/tests/first/index/common.json
        - /src/html/vars/tests/first/index/lang-en.json

#### Predefined vars
There are currently no predefined vars, it will be available in a future release, planned vars: build date, git context (commit hash), toastfront version, config

#### Using vars in your code
You can use [golang templates](https://pkg.go.dev/text/template) with the following delimiters: `<!--#` `-->`
- `<!--#.title-->` will load the title key at the root of the vars object

## CSS
### Imports
Toastfront will search for `@import "local://import file";` in your css directory and replace it with the content of the file
- Imports are handled relative to the css folder (with the default configuration local://includes/common/reset.css will load src/css/includes/common/reset.css)
### Vars
#### User defined
Vars are loaded from the config.json file in the css folder
#### Predefined vars
There are currently no predefined vars, it will be available in a future release, planned vars: build date, git context (commit hash), toastfront version, config
#### Using vars in your code
You can use [golang templates](https://pkg.go.dev/text/template) with the following delimiters: `{{` `}}`
- `{{#.maxwidth__viewport_5}}` will load the maxwidth__viewport_5 key at the root of the vars object

Planned: build time, and build metadata

## JS 
### Import
Toastfront will search for `import "local://import file";` in your css directory and replace it with the content of the file
- Imports are handled relative to the js folder (with the default configuration import "local://includes/utils/date.js"; will load src/js/includes/urils/date.js)
import "local://includes/utils/date.js";

### Using HTML page vars in JS
Toastfront will search for `toastfront.pagevars("page")` in your js directory and replace it with the vars of the html page
    - In this example: 
```js
let indexPageVars = toastfront.pagevars("index.html");
``` 
indexPageVars will be the vars object as defined for the index.html page in the current language
