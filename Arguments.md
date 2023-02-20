The CLI arguments are described on this page.


# --report_path

Path to allure-report folder. If this argument is not specified, a script will search for it in current working directory.

```shell
python3 main/make.py --report_path path/to/allure-report
```

# --id

Spreadsheet ID. To extract spreadsheet ID:
* Open your spreadsheet, for example [https://docs.google.com/spreadsheets/d/1GOOG39g3lESP0rEADS5EeetIDtoE9XtRactAndUseE8/](https://docs.google.com/spreadsheets/d/1GOOG39g3lESP0rEADS5EeetIDtoE9XtRactAndUseE8/)
* Find your spreadsheet ID in URL, which is `1GOOG39g3lESP0rEADS5EeetIDtoE9XtRactAndUseE8` in example

If `--id` argument is not specified, the script will look for the `id` parameter in config.json. If the `id` is specified in config.json and is passed to a script as CLI argument, the value from CLI argument will be used.

```shell
python3 main/make.py --id 1GOOG39g3lESP0rEADS5EeetIDtoE9XtRactAndUseE8
```

# --token

Refresh token. You will find you in the script run output, after following steps from the [Setup](https://github.com/klvl/allure-revision#setup) section in README.md. It is required to run script without Google Authorization each time. If `--token` argument is not specified, the script will look for`--token` parameter in config.json file, in current working directory.

```shell
python3 main/make.py --token 1//079xMTmTOxNswPgXIANACGTcSNwF-O9Br9IEYQw7mKPzZJ9GT2i5e1qWvPGSTfqIdr44Is92yXZw8gEX-d2_JhIRGxNXNwBOonIw
```

# --sheet_name

Sheet name. When you run a script, it creates new sheet in your spreadsheet. This argument sets a new sheet name. If `--sheet_name` argument is not specified, the name of new sheet will be named as current day and time in a format `MM/DD/YY | HH:MM:SS`.

```shell
python3 main/make.py --sheet_name build-7
```

# --sheet_index

New sheet index. It specifies where to put new sheet in a document. If this value is not specified, the [newSheetIndex](https://github.com/klvl/allure-revision/wiki/Configuration#newsheetindex) value will be taken from `config.json`. If it is not present in `config.json` and is not passed as argument — the new sheet will be created at the end of all sheets in a document.

```shell
python3 main/make.py --sheet_name build-7
```

# --config_path

Path to config. See a [Configurations](https://github.com/klvl/allure-revision/wiki/Configuration) page to know more about a config. If the `--config_path` argument is not specified, the script will search for it in current working directory. If the config.json is not found in current working directory, the script  will use a [default config](https://github.com/klvl/allure-revision/blob/master/main/default_config.py).

```shell
python3 main/make.py --config_path path/to/config.json
```