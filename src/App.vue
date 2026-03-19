<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

const DEFAULT_TIME = 25 * 60
const STORAGE_KEY = 'focus-records'

const timeLeft = ref(DEFAULT_TIME)
const isRunning = ref(false)
const isPaused = ref(false)
const isFinished = ref(false)
const records = ref<string[]>([])

let timer: number | null = null

const statusText = computed(() => {
  if (isFinished.value) return '计时结束'
  if (isPaused.value) return '已暂停'
  if (isRunning.value) return '专注中'
  return '准备开始'
})

const formattedTime = computed(() => {
  const minutes = Math.floor(timeLeft.value / 60)
  const seconds = timeLeft.value % 60
  return `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`
})

const loadRecords = () => {
  const stored = localStorage.getItem(STORAGE_KEY)
  if (stored) {
    records.value = JSON.parse(stored)
  }
}

const saveRecords = () => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(records.value))
}

const addRecord = () => {
  const now = new Date()
  const year = now.getFullYear()
  const month = String(now.getMonth() + 1).padStart(2, '0')
  const day = String(now.getDate()).padStart(2, '0')
  const hours = String(now.getHours()).padStart(2, '0')
  const minutes = String(now.getMinutes()).padStart(2, '0')
  const record = `${year}-${month}-${day} ${hours}:${minutes} 完成专注`
  records.value.unshift(record)
  if (records.value.length > 10) {
    records.value = records.value.slice(0, 10)
  }
  saveRecords()
}

const tick = () => {
  if (timeLeft.value > 0) {
    timeLeft.value--
  } else {
    stopTimer()
    isFinished.value = true
    addRecord()
  }
}

const startTimer = () => {
  if (timer) return
  isRunning.value = true
  isPaused.value = false
  isFinished.value = false
  timer = window.setInterval(tick, 1000)
}

const pauseTimer = () => {
  if (timer) {
    clearInterval(timer)
    timer = null
  }
  isPaused.value = true
  isRunning.value = false
}

const resumeTimer = () => {
  isPaused.value = false
  isRunning.value = true
  timer = window.setInterval(tick, 1000)
}

const resetTimer = () => {
  if (timer) {
    clearInterval(timer)
    timer = null
  }
  timeLeft.value = DEFAULT_TIME
  isRunning.value = false
  isPaused.value = false
  isFinished.value = false
}

const stopTimer = () => {
  if (timer) {
    clearInterval(timer)
    timer = null
  }
  isRunning.value = false
}

const handleMainButton = () => {
  if (isFinished.value) {
    resetTimer()
    return
  }
  if (isRunning.value) {
    pauseTimer()
  } else if (isPaused.value) {
    resumeTimer()
  } else {
    startTimer()
  }
}

const mainButtonText = computed(() => {
  if (isFinished.value) return '重新开始'
  if (isPaused.value) return '继续'
  if (isRunning.value) return '暂停'
  return '开始专注'
})

onMounted(() => {
  loadRecords()
})

onUnmounted(() => {
  if (timer) {
    clearInterval(timer)
  }
})
</script>

<template>
  <div class="container">
    <div class="card">
      <h1 class="title">专注模式</h1>
      
      <div class="status" :class="{ finished: isFinished }">
        {{ statusText }}
      </div>
      
      <div class="timer" :class="{ flashing: isFinished }">
        {{ formattedTime }}
      </div>
      
      <div class="controls">
        <button class="btn btn-primary" @click="handleMainButton">
          {{ mainButtonText }}
        </button>
        <button class="btn btn-secondary" @click="resetTimer">
          重置
        </button>
      </div>
    </div>
    
    <div class="records-card">
      <h2 class="records-title">历史记录</h2>
      <div class="records-list" v-if="records.length > 0">
        <div class="record-item" v-for="(record, index) in records" :key="index">
          {{ record }}
        </div>
      </div>
      <div class="no-records" v-else>
        暂无记录，开始你的第一次专注吧！
      </div>
    </div>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
  background-color: #1e1e2f;
  min-height: 100vh;
  color: #e0e0e0;
}

.container {
  max-width: 480px;
  margin: 0 auto;
  padding: 20px;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 24px;
}

.card {
  background-color: #2a2a40;
  border-radius: 16px;
  padding: 40px 32px;
  width: 100%;
  text-align: center;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
}

.title {
  font-size: 28px;
  font-weight: 600;
  color: #ffffff;
  margin-bottom: 32px;
}

.status {
  font-size: 16px;
  color: #8888aa;
  margin-bottom: 16px;
  transition: color 0.3s;
}

.status.finished {
  color: #4ade80;
}

.timer {
  font-size: 72px;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  color: #ffffff;
  margin-bottom: 40px;
  letter-spacing: 2px;
}

.timer.flashing {
  animation: flash 1s ease-in-out infinite;
}

@keyframes flash {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.3;
  }
}

.controls {
  display: flex;
  gap: 16px;
  justify-content: center;
}

.btn {
  padding: 14px 32px;
  font-size: 16px;
  font-weight: 500;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s;
  min-width: 120px;
}

.btn-primary {
  background-color: #6366f1;
  color: #ffffff;
}

.btn-primary:hover {
  background-color: #4f46e5;
  transform: translateY(-1px);
}

.btn-primary:active {
  transform: translateY(0);
}

.btn-secondary {
  background-color: #3a3a50;
  color: #e0e0e0;
}

.btn-secondary:hover {
  background-color: #4a4a60;
}

.records-card {
  background-color: #2a2a40;
  border-radius: 16px;
  padding: 24px;
  width: 100%;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
}

.records-title {
  font-size: 18px;
  font-weight: 600;
  color: #ffffff;
  margin-bottom: 16px;
}

.records-list {
  max-height: 200px;
  overflow-y: auto;
}

.record-item {
  padding: 12px 0;
  border-bottom: 1px solid #3a3a50;
  font-size: 14px;
  color: #b0b0c0;
}

.record-item:last-child {
  border-bottom: none;
}

.no-records {
  color: #666680;
  font-size: 14px;
  text-align: center;
  padding: 20px 0;
}

.records-list::-webkit-scrollbar {
  width: 6px;
}

.records-list::-webkit-scrollbar-track {
  background: #2a2a40;
  border-radius: 3px;
}

.records-list::-webkit-scrollbar-thumb {
  background: #4a4a60;
  border-radius: 3px;
}

@media (max-width: 480px) {
  .container {
    padding: 16px;
  }
  
  .card {
    padding: 32px 24px;
  }
  
  .title {
    font-size: 24px;
  }
  
  .timer {
    font-size: 56px;
  }
  
  .btn {
    padding: 12px 24px;
    font-size: 14px;
    min-width: 100px;
  }
  
  .records-card {
    padding: 20px;
  }
}
</style>
