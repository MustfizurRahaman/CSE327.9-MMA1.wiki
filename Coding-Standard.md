# Coding Standards: (Python)

## Naming Conventions:

### Variable Name:
Variable name should in lower case. For multiple word variable the should in **“lower_case_with_underscores”**.

**Example:**

```
work_is_done_by

students_name
```

For Boolean type variable start with “is/has/have”. (if it’s not necessary then you can use general naming convention)

**Example:**

```
is_infected = True
```

### Constants Name:

Constants are usually defined on a module level and written in all capital letters with underscores separating words.

**Example:**

```
MAX_OVERFLOW

TOTAL
```

### Method Name:

Method name should in lower case. For multiple word variable the should in **“lower_case_with_underscores”**.

**Example:**

```
def say_hello():

….print("Hello World")
```

### Package and Module Names:

Package or module name should in lower case and short. For multiple word variable the should in **“lower_case_with_underscores”**.


### Class Name:

Class names should normally use the **Pascal Casing** convention.

**Example:**

```
class MyMoney:

….spent_money = 500
```

### Exception Names:

Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).


### Indentation:

Uses four spaces for indentation by default.

**Example:**

```
Def foo():
      
    Print(“Hi”)
 
    If is_true:

        Print(“true”)

    If is_false:
    
        Print(“false”)

    Print(“done”)
```