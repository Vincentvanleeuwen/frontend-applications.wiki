In vue, you have access to a few different built in functions you can use that will execute on different places while creating the app. 
For instance you start by calling setup(). This function executes once the component is created. Here you can initialize your states and data. Setup() also allows your props as an argument.
There are nine more lifecycle hooks. Each lifecyclehook is usable in the setup() hook. The only difference is that you change i.e. mounted() to onMounted().
- beforeMount()
  
  This function will be executed before the component is mounted
- mounted() [Reference in this project](https://github.com/Vincentvanleeuwen/frontend-applications/blob/main/src/views/GraphView.vue#L61)
  
  This function will be executed when the component is mounted
- beforeUpdate()
  
  This function will be executed after the data has been updated, but before it has been re-rendered
- updated() [Reference in this project](https://github.com/Vincentvanleeuwen/frontend-applications/blob/main/src/components/Graph.vue#L79)
  
  This function will be executed after the re-render
- beforeUnmount()
  
  This function will be executed after the Vue instance is destroyed
- unmounted()
  
  This function will be executed after the whole instance is destroyed
- errorCaptured() [Reference in this project](https://github.com/Vincentvanleeuwen/frontend-applications/blob/main/src/App.vue#L26)
  
  This function will be executed when an error is captured from a child component

The last two hooks are new with Vue 3 and are used for debugging purposes.
- renderTracked()	
- renderTriggered()	

Source: https://learnvue.co/2020/03/how-to-use-lifecycle-hooks-in-vue3/