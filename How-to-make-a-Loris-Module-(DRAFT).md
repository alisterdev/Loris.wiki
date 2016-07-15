Loris module consist of a group of pages that solve a specific issue or assist in doing a specific task.

In loris, all active modules are shown as submenu items in the main menu on top of the page. Example of modules include Document Repository, Candidate List, Imaging Browse, etc

In order to create a new module:

## 1) Create directory structure

1. Create new folder corresponding to your module name under ```$LORIS$/modules/```
  - **Important**: the name you choose for the module will be used as a descriptive URL to access the module, so it is important to have a short and descriptive name (i.e media)
2. Create the remaining folder as seen below:

```js
├── ajax/  //contains PHP scripts that are often used to make AJAX request and retrieve info bypassing Loris Page hierarchy
│
├──css/    //contains css files relevant for the module
│
├──js/     //compiled React files in vanilla javascript that are served to the browser
│
├──jsx/    //contains React files that are later compiled in plain javascript files under ```js/```
│
├── php/   //contains php scripts that retrieve necessary info for the 
│   │
│   ├── NDB_Menu_Filter_$ModuleName$ 
│   ├── NDB_Form_$ModuleName$
│  
├──templates/  //contains all Smarty (.tpl) files with markup that renders the pages of the module 
│
├──test/  //contains the Test Plan and integration tests for the current module
│
├──README.md //it is advised to include a README under the module root directory with a brief description of what the module is and what it does 
│
```




## 2) Add required files

// TODO

## 3) Test


// TODO

---

**Notes:**

- To access your new module, go to ```$LORIS$/$ModuleName$/```
- **Note**: all Loris URLs must end with a backslash

Everytime you link to a module or page: 
- {$baseurl}/$something/

- When CandID is specified eg. for timepointList: https://github.com/aces/Loris/pull/1629/files

- javascript: #1632 : https://github.com/aces/Loris/pull/1632/files