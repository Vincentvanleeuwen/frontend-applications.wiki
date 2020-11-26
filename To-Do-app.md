After I had created a simple calculator app, I wanted to challenge myself a little more by trying to make a to do application.
In Vue, it's good practice to only get the data from your parent component. So I started by creating a small data set and added a couple functions that are listening to the child component.
```jsx
<template>
  <section id="todo-container">
        // For each todo in items, create a todo!
        <ToDo v-for="todo in reverse(items)"
          v-bind:key="todo.id"
          v-bind:todo="todo"
          v-on:remove-todo="removeToDo"
          v-on:complete-edit="completeEdit"/>
  </section>
</template>
...
data: () => {
    return {
      items: [
        { todo: 'Eat' },
        { todo: 'Sleep' },
        { todo: 'Drink' }
      ]
    }
},
methods: {
  addToDo() {
   ...
  },
  removeToDo() {
   ...
  }
  completeEdit() {
   ...
  }
}

```


In our children component we can now use the $emit function of Vue to call for changes when an event has been fired.
For instance:

```jsx
  <section class="option-container">
      <font-awesome-icon :icon="editIcon"
                         :style="{ zIndex: 10 }"
                         @click="enableEditMode"/>
      <font-awesome-icon :icon="deleteIcon"
                         :style="{ zIndex: 10 }"
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
                         // Emit a function to parent named "remove-todo" send todo.id as an attribute.
                         @click="$emit('remove-todo', todo.id)"/>
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    </section>
```
Code: 

[To Do List View](https://github.com/Vincentvanleeuwen/frontend-applications/blob/main/src/views/ToDoList.vue)

[To Do Component](https://github.com/Vincentvanleeuwen/frontend-applications/blob/main/src/components/ToDo.vue)

Result:

![Preview To Do App](https://github.com/Vincentvanleeuwen/frontend-applications/blob/main/public/media/todo.png)