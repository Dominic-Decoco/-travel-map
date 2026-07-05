<script setup>
import { stops, routePath, flightPath } from '../data/trip.js'

defineProps({
  visited: { type: Array, default: () => [] },
  selectedId: { type: String, default: null },
})
const emit = defineEmits(['select'])

// Декорации: горы (x, y, размер)
const mountains = [
  [120, 300, 1.3], [190, 270, 1], [255, 320, 1.5], [150, 400, 1.1],
  [230, 450, 1.4], [300, 500, 1], [95, 500, 1.2], [430, 300, 1],
  [310, 380, 1.2], [480, 470, 1.1], [545, 380, 0.9], [170, 590, 1.3],
  [280, 620, 1], [420, 615, 0.9],
]
// Деревья (x, y)
const trees = [
  [370, 200], [420, 230], [340, 250], [560, 250], [600, 300],
  [520, 540], [580, 500], [640, 460], [130, 200], [90, 240],
]
</script>

<template>
  <svg
    class="adventure-map"
    viewBox="0 0 1000 700"
    xmlns="http://www.w3.org/2000/svg"
    role="img"
    aria-label="Карта путешествия по Дагестану"
  >
    <!-- ===== Пергамент ===== -->
    <defs>
      <radialGradient id="parchment" cx="50%" cy="45%" r="75%">
        <stop offset="0%" stop-color="#f5e7c1" />
        <stop offset="70%" stop-color="#eeddb0" />
        <stop offset="100%" stop-color="#dfc38b" />
      </radialGradient>
      <linearGradient id="sea" x1="0" y1="0" x2="1" y2="0">
        <stop offset="0%" stop-color="#bcdbe2" />
        <stop offset="100%" stop-color="#8ec3d2" />
      </linearGradient>
    </defs>

    <rect x="0" y="0" width="1000" height="700" rx="14" fill="url(#parchment)" />

    <!-- ===== Каспийское море ===== -->
    <path
      d="M 688 0
         C 700 60, 672 130, 700 200
         C 728 270, 700 330, 722 400
         C 744 470, 726 540, 756 610
         C 770 645, 768 675, 775 700
         L 1000 700 L 1000 0 Z"
      fill="url(#sea)"
      stroke="#5b8fa3"
      stroke-width="3"
    />
    <!-- волны -->
    <g stroke="#6faabc" stroke-width="2.5" fill="none" stroke-linecap="round">
      <path d="M 790 120 q 12 -10 24 0 q 12 10 24 0" />
      <path d="M 850 220 q 12 -10 24 0 q 12 10 24 0" />
      <path d="M 800 330 q 12 -10 24 0 q 12 10 24 0" />
      <path d="M 880 430 q 12 -10 24 0 q 12 10 24 0" />
      <path d="M 820 540 q 12 -10 24 0 q 12 10 24 0" />
      <path d="M 900 620 q 12 -10 24 0 q 12 10 24 0" />
    </g>
    <text x="905" y="180" class="map-sea-label" transform="rotate(78 905 180)">
      КАСПИЙСКОЕ МОРЕ
    </text>
    <text x="855" y="290" font-size="34">⛵</text>
    <text x="900" y="500" font-size="26">🐟</text>
    <text x="815" y="600" font-size="22">🐬</text>
    <text x="870" y="527" class="map-caption">здесь водятся осетры!</text>

    <!-- ===== Декорации суши ===== -->
    <!-- горы -->
    <g
      v-for="([mx, my, s], i) in mountains"
      :key="'m' + i"
      :transform="`translate(${mx} ${my}) scale(${s})`"
      stroke="#7a5c33"
      stroke-width="2.5"
      stroke-linejoin="round"
      stroke-linecap="round"
    >
      <path d="M -26 0 L 0 -38 L 26 0 Z" fill="#e0cb9d" />
      <path d="M -8 -26 L 0 -38 L 8 -26 L 4 -22 L 0 -26 L -4 -22 Z" fill="#fdf6e4" stroke-width="1.5" />
    </g>
    <!-- деревья -->
    <g v-for="([tx, ty], i) in trees" :key="'t' + i" :transform="`translate(${tx} ${ty})`">
      <line x1="0" y1="0" x2="0" y2="-10" stroke="#7a5c33" stroke-width="2.5" />
      <circle cx="0" cy="-16" r="8" fill="#8aa663" stroke="#5f7a41" stroke-width="2" />
    </g>
    <!-- река Сулак: от каньона к морю -->
    <path
      d="M 452 126 C 510 150, 560 130, 600 150 C 640 172, 660 162, 694 170"
      fill="none"
      stroke="#7fb4c4"
      stroke-width="5"
      stroke-linecap="round"
      opacity="0.8"
    />
    <!-- солнце -->
    <g transform="translate(70 74)" stroke="#d9962e" stroke-width="3" stroke-linecap="round">
      <circle r="20" fill="#f4c542" />
      <g v-for="n in 8" :key="'r' + n" :transform="`rotate(${n * 45})`">
        <line x1="28" y1="0" x2="38" y2="0" />
      </g>
    </g>

    <!-- ===== Заголовок-лента ===== -->
    <g transform="translate(390 46) rotate(-1.5)">
      <rect x="-190" y="-30" width="380" height="62" rx="10" fill="#fdf3d7" stroke="#8a6a3b" stroke-width="3" />
      <text x="0" y="-2" text-anchor="middle" class="map-title">ДАГЕСТАН</text>
      <text x="0" y="24" text-anchor="middle" class="map-subtitle">карта искателей приключений · июль 2026</text>
    </g>

    <!-- ===== Компас ===== -->
    <g transform="translate(105 585)">
      <circle r="52" fill="#fdf3d7" stroke="#8a6a3b" stroke-width="3" />
      <circle r="42" fill="none" stroke="#c4a469" stroke-width="1.5" />
      <path d="M 0 -38 L 9 0 L 0 38 L -9 0 Z" fill="#b5432e" stroke="#7c2d1e" stroke-width="1.5" />
      <path d="M -38 0 L 0 9 L 38 0 L 0 -9 Z" fill="#e5d3a8" stroke="#8a6a3b" stroke-width="1.5" />
      <circle r="5" fill="#5b4327" />
      <text x="0" y="-62" text-anchor="middle" class="map-compass">С</text>
      <text x="0" y="76" text-anchor="middle" class="map-compass">Ю</text>
      <text x="68" y="6" text-anchor="middle" class="map-compass">В</text>
      <text x="-68" y="6" text-anchor="middle" class="map-compass">З</text>
    </g>

    <!-- ===== Легенда ===== -->
    <g transform="translate(505 664)">
      <path d="M 0 -6 h 52" stroke="#b5432e" stroke-width="4" stroke-dasharray="10 8" stroke-linecap="round" />
      <text x="60" y="0" class="map-caption">— наш путь</text>
      <text x="170" y="2" font-size="18">⭐</text>
      <text x="194" y="0" class="map-caption">— мы тут были!</text>
    </g>

    <!-- ===== Перелёт ===== -->
    <path :d="flightPath" fill="none" stroke="#7d8bb0" stroke-width="3" stroke-dasharray="3 10" stroke-linecap="round" />
    <g font-size="30">
      <text x="-15" y="10" transform="rotate(35)">✈️</text>
      <animateMotion :path="flightPath" dur="9s" repeatCount="indefinite" rotate="auto" />
    </g>

    <!-- ===== Маршрут ===== -->
    <path :d="routePath" fill="none" stroke="#f7ecd0" stroke-width="9" stroke-linecap="round" opacity="0.9" />
    <path :d="routePath" class="route-line" fill="none" stroke="#b5432e" stroke-width="4.5" stroke-linecap="round" />
    <g font-size="28">
      <text x="-14" y="10">🚙</text>
      <animateMotion :path="routePath" dur="16s" repeatCount="indefinite" />
    </g>

    <!-- ===== Остановки ===== -->
    <g
      v-for="stop in stops"
      :key="stop.id"
      class="stop"
      :transform="`translate(${stop.x} ${stop.y})`"
      @click="emit('select', stop.id)"
      role="button"
      tabindex="0"
      @keydown.enter="emit('select', stop.id)"
    >
      <g class="stop-body" :class="{ 'stop-body--active': stop.id === selectedId }">
        <circle class="stop-pulse" r="26" fill="none" stroke="#b5432e" stroke-width="3" />
        <circle r="26" fill="#fdf3d7" stroke="#8a6a3b" stroke-width="3.5" />
        <text y="9" text-anchor="middle" font-size="26">{{ stop.icon }}</text>
        <!-- бейдж с номером -->
        <g transform="translate(20 18)">
          <circle r="11" fill="#b5432e" stroke="#fdf3d7" stroke-width="2" />
          <text y="4.5" text-anchor="middle" font-size="13" fill="#fff" font-weight="bold">{{ stop.num }}</text>
        </g>
        <!-- звезда «мы тут были» -->
        <text v-if="visited.includes(stop.id)" x="-38" y="-22" font-size="24" class="stop-star">⭐</text>
        <!-- подпись -->
        <text :y="stop.labelDy" text-anchor="middle" class="stop-name">{{ stop.title }}</text>
        <text :y="stop.labelDy + 20" text-anchor="middle" class="stop-dates">{{ stop.dates }}</text>
      </g>
    </g>

    <!-- рамка поверх всего -->
    <rect x="8" y="8" width="984" height="684" rx="10" fill="none" stroke="#8a6a3b" stroke-width="3" />
    <rect x="16" y="16" width="968" height="668" rx="8" fill="none" stroke="#c4a469" stroke-width="1.5" />
  </svg>
