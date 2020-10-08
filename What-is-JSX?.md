- References for this page:
    - https://reactjs.org/docs/jsx-in-depth.html
    - https://kentcdodds.com/blog/what-is-jsx

- JSX is syntactic sugar for the creation of React elements

  This JSX:
  ```html
  <MyButton color="blue" shadowSize={2}>
    Click Me
  </MyButton>
  ```
  compiles to:
  ```javascript
  React.createElement(
    MyButton, 
    {color: "blue", shadowSize: 2}, 
    "Click Me"
  )
  ```
- JSX elements can be custom react components, built-in components (like div) or fragments (<>)
- Custom React components __must be capitalized__
- A react element type can't be an expression, you must assign the expression to a capitalized variable before using it.
  ```javascript
  const MyComponent = components[props.type];
  return <MyComponent />
  ```
- Statements can't be used directly in JSX, only expressions surrounded by {}.
- String literals can be passed as props without {}
- Props without values default to true
  `<MyComponent someProp />` someProp = true
- Components can return arrays of elements in the case where no wrapping element is needed.
- Children can be a function
  ```javascript
  function Repeat(props) {
    let items = [];
    for (let i = 0; i < props.numTimes; i++) {
      items.push(props.children(i));
    }
    return <div>{items}</div>;
  }
  
  function ListOfTenThings() {
    return (
      <Repeat numTimes={10}>
        {(index) => <div key={index}>This is item {index} in the list</div>}
      </Repeat>
    );
  }
  ```
- Rendering can be skipped by passing false, null, undefined or true
