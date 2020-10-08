- Array destructuring
  - Unpacks values from an array
  ```javascript
  let a, b, rest
  [a, b, ...rest] = [10, 20, 30, 40, 50];
  // a = 10, b = 20, rest = [30, 40, 50]
  ```
  - Can be used to swap values of variables and array positions.
  ```javascript
  let first = 1;
  let second = 2;
  [first, second] = [second, first]
  // first = 2, second = 1
  
  let arr = [10, 20]
  [arr[2], arr[1]] = [arr[1], arr[2]]
  // arr = [20, 10]
  ```
    - You can ignore array elements. 
  ```javascript
  let [x, ,z] = [10,20,30]
  // x = 10, z = 30
  ```
    - Providing default values 
  ```javascript
  let [x = 50, y = 20] = [10]
  // x = 10, z = 20
  ```
- Object Destructuring
    - Unpacks properties from an object
  ```javascript
  let { a, b, ...rest } = { a: 5, b: 6, c: 7, d: 8 }
  // a = 5, b = 6, rest = { c: 7, d: 8 }
  ```
    - Must use parenthesis when not doing a declaration since the parenthesis will be interpreted as a code block.
  ```javascript
  ({ a, b, ...rest } = { a: 5, b: 6, c: 7, d: 8 })
  // a = 5, b = 6, rest = { c: 7, d: 8 }
  ```
    - Using new variable names 
  ```javascript
  let { a: foo, b: bar, ...baz } = { a: 5, b: 6, c: 7, d: 8 }
  // foo = 5, bar = 6, baz = { c: 7, d: 8 }
  ```
    - Providing default values 
  ```javascript
  let { a: aPrime, b: bPrime, f: fPrime = 100, ...extra} = { a: 5, b: 6, c: 7, d: 8 }
  // aPrime = 5, bPrime = 6, fPrime = 100, extra = { c: 7, d: 8 }
  ```
    - You can use destructuring along with [[computed properties]] to assign values. 
  ```javascript
  let k = "m";
  let { [k]: someValue } = { m: "boo" };
  // someValue = "boo"
  ```
- Convoluted example:
```javascript
// convoluted example:
const info = {
  title: 'Once Upon a Time',
  protagonist: {
    name: 'Emma Swan',
    enemies: [
      { name: 'Regina Mills', title: 'Evil Queen' },
      { name: 'Cora Mills', title: 'Queen of Hearts' },
      { name: 'Peter Pan', title: `The boy who wouldn't grow up` },
      { name: 'Zelena', title: 'The Wicked Witch' },
    ],
  },
};

const { title, protagonist: { name: protagonistName, enemies: [,,,{ name: enemyName, title: enemyTitle }] }} = info;

console.log(`${enemyName} (${enemyTitle}) is an enemy to ${protagonistName} in "${title}"`)

// Zelena (The Wicked Witch) is an enemy to Emma Swan in "Once Upon a Time"
```
