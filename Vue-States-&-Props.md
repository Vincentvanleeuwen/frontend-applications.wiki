In Vue you have a couple ways of handling your states and your props.
The first and most simple way is to make use of vue's "ref"

By creating a variable as a ref ``` let newVar = ref(null)``` you're saying that this variable is going to be able to be referenced in the Vue template.
You can set a value to the referenced variable by saying ``` newVar.value = "newValue!"```.
To use the state in your view, you can return the variable at the end of the setup function. ``` return { newVar }```

full example:
```jsx
 <script>
   export default {
    name: 'component'
    setup() {
      let newVar = ref(null)
      functionChain()
          .then(data => newVar.value = data)
          .catch(e => console.log(e))
      return { newVar }
    }
    
   }
 </script>

 <template>
   // You can now use it in your child component!
   <ChildComponent :sendData="newVar"/>
 </template>
```

You can also go a step further and use reactive states! Reactive makes it easy for us to make many states that react to our changes.
It is written a little bit different, but it looks very much alike the simpler version from above.

```jsx
 <script>
   import { Reactive, toRefs } from 'vue'
   
   // Create a function with reactive states
   const componentStates = () => {
      let states = reactive({
         firstState: null,
         secondState: [],
         thirdState: 'defaultValue'
      })
      // Make a reference of each state
      return toRefs(states)
   }
   export default {
     setup() {
        // import the states
        let {
          firstState,
          secondState,
          thirdState
        } = componentStates()

        // Return the states so they can be used in the view
        return {
          firstState,
          secondState,
          thirdState 
        }
     }

   }
 </script>
```