</template>

<style scoped>
.adventure-map {
  display: block;
  width: 100%;
  height: 100%;
  filter: drop-shadow(0 10px 24px rgba(60, 40, 10, 0.45));
}
@media (max-width: 640px) {
  .adventure-map {
    height: auto;
  }
}

.map-title {
  font-family: 'Caveat', cursive;
  font-size: 38px;
  font-weight: 700;
  fill: #5b4327;
  letter-spacing: 6px;
}
.map-subtitle {
  font-family: 'Neucha', cursive;
  font-size: 17px;
  fill: #8a6a3b;
}
.map-sea-label {
  font-family: 'Neucha', cursive;
  font-size: 26px;
  fill: #4e7f93;
  letter-spacing: 10px;
}
.map-caption {
  font-family: 'Neucha', cursive;
  font-size: 16px;
  fill: #7a5c33;
}
.map-compass {
  font-family: 'Neucha', cursive;
  font-size: 20px;
  font-weight: bold;
  fill: #5b4327;
}

.route-line {
  stroke-dasharray: 12 10;
  animation: march 1.2s linear infinite;
}
@keyframes march {
  to { stroke-dashoffset: -22; }
}

.stop {
  cursor: pointer;
}
.stop:focus {
  outline: none;
}

.stop-body {
  transition: transform 0.2s ease;
  transform-box: fill-box;
  transform-origin: center;
}
.stop:hover .stop-body,
.stop-body--active {
  transform: scale(1.12);
}

.stop-pulse {
  animation: pulse 2s ease-out infinite;
  transform-box: fill-box;
  transform-origin: center;
}
@keyframes pulse {
  0% { transform: scale(1); opacity: 0.9; }
  100% { transform: scale(1.9); opacity: 0; }
}

.stop-name {
  font-family: 'Neucha', cursive;
  font-size: 21px;
  font-weight: bold;
  fill: #5b4327;
  paint-order: stroke;
  stroke: #f5e7c1;
  stroke-width: 5px;
  stroke-linejoin: round;
}
.stop-dates {
  font-family: 'Neucha', cursive;
  font-size: 16px;
  fill: #8a6a3b;
  paint-order: stroke;
  stroke: #f5e7c1;
  stroke-width: 4px;
  stroke-linejoin: round;
}

.stop-star {
  animation: star-pop 0.4s ease;
}
@keyframes star-pop {
  0% { transform: scale(0); }
  70% { transform: scale(1.4); }
  100% { transform: scale(1); }
}
</style>
