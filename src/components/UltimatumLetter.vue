<script setup>
const demands = [
  "1화 스토리 초안 — 씬 구성 + 핵심 대사 포함해서 제출할 것",
  "주요 캐릭터 소개 문서 (성격 / 관계도 / 말투 예시) 첨부할 것",
  '"이따가 쓸게", "곧 보낼게"과 같은 발언은 이 문서를 읽는 순간부로 영구 폐기할 것',
];

const escalation = [
  {
    stage: "1단계",
    text: '대화가 전부 "웅나"로 도배된다.',
  },
  {
    stage: "2단계",
    text: '내가 대신 스토리를 쓰기 시작한다. 여주인공 이름 1순위 후보는 "김시발".',
  },
  { stage: "3단계", text: "웅나 와따" },
  {
    stage: "4단계",
    text: "경조가 애정을 담아 만든 최애 캐릭터가 몹으로 강등되어 1화 3분 만에 퇴장한다.",
  },
];

const caseFile = [
  ["사건번호", "SC-2026-004"],
  ["피의자", "정경조"],
  ["혐의", '스토리 미제출, "곧 씀" 발언 반복, 마감 회피'],
  ["공범", "없음 (단독 범행으로 추정)"],
  ["위험도", "★★★★★"],
];
</script>

<template>
  <div class="sheet">
    <div class="pushpin"></div>
    <div class="tape tape-tl"></div>
    <div class="tape tape-tr"></div>

    <div class="stamp">
      <div class="stamp-text">최후<br />통첩</div>
    </div>

    <p class="eyebrow">지 명 수 배 · WANTED</p>
    <h1 class="headline">스토리<br />내놔라</h1>
    <div class="target-name">정경조</div>
    <p class="subline">— 프로젝트 스토리, 잠적 2달차 —</p>

    <div class="case-file">
      <dl>
        <template v-for="[label, value] in caseFile" :key="label">
          <dt>{{ label }}</dt>
          <dd>{{ value }}</dd>
        </template>
      </dl>
    </div>

    <h2 class="section-title">요구사항</h2>
    <ol class="demands">
      <li v-for="item in demands" :key="item">{{ item }}</li>
    </ol>

    <h2 class="section-title">불응 시 집행 절차</h2>
    <ul class="escalation">
      <li v-for="step in escalation" :key="step.stage">
        <span class="stage">{{ step.stage }}</span>
        <span>{{ step.text }}</span>
      </li>
    </ul>

    <div class="deadline-box">
      <div class="label">협상 마감 시한</div>
      <div class="value">지금 당장, 안 늦었을 때</div>
    </div>

    <hr class="rule" />

    <div class="signoff">
      <div class="from">
        <strong>발신: 정경조</strong>
      </div>
      <div class="seal">팀<br />직인</div>
    </div>

    <p class="disclaimer">본 문서의 100%는 진심임. 그래서 빨리 내놔요라</p>
  </div>
</template>

<style scoped>
.demands {
  margin: 0 0 30px;
  padding: 0;
  list-style: none;
  counter-reset: demand;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.demands li {
  counter-increment: demand;
  display: flex;
  gap: 12px;
  font-size: 15px;
  line-height: 1.55;
  align-items: flex-start;
}
.demands li::before {
  content: counter(demand);
  flex: none;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: var(--stamp);
  color: var(--paper);
  font-family: "Arial Black", sans-serif;
  font-size: 12px;
  font-weight: 900;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-top: 1px;
}

.escalation {
  margin: 0 0 32px;
  padding: 0;
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.escalation li {
  display: grid;
  grid-template-columns: 66px 1fr;
  gap: 12px;
  font-size: 14px;
  line-height: 1.6;
  align-items: baseline;
  border-left: 3px solid var(--stamp);
  padding-left: 12px;
}
.escalation .stage {
  font-family: "Arial Black", sans-serif;
  font-size: 11px;
  letter-spacing: 0.06em;
  color: var(--stamp-dark);
  font-weight: 900;
  white-space: nowrap;
}

.deadline-box {
  background: var(--ink);
  color: var(--paper);
  padding: 18px 20px;
  margin-bottom: 8px;
  transform: rotate(0.4deg);
  box-shadow: 4px 4px 0 rgba(0, 0, 0, 0.12);
}
.deadline-box .label {
  font-size: 11px;
  letter-spacing: 0.25em;
  opacity: 0.7;
  margin-bottom: 6px;
}
.deadline-box .value {
  font-family: "Arial Black", "Noto Sans KR", sans-serif;
  font-size: 24px;
  font-weight: 900;
}
</style>
