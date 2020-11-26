I'd say my Graph.Vue component is my coolest component.
In this component I'm rendering the D3 graph, and using Vue's updated() lifecycle hook to update the D3 graph.

I fetch my data in the parent component (GraphView.Vue) and send it as a prop to Graph.vue.
```jsx
props: {
   cleanedData: {
      type: Array
   }
},
```
Because I want the graph to change once a button is clicked, I'll have to create data, and watch that data for changes before re-rendering the graph.
```jsx
   data() {
      return {
        currentColumn: 'capacity',
        currentType: 'city'
      }
   },
```

Now I can initialize the first graph on pageload. I'm setting an event listener on both inputs with name column and put create the chart.

```jsx
mounted() {
    // Create the graph container
    select('#d3-chart').attr(`viewBox`, `0, 0, ${(width + margin.left + margin.right)}, ${(height + margin.top 
        + margin.bottom)}`)
        .append('g')
        .attr('transform', `translate( ${margin.left} , ${margin.top} )`)
        .classed('graph-content', true)

    // First init of graph
    this.initiateData()

    // Eventlistener for column change
    select('body').selectAll((`input[name='column']`)).on('change', (e) => {
      e.preventDefault();
      e.currentTarget.value === 'Aantal oplaadpunten' ?
          this.currentColumn = 'chargingPointCapacity' :
          this.currentColumn = 'capacity'
    });

    // Eventlistener for type change
    select('body').selectAll((`input[name='type']`)).on('change', (e) => {
      e.preventDefault();
      e.currentTarget.value === 'Dorpen' ?
          this.currentType = 'town' :
          this.currentType = 'city'
    });
  },
```

For the updated() lifecycle hook to run it needs to see data change in the DOM. Therefore we first have to bind our data in the view. In my case I'm hiding the data, but you can also use these variables in the DOM so they don't have to be hidden.
```jsx
<!--  DOM needs to see an update in order for the graph to update-->
  <div style="display:none;">
    {{ currentColumn }}
    {{ currentType }}
  </div>

```

Now when you click on a button, the updated() function will be executed and the D3 graph will be rendered!

See: https://github.com/Vincentvanleeuwen/frontend-applications/blob/main/src/components/Graph.vue#L98