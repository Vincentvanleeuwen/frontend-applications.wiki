To get used to Vue I decided to start by making a simple calculator application.

I created a state for the first and second number values.
By using computed I'm binding number one and number two to the result.
```jsx
  const useCalculator = () => {
    // Create states
    let state = reactive({
      numberOne: 0,
      numberTwo: 0,
      result: computed(() => parseInt(state.numberOne) + parseInt(state.numberTwo))
    })
    // make the states reactive
    return toRefs(state)
  }
```
In the template I'm assigning a v-model to each input field. The value of the input field is the state we have just created for it.

```jsx
  <label for="num1">
     <input type="text" v-model="numberOne" id="num1" maxlength="2"/>
  </label>
  <label for="num2">
     <input type="text" v-model="numberTwo" id="num2" maxlength="2"/>
   </label>
```

Because all this code does is add numbers with eachother, I thought it'd be a fun challenge to be able to switch from add to divide, times or minus.
I created a new select element where the user can select between each operator. To this operator I added a v-model so it checks for changes.
```jsx
     <label for="operator">
        <select name="operator" id="operator" v-model="operator">
          <option value="+">+</option>
          <option value="-">-</option>
          <option value="/">/</option>
          <option value="*">*</option>
        </select>
      </label>
```
I edited my result function so it first checks if the operator has changed, based on that it will return the result.

```jsx
const useCalculator = () => {
  // Create states
  let state = reactive({
    numberOne: 0,
    numberTwo: 0,
    operator: '+',
    result: computed(() => {
      switch(state.operator) {
        case '+':
          return parseInt(state.numberOne) + parseInt(state.numberTwo)
        case '-':
          return parseInt(state.numberOne) - parseInt(state.numberTwo)
        case '/':
          return parseInt(state.numberOne) / parseInt(state.numberTwo)
        case '*':
          return parseInt(state.numberOne) * parseInt(state.numberTwo)
      }
    })
  })
  // make the states reactive
  return toRefs(state)
}
```
