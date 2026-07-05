<script setup>
import { ref, computed, watch } from 'vue'
import AdventureMap from './components/AdventureMap.vue'
import StopCard from './components/StopCard.vue'
import { stops } from './data/trip.js'

const STORAGE_KEY = 'dagestan-2026-visited'

const visited = ref(JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]'))
const selectedId = ref(null)

const selectedStop = computed(() => stops.find((s) => s.id === selectedId.value) || null)
const allVisited = computed(() => visited.value.length === stops.length)

watch(visited, (v) => localStorage.setItem(STORAGE_KEY, JSON.stringify(v)), { deep: true })

function toggleVisited(id) {
  if (visited.value.includes(id)) {
    visited.value = visited.value.filter((v) => v !== id)
  } else {
    visited.value = [...visited.value, id]
  }
}

// Салют, когда все места отмечены
const confetti = ['🎉', '⭐', '🎊', '🏆', '✨', '🎈', '⭐', '🎉', '✨', '🎊', '🏆', '🎈', '⭐', '✨']
</script>

<template>
  <div class="page">
    <header class="header">
      <h1 class="header-title">🧭 Наше приключение в Дагестане</h1>
      <p class="header-progress">
        <template v-if="allVisited">🏆 Все приключения пройдены! Ты — настоящий искатель приключений!</template>
        <template v-else>
          Пройдено приключений: {{ visited.length }} из {{ stops.length }}
          <span class="header-stamps">
            <span v-for="stop in stops" :key="stop.id" class="stamp" :class="{ 'stamp--done': visited.includes(stop.id) }">
              {{ stop.icon }}
            </span>
          </span>
        </template>
      </p>
    </header>

    <main class="map-wrap">
      <AdventureMap :visited="visited" :selected-id="selectedId" @select="selectedId = $event" />
    </main>

    <p class="hint">👆 Нажимай на кружки на карте, чтобы узнать, что нас ждёт!</p>

    <section class="stops-list">
      <button
        v-for="stop in stops"
        :key="stop.id"
        class="stop-chip"
        @click="selectedId = stop.id"
      >
        <span class="chip-icon">{{ stop.icon }}</span>
        <span class="chip-text">
          <strong>{{ stop.num }}. {{ stop.title }}</strong>
          <small>{{ stop.dates }}</small>
        </span>
        <span v-if="visited.includes(stop.id)" class="chip-star">⭐</span>
      </button>
    </section>

    <StopCard
      v-if="selectedStop"
      :stop="selectedStop"
      :is-visited="visited.includes(selectedStop.id)"
      @close="selectedId = null"
      @toggle-visited="toggleVisited"
    />

    <div v-if="allVisited" class="confetti" aria-hidden="true">
      <span
        v-for="(c, i) in confetti"
        :key="i"
        class="confetti-piece"
        :style="{ left: (i + 0.5) * (100 / confetti.length) + '%', animationDelay: (i % 5) * 0.4 + 's' }"
      >
        {{ c }}
      </span>
    </div>
  </div>
</template>

<style scoped>
.page {
  height: 100dvh;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 12px 16px 14px;
}

.header {
  flex: none;
  text-align: center;
  margin-bottom: 8px;
}
.header-title {
  font-family: 'Caveat', cursive;
  font-size: clamp(24px, 4.5vh, 42px);
  margin: 0;
  color: #f5e7c1;
  text-shadow: 0 3px 8px rgba(0, 0, 0, 0.5);
}
.header-progress {
  font-family: 'Neucha', cursive;
  font-size: 18px;
  color: #e5d3a8;
  margin: 4px 0 0;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  flex-wrap: wrap;
}
.header-stamps {
  display: inline-flex;
  gap: 6px;
}
.stamp {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  border-radius: 50%;
  border: 2px dashed #c4a469;
  font-size: 17px;
  opacity: 0.35;
  filter: grayscale(1);
  transition: all 0.3s ease;
}
.stamp--done {
  opacity: 1;
  filter: none;
  border-style: solid;
  background: rgba(245, 231, 193, 0.15);
}

.map-wrap {
  flex: 1 1 auto;
  min-height: 0;
  width: 100%;
  max-width: 1400px;
  display: flex;
  justify-content: center;
}

.hint {
  flex: none;
  font-family: 'Neucha', cursive;
  font-size: 17px;
  color: #c4a469;
  margin: 8px 0 0;
  text-align: center;
}

/* Кнопки-остановки: только на мобильных */
.stops-list {
  display: none;
}

/* ===== Мобильная верстка ===== */
@media (max-width: 640px) {
  .page {
    height: auto;
    min-height: 100dvh;
    overflow: visible;
    padding: 14px 10px 24px;
  }
  .header-title {
    font-size: 28px;
  }
  .header-progress {
    font-size: 16px;
  }
  .map-wrap {
    flex: none;
  }
  .hint {
    font-size: 16px;
  }

  .stops-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
    width: 100%;
    max-width: 440px;
    margin-top: 14px;
  }
  .stop-chip {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 10px 14px;
    background: #f5e7c1;
    border: 2px solid #8a6a3b;
    border-radius: 12px;
    font-family: 'Neucha', cursive;
    color: #4a3620;
    text-align: left;
    cursor: pointer;
  }
  .stop-chip:active {
    background: #eeddb0;
  }
  .chip-icon {
    font-size: 28px;
  }
  .chip-text {
    flex: 1;
    display: flex;
    flex-direction: column;
    line-height: 1.25;
  }
  .chip-text strong {
    font-size: 17px;
  }
  .chip-text small {
    font-size: 14px;
    color: #8a6a3b;
  }
  .chip-star {
    font-size: 20px;
  }
}

.confetti {
  position: fixed;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
  z-index: 5;
}
.confetti-piece {
  position: absolute;
  top: -50px;
  font-size: 30px;
  animation: fall 4s linear infinite;
}
@keyframes fall {
  to {
    transform: translateY(110vh) rotate(360deg);
  }
}
</style>
