# `save` function

Save variables to a JSON file.

## Parameters

- `config_file` (str): The file to save the variables to.
- `**kwargs` (Any): The variables to save. Any number of keyword arguments can be passed to this function, and they will all be saved to the JSON file as a dictionary.

## Raises

- `FileNotFoundError`: If the directory for `config_file` does not exist.
- `PermissionError`: If the file cannot be opened for writing due to insufficient permissions.
- `IOError`: If there is an error writing to the file.

## Example

```python
# Save a dictionary to a JSON file
settings = {"foo": 1, "bar": "hello"}
save("settings.json", **settings)

# Save multiple dictionaries to a JSON file
settings1 = {"foo": 1, "bar": "hello"}
settings2 = {"baz": 2, "qux": "world"}
save("settings.json", **settings1, **settings2)
