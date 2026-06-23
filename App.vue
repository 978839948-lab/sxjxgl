<template>
  <div class="app">
    <el-button type="primary" @click="dialogVisible = true">
      打开加签弹窗
    </el-button>

    <AddSignDialog
      v-model="dialogVisible"
      @confirm="handleConfirm"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import AddSignDialog from './AddSignDialog.vue'

const dialogVisible = ref(false)

const handleConfirm = (data) => {
  console.log('加签数据:', data)
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background: #f0f2f5;
}

.app {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  padding: 20px;
}
</style>
