<!-- Last updated: 2017/02/05 // Loris 17.1 -->

## Guide to Loris React components

>**Note**: this guide assume a basic understanding of React concepts and lifecycle.  
>For React documentation **[click here](https://facebook.github.io/react/docs/hello-world.html)**


You can find a set of reusable components under `jsx/` directory of your Loris installation.
The list is continuously expanding, so watch out for updates.


---

### Table of Contents
<!-- Remove "new" badges after 3 months of usage -->
1. [StaticDataTable.js](#staticdatatable)
2. [DynamicDataTable.js](#dynamicdatatable)
3. [Form.js](#form)
    - [FormElement](#formelement)
    - [SelectElement](#selectelement)
    - [TextboxElement](#textboxelement)
    - [TextareaElement](#textareaelement)
    - [DateElement](#dateelement)
    - [NumericElement](#numericelement)
    - [FileElement](#fileelement)
    - [StaticElement](#staticelement)
    - [ButtonElement](#buttonelement)
    - [LorisElement](#loriselement)
4. [FilterForm.js](#filterform) :new:
5. [Tabs.js](#tabs) :new:
6. [Panel.js](#panel) :new:
7. [Breadcrumbs.js](#breadcrumbs)
8. [PaginationLinks.js](#paginationlinks)
9. [Markdown.js](#markdown)
10. [MultiSelectDropdown.js](#multiselectdropdown) (Currently only used by DQT, ask Jordan for details)

----

### StaticDataTable

Static Data Table displays a set of data that is receives via props.  
Optional props are in `[]` brackets.

| Props                | Type       | Description                              |
| :------------------- | ---------- | ---------------------------------------- |
| `Headers`            | `array`    | Headers of the given table               |
| `Data`               | `array`    | Data to be shown in the table            |
| `[RowNumLabel]`      | `string`   | Header of the first column of every table (**Default**: 'No.') |
| `[getFormattedCell]` | `function` | **Signature**: `function formatColumn(column, cell, rowData, rowHeaders){}` <br> **Return**:  JSX element for a table cell |
| `[freezeColumn]`     | `string`   | Name of the column that stays in place when table is scrolled horizontally |
| `[RowNameMap]`       | ???        | ???                                      |
| `[Filter]`           | `object`   | Object used to filter displayed data     |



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

---

### Form

Form.js contains a collection of components commonly used to built interactive forms.

### FormElement
FormElement is a react wrapper around HTML `<form>` element, adding dynamic functionality, such as:
..., ..., ... 

### SelectElement
SelectElement is a react wrapper around HTML `<select>`, adding dynamic functionality, such as:
..., ...

### TextboxElement
TextboxElement is a react wrapper around HTML `<input type="text">`, adding dynamic functionality, such as: ..., ...

### TextareaElement
TextareaElement element is a react wrapper around HTML `<textarea>`, adding dynamic functionality, such as: ..., ...

### DateElement
DateElement is a react wrapper around HTML `<input type="date">`, adding dynamic functionality, such as: ..., ...


### NumericElement
NumericElement is a react wrapper around HTML `<input type="number">`, adding dynamic functionality, such as: ..., ...

### FileElement
FileElement renders custom HTML used to upload files

### StaticElement
StaticElement is a react wrapper around HTML `<label>`...

### ButtonElement
ButtonElement  is a react wrapper around HTML `<button>`, adding dynamic functionality, such as: ..., ...

### LorisElement
Loris element is a generic component that receives a type and renders an appropriate component from the list above.

---

### FilterForm

Wrapper around Form wrapper

---

### Tabs

Wrapper around bootstrap tabs

---

### Panel
Wrapper around bootstrap panel

---

### Breadcrumbs
Wrapper around bootstrap breadcrumbs used for Loris navigation

---

### PaginationLinks
Component used by StaticDataTable to add pagination to table results 

---

### Markdown
Used to render markdown text

---

### MultiSelectDropdown
Used by DQT for ...some reason

