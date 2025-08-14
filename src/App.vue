<script setup>
import { watch } from 'vue';

let num = 0;

const handleClick = () => {
  num++;
  console.log('[handleClick][num]', num);
}

watch(() => num, (val) => {
  // 监听不到的
  console.log('[watch][val]', val);
})

</script>

<template>
  <div>
    <button @click="handleClick">点击</button>
  </div>
</template>

<style scoped></style>
