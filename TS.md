### Core Types
- Number: all numbers, no different.
  + const smt = 5  =>  smt is 5
  + let smt = 5 => smt is number
- String: All text.
- Boolean: just there two.

### Core Types Next Step
- Obj: js obj
- Array: use any[] to back js.
  + hobbies: ['Sports','Cooking'], can use console.log(hobby.toUpperCase()), but hobby.map() is ERROR.
- Tuple: Mix type array [2, 'author']
  + care full with position
  + push another string to array => not error, if push more than 2 element => error.
- Enum: use for constant
  + constant for 
- Any: Freedom

- Union Types: the way runtime check type (number | string or smt)
- Literal Types: go with union types, send as-number as-string to check.
- Type Aliases: go with Literal types, for fake name.

- Function Return Types
- void: void is notthing. 
- undefined: undefined.
- Function Types: make sur function take type and return type.
- Function Types and Callbacks: 
- The Unknown Type: more check than any.
- The Never Type: throw{} make the move.

### 