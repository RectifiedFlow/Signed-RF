<script setup>
// ImageNet-256 best FID vs NFE, in the style of the poster's chart:
// CFG (gray) and Signed RF (blue); solid = Euler, dashed = 2nd-order solver;
// values on the 2nd-order Signed RF points; REPA as a dotted reference line;
// the headline stat on the empty upper right of the plot.
import { computed } from 'vue'

const props = defineProps({
  height: { type: Number, default: 430 },
})

const W = 900
const PX0 = 118
const PX1 = 716
const PY0 = 44
const PY1 = computed(() => props.height - 58)
const INSET = 40

const NFES = [16, 32, 64]
const FID_LO = 1.17
const FID_HI = 2.46

const HERO = '#3250BC'
const CTX = '#8C95A8'
const INK = '#2B3445'
const MUTED = '#5A6578'
const BG = '#FDFBF7'

const SERIES = [
  { key: 'cfg-euler', vals: [2.38, 1.87, 1.73], color: CTX, dash: '', w: 1.9, hero: false },
  { key: 'cfg-2nd', vals: [1.86, 1.66, 1.67], color: CTX, dash: '8 5', w: 1.9, hero: false },
  { key: 'srf-euler', vals: [1.82, 1.51, 1.41], color: HERO, dash: '', w: 3.2, hero: true },
  { key: 'srf-2nd', vals: [1.52, 1.39, 1.36], color: HERO, dash: '10 6', w: 3.2, hero: true, valueDy: [-13, 23, 23] },
]
const REPA = 1.42

const x = i => PX0 + INSET + (i / (NFES.length - 1)) * (PX1 - PX0 - 2 * INSET)
const y = computed(() => v => PY1.value - ((v - FID_LO) / (FID_HI - FID_LO)) * (PY1.value - PY0))

const gridVals = [1.4, 1.6, 1.8, 2.0, 2.2, 2.4]

const shapes = computed(() => {
  const ys = y.value
  return SERIES.map((s) => {
    const pts = s.vals.map((v, i) => [x(i), ys(v)])
    const d = pts.map((p, k) => `${k ? 'L' : 'M'}${p[0].toFixed(1)},${p[1].toFixed(1)}`).join('')
    const dots = pts.map((p, k) => ({ cx: p[0], cy: p[1], v: s.vals[k], dy: s.valueDy ? s.valueDy[k] : null }))
    return { ...s, d, dots }
  })
})

// direct labels at the right edge: one per method
const rightLabels = computed(() => {
  const ys = y.value
  return [
    { text: 'CFG', color: MUTED, hero: false, y: ys(1.70) },
    { text: 'Signed RF', color: HERO, hero: true, y: ys(1.385) },
  ]
})

// headline stat, on the empty upper right of the plot
const stat = computed(() => {
  const right = PX1 - 6
  const top = PY0 + 4
  return { right, top, w: 236, h: 96 }
})
</script>

