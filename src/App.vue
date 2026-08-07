<script setup>
import UltimatumLetter from './components/UltimatumLetter.vue'
import HairPlucker from './components/HairPlucker.vue'
</script>

<template>
  <div class="board-inner">
    <div class="case-tag">SUBCULTURE PROJECT · 내부 기밀 문서 · 열람 시 즉시 반응 요망</div>
    <UltimatumLetter />
    <HairPlucker />
  </div>
</template>

<style scoped>
.board-inner {
  width: 100%;
  max-width: 720px;
}

.case-tag {
  text-align: center;
  font-size: 11px;
  letter-spacing: 0.35em;
  color: var(--ink-soft);
  text-transform: uppercase;
  margin-bottom: 18px;
  opacity: 0.8;
}
</style>
