<!-- src/views/Home.vue -->
<template>
  <div>
    <h2 class="text-primary mb-3">Welcome to Student Grade Tracker</h2>
    <ul>
      <li>✅ Class/Object Binding</li>
      <li>✅ Form Handling</li>
      <li>✅ Emitting Events</li>
      <li>✅ Bootstrap CSS</li>
      <li>✅ Parent-Child Communication</li>
      <li>✅ Fetching From API (Motivational Quote)</li>
      <li>✅ Route Configuration</li>
      <li>✅ Composition vs Options API</li>
      <li>✅ Local Storage CRUD</li>
    </ul>

    <hr />

    <h4>Motivational Quote (from API):</h4>
    <p class="fst-italic" v-if="quote">“{{ quote }}”</p>
    <button class="btn btn-primary" @click="fetchQuote">Fetch New Quote</button>

    <hr />
    <parent-component />
  </div>
</template>

<script>
import ParentComponent from '../components/ParentComponent.vue'

export default {
  name: 'Home',
  components: { ParentComponent },
  data() {
    return { quote: '' }
  },
  methods: {
    async fetchQuote() {
      const res = await fetch('https://api.quotable.io/random')
      const data = await res.json()
      this.quote = data.content
    }
  },
  mounted() {
    this.fetchQuote()
  }
}
</script>
