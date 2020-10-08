# For-of

- For-of is a statement that creates a loop iterating over iterable objects such as arrays, array-like objects, Set, Map, NodeList, arguments, String and TypedArray,
- With Arrays 
```javascript
const arr = [1,2,3];
for (const element of arr) {
  console.log("Element: " + element)
}
/* Output: 
Element: 1
Element: 2
Element: 3 
*/
```
- With String 
```javascript
const name = "Gus"
for (const letter of name) {
  console.log(letter)
}
/* Output:
'G'
'u'
's' 
*/
```
- With Map 
```javascript
let a = new Map([["a", 1], ["b", 2]]) 
for (const v of a) {
  console.log(v);
}

/* Output:
["a", 1]
["b", 2] 
/*
```
- With Set 
```javascript
let s = new Set([1,2,3,1,2,3])

for (const element of s) {
  console.log("Element: " + element)
}
/* Output: 
Element: 1
Element: 2
Element: 3 
*/
```
- TODO: Generators