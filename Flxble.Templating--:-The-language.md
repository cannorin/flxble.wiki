The flxble's templating language is a dynamically-typed ML-like (F#-ish) language and consists of:

* **Values**      .. Just the values. The normal forms.
* **Expressions** .. Things which are not values themselves but evaluate to values.
* **Statements**  .. Instructions which the engine executes. Statements are not expressions nor values.

## Values

* Boolean values
* Integer values
* String  values
* Null values     .. Indicates an error. Can contain a error message.
* Date    values  .. Represents a date time.
* TimeSpan values .. The difference between two date values.
* Array values
* Record values .. A hashtable.
* Function values

## Expressions

### Literal Expressions

A literal expression creates a value.

* Boolean literals ... `true`, `false`.
* Integer literals ... `0`, `-1`, `42`, etc.
* String  literals ... `"Lorem ipsum"`, etc.
* Null    literals ... `null`, `()`

Arrays, Records, and Functions have their own expressions to create their values, and will be introduced later.

Dates and TimeSpans do not have literal expressions nor their own expressions. Instead, you can use the following functions:

#### `date.new : Record -> Date`

Creates a new Date value. 

```fsharp
def d = date.new {
  year = 2019,
  month = 1,
  day = 1,
  hour = 12,
  minute = 34,
  second = 56,
  millisecond = 789
}
```
The fields `year`, `month`, and `day` are **required**. The other fields are **optional** and will be `0` if omitted.

#### `timespan.new : Record -> TimeSpan`

```fsharp
def t = timespan.new {
  day = 1,
  hour = 23,
  minute = 45,
  second = 6,
  millisecond = 789
}
```
All the fields are **optional** and will be `0` if omitted.

### Variable expressions

A valid variable has a form of `[a-zA-z_]+[a-zA-z0-9_]*`. e.g. `foo1, _foo_bar`.

Variables can be defined by [Let-expressions](#let-expression) and [Define-statements](#define-statement).

A variable evaluates to the corresponding value. If not defined, it evaluates to Null value with error message (`the variable '<name>' does not exist`).

### Let-expression

A let-expression creates a local variables to be used inside a scope.

```fsharp
let <variable_name> = <expression> in <expression>
```

e.g. `let x = 41 in let y = 1 in x + y` evaluates to `42`.

### Lambda-abstraction expression

A lambda abstraction creates a function value.

```fsharp
fun <arg_name>+ -> <expression> 
```

e.g. `fun x y -> x + y` evaluates to a function that computes the sum of the two input values.

#### Function definition by let expression

```fsharp
let <variable_name> <arg_name>+ = <expression>
```

is a syntax sugar of

```fsharp
let <variable_name> = fun <arg_name>+ -> expression
```
### Application expression

An application expression applies the arguments to the function.

```fsharp
<expression> <expression>+
```

e.g. `(fun x y -> x + y) 21 21` and `let f x y = x + y in f 21 21` both evaluate to `42`.

Application expression supports **partial application**; for example, `(fun x y -> x + y) 21` evaluates to *a new function* that adds `21` to the input value:

```fsharp
let f x y = x + y in
let g y = f 21 in
g 21
```

### Binary operator expression

An binary operator expression is just like the application expression but in an infix form.

e.g. `1 + 2` evaluates to `3` by the definition of `+`.

#### Treating operator as an ordinary function

You can use an operator as a function by enclosing it by ``` ` ```.

e.g. ``` `+` 1 2 ``` evaluates to `3`.

### Array expression

### Record expression

### Record extension expressions

### Indexer access expression

### Member access expressions

### If expression

## Statements

### Print-expression statement

### Open statement

### Define statement

### Partial statement

### Block statement

### When statement

### For statement

### Raw text statement
