<template>
  <div class="flex items-center gap-4 border-slate-100 p-4 md:border-r last:border-r-0">
    <div class="grid h-12 w-12 place-items-center rounded-2xl bg-sky-50 text-sky-600">
      <i :class="[icon, 'text-2xl']"></i>
    </div>

    <div>
      <strong class="block">{{ title }}</strong>
      <span class="text-sm text-slate-500">{{ text }}</span>
    </div>
  </div>
</template>

<script setup>
defineProps({
  icon: String,
  title: String,
  text: String
})
</script>