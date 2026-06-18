<script setup lang="ts">
import { ref, watch, nextTick, computed } from 'vue'
import { useGameStore } from '../stores/gameStore'
import gameConfig from '../config/gameConfig'
import { getTimeLabel } from '../utils/gameUtils'
import type { LogEntry } from '../stores/gameStore'

const gameStore = useGameStore()
const logContainer = ref<HTMLElement | null>(null)

const selectedCharacterId = ref<string>('all')
const selectedTypes = ref<string[]>(['action', 'event', 'system', 'story'])
const selectedDayRange = ref<string>('all')

const logTypes = [
  { value: 'action', label: '行动', icon: '🎯' },
  { value: 'event', label: '事件', icon: '📖' },
  { value: 'system', label: '系统', icon: '💻' },
  { value: 'story', label: '剧情', icon: '📝' }
]

const dayRanges = [
  { value: '1', label: '最近1天' },
  { value: '3', label: '最近3天' },
  { value: '7', label: '最近7天' },
  { value: 'all', label: '全部' }
]

const availableCharacters = computed(() => {
  const unlocked = gameStore.unlockedCharacters.map(c => {
    const config = gameConfig.characters.find(cc => cc.id === c.id)
    return { id: c.id, name: config?.name || c.id, avatar: config?.avatar || '👤' }
  })
  return [{ id: 'all', name: '全部角色', avatar: '👥' }, ...unlocked]
})

function isKeyNode(log: LogEntry): boolean {
  if (log.type === 'system') {
    if (log.message.includes('解锁新角色')) return true
    if (log.message.includes('获得新卡牌')) return true
    if (log.message.includes('获得卡牌')) return true
    if (log.message.includes('游戏开始')) return true
    if (log.message.includes('天开始了')) return true
  }
  if (log.type === 'event') return true
  if (log.message.includes('好感 +1') || log.message.includes('好感 -')) {
    const match = log.message.match(/好感\s*([+-]?\d+(?:\.\d+)?)/)
    if (match) {
      const value = parseFloat(match[1])
      if (Math.abs(value) >= 10) return true
    }
  }
  return false
}

function toggleType(type: string) {
  const index = selectedTypes.value.indexOf(type)
  if (index > -1) {
    if (selectedTypes.value.length > 1) {
      selectedTypes.value.splice(index, 1)
    }
  } else {
    selectedTypes.value.push(type)
  }
}

const filteredLogs = computed(() => {
  let result = [...gameStore.logs]

  if (selectedCharacterId.value !== 'all') {
    result = result.filter(log => log.characterId === selectedCharacterId.value)
  }

  result = result.filter(log => selectedTypes.value.includes(log.type))

  if (selectedDayRange.value !== 'all') {
    const days = parseInt(selectedDayRange.value)
    const currentDay = gameStore.day
    const minDay = currentDay - days + 1
    result = result.filter(log => log.day >= minDay)
  }

  return result
})

function getCharacterName(characterId?: string): string {
  if (!characterId) return ''
  const char = gameConfig.characters.find(c => c.id === characterId)
  return char?.name || ''
}

function getCharacterAvatar(characterId?: string): string {
  if (!characterId) return ''
  const char = gameConfig.characters.find(c => c.id === characterId)
  return char?.avatar || ''
}

function getLogTypeClass(type: string): string {
  const classes: Record<string, string> = {
    action: 'log-action',
    event: 'log-event',
    system: 'log-system',
    story: 'log-story'
  }
  return classes[type] || ''
}

function getLogTypeIcon(type: string): string {
  const icons: Record<string, string> = {
    action: '🎯',
    event: '📖',
    system: '💻',
    story: '📝'
  }
  return icons[type] || '•'
}

watch(() => gameStore.logs.length, async () => {
  await nextTick()
  if (logContainer.value) {
    logContainer.value.scrollTop = logContainer.value.scrollHeight
  }
})
</script>

<template>
  <div class="log-panel card">
    <h2 class="panel-title">
      <span class="title-icon">📜</span>
      游戏日志
    </h2>

    <div class="filter-section">
      <div class="filter-row">
        <div class="filter-label">角色</div>
        <div class="character-filter">
          <button
            v-for="char in availableCharacters"
            :key="char.id"
            class="char-filter-btn"
            :class="{ active: selectedCharacterId === char.id }"
            @click="selectedCharacterId = char.id"
            :title="char.name"
          >
            <span class="char-avatar">{{ char.avatar }}</span>
            <span class="char-name">{{ char.name }}</span>
          </button>
        </div>
      </div>

      <div class="filter-row">
        <div class="filter-label">类型</div>
        <div class="type-filter">
          <button
            v-for="t in logTypes"
            :key="t.value"
            class="type-filter-btn"
            :class="{ active: selectedTypes.includes(t.value) }"
            @click="toggleType(t.value)"
          >
            <span class="type-icon">{{ t.icon }}</span>
            <span class="type-name">{{ t.label }}</span>
          </button>
        </div>
      </div>

      <div class="filter-row">
        <div class="filter-label">天数</div>
        <div class="day-filter">
          <button
            v-for="d in dayRanges"
            :key="d.value"
            class="day-filter-btn"
            :class="{ active: selectedDayRange === d.value }"
            @click="selectedDayRange = d.value"
          >
            {{ d.label }}
          </button>
        </div>
      </div>

      <div class="filter-hint">
        <span class="hint-icon">⭐</span>
        高亮关键节点：解锁角色、获得卡牌、触发事件、好感度大幅变化
      </div>
    </div>

    <div class="log-container scrollbar-thin" ref="logContainer">
      <div
        v-for="log in filteredLogs"
        :key="log.id"
        class="log-item"
        :class="[getLogTypeClass(log.type), { 'log-keypoint': isKeyNode(log) }]"
      >
        <div v-if="isKeyNode(log)" class="keypoint-badge">
          <span class="keypoint-icon">⭐</span>
          关键
        </div>
        <div class="log-header">
          <span class="log-time">
            第{{ log.day }}天 {{ getTimeLabel(log.time) }}
          </span>
          <span v-if="log.characterId" class="log-character">
            <span class="log-char-avatar">{{ getCharacterAvatar(log.characterId) }}</span>
            {{ getCharacterName(log.characterId) }}
          </span>
        </div>
        <div class="log-content">
          <span class="log-icon">{{ getLogTypeIcon(log.type) }}</span>
          <span class="log-message">{{ log.message }}</span>
        </div>
      </div>

      <div v-if="filteredLogs.length === 0" class="empty-log">
        <div class="empty-icon">🔍</div>
        <div>暂无符合条件的日志记录</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.log-panel {
  padding: 20px;
  display: flex;
  flex-direction: column;
  height: calc(100vh - 120px);
  min-height: 400px;
}

