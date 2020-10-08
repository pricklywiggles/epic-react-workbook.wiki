* React Fundamentals
    1. Intro to Raw React APIs
        * [[What is declarative programming and how does it compare to Imperative programming?]]
        * Creating an element: 
            * Signature: `React.createElement(component, props, ...children)`
            * `const element = React.createElement("div", {className: "container", children: "Hello World"})`
        * Rendering the element: 
            * Signature: `ReactDOM.render(element, container[, callback])`
            * `ReactDOM.render(element, document.getElementById("root"))`
        * [[Loading and using react directly into an html page]]
    4. Using JSX
        - Play around with the JSX [babel REPL](https://babeljs.io/repl#?builtIns=App&code_lz=MYewdgzgLgBArgSxgXhgHgCYIG4D40QAOAhmLgBICmANtSGgPRGm7rNkDqIATtRo-3wMseAFBA&presets=react&prettier=true)
        - What is interpolation?
            - The creation of a new data point from other existing data points.
            - Example: String interpolation ``let fullName = `${name} ${lastName}` ``
        - [[Loading and using react with JSX directly into an html page]] 
    5. Creating custom components
        - [[What is JSX?]]
        - [[How do I use a React Fragment?]]
        - A component is nothing but a javascript function (with a capitalized name) that can be passed into React.createElement. The function arguments are the component props (the jsx element props).
        - Component.propTypes is a special object where one can add validators for the properties of a component. 
        - the prop-types package can be used to import default validators for propTypes.

        ```javascript
        import PropTypes from prop-types   
        Message.propTypes = {
              subject: PropTypes.string.isRequired,
              greeting: PropTypes.string.isRequired,
        }
        ```

    6. Styling
        - Inline
            - In html you can style an element inline by passing a string of css to the "style" attribute (with kebab-cased properties) `<div style="margin-top: 50px;">Some text</div>`
            - In React you can style a component inline by passing CSS object (with camel cased properties) `<div style={ {marginTop: "50px"} } />`
        - Regular CSS
            - in html you use the class attribute `<div class="box">A box</div>`
            - In react you use the className property `<div className="box">A box</div>`
    7. Forms
        - In React when handling form submissions, you normally want to call `event.preventDefault()` in your onSubmit handler to avoid page refresh.
        - the event passed to the onSubmit event handler has a reference to all the form elements through event.target.elements, you can refer to them by index `event.target.elements[0].value` or id or name `event.target.elements.usernameInput.value`
        - React creates synthetic events for performance reasons and event delegation, to get to the actual event, you can inspect `event.nativeEvent`
    8. Rendering Arrays
        - adding a key when programmatically generating a list of react components is key. :)
