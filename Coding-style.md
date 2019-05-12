### Coding style
https://google.github.io/styleguide/pyguide.html

* `modulename, packagename, ClassName, method_name, ExceptionName, function_name, global_var_name, instance_var_name, function_parameter_name, local_var_name`
* two spaces indentation
* constants: use functions instead of global const e.g. 
```python
def get_const_val(): return 42
```
* no comments
* two blank line after each class
* google style python docstrings: https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html