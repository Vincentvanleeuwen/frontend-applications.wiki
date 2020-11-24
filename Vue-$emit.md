To keep a nice hierarchy you can choose to run functions from within your child components using $emit.

Lets say you have a button, and you want to fire off an event once it's clicked. The only thing is, the function is defined in the parent component.
```jsx
  // Child component
 <template>
   <button @click=" | Fire an event here!  |  "> Click me! </button>
 </template>
```
With $emit you can fire off an event that has been created in the parent component.
```jsx
      //name of $emitter
              |      //Add as many arguments as you want!
              |      | 
              v      v
   $emit('add-todo', todo.id, todo.title)
```

This will send all of the arguments to the parent component.
In the parent component you will need to add a small bit of code to help direct the child component.

```jsx
// Parent component
<template>
               //name of $emitter
                        |         //Function that's been defined in methods
                        |            |
                        v            v
 <ChildComponent v-on:add-todo="addToDo"/>
</template>
<script> 
 export default {
   methods: {
      addToDo(id, title) {
          ...
      }
   }
 }
</script>
```
