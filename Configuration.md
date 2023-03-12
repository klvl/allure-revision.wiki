There are different configuration options for allure-revision. It is possible to configure statuses of test cases in allure-report, columns in a spreadsheet, conditional formatting, dropdown menus and other. The config.json file is used to configure it and this section describes how to do it.


# How to specify

There are different options to specify config:
* Run a script in directory where a config.json file exists
* Create a config.json file somewhere and run a script with [--config](https://github.com/klvl/allure-revision/wiki/Arguments#--config) argument, passing path to a file
* If a file is not present in working directory and [--config](https://github.com/klvl/allure-revision/wiki/Arguments#--config) argument is not specified, a [default config](https://github.com/klvl/allure-revision/blob/master/main/default_config.py) will be used


# id

*This field is optional*

To extract spreadsheet ID:
* Open your spreadsheet, for example [https://docs.google.com/spreadsheets/d/1GOOG39g3lESP0rEADS5EeetIDtoE9XtRactAndUseE8/](https://docs.google.com/spreadsheets/d/1GOOG39g3lESP0rEADS5EeetIDtoE9XtRactAndUseE8/)
* Find your spreadsheet ID in URL, which is `1GOOG39g3lESP0rEADS5EeetIDtoE9XtRactAndUseE8` in example

If `id` parameter is not specified, the script will look for the [--id](https://github.com/klvl/allure-revision/wiki/Arguments#--id) CLI argument. If the `id` is specified in config.json and is passed to a script as CLI argument, the value from CLI argument will be used.

```json
{
  "id": "1GOOo39g3lESP0rEADS5EeetIDtoE9XtRactAndUseE8"
}
```


# token

*This field is optional*

The `token` parameter is a refresh token. If `token` parameter is not specified the script will look for [--token](https://github.com/klvl/allure-revision/wiki/Arguments#--token) section. If `token` is specified in a config.json and is passed as a CLI argument, the value from argument will be used. See how to generate token in [Setup](https://github.com/klvl/allure-revision#setup) section of README.

```json
{
  "token": "1//079xMTmTOxNswPgXIANACGTcSNwF-O9Br9IEYQw7mKPzZJ9GT2i5e1qWvPGSTfqIdr44Is92yXZw8gEX-d2_JhIRGxNXNwBOonIw"
}
```


# statuses

*This field is mandatory*

The `statuses` array specifies which tests statuses it will get from allure report and upload to a spreadsheet. For example, if only "failed" status is specified, it will get only tests with "failed" status from allure report and upload to a spreadsheet. The `statuses` array cannot be empty.

Supported values: "failed", "passed", "skipped", "broken", "unknown"

```json
{
  "statuses": ["failed", "broken"]
}
```


# sheetIndex

*This field is optional*

The `sheetIndex` specifies where to put sheet in a document. If this value is not specified, the new sheet is created in the end of all sheets in a document.

```json
{
  "sheetIndex": 0
}
```


# headerFormatting

*This field is optional*

The `headerFormatting` specifies the first row (header) formatting. Read about sub-fields in a separate [Formatting](#formatting) section.

```json
{
  "headerFormatting": {
    "backgroundColor": "blue",
    "horizontalAlignment": "CENTER",
    "textFormat": {
      "foregroundColor": "white",
      "fontSize": 11,
      "bold": true
    }
  }
}
```


The `headerFormatting.backgroundColor` specifies a background color for header row. The `headerFormatting.foregroundColor` specifies the font color for header row. The `headerFormatting.fontSize` specifies the font size for a header row. See available `backgroundColor` and `foregroundColor` values in a Colors page.


# columns

*This field is mandatory*

The `columns` is array of column json objects. It specifies the columns and its properties which will be displayed in allure report. The columns sequence in a spreadsheet should be defined in columns array from top to bottom. For example, if you want to specify the 'REVISION' in the 2nd column of a spreadsheet, you should put its json object configuration on the 2nd place of columns array. Read about column properties in the following sections. 

```json
{
  "columns": [
    {
      "name": "REVISION",
      "size": 100,
      "horizontalAlignment": "CENTER",
      "dropdown": ["fixed", "passed", "bug"],
      "conditionalFormatting": [
        {
          "color": "light_green",
          "ifValue": "fixed"
        },
        {
          "color": "light_green",
          "ifValue": "passed"
        },
        {
          "color": "red",
          "ifValue": "bug"
        }
      ]
    }
  ]
}
```

# columns.column.name

*This field is mandatory*

The `columns.column.name` is a column name which will be displayed in a spreadsheet.

```json
{
  "columns": [
    {
      "name": "TEST"
    }
  ]
}
```


# columns.column.size

*This field is optional*

The `columns.column.size` specifies a column size in a spreadsheet, in pixels.

```json
{
  "columns": [
    {
      "size": 100
    }
  ]
}
```


# columns.column.reportValue

*This field is optional*

The `columns.column.reportValue` specifies the information which we want to get from allure report and display in a spreadsheet. If this value is not specified, the column will be a blank or with a [dropdown](#columnscolumndropdown) value if specified. The column cannot contain both options together (`columns.column.reportValue` and `columns.column.dropdown`).

Check the [Report values](https://github.com/klvl/allure-revision/wiki/Report-values) page to find a supported report values.


```json
{
  "columns": [
    {
      "reportValue": "fullName"
    }
  ]
}
```


# columns.column.horizontalAlignment

*This field is optional*

The `columns.column.horizontalAlignment` specifies a horizontal alignment for all rows for a column.

Supported values: "LEFT", "CENTER", "RIGHT", "JUSTIFYLEFT"

```json
{
  "columns": [
    {
      "horizontalAlignment": "CENTER"
    }
  ]
}
```


# columns.column.dropdown

*This field is optional*

The `columns.column.dropdown` specifies array of dropdown values for all rows for a given column. The values are a free string input. If this value is not specified, the column will be a blank or with a [reportValue](#columnscolumnreportvalue) value if specified. The column cannot contain both options together (`columns.column.reportValue` and `columns.column.dropdown`). 

```json
{
  "columns": [
    {
      "dropdown": ["fixed", "passed", "bug"]
    }
  ]
}
```


# columns.column.conditionalFormatting

*This field is optional*

The `columns.column.conditionalFormatting` specifies array of conditional formatting rules. The `columns.column.conditionalFormatting.ifValue` specifies the text which triggers a conditional formatting. The `columns.column.conditionalFormatting.color` specifies a background color if the value from `ifValue` parameter is present in cell. According to example above, if in a given column, in any row, a cell value is "failed", then full row will have a red background color. 

The conditional formatting rules are unlimited. The `ifValue` is a free string value. See available colors in a [Colors](https://github.com/klvl/allure-revision/wiki/Colors) page.

```json
{
  "columns": [
    {
      "conditionalFormatting": [
        {
          "color": "red",
          "ifValue": "failed"
        }
      ]
    }
  ]
}
```


# columns.column.formatting

```json
{
  "columns": [
    {
      "formatting": {
        "backgroundColor": "blue",
        "horizontalAlignment": "CENTER",
        "verticallAlignment": "MIDDLE",
        "wrapStrategy": "CLIP",
        "textFormat": {
          "foregroundColor": "white",
          "fontSize": 11,
          "bold": true
        }
      }
    }
  ]
}
```

The `columns.column.formatting` specifies a formatting rules for all rows, for a given column. Read about sub-fields in a separate [Formatting](#formatting) section.


# Formatting (`headerFormating` and `column.formatting`)

This section describes sub-fields for `headerFormatting` and `column.formatting` sub-fields. *All sub-fields are optional.*

```json
{
  "headerFormatting | column.formatting": {
    "backgroundColor": "blue",
    "horizontalAlignment": "CENTER",
    "verticallAlignment": "MIDDLE",
    "wrapStrategy": "CLIP",
    "textFormat": {
      "foregroundColor": "white",
      "fontSize": 11,
      "bold": true
    }
  }
}
```


**backgroundColor** 

For `headerFormatting` it specifies a background color for a header row. For `column.formatting` it specifies a background color for all rows, for a given column, except header row. See [Colors](https://github.com/klvl/allure-revision/wiki/Colors) page to see available values of `textFormat.foregroundColor`.


**horizontalAlignment**

AVALIABLE VALUES: `LEFT`, `CENTER`, `RIGHT`, `JUSTIFYLEFT`

For `headerFormatting` it specifies the horizontal alignment for a header row. For `column.formatting` it specifies a horizontal alignment for all rows, for a given column, except header row. 


**verticalAlignment**

AVALIABLE VALUES: `TOP`, `MIDDLE`, `BOTTOM`

For `headerFormatting` it specifies the vertical alignment for a header row. For `column.formatting` it specifies a vertical alignment for all rows, for a given column, except header row. 


**wrapStrategy**

AVALIABLE VALUES: `WRAP`, `OVERFLOW`, `CLIP`

Specifies what to do with text, when the text does not fit a cell. For `headerFormatting` it specifies the wrap strategy for a header row. For `column.formatting` it specifies a wrap strategy for all rows, for a given column, except header row. 


**textFormat.foregroundColor**

For `headerFormatting` it specifies a font color for a header row. For `column.formatting` it specifies a font color for all rows, for a given column, except header row. See [Colors](https://github.com/klvl/allure-revision/wiki/Colors) page to see available values of `textFormat.foregroundColor`.


**textFormat.fontSize**

For `headerFormatting` it specifies the font size for a header row. For `column.formatting` it specifies a font size for all rows, for a given column, except header row.


**textFormat.bold**

For `headerFormatting` it specifies a bold font if value is `true`, for a header row. For `column.formatting` it specifies a bold font if value is `true` for all rows, for a given column, except header row.