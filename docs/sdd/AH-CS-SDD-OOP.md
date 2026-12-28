# Object-Orientated Programming (OOP)


## Notes

Encapsulation involves grouping an object's data and the methods that operate on it within a class, while controlling access to its internal state.

In Python, a double underscore prefix causes name mangling.
This discourages direct access to properties from outside the class, although it does not make them completely inaccessible.

Public methods, such as getters and setters, can provide controlled access to an object's properties.

Special methods that begin and end with double underscores, such as `__init__()` and `__str__()`, are not subject to name mangling.

## Introduction

Classes create objects.  Objects have properties and methods.

An object is a way of representing _something_ in software, e.g. a person or a vehicle.
Objects have instance variables, also known as properties, and methods:

* Instance variable - something about the object (property: data)
* Method - something the object can do (a sub-program: behaviour)


## Declaration

The `class` keyword is used to declare the _blueprint_ for new objects.
New classes are named using `CapitalisedWords`.

The `__init__()` method is automatically called to initialise an object when it is instantiated.

It is normal for `self` to be the first parameter of any method.  `self` refers to the current object.

In Python, a double underscore (`__`) prefix is used to indicate that a property or method is intended to be private.
Accessor (getter) and mutator (setter) methods can be provided to allow controlled access to private properties.

``` python
class Person:
    """A class to define a person."""

    def __init__(self, name: str='TBC', age: int=0):
        """Object constructor method.
           Automatically called when an object is created.
           """
        
        # Instance properties - Private
        self.__name: str = name
        self.__age: int = age

    def __str__(self) -> str:
        """Return the string representation of the person."""
        return f'{self.__name}, {self.__age}'

    def get_age(self) -> int:
        """Getter method for age."""
        return self.__age

    def set_age(self, age: int=0) -> None:
        """Setter method for age."""
        self.__age = age
    
    def get_name(self) -> str:
        """Getter method for name."""
        return self.__name
```

An example of instantiation, creating an object, is shown below:

``` python
# Create a new object
new_person: Person = Person('Tom', 25)

# Display their age
print(new_person.get_age())
```


## Inheritance and Overriding

New classes can be declared that inherit the properties and methods of an existing class. 
The new class can be extended with additional properties and / or methods.

A method can be overridden with a new method of the same name.


- Polymorphism: different classes responding to the same method call in different ways.

- Method overriding: a subclass providing its own implementation of an inherited method.

Both `Person` and `Pupil` objects respond to `str()`.
The method executed depends on the class of the object.

``` python
class Pupil(Person):
    """A class to define a pupil.  Inherits from the Person class."""

    def __init__(self, name: str='TBC', age: int=5, year_group: str='P1'):
        """Object constructor method.
           Automatically called when an object is created.
           """
        
        # Use superclass initialisation
        super().__init__(name, age)
        
        # Sub-class property - Private
        self.__year_group: str = year_group
        
    def __str__(self) -> str:
        """Return the string representation of the pupil.

        Overrides superclass method.
        """
        return f'{super().__str__()}, {self.__year_group}'

    def get_year_group(self) -> str:
        """Getter method for year_group."""
        return self.__year_group

    def set_year_group(self, year_group: str='P1') -> None:
        """Setter method for year_group."""
        self.__year_group = year_group
```

An example is shown below:

``` python
# Create a new object
new_pupil: Pupil = Pupil('Emma', 17, 'S5')

# Display their age - Encapsulation!
print(new_pupil.get_age())
```

An example of overriding and polymorphism is shown below:

``` python
# Display person information
print(new_person)

# Display pupil information
print(new_pupil)
```


## Array of objects

The data to create an array of objects could be read from a file.

``` python
# Data for the objects
people: list[str] = ['Alan, 24', 'Beth, 23', 'Carl, 22', 'Dina, 21']
```

Create an empty array.

``` python
# Empty array
array_of_objects: list[Person] = []
```

Loop for each object, create an object and append to the empty array

``` python
# Populate array
for index in range(len(people)):
    
    # Split data at comma
    data = people[index].split(',')
    
    # Extract values
    name = data[0].strip()
    age = int(data[1].strip())
    
    # Create new object and append to array
    array_of_objects.append(Person(name, age))
```

Loop for each object in array.

``` python
# Loop for each object
for index in range(len(array_of_objects)):

    # Display info about the current object
    print(array_of_objects[index])
```
