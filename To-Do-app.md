After I had created a simple calculator app, I wanted to challenge myself a little more by trying to make a to do application.
In Vue, it's good practice to only get the data from your parent component. So I started by creating a little to do list to practise with and sent it to the child component.
```jsx
<template>
  <ul id="todo-container">
    // You can send your data as props to your child component. :items is what kind of name you're sending it with to your child component.
    <ToDo :items="items"/>
  </ul>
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
...
```

