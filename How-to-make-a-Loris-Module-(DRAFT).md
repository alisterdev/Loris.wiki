## Overview

A Loris module consists of a group of pages that solve a specific issue or assist in doing a specific task. In Loris, all active modules are shown as submenu items in the main menu on top of the page. Examples of modules include ```Document Repository```, ```Candidate List```, ```Imaging Browser``` ...

>The following tutorial outlines a set of steps to follow in order to create a new Loris module. 

---

## 1) Create directory structure

1. Create a new folder corresponding to your module name under ```$LORIS$/modules/```
  - **Important**: the name you choose for the module will be used as a descriptive URL to access the module, so it is important to have a short and descriptive name (i.e media)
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
├── php/        // PHP classes used to render m
│  
├── templates/  // Smarty files (.tpl) that define page markup (HTML)
│
├── test/       // Test Plan and Integration Tests for the current module
│
├── README.md   // Brief description of what the module is and what it does 
│
```




## 2) Add required files

The most basic version of a module will require 1 php file to retrieve information from database and 1 .tpl file to render the page.


Common files:

**PHP**
- NDB_Menu_Filter_$ModuleName$
- NDB_Form_$ModuleName$ extends NDB_Form - 

**TPL**
- form_$ModuleName$ - tpl associated with NDB_Form_$ModuleName$
- menu_$ModuleName$ - tpl associated with NDB_Menu_Filter_$ModuleName$

## 3) Test


// TODO

---

## Loris URLs

1. To access your new module, go to ```$LORIS$/$ModuleName$/```

>**Note:** all URLs must end with a backslash ```/``` 

2. Different information can be rendered by the page based on the parameters received in the QueryString



**Notes:**



- When CandID is specified eg. for timepointList: https://github.com/aces/Loris/pull/1629/files

- javascript: #1632 : https://github.com/aces/Loris/pull/1632/files