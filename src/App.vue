<template>
  <div class="focus-mode">
    <header class="header">
      <h1>专注模式</h1>
    </header>

    <main class="main-content">
      <div class="timer-section">
        <div class="status" :class="statusClass">{{ statusText }}</div>
        <div class="timer" :class="{ 'timer-flash': isFlashing }">{{ formattedTime }}</div>
      </div>

      <div class="controls">
        <button class="btn btn-primary" @click="toggleTimer">
          {{ isRunning ? '暂停' : (isPaused ? '继续' : '开始专注') }}
        </button>
        <button class="btn btn-secondary" @click="resetTimer">重置</button>
      </div>
    </main>

    <section class="history-section">
      <h2>专注记录</h2>
      <ul class="history-list">
        <li v-for="(record, index) in records" :key="index" class="history-item">
          {{ record }}
        </li>
        <li v-if="records.length === 0" class="history-empty">暂无专注记录</li>
      </ul>
    </section>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

const DEFAULT_TIME = 25 * 60
const STORAGE_KEY = 'focus-mode-records'

const timeLeft = ref(DEFAULT_TIME)
const isRunning = ref(false)
const isPaused = ref(false)
const isFlashing = ref(false)
const records = ref<string[]>([])
let timerInterval: number | null = null

const formattedTime = computed(() => {
  const minutes = Math.floor(timeLeft.value / 60)
  const seconds = timeLeft.value % 60
  return `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`
})

const statusText = computed(() => {
  if (isFlashing.value) return '计时结束'
  if (isRunning.value) return '专注中'
  if (isPaused.value) return '已暂停'
  return '准备开始'
})

const statusClass = computed(() => {
  if (isFlashing.value) return 'status-finished'
  if (isRunning.value) return 'status-running'
  if (isPaused.value) return 'status-paused'
  return 'status-ready'
})

const playNotificationSound = () => {
  const audioContext = new (window.AudioContext || (window as any).webkitAudioContext)()
  const oscillator = audioContext.createOscillator()
  const gainNode = audioContext.createGain()
  
  oscillator.connect(gainNode)
  gainNode.connect(audioContext.destination)
  
  oscillator.frequency.value = 800
  oscillator.type = 'sine'
  
  gainNode.gain.setValueAtTime(0.3, audioContext.currentTime)
  gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.5)
  
  oscillator.start(audioContext.currentTime)
  oscillator.stop(audioContext.currentTime + 0.5)
}

const startFlash = () => {
  isFlashing.value = true
  let flashCount = 0
  const flashInterval = setInterval(() => {
    flashCount++
    if (flashCount >= 6) {
      clearInterval(flashInterval)
      isFlashing.value = false
    }
  }, 500)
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

const saveRecords = () => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(records.value))
}

const loadRecords = () => {
  const saved = localStorage.getItem(STORAGE_KEY)
  if (saved) {
    records.value = JSON.parse(saved)
  }
}

const toggleTimer = () => {
  if (isFlashing.value) {
    isFlashing.value = false
  }
  
  if (isRunning.value) {
    pauseTimer()
  } else {
    startTimer()
  }
}

const startTimer = () => {
  isRunning.value = true
  isPaused.value = false
  
  timerInterval = window.setInterval(() => {
    if (timeLeft.value > 0) {
      timeLeft.value--
    } else {
      finishTimer()
    }
  }, 1000)
}

const pauseTimer = () => {
  isRunning.value = false
  isPaused.value = true
  if (timerInterval) {
    clearInterval(timerInterval)
    timerInterval = null
  }
}

const resetTimer = () => {
  isRunning.value = false
  isPaused.value = false
  isFlashing.value = false
  timeLeft.value = DEFAULT_TIME
  if (timerInterval) {
    clearInterval(timerInterval)
    timerInterval = null
  }
}

const finishTimer = () => {
  isRunning.value = false
  isPaused.value = false
  if (timerInterval) {
    clearInterval(timerInterval)
    timerInterval = null
  }
  playNotificationSound()
  startFlash()
  addRecord()
}

onMounted(() => {
  loadRecords()
})

onUnmounted(() => {
  if (timerInterval) {
    clearInterval(timerInterval)
  }
})
</script>

<style scoped>
.focus-mode {
  min-height: 100vh;
  background-color: #1e1e2f;
  color: #ffffff;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 2rem;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

.header {
  margin-bottom: 3rem;
}

.header h1 {
  font-size: 2rem;
  font-weight: 300;
  letter-spacing: 0.1em;
  color: #ffffff;
}

.main-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
  margin-bottom: 3rem;
}

.timer-section {
  text-align: center;
}

.status {
  font-size: 1.2rem;
  margin-bottom: 1rem;
  padding: 0.5rem 1.5rem;
  border-radius: 20px;
  transition: all 0.3s ease;
}

.status-ready {
  background-color: #3a3a4f;
  color: #a0a0b0;
}

.status-running {
  background-color: #4caf50;
  color: #ffffff;
}

.status-paused {
  background-color: #ff9800;
  color: #ffffff;
}

.status-finished {
  background-color: #f44336;
  color: #ffffff;
  animation: pulse 0.5s ease-in-out;
}

.timer {
  font-size: 6rem;
  font-weight: 200;
  letter-spacing: 0.05em;
  color: #ffffff;
  font-variant-numeric: tabular-nums;
  transition: opacity 0.3s ease;
}

.timer-flash {
  animation: flash 0.5s ease-in-out 6;
}

@keyframes flash {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.3;
  }
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
}

.controls {
  display: flex;
  gap: 1rem;
}

.btn {
  padding: 1rem 2rem;
  font-size: 1rem;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: 500;
  min-width: 120px;
}

.btn-primary {
  background-color: #4caf50;
  color: #ffffff;
}

.btn-primary:hover {
  background-color: #45a049;
  transform: translateY(-2px);
}

.btn-secondary {
  background-color: #3a3a4f;
  color: #ffffff;
}

.btn-secondary:hover {
  background-color: #4a4a5f;
  transform: translateY(-2px);
}

.history-section {
  width: 100%;
  max-width: 500px;
}

.history-section h2 {
  font-size: 1.2rem;
  font-weight: 400;
  margin-bottom: 1rem;
  color: #a0a0b0;
  text-align: center;
}

.history-list {
  list-style: none;
  padding: 0;
  margin: 0;
  max-height: 300px;
  overflow-y: auto;
  background-color: #2a2a3f;
  border-radius: 12px;
  padding: 1rem;
}

.history-list::-webkit-scrollbar {
  width: 6px;
}

.history-list::-webkit-scrollbar-track {
  background: #2a2a3f;
  border-radius: 3px;
}

.history-list::-webkit-scrollbar-thumb {
  background: #4a4a5f;
  border-radius: 3px;
}

.history-item {
  padding: 0.75rem 1rem;
  border-bottom: 1px solid #3a3a4f;
  color: #d0d0e0;
  font-size: 0.95rem;
}

.history-item:last-child {
  border-bottom: none;
}

.history-empty {
  padding: 2rem;
  text-align: center;
  color: #6a6a7f;
  font-style: italic;
}

@media (max-width: 600px) {
  .focus-mode {
    padding: 1.5rem;
  }

  .header h1 {
    font-size: 1.5rem;
  }

  .timer {
    font-size: 4rem;
  }

  .status {
    font-size: 1rem;
  }

  .btn {
    padding: 0.875rem 1.5rem;
    font-size: 0.9rem;
    min-width: 100px;
  }

  .history-section {
    max-width: 100%;
  }
}
</style>
