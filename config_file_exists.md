# `config_file_exists` function

Check whether a configuration file exists.

## Parameters

- `config_file` (str): The file to check for existence.

## Returns

- `bool`: `True` if the file exists, `False` if it does not.

## Example

```python
exists = config_file_exists("settings.json")
if exists:
    print("Settings file found")
else:
    print("Settings file not found")
