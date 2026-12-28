# Testing

Functions, records, and classes can be saved in separate modules (`.py` files), and tested as standalone code.


## Assert

The keyword `assert` is used for testing.
If the condition evaluates to `False`, an `AssertionError` exception is raised.

``` python
# Will not throw an exception
assert 1 == 1

# Will throw an exception
assert 1 == 2
```


### Try, Except

Initially, the code in `try` is run.

If an exception is thrown by the `assert` result being `False`, the code in `except` is then run.


#### Example - No exception thrown

``` python
try:

    assert 1 == 1
    print('Pass: 1 == 1')

except AssertionError:

    print('Fail: 1 == 1')
```


#### Example - Exception thrown

``` python
try:

    assert 1 == 2
    print('Pass: 1 == 2')

except AssertionError:

    print('Fail: 1 == 2')
```


#### Example

If an assertion passes, execution continues without displaying a message.
If an assertion fails, an `AssertionError` is raised.

``` python
def calculate_area(length: int, width: int) -> int:
    """Calculate area."""
    
    # Initialise variable
    area: int = 0
    
    # Calculate area
    area = length * width
    
    # Return answer
    return area


assert calculate_area(5, 3) == 15
assert calculate_area(4, 2) == 8
assert calculate_area(0, 5) == 0
```