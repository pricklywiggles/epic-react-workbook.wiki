- (Summary Source: https://ui.dev/imperative-vs-declarative-programming/)
- Formal Definitions:
    - Declarative Programming is programming with declarations, i.e., declarative sentences.
    - Declarative programming is “the act of programming in languages that conform to the mental model of the developer rather than the operational model of the machine.”
    - In computer science, declarative programming is a programming paradigm that expresses the logic of a computation without describing its control flow.
- Imperative programming is like **how** you do something, and declarative programming is more like **what** you do.
- Many (if not all) declarative approaches have some sort of underlying imperative abstraction
- Another less-spoken-of benefit to declarative code is that your program can be context-independent. This means that because your code is concerned with what the ultimate goal is— rather than the steps it takes to accomplish that goal — the same code can be used in different programs, and work just fine.
- Functional Programming is a subset of declarative programming.
- Declarative Examples:
    - **WHAT** Do you want? Mexican users or a new header and paragraph:
    ```sql
    SELECT * FROM Users WHERE Country='Mexico';
    ```
    ```html
    <article>
      <header>
        <h1>Declarative Programming</h1>
        <p>Sprinkle Declarative in your verbiage to sound smart</p>
      </header>
    </article>
    ```
- Example: for a given array, return an array of the square of each element of the original
    - Imperative: 
    ```javascript
    function double (arr) {
      let results = []
      for (let i = 0; i < arr.length; i++){
        results.push(arr[i] * 2)
      }
      return results
    }
    ```
    - Declarative: 
    ```javascript
    function double (arr) {
      return arr.map((item) => item * 2)
    }
    ```
