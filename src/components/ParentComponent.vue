
<template>
    <div class="card p-3 mb-3">
      <h4>Parent Component (Options API)</h4>
      <p :class="classBox">Message from Parent: {{ message }}</p>
  
      <child-component :msg="message" @update-msg="updateMessage" />
    </div>
  </template>
  
  <script>
  import ChildComponent from './ChildComponent.vue'
  export default {
    name: 'ParentComponent',
    components: { ChildComponent },
    data() {
      return { message: 'Study hard and aim high!', important: true }
    },
    computed: {
      classBox() {
        return {
          'fw-bold': this.important,
          'text-success': this.important,
          'text-muted': !this.important,
        }
      }
    },
    methods: {
      updateMessage(newMsg) {
        this.message = newMsg
        this.important = !this.important
      }
    }
  }
  </script>
  