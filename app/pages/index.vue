<script setup lang="ts">
import type { Task, TaskDb } from "../interfaces/Task.interface"

let tasks: Task[] = []

tasks.push({
  text: "123",
  deadline: "30.11.2025"
})

tasks.push({
  text: "3213123",
  deadline: "30.11.2025"
})
tasks.push({
  text: "13123123",
  deadline: "30.11.2025"
})
</script>
<template>
  <div v-for="(t, index) in tasks" :key="index">
    <TaskCard :task="t" />
  </div>
</template>
<style scoped></style>