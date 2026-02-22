<template>
  <main class="container">
    <a-typography-title :level="3">MCP Front Test Starter</a-typography-title>
    <a-typography-paragraph>
      화면 테스트용 최소 Vue + TypeScript 환경이 준비되었습니다.
    </a-typography-paragraph>
    <a-button type="primary" @click="count += 1">
      클릭 카운트: {{ count }}
    </a-button>
  </main>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const count = ref(0);
</script>

<style scoped>
.container {
  max-width: 720px;
  margin: 60px auto;
  padding: 24px;
}
</style>
