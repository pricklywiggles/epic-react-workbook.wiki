- A React Fragment is used to group a list of children without adding extra nodes to the DOM. Can be done in two ways:
```html
<React.Fragment>
  <ChildA />
  <ChildB />
  <ChildC />
</Rreact.Framgent>
```
- or with shorthand: 
```javascript
<>
  <ChildA />
  <ChildB />
  <ChildC />
</>
```
- React.Fragment must be used instead of shorthand if you require adding a key attribute (shorthand cannot have props)
