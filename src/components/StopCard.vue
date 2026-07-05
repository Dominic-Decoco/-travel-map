<script setup>
defineProps({
  stop: { type: Object, required: true },
  isVisited: { type: Boolean, default: false },
})
const emit = defineEmits(['close', 'toggle-visited'])
</script>

<template>
  <div class="card-backdrop" @click.self="emit('close')">
    <article class="card">
      <button class="card-close" @click="emit('close')" aria-label="Закрыть">✕</button>

      <header class="card-header">
        <span class="card-icon">{{ stop.icon }}</span>
        <div>
          <p class="card-dates">📅 {{ stop.dates }}</p>
          <h2 class="card-title">{{ stop.title }}</h2>
          <p class="card-subtitle">{{ stop.subtitle }}</p>
        </div>
      </header>

      <p class="card-text">{{ stop.description }}</p>

      <section class="card-tasks">
        <h3>🗺️ Задания искателя приключений</h3>
        <ul>
          <li v-for="task in stop.tasks" :key="task">{{ task }}</li>
        </ul>
      </section>

      <aside class="card-fact">
        <strong>🔍 А ты знал?</strong> {{ stop.fact }}
      </aside>

      <p v-if="stop.parentNote" class="card-parent-note">🔑 Для взрослых: {{ stop.parentNote }}</p>

      <button
        class="card-visit-btn"
        :class="{ 'card-visit-btn--done': isVisited }"
        @click="emit('toggle-visited', stop.id)"
      >
        {{ isVisited ? '⭐ Мы здесь были!' : 'Отметить: мы здесь были!' }}
      </button>
    </article>
  </div>
</template>

<style scoped>
.card-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(40, 25, 8, 0.55);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 16px;
  z-index: 10;
}

.card {
  position: relative;
  width: min(460px, 100%);
  max-height: 90vh;
  overflow-y: auto;
  background: #f5e7c1;
  border: 3px solid #8a6a3b;
  border-radius: 14px;
  box-shadow: 0 16px 40px rgba(20, 10, 0, 0.5), inset 0 0 60px rgba(196, 164, 105, 0.35);
  padding: 22px 24px;
  font-family: 'Neucha', cursive;
  color: #4a3620;
  animation: card-in 0.25s ease;
}
@keyframes card-in {
  from { transform: translateY(24px) scale(0.96); opacity: 0; }
  to { transform: none; opacity: 1; }
}

.card-close {
  position: absolute;
  top: 10px;
  right: 12px;
  border: 2px solid #8a6a3b;
  background: #fdf3d7;
  color: #5b4327;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  font-size: 16px;
  cursor: pointer;
}
.card-close:hover {
  background: #eeddb0;
}

.card-header {
  display: flex;
  gap: 14px;
  align-items: center;
  margin-bottom: 10px;
}
.card-icon {
  font-size: 46px;
  line-height: 1;
}
.card-dates {
  margin: 0;
  font-size: 15px;
  color: #8a6a3b;
}
.card-title {
  margin: 2px 0;
  font-family: 'Caveat', cursive;
  font-size: 30px;
  line-height: 1.1;
  color: #5b4327;
}
.card-subtitle {
  margin: 0;
  font-size: 17px;
  color: #b5432e;
}

.card-text {
  font-size: 17px;
  line-height: 1.45;
  margin: 10px 0;
}

.card-tasks {
  background: #fdf3d7;
  border: 2px dashed #c4a469;
  border-radius: 10px;
  padding: 10px 14px;
  margin: 12px 0;
}
.card-tasks h3 {
  margin: 0 0 6px;
  font-size: 17px;
  color: #5b4327;
}
.card-tasks ul {
  margin: 0;
  padding-left: 22px;
  font-size: 16px;
  line-height: 1.5;
}

.card-fact {
  display: block;
  background: #e9f2ee;
  border: 2px solid #9dbcae;
  border-radius: 10px;
  padding: 10px 14px;
  font-size: 15px;
  line-height: 1.4;
  color: #3d5c4e;
}

.card-parent-note {
  font-size: 13px;
  color: #8a6a3b;
  margin: 10px 0 0;
}

.card-visit-btn {
  display: block;
  width: 100%;
  margin-top: 14px;
  padding: 12px;
  font-family: 'Neucha', cursive;
  font-size: 19px;
  color: #fff;
  background: #b5432e;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: transform 0.15s ease, background 0.15s ease;
}
.card-visit-btn:hover {
  transform: scale(1.02);
}
.card-visit-btn--done {
  background: #d9962e;
}

@media (max-width: 640px) {
  .card {
    padding: 16px 16px 18px;
  }
  .card-icon {
    font-size: 38px;
  }
  .card-title {
    font-size: 26px;
  }
  .card-text {
    font-size: 16px;
  }
}
</style>
