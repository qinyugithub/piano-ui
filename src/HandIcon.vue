<script setup lang="ts">
withDefaults(defineProps<{ size?: number }>(), { size: 24 })
</script>

<template>
  <svg
    :width="size"
    :height="size"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="1.25"
    stroke-linecap="round"
    stroke-linejoin="round"
    aria-hidden="true"
  >
    <path d="M7.4 11.2V7.3a1.1 1.1 0 0 1 2.2 0v3.1-5a1.1 1.1 0 0 1 2.2 0v4.7-3.8a1.1 1.1 0 0 1 2.2 0v4-2.6a1.1 1.1 0 0 1 2.2 0v4.7l1.1-1.1a1.25 1.25 0 0 1 1.8 1.7l-3.4 4.4a4.5 4.5 0 0 1-3.6 1.8H9.7a4.5 4.5 0 0 1-4.1-2.7l-1.2-2.8a1.4 1.4 0 0 1 2.4-1.4l.6.9Z" />
  </svg>
</template>
