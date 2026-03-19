<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

type TimerStatus = 'idle' | 'running' | 'paused' | 'finished'

const FOCUS_DURATION = 25 * 60 // 25分钟，单位秒
const STORAGE_KEY = 'focus-mode-records'

const remainingTime = ref(FOCUS_DURATION)
const status = ref<TimerStatus>('idle')
const records = ref<string[]>([])

let intervalId: number | null = null
let audioContext: AudioContext | null = null

const formatTime = (seconds: number): string => {
  const mins = Math.floor(seconds / 60)
  const secs = seconds % 60
  return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`
}

const getStatusText = (): string => {
  switch (status.value) {
    case 'idle':
      return '准备开始'
    case 'running':
      return '专注中'
    case 'paused':
      return '已暂停'
    case 'finished':
      return '计时结束'
    default:
      return ''
  }
}

const getButtonText = (): string => {
  switch (status.value) {
    case 'idle':
      return '开始专注'
    case 'running':
      return '暂停'
    case 'paused':
      return '继续'
    case 'finished':
      return '开始专注'
    default:
      return ''
  }
}

const playAlertSound = () => {
  try {
    if (!audioContext) {
      audioContext = new (window.AudioContext || (window as any).webkitAudioContext)()
    }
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
  } catch (e) {
    console.log('音频播放失败')
  }
}

const saveRecord = () => {
  const now = new Date()
  const year = now.getFullYear()
  const month = (now.getMonth() + 1).toString().padStart(2, '0')
  const day = now.getDate().toString().padStart(2, '0')
  const hours = now.getHours().toString().padStart(2, '0')
  const minutes = now.getMinutes().toString().padStart(2, '0')
  
  const record = `${year}-${month}-${day} ${hours}:${minutes} 完成专注`
  records.value.unshift(record)
  
  if (records.value.length > 10) {
    records.value = records.value.slice(0, 10)
  }
  
  localStorage.setItem(STORAGE_KEY, JSON.stringify(records.value))
}

const startTimer = () => {
  if (status.value === 'finished') {
    remainingTime.value = FOCUS_DURATION
  }
  
  status.value = 'running'
  
  intervalId = window.setInterval(() => {
    remainingTime.value--
    
    if (remainingTime.value <= 0) {
      stopTimer()
      status.value = 'finished'
      playAlertSound()
      saveRecord()
    }
  }, 1000)
}

const pauseTimer = () => {
  stopTimer()
  status.value = 'paused'
}

const stopTimer = () => {
  if (intervalId) {
    clearInterval(intervalId)
    intervalId = null
  }
}

const resetTimer = () => {
  stopTimer()
  remainingTime.value = FOCUS_DURATION
  status.value = 'idle'
}

const handleToggle = () => {
  if (status.value === 'running') {
    pauseTimer()
  } else {
    startTimer()
  }
}

const loadRecords = () => {
  const stored = localStorage.getItem(STORAGE_KEY)
  if (stored) {
    try {
      records.value = JSON.parse(stored)
    } catch (e) {
      records.value = []
    }
  }
}

onMounted(() => {
  loadRecords()
})

onUnmounted(() => {
  stopTimer()
})
</script>

<template>
  <div class="container">
    <header class="header">
      <h1 class="title">专注模式</h1>
    </header>
    
    <main class="main">
      <div class="timer-card">
        <div class="status" :class="{ finished: status === 'finished' }">
          {{ getStatusText() }}
        </div>
        <div class="timer" :class="{ blink: status === 'finished' }">
          {{ formatTime(remainingTime) }}
        </div>
        <div class="controls">
          <button class="btn btn-primary" @click="handleToggle">
            {{ getButtonText() }}
          </button>
          <button class="btn btn-secondary" @click="resetTimer">
            重置
          </button>
        </div>
      </div>
      
      <div class="records-section">
        <h2 class="records-title">历史记录</h2>
        <div class="records-list">
          <div v-if="records.length === 0" class="empty-record">
            暂无专注记录
          </div>
          <div v-else v-for="(record, index) in records" :key="index" class="record-item">
            {{ record }}
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<style scoped>
.container {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.header {
  text-align: center;
  padding: 20px 0;
}

.title {
  font-size: 1.8rem;
  font-weight: 600;
  color: #ffffff;
}

.main {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.timer-card {
  background-color: #2a2a3e;
  border-radius: 16px;
  padding: 40px 20px;
  text-align: center;
}

.status {
  font-size: 1.2rem;
  color: #a0a0b0;
  margin-bottom: 20px;
}

.status.finished {
  color: #4ade80;
}

.timer {
  font-size: 5rem;
  font-weight: 300;
  color: #ffffff;
  font-variant-numeric: tabular-nums;
  letter-spacing: 2px;
  margin-bottom: 40px;
}

.timer.blink {
  animation: blink 1s ease-in-out infinite;
}

@keyframes blink {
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
  flex-wrap: wrap;
}

.btn {
  padding: 14px 32px;
  font-size: 1rem;
  font-weight: 500;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s ease;
  min-width: 120px;
}

.btn:hover {
  transform: translateY(-2px);
}

.btn:active {
  transform: translateY(0);
}

.btn-primary {
  background-color: #6366f1;
  color: #ffffff;
}

.btn-primary:hover {
  background-color: #4f46e5;
}

.btn-secondary {
  background-color: #3f3f5a;
  color: #ffffff;
}

.btn-secondary:hover {
  background-color: #4f4f6a;
}

.records-section {
  background-color: #2a2a3e;
  border-radius: 16px;
  padding: 24px;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.records-title {
  font-size: 1.1rem;
  color: #a0a0b0;
  margin-bottom: 16px;
  font-weight: 500;
}

.records-list {
  flex: 1;
  overflow-y: auto;
  max-height: 240px;
}

.empty-record {
  color: #6b6b80;
  text-align: center;
  padding: 20px;
  font-size: 0.95rem;
}

.record-item {
  padding: 12px 16px;
  background-color: #35354a;
  border-radius: 8px;
  margin-bottom: 8px;
  color: #c0c0d0;
  font-size: 0.9rem;
}

.record-item:last-child {
  margin-bottom: 0;
}

@media (max-width: 480px) {
  .container {
    padding: 16px;
  }
  
  .title {
    font-size: 1.5rem;
  }
  
  .timer-card {
    padding: 30px 16px;
  }
  
  .timer {
    font-size: 3.5rem;
  }
  
  .btn {
    padding: 12px 24px;
    font-size: 0.95rem;
    min-width: 100px;
  }
  
  .records-section {
    padding: 20px 16px;
  }
}
</style>
