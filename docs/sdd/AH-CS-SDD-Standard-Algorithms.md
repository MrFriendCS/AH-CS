# Standard Algorithms


## Bubble Sort

``` python
# Initialise variables
array: list[int] = [7, 2, 6, 5, 4, 3, 1]
temp: int = 0

# Get number of elements
n: int = len(array)

# Turn sort on
sort: bool = True

# Sort if needed
while sort == True:
    
    # Turn sort off
    sort = False
    
    # Loop from start of array
    for index in range(n - 1):
        
        # Compare current element with next element
        if array[index] > array[index + 1]:
            
            # Swap values
            temp = array[index]
            array[index] = array[index + 1]
            array[index + 1] = temp
            
            # Sorting still needed
            sort = True
    
    # Reduce the number of elements to be checked
    n = n - 1
```


## Insertion Sort

``` python
# Initialise variables
array: list[float] = [7.1, 2.9, 4.3, 5.7, 3.2, 6.1, 1.9]

current_value: float = 0.0
position: int = 0

# Loop over array
for index in range(1, len(array)):
    
    # Get current value from array
    current_value = array[index]
    
    # Get current position
    position = index
    
    # Loop while current value is smaller than value to the left
    while (position > 0) and (current_value < array[position-1]):
        
        # Move value right
        array[position] = array[position-1]
        
        # Decrement position
        position = position - 1
    
    # Insert the saved value into its correct position
    array[position] = current_value
```


## Binary Search

The array must be sorted before a binary search can be used.
The following example uses an array that is sorted into ascending order.

``` python
# Initialise variables
array: list[int] = [3, 18, 21, 29, 51, 76, 82]
target: int = 51

# First and last index of array
start: int = 0
end: int = len(array) - 1

# Result
found: bool = False

# Loop until found, or search range is empty
while not found and (start <= end):
    
    # Calculate mid point of array to be searched
    mid = int((start + end) / 2)
    
    # Check if found
    if array[mid] == target:
        
        # Update result
        found = True
    
    # Check if current value is greater than target value
    elif array[mid] > target:
        
        # Update end of array to be searched
        end = mid - 1
        
    else:
        
        # Update start of array to be searched
        start = mid + 1
```
