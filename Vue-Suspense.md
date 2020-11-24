With Suspense you can switch between views while your data is being loaded.
You can use async await with Suspense and show your error handling if the data fails to be loaded

Suspense can be written like so:

```jsx
<template>
  // Prints the error in a H1 tag if there is one
  <h1 v-if="error"> {{error}}</h1>

  // If there is no error, use Suspense.
  <Suspense v-else>

    // Show the view if all data has been loaded
    <template #default>
      <router-view/>
    </template>

    // Show code that shows when loading the data.
    <template #fallback>
      <p> Loading...</p>
    </template>
  </Suspense>
</template>
<script>
  // import vue onErrorCaptured lifecycle hook to send error to the Suspense
  import { ref, onErrorCaptured } from 'vue'
  setup () {
    // Create error variable with no definition
    const err = ref(null);
  
    // Capture the error
    onErrorCaptured( e=> {

     // Set error value to new error
     error.value = e
     return true
    })

    // Return the error to the view
    return { error }
  }
</script>
```

This piece of simple code will make it really easy to implement different kind of loaders into your application.