<template>
  <h1>Student List</h1>
  <div class="students">
    <div v-for="student in students" :key="student.id" class="student-card">
      <img :src="student.image" alt="student image" class="student-img" />
      <div class="student-info">
        <h2>{{ student.name }} {{ student.surname }}</h2>
        <p>GPA: {{ student.gpa }}</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import StudentService from '../services/StudentService'
import type { Student } from '@/types'

const students = ref<Student[]>([])

onMounted(() => {
  StudentService.getStudents()
    .then((response) => {
      students.value = response.data
    })
    .catch((error) => {
      console.error('There was an error!', error)
    })
})
</script>

<style scoped>

</style> 