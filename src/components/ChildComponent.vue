
<template>
    <div class="card p-3 mt-3 bg-light">
      <h5>Child Component (Composition API)</h5>
      <input v-model="childMsg" class="form-control mb-2" />
      <button class="btn btn-primary" @click="emitUpdate">Send to Parent</button>
    </div>
  </template>
  
  <script setup>
  import { ref } from 'vue'
  
  const props = defineProps({ msg: String })
  const emit = defineEmits(['update-msg'])
  const childMsg = ref(props.msg)
  
  function emitUpdate() {
    emit('update-msg', childMsg.value)
  }
  </script>
  