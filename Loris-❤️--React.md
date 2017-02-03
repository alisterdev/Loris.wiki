## Guide to Loris React components

>**Note**: this guide assume a basic understanding of React concepts and lifecycle.  
>For React documentation **[click here](https://facebook.github.io/react/docs/hello-world.html)**

You can find a set of reusable components under `jsx/` directory of your Loris installation.
The list is continuously expanding, so watch out for updates.

---

### Table of Contents

1. [StaticDataTable.js](#staticdatatable)
2. [DynamicDataTable.js](#dynamicdatatable)
3. [Form.js](#form)
    - FormElement
    - SelectElement
    - TextboxElement
    - TextareaElement
    - DateElement
    - NumericElement
    - FileElement
    - StaticElement
    - ButtonElement
    - LorisElement
4. FilterForm.js
5. Tabs.js
6. Panel.js
7. Breadcrumbs.js
8. PaginationLinks.js
9. Markdown.js
10. MultiSelectDropdown.js (Currently only used by DQT, ask Jordan for details)

----

### StaticDataTable

Static Data Table displays a set of data that is receives via props.  
Optional props are in `[]` brackets.

| Props                | Description                              |
| :------------------- | ---------------------------------------- |
| `Headers`            | Array of headers of the given Table      |
| `Data`               | Array of Data to be shown in the Table   |
| `[RowNumLabel]`      | String displayed as the header of the first column of every table (By default: 'No.') |
| `[getFormattedCell]` | Function that returns a JSX element for a table cell.  Takes parameters of the form: `function formatColumn(column, cell, rowData, rowHeaders){}`|
| `[freezeColumn]`     | name of the column that stays in place when table is scrolled horizontally |
| `[RowNameMap]`       | Map of row names?                        |
| `[Filter]`           | Object used to filter displayed data     |



**Common usage**

```js
<StaticDataTable
    Headers={['ID', 'First Name', 'Last Name']}
    Data=[[1, 'Ted', 'Mosby'], [2, 'Barney', 'Stinson'], [3, 'Robin', 'Scherbatsky']]
    getFormattedCell={formatColumn}
    freezeColumn="ID"
/>
```

>**Note**: `formatColumn()` is usually declared in a separate file, typically named `columnFormatter.js`

---

### DynamicDataTable

`DynamicDataTable` is a wrapper around `StaticDataTable`

Instead of raw `Data` and `Headers`, it expects a URL pointing to JSON data which it retrieves and passes down to `StaticDataTable`. All other properties are the same as in `StaticDataTable` as they are passed down to it.

```js
<DynamicDataTable
  DataURL="https://loris.ca/media/?format=json",
  getFormattedCell={formatColumn},
  freezeColumn="File Name"
/>
```

