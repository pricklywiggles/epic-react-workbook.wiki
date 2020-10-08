- Short circuits (to undefined) the evaluation of a chain of properties if the given property is nullish. Allows for evaluating a chain of objects without having to check if all of them exist.
- Properties 
```javascript
const name = user?.details?.name
```
- Functions 
```javascript
someFunctionName?.(5)
```
- Using expression for property name 
```javascript
const gustavo = users?.["gus" + "tavo"]
```
- Arrays 
```javascript
const third = users?.[3]
```
- References:
    - [Mozilla](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining)
