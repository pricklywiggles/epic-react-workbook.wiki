Quick review of the most common

- Find 
```javascript
malamute = dogs.find(dog => dog.name === "Malamute")
// malamute = { name: "Malamute", breed: "St. Bernard", age: 4 }
```
- Some 
```javascript
hasPoodles = dogs.some(dog => dog.breed === "poodle")
// hasPoodles = true if there are poodles
```
- Every 
```javascript
allOld = dogs.every = dogs.every(dog => dog.age > 5)
// allOld = false if there's at least one dog >= 5
```
- Map 
```javascript
dogs.map(dog => dog.name)
// ["Malamute", "charlie", "luna"]
```
- Filter 
```javascript
poodles = dogs.filter(dog => dog.breed === "poodle");
// poodles = [{ name: "charlie", breed: "poddle"}]
```
- Reduce
 ```javascript
combinedAge = dogs.reduce((acc, dog) => acc += dog.age, 0);
```
