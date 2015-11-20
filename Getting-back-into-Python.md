**Python is a little different than Ruby, here's what you forgot about Python:**

**Python string formatting**
https://docs.python.org/2/library/string.html#format-specification-mini-language

**Division**
https://www.python.org/dev/peps/pep-0238/

**What is static?**
static means there is one copy (maybe private to some module) or system-wide.

"Variables declared inside the class definition, but not inside a method are class or static variables” key detail of python

**How do you declare a static method?**

@staticmethod decorator

**Underscore variables: **
Prefixing the function names with a single underscore is a convention to say that they are private, and it will also prevent them from being imported with a from module import *.

Another technique is to specify an `__all__` list in the module - this can just be done in the module itself (you don't need an `__init__.py` file)

`__all__` = ['my_class_name']
This is more of a whitelist approach, so you can have full control over what gets imported without using leading underscores.

So unless your methods logically belong in the class, and from your description they don't, I would leave them as module level functions and use one of these two approaches to make them private.

**How do Python classes get created, what is abc and `__metaclass__`**

https://docs.python.org/2/library/abc.html

Abc is created by Guido (Google) and Talin
Author:    Guido van Rossum <guido at python.org>, Talin <talin at acm.org>

It uses `__metaclass__` to redefine 

Motivations for creating abc:
https://www.python.org/dev/peps/pep-3119/

A new module abc which serves as an "ABC support framework". It defines a metaclass for use with ABCs and a decorator that can be used to define abstract methods.

Example:

`import abc`


`class DrivingDistanceEstimation:`

    `"""Abstract class for predicting driving distances."""`

    `__metaclass__ = abc.ABCMeta`

    `def __init__(self, betas={}):`
        `"""Initialize an instance with the given dictionary of beta values."""`
        `self.betas = betas`

    `def estimated_distance(self, straight_line_distance):`
        `"""Return the estimated distance given a haversine distance."""`
        `return self._regression_function(straight_line_distance)`

    `@abc.abstractmethod`
    `def _regression_function(self, straight_line_distance):`
        `"""Return a float estimating a distance given a haversine distance."""`

New-style classes inherit their metaclass from their base class (e.g. object), unless `__metaclass__` is provided as a class variable.

https://docs.python.org/2.7/reference/datamodel.html

3.4.3. Customizing class creation
By default, new-style classes are constructed using type(). A class definition is read into a separate namespace and the value of class name is bound to the result of type(name, bases, dict).

When the class definition is read, if `__metaclass__` is defined then the callable assigned to it will be called instead of type(). This allows classes or functions to be written which monitor or alter the class creation process:

Modifying the class dictionary prior to the class being created.
Returning an instance of another class – essentially performing the role of a factory function.

**Profiling Python**

pyprof2calltree-1.3.2

http://stackoverflow.com/questions/1896032/using-cprofile-results-with-kcachegrind

python -m cProfile -o profile_data.pyprof run_cli.py

pyprof2calltree -i profile_data.pyprof && qcachegrind profile_data.pyprof.log