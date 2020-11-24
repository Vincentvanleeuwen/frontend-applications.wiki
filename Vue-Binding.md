**v-bind**

You can use v-bind to change values in the dom.
For instance you can use v-bind:checked on a checkbox to change the value of checked being true or false.
```jsx
 <template>

   // todo.completed returns true or false
   <input type="checkbox" v-bind:checked="todo.completed" />
 </template>
``` 

**v-model**

v-model is used to bind the value of the element with a state within the element it's placed on. You can use it on an input to bind the value to a state you have created.
```jsx
 <template> 
   <!-- use the toDoText state as v-model value-->
   <input type="text" v-model="toDoText"
 </template>
 <script>
   const useToDoStates = () => {
     // Create states
     let state = reactive({
       toDoText: null
     })
     // make the states reactive
     return toRefs(state)
   }
   export default {
     setup() {
       let { toDoText } = useToDoStates()
       return { toDoText }
     }
   }
 </script>
```

**:prop**
You can give a prop to your child component by using the :prop directive. This is useful when you want to pass data from the parent to the child.
```jsx
  // Parent component
  <template> 
    <ChildComponent :newProp="thisArray"/>
  </template>
  <script>
    export default {
      name: 'Parent',
      
      setup() {
         let thisArray = ref([])

         // set the array data
         getArray().then(data => thisArray.value = data)

         // Return it to the view
         return { thisArray } 
      }
    }
  </script>
  // Child component
  <script>
    export default {
      name: 'Child',
      // Easy way
      props: ['newProp'],
      // Safe way
      props: {
        newProp: {
          type: Array
        }
      }
      setup(props) {
         console.log(props.newProp) // Your array is now here!
      }
    }
  </script>
```

**@**

@ is just a shorthand for v-on. with v-on you can add event listeners to your elements. You can simply do this by using @ + a method, i.e. @click.
```jsx
  <template>
    <button @click="myFunction" />
  </template>
```

You can create a method named myFunction() and every time the button is clicked, the function will be executed.