In Vue you have a couple ways of handling your states and your props.
The first and most simple way is to make use of vue's "ref"

By creating a variable as a ref ```jsx let newVar = ref(null)``` you're saying that this variable is going to be able to be referenced in the Vue template.
You can set a value to the referenced variable by saying ```jsx newVar.value = "newValue!"```.
To use the state in your view, you can return the variable at the end of the setup function. ```jsx return { newVar }```