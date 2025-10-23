<!-- src/views/Grades.vue -->
<template>
    <div>
      <h2 class="mb-3 text-primary">Student Grades</h2>
      <grade-manager />
    </div>
  </template>
  
  <script>
  import GradeManager from '../components/StudentGradeTraker.vue'
  export default {
    name: 'Grades',
    components: { GradeManager }
  }
  </script>
  