<template>
  <div class="ifid-wrap">
    <svg :viewBox="`0 0 ${W} ${height}`" role="img" aria-label="Best FID by NFE: CFG and Signed RF, Euler and second-order solvers">
      <!-- grid + y labels -->
      <g v-for="g in gridVals" :key="`g-${g}`">
        <line :x1="PX0" :y1="y(g)" :x2="PX1" :y2="y(g)" stroke="rgba(48,58,73,0.12)" stroke-width="1" />
        <line :x1="PX0 - 6" :y1="y(g)" :x2="PX0" :y2="y(g)" stroke="rgba(48,58,73,0.45)" stroke-width="1.1" />
        <text :x="PX0 - 12" :y="y(g) + 5" text-anchor="end" class="ifid-tick">{{ g.toFixed(1) }}</text>
      </g>
      <text :x="PX0 - 62" :y="(PY0 + PY1) / 2" class="ifid-axis" :transform="`rotate(-90 ${PX0 - 62} ${(PY0 + PY1) / 2})`" text-anchor="middle">FID ↓</text>

      <!-- axes -->
      <line :x1="PX0" :y1="PY0 - 6" :x2="PX0" :y2="PY1" stroke="rgba(48,58,73,0.45)" stroke-width="1.1" />
      <line :x1="PX0" :y1="PY1" :x2="PX1" :y2="PY1" stroke="rgba(48,58,73,0.45)" stroke-width="1.1" />
      <g v-for="(n, i) in NFES" :key="`x-${n}`">
        <line :x1="x(i)" :y1="PY1" :x2="x(i)" :y2="PY1 + 6" stroke="rgba(48,58,73,0.45)" stroke-width="1.1" />
        <text :x="x(i)" :y="PY1 + 24" text-anchor="middle" class="ifid-tick">{{ n }}</text>
      </g>
      <text :x="x(1)" :y="PY1 + 46" text-anchor="middle" class="ifid-axis">NFE</text>

      <!-- REPA reference: dotted line, key on the x-label row at the left -->
      <line :x1="PX0" :y1="y(REPA)" :x2="PX1 - 22" :y2="y(REPA)" :stroke="MUTED" stroke-width="1.3" stroke-dasharray="2 4" />
      <line :x1="PX0" :y1="PY1 + 41" :x2="PX0 + 34" :y2="PY1 + 41" :stroke="MUTED" stroke-width="1.3" stroke-dasharray="2 4" />
      <text :x="PX0 + 42" :y="PY1 + 46" class="ifid-note">REPA, 250 NFE</text>

      <!-- key: line style = solver -->
      <line :x1="PX0" :y1="PY0 - 22" :x2="PX0 + 32" :y2="PY0 - 22" :stroke="INK" stroke-width="2.2" />
      <text :x="PX0 + 40" :y="PY0 - 17" class="ifid-key">Euler</text>
      <line :x1="PX0 + 108" :y1="PY0 - 22" :x2="PX0 + 144" :y2="PY0 - 22" :stroke="INK" stroke-width="2.2" stroke-dasharray="8 5" />
      <text :x="PX0 + 152" :y="PY0 - 17" class="ifid-key">2nd-order</text>

      <!-- headline stat (drawn before the series so the lines stay on top if they ever reach it) -->
      <rect :x="stat.right - stat.w" :y="stat.top" :width="stat.w" :height="stat.h" :fill="BG" />
      <text :x="stat.right - stat.w / 2" :y="stat.top + 18" text-anchor="middle" class="ifid-stat-label">FID, 32 NFE, 2nd-order</text>
      <text :x="stat.right - stat.w / 2 - 20" :y="stat.top + 58" text-anchor="end" class="ifid-stat-old">1.66</text>
      <text :x="stat.right - stat.w / 2" :y="stat.top + 55" text-anchor="middle" class="ifid-stat-arrow">→</text>
      <text :x="stat.right - stat.w / 2 + 20" :y="stat.top + 58" text-anchor="start" class="ifid-stat-new">1.39</text>
      <text :x="stat.right - stat.w / 2 - 52" :y="stat.top + 82" text-anchor="middle" class="ifid-stat-name">CFG</text>
      <text :x="stat.right - stat.w / 2 + 54" :y="stat.top + 82" text-anchor="middle" class="ifid-stat-name ifid-stat-name-hero">Signed RF</text>

      <!-- series -->
      <g v-for="s in shapes" :key="s.key">
        <path :d="s.d" fill="none" :stroke-width="s.w" :stroke-dasharray="s.dash" stroke-linecap="round" stroke-linejoin="round" :style="{ stroke: s.color }" />
        <g v-for="(p, k) in s.dots" :key="`${s.key}-${k}`">
          <circle :cx="p.cx" :cy="p.cy" :r="s.hero ? 5 : 3.2" :fill="s.color" :stroke="BG" :stroke-width="s.hero ? 1.6 : 1.2" />
          <text v-if="p.dy !== null" :x="p.cx" :y="p.cy + p.dy" text-anchor="middle" class="ifid-val" :style="{ fill: s.color }">{{ p.v.toFixed(2) }}</text>
        </g>
      </g>

      <!-- direct labels -->
      <text v-for="lb in rightLabels" :key="`lb-${lb.text}`" :x="PX1 - 12" :y="lb.y + 5" class="ifid-label" :class="{ 'ifid-label-hero': lb.hero }" :style="{ fill: lb.color }">{{ lb.text }}</text>
    </svg>
  </div>
</template>

<style scoped>
.ifid-wrap {
  width: 100%;
}

.ifid-wrap svg {
  display: block;
  width: 100%;
  height: auto;
}

.ifid-tick {
  font-family: 'KaTeX_Main', Georgia, serif;
  font-size: 14.5px;
  fill: #5a6578;
}

.ifid-axis {
  font-family: 'KaTeX_Main', Georgia, serif;
  font-size: 16px;
  fill: #2b3445;
}

.ifid-note {
  font-family: 'KaTeX_Main', Georgia, serif;
  font-size: 14px;
  fill: #5a6578;
}

.ifid-key {
  font-family: 'KaTeX_Main', Georgia, serif;
  font-size: 14.5px;
  fill: #2b3445;
}

.ifid-val {
  font-family: 'KaTeX_Main', Georgia, serif;
  font-size: 14.5px;
  font-weight: 700;
}

.ifid-label {
  font-family: 'KaTeX_Main', Georgia, serif;
  font-size: 15px;
  font-weight: 500;
}

.ifid-label-hero {
  font-size: 16px;
  font-weight: 700;
}

.ifid-stat-label {
  font-family: 'KaTeX_Main', Georgia, serif;
  font-size: 14px;
  fill: #5a6578;
}

.ifid-stat-old {
  font-family: 'KaTeX_Main', Georgia, serif;
  font-size: 31px;
  fill: #5a6578;
}

.ifid-stat-arrow {
  font-family: 'KaTeX_Main', Georgia, serif;
  font-size: 24px;
  fill: #5a6578;
}

.ifid-stat-new {
  font-family: 'KaTeX_Main', Georgia, serif;
  font-size: 31px;
  font-weight: 700;
  fill: #3250bc;
}

.ifid-stat-name {
  font-family: 'KaTeX_Main', Georgia, serif;
  font-size: 13.5px;
  fill: #5a6578;
}

.ifid-stat-name-hero {
  font-weight: 700;
  fill: #3250bc;
}
</style>
