# Base Conditions

## get_value(self)

Returns the value that is currently being validated.

```python
value = "test"

Condition\
    .requires_str(value, "value")\
    .get_value() # Returns "test"

Condition\
    .ensures_str(value, "value")\
    .get_value() # Returns "test"
```