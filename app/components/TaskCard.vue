<script setup lang="ts">
import type { Task } from '../interfaces/Task.interface';

defineProps<{
  task: Task
}>()
</script>
<template>
  <h2>task card</h2>
  {{ task }}
</template>