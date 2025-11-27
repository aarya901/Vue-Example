<!-- resources/js/App.vue -->
<template>
    <div id="app">
    <h1>Hello from Vue!</h1> 
    </div>
    <button @click="increment">Count is: {{ count }}</button>
    
    <p v-if="seen">Now you see me</p>
    <a href="url">Click me</a>
</template>

<script setup>
/* export default {
  // reactive state
  data() {
    return {
      count: 0
    }
  },

  // functions that mutate state and trigger updates
  methods: {
    increment() {
      this.count++
    }
  },


  mounted() {
    console.log(`The initial count is ${this.count}.`)
  }
}
*/
import { ref, onMounted } from "vue";

const count = ref(0)
const seen = ref(1) 
const url = ref('https://vuejs.org/')


function increment() {
    count.value++
    
}

onMounted(() => {
  console.log(`The initial count is ${count.value}.`)
})

</script>