.panel-title {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 12px;
  display: flex;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
}

.title-icon {
  font-size: 22px;
}

.filter-section {
  background: var(--bg-tertiary);
  border-radius: var(--radius-md);
  padding: 12px;
  margin-bottom: 12px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  flex-shrink: 0;
}

.filter-row {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.filter-label {
  font-size: 12px;
  font-weight: 600;
  color: var(--text-secondary);
  min-width: 36px;
}

.character-filter,
.type-filter,
.day-filter {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
}

.char-filter-btn,
.type-filter-btn,
.day-filter-btn {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 5px 10px;
  background: var(--bg-secondary);
  border: 1px solid var(--border-light);
  border-radius: var(--radius-sm);
  font-size: 12px;
  color: var(--text-secondary);
  transition: all 0.2s;
}

.char-filter-btn:hover,
.type-filter-btn:hover,
.day-filter-btn:hover {
  background: var(--accent-light);
  border-color: var(--accent-primary);
}

.char-filter-btn.active,
.type-filter-btn.active,
.day-filter-btn.active {
  background: linear-gradient(135deg, var(--accent-primary), var(--accent-secondary));
  color: white;
  border-color: transparent;
}

.char-avatar {
  font-size: 14px;
}

.char-name {
  font-size: 12px;
}

.type-icon {
  font-size: 12px;
}

.type-name {
  font-size: 12px;
}

.filter-hint {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 11px;
  color: var(--text-muted);
  padding-top: 6px;
  border-top: 1px solid var(--border-light);
}

.hint-icon {
  font-size: 12px;
}

.log-container {
  flex: 1;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding-right: 8px;
}

.log-item {
  position: relative;
  padding: 10px 12px;
  background: var(--bg-tertiary);
  border-radius: var(--radius-sm);
  border-left: 3px solid var(--border-color);
  animation: fadeIn 0.3s ease-out;
}

.log-keypoint {
  background: linear-gradient(135deg, #fef3c7 0%, #fde68a 100%);
  border-left-color: #f59e0b;
  box-shadow: 0 2px 8px rgba(245, 158, 11, 0.2);
}

[data-theme='dark'] .log-keypoint {
  background: linear-gradient(135deg, #78350f 0%, #92400e 100%);
  border-left-color: #fbbf24;
  box-shadow: 0 2px 8px rgba(251, 191, 36, 0.2);
}

.keypoint-badge {
  position: absolute;
  top: -8px;
  right: 10px;
  display: flex;
  align-items: center;
  gap: 2px;
  padding: 2px 8px;
  background: linear-gradient(135deg, #f59e0b, #d97706);
  color: white;
  font-size: 10px;
  font-weight: 600;
  border-radius: 9999px;
}

.keypoint-icon {
  font-size: 10px;
}

.log-action {
  border-left-color: #3b82f6;
}

.log-event {
  border-left-color: #8b5cf6;
  background: #faf5ff;
}

[data-theme='dark'] .log-event {
  background: #3b0764;
}

.log-system {
  border-left-color: #6b7280;
  background: #f9fafb;
}

[data-theme='dark'] .log-system {
  background: #1f2937;
}

.log-story {
  border-left-color: #f59e0b;
  background: #fffbeb;
}

[data-theme='dark'] .log-story {
  background: #451a03;
}

.log-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 4px;
}

.log-time {
  font-size: 11px;
  color: var(--text-muted);
}

.log-character {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 11px;
  font-weight: 500;
  color: var(--accent-primary);
  background: var(--accent-light);
  padding: 1px 8px;
  border-radius: 9999px;
}

.log-char-avatar {
  font-size: 12px;
}

.log-content {
  display: flex;
  gap: 6px;
  font-size: 13px;
  line-height: 1.5;
  color: var(--text-primary);
}

.log-icon {
  flex-shrink: 0;
}

.log-message {
  word-break: break-word;
}

.empty-log {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  text-align: center;
  color: var(--text-muted);
  padding: 40px 0;
  font-size: 14px;
}

.empty-icon {
  font-size: 32px;
  opacity: 0.5;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-5px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
