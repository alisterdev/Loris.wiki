## Overview

A Loris module consists of a group of pages that perform a specific function or assist with a specific task. In Loris, all active modules are shown as submenu items in the main menu on top of the page. Examples of modules include ```Document Repository```, ```Candidate List (Access Profiles)```, ```Imaging Browser``` ...

>The following tutorial outlines a set of steps to follow in order to create a new Loris module. 

---

## 1) Create directory structure

1. Create a new folder corresponding to your module name under ```$LORIS$/modules/```
  - **Important**: the name you choose for the module will be used as a descriptive URL to access the module, so it is important to have a short and descriptive name (i.e media)
 - **Note**: module name must use only lowercase alphanumeric characters and underscores (no spaces)
   - i.e `document_repository` 
2. Create remaining folders inside the module according to the following tree structure:

```js
├── ajax/       // PHP files used to make AJAX requests to retrieve information bypassing Loris page router
│
├── css/        // CSS files used by the module
│
├── js/         // Compiled React files (vanilla javascript) that are served to the browser
│
├── jsx/        // Original React files (JSX) - must be compiled
│
├── php/        // PHP classes used to retrieve data from database and display forms
│  
├── templates/  // Smarty files (.tpl) that define page markup (HTML)
│
├── test/       // Test Plan and Integration Tests for the current module
│
├── README.md   // Brief description of what the module is and what it does 
│
```


## 2) Add required files

The most basic version of a module will require a single `php` file to retrieve information from database and a single `.tpl` file to render the page.


**Option 1**: Page with a selection filter

1. `NDB_Menu_Filter_$ModuleName$.class.inc` - usually a main page on a module
2. `menu_$ModuleName$.tpl` - a template associated with `NDB_Menu_Filter_$ModuleName$`

**Option 2**: Page with a regular form (or a placeholder page)

1. `NDB_Form_$ModuleName$.class.inc` - renders a extends `NDB_Form`
2. `form_$ModuleName$` - a template associated with `NDB_Form_$ModuleName$`

>For an example of this implementation module, see [Media](https://github.com/aces/Loris/tree/16.1-dev/modules/media)

## 3) Test

Once you created the modules as described above, go to `$LORIS$/$ModuleName$` to see your newly created page

>**Note 1:** All URLs must end with a backslash ```/``` 

>**Note 2:** Query string parameters can be passed to any URL in the format `$LORIS$/$ModuleName$?key=value`. This parameters can be accessed in PHP using a standard `$_GET` object.

>**Note 3:** When implementing links to different parts of the module, always use relative URLs instead of absolute URLs. 
In PHP, you can get $baseURL as such: 
```
$factory = NDB_Factory::singleton();
$baseURL = $factory->settings()->getBaseURL();
... = $baseURL . "/$ModuleName$/...";
```
In Javascript, a global `loris` variable has a baseUrl property which you can use as such:
```
... = loris.BaseURL + "/$ModuleName$/";
```
**Important**: The base url does not contain trailing slash, so every link to a specific module should start with slash as shown above.