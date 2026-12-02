<script setup>
import { onMounted } from 'vue'

onMounted(async () => {
  const res = await fetch('/api/ping')
  console.log(await res.json())
})
</script>

<template>
  <HelloWorld />
</template>
