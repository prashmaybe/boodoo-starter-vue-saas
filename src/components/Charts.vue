<script setup lang="ts">
import { ref } from 'vue';

defineProps<{
  type: 'mrr' | 'api';
}>();

const hovered = ref<number | null>(null);

const mrrData = [
  { month: 'Jul', value: 14200 },
  { month: 'Aug', value: 16800 },
  { month: 'Sep', value: 18500 },
  { month: 'Oct', value: 20900 },
  { month: 'Nov', value: 22400 },
  { month: 'Dec', value: 24850 },
];

const apiData = [
  { day: 'Mon', requests: 52000 },
  { day: 'Tue', requests: 61000 },
  { day: 'Wed', requests: 58000 },
  { day: 'Thu', requests: 72000 },
  { day: 'Fri', requests: 68500 },
  { day: 'Sat', requests: 49000 },
  { day: 'Sun', requests: 59600 },
];

const w = 480;
const h = 180;
const px = 28;
const py = 20;
const iw = w - px * 2;
const ih = h - py * 2;

const mrrPoints = mrrData.map((d, i) => ({
  ...d,
  x: px + (i / (mrrData.length - 1)) * iw,
  y: py + ih - (d.value / 28000) * ih,
}));

const linePath = mrrPoints.map((p, i) => `${i === 0 ? 'M' : 'L'} ${p.x} ${p.y}`).join(' ');
const areaPath = `${linePath} L ${mrrPoints[mrrPoints.length - 1].x} ${h - py} L ${mrrPoints[0].x} ${h - py} Z`;

const barW = 32;
const step = (w - 40) / apiData.length;
const apiBars = apiData.map((d, i) => {
  const bh = (d.requests / 80000) * ih;
  return {
    ...d,
    x: 20 + i * step + (step - barW) / 2,
    y: py + ih - bh,
    bh,
  };
});
</script>

<template>
  <div class="w-100">
    <svg v-if="type === 'mrr'" :viewBox="`0 0 ${w} ${h}`" class="w-100" style="height: 200px; overflow: visible" role="img" aria-label="MRR Growth Chart">
      <defs>
        <linearGradient id="vueMrrGrad" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#6366f1" stop-opacity="0.35" />
          <stop offset="100%" stop-color="#6366f1" stop-opacity="0.02" />
        </linearGradient>
      </defs>
      <path :d="areaPath" fill="url(#vueMrrGrad)" />
      <path :d="linePath" fill="none" stroke="#6366f1" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" />
      <g v-for="(p, i) in mrrPoints" :key="p.month" style="cursor: pointer" @mouseenter="hovered = i" @mouseleave="hovered = null">
        <circle :cx="p.x" :cy="p.y" :r="hovered === i ? 6 : 4" fill="#6366f1" stroke="#ffffff" stroke-width="2" />
        <text :x="p.x" :y="h - 2" text-anchor="middle" font-size="11" fill="currentColor" opacity="0.7">{{ p.month }}</text>
        <g v-if="hovered === i">
          <rect :x="p.x - 32" :y="p.y - 30" width="64" height="22" rx="4" fill="#0f172a" />
          <text :x="p.x" :y="p.y - 15" text-anchor="middle" font-size="11" fill="#ffffff" font-weight="600">${{ p.value.toLocaleString() }}</text>
        </g>
      </g>
    </svg>

    <svg v-else :viewBox="`0 0 ${w} ${h}`" class="w-100" style="height: 200px; overflow: visible" role="img" aria-label="API Requests Bar Chart">
      <g v-for="(b, i) in apiBars" :key="b.day" style="cursor: pointer" @mouseenter="hovered = i" @mouseleave="hovered = null">
        <rect :x="b.x" :y="b.y" :width="barW" :height="b.bh" rx="6" :fill="hovered === i ? '#4f46e5' : '#818cf8'" />
        <text :x="b.x + barW / 2" :y="h - 2" text-anchor="middle" font-size="11" fill="currentColor" opacity="0.7">{{ b.day }}</text>
        <text v-if="hovered === i" :x="b.x + barW / 2" :y="b.y - 6" text-anchor="middle" font-size="11" fill="currentColor" font-weight="600">
          {{ (b.requests / 1000).toFixed(1) }}k
        </text>
      </g>
    </svg>
  </div>
</template>
