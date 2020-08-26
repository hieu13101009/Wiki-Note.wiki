# Core Basics
https://www.youtube.com/watch?v=2qDywOS7VAc
## Variables & Data Types

### Variables, Constants, Oprerators

- var, let, const .
- +, -, *, /, %, **, = .
- ++a, a++, --a, a--.
- -=, +=
- ''+''
- \n
- string + number, ...

## Data Types
- Code run TOP to Bottom.
- number, string, 
- `${var}`
- Boolean
- obj
- array
- Undefind, Null, NaN(NaN not a type)
- typeof is a keyword (typeof null = obj, typeof NaN = number)


## function
- how define, call or use function.
- return value in function.
- Global and Local Scope.
- how to use "return".
- use function with event
- Type Conversion (care full with Data Type).
- Share and reUse function.


# Tricky Parts of JavaScript
https://www.youtube.com/watch?v=tiRhFGnCltw

- Scope & hoisting
- Primitive & Reference Values
- Closures
- Recursion
- Callbacks (Indirect vs direct functions)
- Asynchronous Code
- this
- Prototypes

# Avoiding JavaScript Type Conversion Issues
https://www.youtube.com/watch?v=XWNq7XJuwoo

## value (before, you need checkout Tricky Parts of JavaScript)
- 1 number + '1' => '11'
- 1 number + 'hello' => '1hello'
- 1 + NaN => NaN
- Number('Hello') => NaN
- 1 + true => 2
- 1 + false => 1
- 1 * '1' => 1
- 1 * '2' => 2
- 1 / '2' => 0.5
- 'string' - 'string' => NaN

- [] == 0 => true
- '' == 0 => true
- {} == 0 => unexpected token
- [] + 1 => '1'
- [].toString() => ''
- [1,2,3].toString() => '1,2,3'

- {} + 1 => 1
- {} + 'hello' => NaN
- const obj = {} => undefined
- obj == 0 => false
- obj.toString() => "[object object]"
- "[object object]" == 0 => false
- obj + 1 => "[object object]1"

- 1 == '1' => true
- 1 === '1' => false
- 0 == '' => true
- string(0) => '0'

## Truthy & Falsy
- https://developer.mozilla.org/vi/docs/Tu-dien-thuat-ngu/Truthy
- https://developer.mozilla.org/vi/docs/Tu-dien-thuat-ngu/Falsy





