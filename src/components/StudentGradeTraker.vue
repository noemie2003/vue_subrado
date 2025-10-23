<template>
    <div class="card shadow-lg p-4 mt-4">
      <h3 class="text-center text-primary mb-4">🎓 Student Grade Tracker</h3>
  
      <!-- Add Form -->
      <form @submit.prevent="addGrade" class="row g-3 mb-4">
        <div class="col-md-4">
          <label class="form-label fw-bold">Student Name</label>
          <input
            v-model="form.name"
            class="form-control"
            placeholder="Enter student name"
            required
          />
        </div>
        <div class="col-md-4">
          <label class="form-label fw-bold">Subject</label>
          <input
            v-model="form.subject"
            class="form-control"
            placeholder="Enter subject"
            required
          />
        </div>
        <div class="col-md-4">
          <label class="form-label fw-bold">Grade</label>
          <input
            v-model.number="form.grade"
            type="number"
            min="0"
            max="100"
            class="form-control"
            placeholder="Enter grade"
            required
          />
        </div>
        <div class="col-12 text-center mt-3">
          <button type="submit" class="btn btn-success px-4">Add Grade</button>
        </div>
      </form>
  
      <!-- Grade List -->
      <div v-if="grades.length" class="table-responsive">
        <table class="table table-striped align-middle text-center">
          <thead class="table-primary">
            <tr>
              <th>Name</th>
              <th>Subject</th>
              <th>Grade</th>
              <th>Status</th>
              <th>Action</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="g in grades" :key="g.id">
              <td>{{ g.name }}</td>
              <td>{{ g.subject }}</td>
              <td>{{ g.grade }}</td>
              <td :class="{'text-success fw-bold': g.grade >= 75, 'text-danger fw-bold': g.grade < 75}">
                {{ g.grade >= 75 ? 'Passed' : 'Failed' }}
              </td>
              <td>
                <button class="btn btn-sm btn-outline-primary me-1" @click="editGrade(g)">
                  Edit
                </button>
                <button class="btn btn-sm btn-outline-danger" @click="deleteGrade(g.id)">
                  Delete
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
  
      <!-- Empty State -->
      <div v-else class="text-center text-muted py-4">
        <p>No grades yet. Please add a student record above.</p>
      </div>
  
      <!-- Edit Section -->
      <div v-if="editing" class="border p-3 rounded bg-light mt-4">
        <h5 class="text-center mb-3 text-info">✏️ Edit Grade</h5>
        <form @submit.prevent="saveEdit" class="row g-2">
          <div class="col-md-4">
            <input v-model="editForm.name" class="form-control" />
          </div>
          <div class="col-md-4">
            <input v-model="editForm.subject" class="form-control" />
          </div>
          <div class="col-md-4">
            <input v-model.number="editForm.grade" type="number" class="form-control" />
          </div>
          <div class="col-12 text-center mt-3">
            <button class="btn btn-primary me-2">Save</button>
            <button class="btn btn-secondary" type="button" @click="cancelEdit">Cancel</button>
          </div>
        </form>
      </div>
    </div>
  </template>
  
  <script setup>
  import { ref, onMounted } from 'vue'
  
  // Local Storage Key
  const STORAGE_KEY = 'grades'
  