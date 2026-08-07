<script setup>
import { ref, computed } from 'vue'

const TOTAL = 36

const MESSAGES = [
  { min: 0.9, text: '아직은… 괜찮아 보이는데?' },
  { min: 0.7, text: '어, 진짜로 뽑네;;' },
  { min: 0.45, text: '경조야 미안한데… 스토리는 언제 줌?' },
  { min: 0.2, text: '머리숱이 위험 신호를 보내고 있다.' },
  { min: 0.01, text: '이 정도면 스토리보다 발모가 급함.' },
  { min: 0, text: '축하합니다. 대머리 각성. 이제 쓸 시간입니다.' },
]

function makeStrands() {
  return Array.from({ length: TOTAL }, (_, i) => {
    const angle = -160 + (140 * i) / (TOTAL - 1)
    const rad = (angle * Math.PI) / 180
    return {
      id: i,
      angle,
      left: 50 + Math.cos(rad) * 34,
      top: 42 + Math.sin(rad) * 26,
      height: 24 + Math.random() * 10,
      plucked: false,
    }
  })
}

const strands = ref(makeStrands())

const remaining = computed(() => strands.value.filter((s) => !s.plucked).length)

const message = computed(() => {
  const ratio = remaining.value / TOTAL
  return MESSAGES.find((m) => ratio >= m.min)?.text ?? MESSAGES[MESSAGES.length - 1].text
})

function transformFor(strand) {
  const base = `rotate(${strand.angle + 90}deg)`
  return strand.plucked ? `${base} translateY(-90px) rotate(25deg) scale(0.5)` : base
}

function pluck(strand) {
  if (strand.plucked) return
  strand.plucked = true
}

function pullAll() {
  const left = strands.value.filter((s) => !s.plucked)
  left.forEach((strand, idx) => {
    setTimeout(() => pluck(strand), idx * 45)
  })
}

function reset() {
  strands.value = makeStrands()
}
</script>

<template>
  <div class="sheet appendix">
    <div class="tape tape-tl"></div>
    <div class="tape tape-tr"></div>

    <p class="eyebrow">부 록 · 강제 집행 장치</p>
    <h2 class="section-title" style="margin-bottom: 6px">머리카락 강제 징수기</h2>
    <p class="appendix-note">
      스토리 한 줄 안 쓸 때마다 한 올씩. 직접 눌러서 뽑아보세요. "다 뽑기"는 최후의 수단입니다.
    </p>

    <div class="hairhead-wrap">
      <svg class="hairhead" viewBox="0 0 220 220" aria-hidden="true">
        <ellipse cx="42" cy="118" rx="14" ry="20" fill="var(--skin-shadow)" />
        <ellipse cx="178" cy="118" rx="14" ry="20" fill="var(--skin-shadow)" />
        <ellipse cx="110" cy="112" rx="72" ry="78" fill="var(--skin)" stroke="var(--ink)" stroke-width="2.5" />
        <circle cx="82" cy="108" r="5" fill="var(--ink)" />
        <circle cx="138" cy="108" r="5" fill="var(--ink)" />
        <path d="M 88 142 Q 110 154 132 142" fill="none" stroke="var(--ink)" stroke-width="3" stroke-linecap="round" />
      </svg>

      <div class="hair-container">
        <div
          v-for="strand in strands"
          :key="strand.id"
          class="strand"
          :class="{ plucked: strand.plucked }"
          :style="{
            left: strand.left + '%',
            top: strand.top + '%',
            height: strand.height + 'px',
            transform: transformFor(strand),
          }"
          @click="pluck(strand)"
        ></div>
      </div>
    </div>

    <div class="hair-stats">
      <span class="hair-count">머리카락: {{ remaining }} / {{ TOTAL }}</span>
      <button class="btn-ghost" type="button" @click="pullAll">다 뽑기</button>
      <button class="btn-ghost" type="button" @click="reset">자비 (복구)</button>
    </div>
    <p class="hair-message">{{ message }}</p>
  </div>
</template>

<style scoped>
.appendix-note {
  font-size: 13px;
  color: var(--ink-soft);
  margin: -4px 0 22px;
  line-height: 1.6;
}

.hairhead-wrap {
  position: relative;
  width: 220px;
  height: 220px;
  margin: 0 auto 20px;
  user-select: none;
}
.hairhead {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}

.hair-container {
  position: absolute;
  inset: 0;
}
.strand {
  position: absolute;
  width: 5px;
  margin-left: -2.5px;
  margin-top: -30px;
  background: linear-gradient(to top, var(--hair-light), var(--hair));
  border-radius: 50% 50% 3px 3px / 65% 65% 3px 3px;
  transform-origin: 50% 100%;
  cursor: pointer;
  transition:
    transform 0.5s cubic-bezier(0.3, 0.8, 0.4, 1.4),
    opacity 0.5s ease;
}
.strand:hover {
  filter: brightness(1.25);
}
.strand.plucked {
  pointer-events: none;
  opacity: 0;
}

.hair-stats {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  flex-wrap: wrap;
  margin-bottom: 12px;
  font-size: 13px;
}
.hair-count {
  font-weight: 700;
  letter-spacing: 0.02em;
}

.btn-ghost {
  font-family: inherit;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.03em;
  background: transparent;
  color: var(--ink);
  border: 1.5px solid var(--ink);
  padding: 7px 14px;
  cursor: pointer;
  transition:
    background 0.15s ease,
    color 0.15s ease;
}
.btn-ghost:hover {
  background: var(--ink);
  color: var(--paper);
}
.btn-ghost:focus-visible {
  outline: 2px solid var(--stamp);
  outline-offset: 2px;
}

.hair-message {
  text-align: center;
  font-size: 14px;
  font-style: italic;
  color: var(--stamp-dark);
  min-height: 20px;
  margin: 4px 0 0;
}

@media (prefers-reduced-motion: reduce) {
  .strand {
    transition: opacity 0.2s ease;
  }
}
</style>
