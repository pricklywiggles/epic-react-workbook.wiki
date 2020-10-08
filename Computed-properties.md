- You can use expressions inside brackets when initializing objects to be used as property names.
```javascript
let i = 0
let a = {
  ['foo' + ++i]: i,
  ['foo' + ++i]: i,
  ['foo' + ++i]: i
}
// a = { foo1: 1, foo2: 2, foo3: 3}
```
