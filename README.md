<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>대피소 식량 맞춤 추천</title>

<!-- ===================== 1. CSS: 화면 모양 ===================== -->
<style>
  :root {
    --bg: #EDF1EA;
    --card: #FFFFFF;
    --ink: #1E2B23;
    --muted: #5B6B61;
    --line: #CBD6CC;
    --leaf: #2E7A4D;
    --leaf-soft: #DDEBDF;
    --amber: #A86508;
    --warn: #A33A2B;
    color-scheme: light;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #141A16;
      --card: #1D2620;
      --ink: #E6EEE8;
      --muted: #9DB0A3;
      --line: #33423A;
      --leaf: #6CC48D;
      --leaf-soft: #243A2D;
      --amber: #E0A64A;
      --warn: #F0907F;
      color-scheme: dark;
    }
  }

  * { box-sizing: border-box; }
  body {
    margin: 0;
    background: var(--bg);
    color: var(--ink);
    font-family: "Noto Sans KR", "Apple SD Gothic Neo", "Malgun Gothic", sans-serif;
    line-height: 1.6;
  }
  main { max-width: 560px; margin: 0 auto; padding: 28px 18px 60px; }
  h1 { font-size: 1.7rem; line-height: 1.25; margin: 0 0 12px; padding-bottom: 10px; border-bottom: 1px solid var(--ink); }
  h2 { font-size: 1.1rem; margin: 0 0 14px; padding-bottom: 8px; border-bottom: 1px solid var(--ink); }
  p { margin: 0; }
  .intro { color: var(--muted); margin-bottom: 24px; }
  .block { margin-bottom: 22px; }
  .hint { color: var(--muted); font-size: .88rem; margin-bottom: 10px; }

  /* 이름 입력 */
  input[type="text"] {
    width: 100%; font: inherit; font-size: 1.05rem;
    padding: 12px 14px; border-radius: 10px;
    border: 1.5px solid var(--line); background: var(--card); color: var(--ink);
  }
  input[type="text"]:focus-visible { outline: 3px solid var(--amber); outline-offset: 2px; }

  /* 코드 카드 */
  .codecard { background: var(--card); border: 1.5px solid var(--line); border-radius: 12px; padding: 16px; margin-bottom: 22px; text-align: center; }
  .code {
    font-family: ui-monospace, "SF Mono", Menlo, Consolas, monospace;
    font-size: 2.1rem; font-weight: 700; letter-spacing: .12em;
    color: var(--leaf); margin: 4px 0 8px;
  }
  .whobar { display: flex; justify-content: space-between; gap: 8px; font-size: .9rem; color: var(--muted); margin: -2px 0 18px; }
  .whobar b { color: var(--ink); }

  /* 선택 버튼(칩) */
  .choices { display: flex; flex-wrap: wrap; gap: 8px; }
  .chip { position: relative; }
  .chip input { position: absolute; opacity: 0; inset: 0; cursor: pointer; }
  .chip span {
    display: flex; flex-direction: column;
    padding: 10px 16px; min-width: 84px;
    border: 1.5px solid var(--line); border-radius: 10px;
    background: var(--card); font-weight: 600;
  }
  .chip small { font-weight: 400; color: var(--muted); font-size: .78rem; }
  .chip input:checked + span {
    border-color: var(--leaf); background: var(--leaf-soft);
    box-shadow: inset 0 0 0 1px var(--leaf);
  }
  .chip input:focus-visible + span { outline: 3px solid var(--amber); outline-offset: 2px; }

  button { font: inherit; font-weight: 700; cursor: pointer; padding: 14px 20px; border-radius: 10px; border: 0; }
  .primary { width: 100%; background: var(--leaf); color: #fff; }
  .primary:disabled { background: var(--line); color: var(--muted); cursor: not-allowed; }
  .ghost { background: transparent; color: var(--leaf); border: 1.5px solid var(--leaf); width: 100%; margin-top: 12px; }
  button:focus-visible { outline: 3px solid var(--amber); outline-offset: 2px; }
  @media (prefers-color-scheme: light) { .primary { color: #fff; } }
  @media (prefers-color-scheme: dark) { .primary:not(:disabled) { color: #0E1F15; } }

  /* 추천 작물 화면 */
  .summary { background: var(--card); border: 1.5px solid var(--line); border-radius: 12px; padding: 16px; margin-bottom: 20px; }
  .summary .who { font-size: 1.15rem; font-weight: 700; margin-bottom: 6px; }
  .summary .part { border-top: 1px solid var(--line); margin-top: 12px; padding-top: 10px; }
  .summary .part:first-of-type { border-top: 0; margin-top: 4px; padding-top: 0; }
  .summary .ptitle { font-weight: 700; color: var(--leaf); }
  .summary dl { margin: 8px 0 0; }
  .summary dt { font-size: .82rem; color: var(--muted); margin-top: 8px; }
  .summary dd { margin: 0; }
  .removed { color: var(--amber); font-size: .9rem; margin-bottom: 14px; }

  .plants { list-style: none; margin: 0; padding: 0; display: grid; gap: 10px; }
  .plant { display: flex; gap: 12px; background: var(--card); border: 1.5px solid var(--line); border-radius: 12px; padding: 14px; }
  .plant:first-child { border-color: var(--leaf); }
  .rank { font-size: 1.4rem; font-weight: 700; color: var(--leaf); min-width: 1.6rem; text-align: center; }
  .plant-body { flex: 1; }
  .plant-top { display: flex; justify-content: space-between; align-items: baseline; gap: 8px; }
  .plant-top strong { font-size: 1.1rem; }
  .score { color: var(--amber); font-weight: 700; white-space: nowrap; }
  .bar { height: 7px; background: var(--leaf-soft); border-radius: 4px; margin: 6px 0 8px; overflow: hidden; }
  .bar i { display: block; height: 100%; background: var(--leaf); }
  .tags { display: flex; flex-wrap: wrap; gap: 6px; }
  .tags span { font-size: .8rem; color: var(--muted); border: 1px solid var(--line); border-radius: 6px; padding: 1px 8px; }
  .tags span.match { color: var(--leaf); border-color: var(--leaf); font-weight: 700; }
  .empty { background: var(--card); border: 1.5px dashed var(--line); border-radius: 12px; padding: 18px; color: var(--muted); }

  /* 배분 결과 화면 */
  .order { background: var(--card); border: 1.5px solid var(--line); border-radius: 12px; padding: 18px; margin-bottom: 14px; text-align: center; }
  .order .big { font-size: 2.2rem; font-weight: 700; color: var(--leaf); line-height: 1.2; }
  .order .big small { font-size: 1rem; color: var(--muted); font-weight: 400; }
  .order .why { color: var(--muted); font-size: .88rem; margin-top: 6px; }
  .status { border-radius: 12px; padding: 14px 16px; margin-bottom: 18px; border: 1.5px solid var(--leaf); background: var(--leaf-soft); }
  .status.partial { border-color: var(--amber); background: transparent; }
  .status.none { border-color: var(--warn); background: transparent; }
  .status strong { display: block; font-size: 1.1rem; }
  .status.partial strong { color: var(--amber); }
  .status.none strong { color: var(--warn); }
  .status p { font-size: .9rem; margin-top: 4px; }
  .table { display: grid; gap: 0; background: var(--card); border: 1.5px solid var(--line); border-radius: 12px; overflow: hidden; margin-bottom: 18px; }
  .row { display: grid; grid-template-columns: 1.3fr 1fr 1fr; gap: 8px; padding: 10px 14px; border-top: 1px solid var(--line); align-items: center; }
  .row:first-child { border-top: 0; }
  .row.head { font-size: .8rem; color: var(--muted); background: var(--leaf-soft); }
  .row .num { text-align: right; }
  .row .got { color: var(--leaf); font-weight: 700; }
  .stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-bottom: 8px; }
  .stat { background: var(--card); border: 1.5px solid var(--line); border-radius: 10px; padding: 10px; text-align: center; }
  .stat b { display: block; font-size: 1.3rem; }
  .stat span { font-size: .78rem; color: var(--muted); }
  .note { color: var(--muted); font-size: .82rem; margin-top: 10px; }

  [hidden] { display: none !important; }
</style>
</head>

<!-- ===================== 2. HTML: 화면 뼈대 ===================== -->
<body>
<main>
  <header>
    <h1>내게 맞는 대피소 식량</h1>
    <p class="intro">연령대, 건강 상태, 알레르기에 맞는 작물을 우선순위대로 보여주겠습니다. 자신에게 맞는 작물을 선택받으세요!</p>
  </header>

  <div class="whobar" id="whoBar" hidden>
    <span id="whoName"></span>
    <span id="whoCode"></span>
  </div>

  <!-- 화면 1: 이름 입력 + 코드 받기 -->
  <section class="screen" id="screenStart">
    <div class="block">
      <h2>이름</h2>
      <input type="text" id="nameInput" maxlength="12" placeholder="이름을 입력하세요" autocomplete="off">
    </div>
    <div class="codecard">
      <p class="hint">내 대피자 코드</p>
      <div class="code" id="codeText"></div>
      <p class="hint">이 코드로 자신의 배분 순서를 확인합니다.</p>
    </div>
    <button class="primary" id="startBtn" disabled>시작하기</button>
  </section>

  <!-- 화면 2: 사전 조사 -->
  <section class="screen" id="screenSurvey" hidden>
    <div class="block">
      <h2>연령대</h2>
      <div class="choices" id="ageBox"></div>
    </div>
    <div class="block">
      <h2>건강 상태</h2>
      <p class="hint">해당하는 항목을 모두 고르세요. 해당 없으면 '없음'을 고르세요.</p>
      <div class="choices" id="condBox"></div>
    </div>
    <div class="block">
      <h2>알레르기</h2>
      <p class="hint">해당하는 항목을 모두 고르세요. 고른 식품이 들어간 작물은 결과에서 빠집니다.</p>
      <div class="choices" id="allergyBox"></div>
    </div>
    <button class="primary" id="goBtn" disabled>결과 보기</button>
  </section>

  <!-- 화면 3: 추천 작물 -->
  <section class="screen" id="screenCrops" hidden>
    <div class="summary" id="summaryBox"></div>
    <p class="removed" id="removedBox" hidden></p>
    <h2>우선 배분할 작물</h2>
    <p class="hint">점수가 높을수록 먼저 배분합니다.</p>
    <ol class="plants" id="plantList"></ol>
    <button class="primary" id="nextBtn" style="margin-top:18px">내 배분 순서 확인하기</button>
    <button class="ghost" id="editBtn">입력 다시 하기</button>
  </section>

  <!-- 화면 4: 배분 순서와 배분량 -->
  <section class="screen" id="screenAlloc" hidden>
    <div id="allocBox"></div>
    <button class="ghost" id="backBtn">추천 작물 다시 보기</button>
    <button class="ghost" id="resetBtn">새 대피자로 시작하기</button>
  </section>
</main>

<!-- ===================== 3. JavaScript: 프로그램 동작 ===================== -->
<script>
/* ===== A. 데이터 ===== */

const AGES = [
  { id: "child",  label: "어린이~청소년", sub: "0~19세" },
  { id: "adult",  label: "성인",   sub: "20~59세" },
  { id: "senior", label: "노인",   sub: "60세 이상" },
];

const CONDITIONS = [
  { id: "none",          label: "없음" },
  { id: "diabetes",      label: "당뇨" },
  { id: "malnutrition",  label: "영양실조" },
  { id: "dehydration",   label: "탈수" },
];

const ALLERGIES = [
  { id: "none",    label: "없음",   sub: "",          plants: [] },
  { id: "bean",    label: "콩류",   sub: "콩, 완두콩", plants: ["콩", "완두콩"] },
  { id: "peanut",  label: "땅콩",   sub: "",          plants: ["땅콩"] },
  { id: "sesame",  label: "참깨",   sub: "",          plants: ["참깨"] },
  { id: "tomato",  label: "토마토", sub: "방울토마토", plants: ["방울토마토"] },
];

// score는 센서 총점 (지금은 예시 값)
const PLANTS = {
  "감자":       { score: 72, nutrients: ["탄수화물", "비타민C", "칼륨"] },
  "고구마":     { score: 92, nutrients: ["탄수화물", "베타카로틴", "식이섬유"] },
  "당근":       { score: 91, nutrients: ["베타카로틴", "식이섬유"] },
  "콩":         { score: 88, nutrients: ["단백질", "철분", "마그네슘"] },
  "완두콩":     { score: 77, nutrients: ["단백질", "탄수화물", "식이섬유"] },
  "땅콩":       { score: 89, nutrients: ["불포화지방산", "단백질", "비타민E"] },
  "참깨":       { score: 96, nutrients: ["불포화지방산", "칼슘", "철분"] },
  "시금치":     { score: 61, nutrients: ["엽산", "철분", "비타민K"] },
  "케일":       { score: 80, nutrients: ["비타민C", "비타민K", "칼슘"] },
  "청경채":     { score: 62, nutrients: ["비타민C", "비타민K", "칼슘", "칼륨"] },
  "방울토마토": { score: 79, nutrients: ["리코펜", "비타민C", "칼륨"] },
  "파프리카":   { score: 91, nutrients: ["비타민C", "베타카로틴"] },
  "브로콜리":   { score: 72, nutrients: ["비타민C", "비타민K", "엽산", "식이섬유"] },
};

// 12가지 유형: 키는 "연령id-상태id"
const TYPES = {
  "child-none": {
    no: 1,
    plants: ["감자", "고구마", "콩", "완두콩", "당근", "브로콜리"],
    nutrients: "탄수화물, 단백질, 지방, 칼슘, 철분, 비타민 D",
    caution: "나트륨과 첨가당 과다 섭취 주의",
    reason: "성장에 필요한 에너지와 단백질을 공급하고 비타민·무기질을 보충.",
  },
  "child-diabetes": {
    no: 2,
    plants: ["콩", "시금치", "케일", "청경채", "브로콜리", "방울토마토"],
    nutrients: "단백질, 식이섬유, 비타민, 무기질",
    caution: "탄수화물의 양과 식사 간격 조절, 첨가당 제한",
    reason: "단백질과 식이섬유를 공급하고 탄수화물 섭취량을 조절하기 쉬운 식물 위주로 구성.",
  },
  "child-malnutrition": {
    no: 3,
    plants: ["감자", "고구마", "콩", "완두콩", "땅콩", "참깨"],
    nutrients: "열량, 단백질, 지방, 철분, 아연, 비타민",
    caution: "초기 과잉 열량 공급 주의, 의료진 관리 필요",
    reason: "열량과 단백질, 지방을 함께 공급해 부족한 에너지와 영양소를 보충.",
  },
  "child-dehydration": {
    no: 4,
    plants: ["감자", "고구마", "청경채", "방울토마토", "파프리카"],
    nutrients: "수분, 나트륨, 칼륨 등 전해질",
    caution: "당분이 지나치게 높은 음료 주의, 적절한 ORS 제공",
    reason: "수분이 있는 채소와 칼륨 등 무기질을 공급합니다. 단, 식수와 전해질 보충이 우선.",
  },

  "adult-none": {
    no: 5,
    plants: ["감자", "콩", "완두콩", "시금치", "파프리카", "브로콜리"],
    nutrients: "탄수화물, 단백질, 지방, 비타민, 무기질",
    caution: "나트륨과 첨가당 과다 섭취 주의",
    reason: "탄수화물·단백질·비타민·무기질을 균형 있게 공급.",
  },
  "adult-diabetes": {
    no: 6,
    plants: ["콩", "시금치", "케일", "청경채", "브로콜리", "방울토마토"],
    nutrients: "단백질, 식이섬유, 비타민, 무기질",
    caution: "탄수화물의 양과 식사 간격 조절, 첨가당 제한",
    reason: "식이섬유와 단백질을 공급하고 전분이 많은 식물의 섭취량을 조절.",
  },
  "adult-malnutrition": {
    no: 7,
    plants: ["감자", "고구마", "콩", "완두콩", "땅콩", "참깨"],
    nutrients: "열량, 단백질, 지방, 철분, 아연, 비타민",
    caution: "초기 과잉 열량 공급 주의, 단계적인 영양 보충",
    reason: "에너지와 단백질, 불포화지방산을 함께 보충.",
  },
  "adult-dehydration": {
    no: 8,
    plants: ["방울토마토", "청경채", "파프리카", "감자", "고구마"],
    nutrients: "수분, 나트륨, 칼륨 등 전해질",
    caution: "당분이 지나치게 높은 음료 주의, 적절한 ORS 제공",
    reason: "수분과 칼륨 등 무기질 공급을 보조하고 기본 식사를 유지.",
  },

  "senior-none": {
    no: 9,
    plants: ["콩", "완두콩", "참깨", "케일", "청경채", "브로콜리"],
    nutrients: "단백질, 칼슘, 비타민 D, 비타민 B12, 식이섬유",
    caution: "나트륨 과다 섭취 주의",
    reason: "단백질과 칼슘, 비타민 등 노년기 영양 관리에 필요한 성분을 보충.",
  },
  "senior-diabetes": {
    no: 10,
    plants: ["콩", "시금치", "케일", "청경채", "브로콜리", "방울토마토"],
    nutrients: "단백질, 식이섬유, 비타민, 무기질",
    caution: "탄수화물의 양과 식사 간격 조절, 첨가당 제한",
    reason: "식이섬유와 단백질을 공급하고 탄수화물 섭취량을 조절.",
  },
  "senior-malnutrition": {
    no: 11,
    plants: ["감자", "고구마", "콩", "완두콩", "땅콩", "참깨"],
    nutrients: "열량, 단백질, 지방, 철분, 아연, 비타민",
    caution: "초기 과잉 열량 공급 주의, 소화·저작 능력 고려",
    reason: "열량과 단백질, 지방을 보충하고 섭취하기 쉬운 형태로 제공.",
  },
  "senior-dehydration": {
    no: 12,
    plants: ["방울토마토", "청경채", "파프리카", "감자", "고구마"],
    nutrients: "수분, 나트륨, 칼륨 등 전해질",
    caution: "수분 섭취 여부를 주기적으로 확인하고 적절한 ORS 제공",
    reason: "수분과 무기질 공급을 보조하고 수분 섭취 상태를 지속적으로 확인.",
  },
};

const CIRCLED = ["①","②","③","④","⑤","⑥","⑦","⑧","⑨","⑩","⑪","⑫"];


/* ===== B. 배분 설정 (팀에서 정할 값. 여기 숫자만 바꾸면 결과가 바뀝니다) ===== */

const SHELTER_SIZE = 200;   // 대피소 인원 (가상의 199명 + 나)

// 우선도 점수 = 연령 점수 + 건강 상태 점수 (여러 개면 모두 더함)
const AGE_WEIGHT = { child: 2, adult: 0, senior: 2 };
const CONDITION_WEIGHT = { none: 0, diabetes: 3, dehydration: 4, malnutrition: 5 };

// 1인 하루 필요량 (인분)과, 한 작물에서 한 사람이 받을 수 있는 최대량
const DAILY_NEED = { child: 3, adult: 4, senior: 3 };
const MAX_PER_CROP = 2;

// 하루 작물별 재고 (인분). 지금은 예시 값
const DAILY_STOCK = {
  "감자": 84, "고구마": 84, "당근": 42, "콩": 98, "완두콩": 56, "땅콩": 42, "참깨": 28,
  "시금치": 56, "케일": 56, "청경채": 70, "방울토마토": 70, "파프리카": 56, "브로콜리": 70,
};


/* ===== C. 계산 (프로그램의 두뇌) ===== */

// 6자리 랜덤 코드 만들기 (헷갈리는 글자 0, O, 1, I는 뺐어요)
function makeCode() {
  const chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
  let c = "";
  for (let i = 0; i < 6; i++) {
    c += chars[Math.floor(Math.random() * chars.length)];
  }
  return c.slice(0, 3) + "-" + c.slice(3);
}

// 시뮬레이션에서 내 등록 순서를 코드로 정하기 (코드가 같으면 항상 같은 순서)
function regNoFromCode(code) {
  let h = 0;
  for (const ch of code) h = (h * 31 + ch.charCodeAt(0)) % 100003;
  return (h % SHELTER_SIZE) + 1;
}

// 씨앗(seed)이 같으면 항상 같은 순서로 나오는 난수 (가상 대피자를 매번 똑같이 만들기 위해)
function makeRandom(seed) {
  return function () {
    seed = (seed + 0x6D2B79F5) | 0;
    let t = Math.imul(seed ^ (seed >>> 15), 1 | seed);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}

// 연령, 건강 상태(여러 개), 알레르기로 추천 작물 목록 만들기
function recommend(ageId, condIds, allergyIds) {
  const types = condIds.map(id => TYPES[ageId + "-" + id]);

  const blocked = [];
  for (const id of allergyIds) {
    const allergy = ALLERGIES.find(a => a.id === id);
    blocked.push(...allergy.plants);
  }

  // 여러 상태에서 몇 번 나왔는지 세기 (많이 겹칠수록 먼저 추천)
  const count = {};
  for (const t of types) {
    for (const name of t.plants) {
      count[name] = (count[name] || 0) + 1;
    }
  }
  const names = Object.keys(count);

  const list = names
    .filter(n => !blocked.includes(n))
    .map(n => ({ name: n, matches: count[n], ...PLANTS[n] }))
    .sort((a, b) => b.matches - a.matches || b.score - a.score);

  const removed = names.filter(n => blocked.includes(n));
  return { types, list, removed };
}

// 사람의 우선도 점수
function priorityOf(ageId, condIds) {
  let total = AGE_WEIGHT[ageId];
  for (const id of condIds) total += CONDITION_WEIGHT[id];
  return total;
}

// 사람 한 명의 정보를 계산에 쓸 형태로 만들기
function makePerson(info) {
  const { list } = recommend(info.age, info.conds, info.allergies);
  return { ...info, priority: priorityOf(info.age, info.conds), list };
}

// 가상의 대피자 만들기 (매번 같은 사람들이 만들어집니다)
let virtualCache = null;
function makeVirtualPeople(count) {
  if (virtualCache) return virtualCache;
  const rand = makeRandom(2026);
  const pool = ["diabetes", "malnutrition", "dehydration"];
  const allergyPool = ["bean", "peanut", "sesame", "tomato"];
  const people = [];
  for (let i = 1; i <= count; i++) {
    const r = rand();
    const age = r < 0.25 ? "child" : r < 0.8 ? "adult" : "senior";
    let conds = ["none"];
    if (rand() >= 0.7) {
      conds = [pool[Math.floor(rand() * 3)]];
      if (rand() < 0.2) {
        const other = pool[Math.floor(rand() * 3)];
        if (!conds.includes(other)) conds.push(other);
      }
    }
    const allergies = rand() < 0.8 ? [] : [allergyPool[Math.floor(rand() * 4)]];
    people.push(makePerson({ name: "가상 대피자 " + i, code: "-", age, conds, allergies, regNo: i }));
  }
  virtualCache = people;
  return people;
}

// 핵심 알고리즘: 우선도 높은 순서대로 재고에서 나눠 주기
function allocate(people) {
  const stock = { ...DAILY_STOCK };

  // 1) 우선도 높은 사람이 앞, 같으면 먼저 등록한 사람이 앞
  const order = [...people].sort((a, b) => b.priority - a.priority || a.regNo - b.regNo);

  // 2) 순서대로 한 명씩, 자신의 추천 작물 순서대로 재고를 가져갑니다
  order.forEach((p, i) => {
    p.rank = i + 1;
    p.need = DAILY_NEED[p.age];
    p.seen = {};
    p.received = {};

    for (const plant of p.list) p.seen[plant.name] = stock[plant.name];   // 내 차례 때 재고 기록

    let left = p.need;
    for (const plant of p.list) {
      if (left <= 0) break;
      const take = Math.min(left, MAX_PER_CROP, stock[plant.name]);
      if (take > 0) {
        p.received[plant.name] = take;
        stock[plant.name] -= take;
        left -= take;
      }
    }

    p.got = p.need - left;
    p.status = left === 0 ? "full" : p.got > 0 ? "partial" : "none";
  });

  const stats = { full: 0, partial: 0, none: 0 };
  order.forEach(p => { stats[p.status] += 1; });
  return { order, stock, stats };
}

// 이름을 화면에 넣을 때 특수문자를 안전하게 바꾸기
function esc(s) {
  return String(s).replace(/[&<>"']/g, c => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]));
}


/* ===== D. 화면 동작 ===== */

const state = { name: "", code: "", age: "", conds: [], allergies: [], rec: null };

const $ = (id) => document.getElementById(id);   // 짧게 쓰려고 만든 함수

function showScreen(id) {
  document.querySelectorAll(".screen").forEach(s => { s.hidden = (s.id !== id); });
  window.scrollTo(0, 0);
}

function makeChoices(box, inputName, inputType, items) {
  box.innerHTML = items.map(item => `
    <label class="chip">
      <input type="${inputType}" name="${inputName}" value="${item.id}">
      <span>${item.label}${item.sub ? `<small>${item.sub}</small>` : ""}</span>
    </label>
  `).join("");
}

// "없음"과 다른 항목이 같이 선택되지 않게 하기 (건강 상태, 알레르기 둘 다 사용)
function setupExclusive(box) {
  box.addEventListener("change", (e) => {
    const boxes = [...box.querySelectorAll("input")];
    const noneBox = boxes.find(b => b.value === "none");
    if (!e.target.checked) return;
    if (e.target === noneBox) {
      boxes.forEach(b => { if (b !== noneBox) b.checked = false; });
    } else {
      noneBox.checked = false;
    }
  });
}

makeChoices($("ageBox"), "age", "radio", AGES);
makeChoices($("condBox"), "cond", "checkbox", CONDITIONS);
makeChoices($("allergyBox"), "allergy", "checkbox", ALLERGIES);
setupExclusive($("condBox"));
setupExclusive($("allergyBox"));

// ---- 화면 1: 이름과 코드
let currentCode = makeCode();
$("codeText").textContent = currentCode;

$("nameInput").addEventListener("input", () => {
  $("startBtn").disabled = $("nameInput").value.trim() === "";
});
$("nameInput").addEventListener("keydown", (e) => {
  if (e.key === "Enter" && !$("startBtn").disabled) $("startBtn").click();
});
$("startBtn").addEventListener("click", () => {
  state.name = $("nameInput").value.trim();
  state.code = currentCode;
  $("whoName").textContent = state.name;
  $("whoCode").textContent = "코드 " + state.code;
  $("whoBar").hidden = false;
  showScreen("screenSurvey");
});

// ---- 화면 2: 사전 조사 (연령, 건강 상태, 알레르기를 모두 골라야 버튼이 켜집니다)
function updateGoButton() {
  const ok = document.querySelector('input[name="age"]:checked')
          && document.querySelector('input[name="cond"]:checked')
          && document.querySelector('input[name="allergy"]:checked');
  $("goBtn").disabled = !ok;
}
$("screenSurvey").addEventListener("change", updateGoButton);

$("goBtn").addEventListener("click", () => {
  state.age = document.querySelector('input[name="age"]:checked').value;
  state.conds = [...document.querySelectorAll('input[name="cond"]:checked')].map(b => b.value);
  state.allergies = [...document.querySelectorAll('input[name="allergy"]:checked')]
    .map(b => b.value)
    .filter(v => v !== "none");
  state.rec = recommend(state.age, state.conds, state.allergies);
  renderCrops();
  showScreen("screenCrops");
});

// ---- 화면 3: 추천 작물
function renderCrops() {
  const { types, list, removed } = state.rec;
  const ageLabel = AGES.find(a => a.id === state.age).label;
  const condLabels = state.conds.map(id => CONDITIONS.find(c => c.id === id).label);

  $("summaryBox").innerHTML = `
    <div class="who">${esc(state.name)}님 · ${ageLabel} · ${condLabels.join(", ")}</div>
    ` + types.map((t, i) => `
    <div class="part">
      <div class="ptitle">${condLabels[i]} (유형 ${CIRCLED[t.no - 1]})</div>
      <p>${t.reason}</p>
      <dl>
        <dt>우선 공급할 영양소</dt><dd>${t.nutrients}</dd>
        <dt>섭취할 때 참고</dt><dd>${t.caution}</dd>
      </dl>
    </div>`).join("") + (types.length > 1
      ? `<p class="note">건강 상태가 여러 개라서, 여러 상태에 함께 해당하는 작물을 먼저 추천합니다.</p>` : "");

  if (removed.length > 0) {
    $("removedBox").textContent = "알레르기로 제외한 작물: " + removed.join(", ");
    $("removedBox").hidden = false;
  } else {
    $("removedBox").hidden = true;
  }

  if (list.length === 0) {
    $("plantList").innerHTML = `<li class="empty">추천할 수 있는 작물이 없습니다. 알레르기 항목을 다시 확인하거나 구조대원에게 알려 주세요.</li>`;
  } else {
    $("plantList").innerHTML = list.map((p, i) => `
      <li class="plant">
        <div class="rank">${i + 1}</div>
        <div class="plant-body">
          <div class="plant-top"><strong>${p.name}</strong><span class="score">${p.score}점</span></div>
          <div class="bar"><i style="width:${p.score}%"></i></div>
          <div class="tags">
            ${types.length > 1 && p.matches > 1 ? `<span class="match">${p.matches}개 상태에 해당</span>` : ""}
            ${p.nutrients.map(n => `<span>${n}</span>`).join("")}
          </div>
        </div>
      </li>`).join("");
  }
}
$("nextBtn").addEventListener("click", () => { renderAlloc(); showScreen("screenAlloc"); });
$("editBtn").addEventListener("click", () => showScreen("screenSurvey"));

// ---- 화면 4: 배분 순서와 배분량
function renderAlloc() {
  const me = makePerson({
    name: state.name, code: state.code, age: state.age,
    conds: state.conds, allergies: state.allergies, regNo: regNoFromCode(state.code),
  });
  const { order, stats } = allocate([...makeVirtualPeople(SHELTER_SIZE - 1), me]);

  // 우선도 점수 설명 문장
  const ageLabel = AGES.find(a => a.id === me.age).label;
  const parts = [`${ageLabel} +${AGE_WEIGHT[me.age]}`];
  for (const id of me.conds) {
    if (id !== "none") parts.push(`${CONDITIONS.find(c => c.id === id).label} +${CONDITION_WEIGHT[id]}`);
  }

  const statusText = {
    full:    ["전량 배분", `하루 필요량 ${me.need}인분을 모두 받습니다.`],
    partial: ["일부 배분", `${me.need}인분 중 ${me.got}인분을 받고, ${me.need - me.got}인분은 재고가 부족합니다.`],
    none:    ["대기", `내 차례에 추천 작물 재고가 모두 소진되어 오늘은 배분받지 못합니다.😢`],
  }[me.status];

  const rows = me.list.map(p => `
    <div class="row">
      <span>${p.name}</span>
      <span class="num">${me.seen[p.name]}</span>
      <span class="num ${me.received[p.name] ? "got" : ""}">${me.received[p.name] ? me.received[p.name] + "인분" : "-"}</span>
    </div>`).join("");

  $("allocBox").innerHTML = `
    <div class="order">
      <p class="hint">${esc(me.name)}님 · 코드 ${me.code}</p>
      <div class="big">${me.rank}번째 <small>/ ${order.length}명</small></div>
      <p class="why">우선도 ${me.priority}점 (${parts.join(", ")})<br>점수가 같으면 먼저 등록한 순서대로 배분합니다.</p>
    </div>

    <div class="status ${me.status}">
      <strong>${statusText[0]} · ${me.got} / ${me.need}인분</strong>
      <p>${statusText[1]}</p>
    </div>

    <h2>작물별 배분량</h2>
    <div class="table">
      <div class="row head"><span>작물</span><span class="num">내 차례 재고</span><span class="num">내 배분량</span></div>
      ${rows || `<div class="row"><span>추천 작물이 없습니다.</span><span></span><span></span></div>`}
    </div>

    <h2>대피소 전체 현황</h2>
    <div class="stats">
      <div class="stat"><b>${stats.full}</b><span>전량 배분</span></div>
      <div class="stat"><b>${stats.partial}</b><span>일부 배분</span></div>
      <div class="stat"><b>${stats.none}</b><span>대기</span></div>
    </div>
    <p class="note">가상의 대피자 ${SHELTER_SIZE - 1}명과 함께 하루 재고를 나누는 시뮬레이션이며, 내 등록 순서는 코드로 정했습니다! 이름과 입력 내용은 이 기기 밖으로 전송되지 않습니다.🫵</p>
  `;
}
$("backBtn").addEventListener("click", () => showScreen("screenCrops"));

// ---- 처음으로
$("resetBtn").addEventListener("click", () => {
  document.querySelectorAll(".chip input").forEach(b => { b.checked = false; });
  $("nameInput").value = "";
  $("startBtn").disabled = true;
  $("goBtn").disabled = true;
  currentCode = makeCode();
  $("codeText").textContent = currentCode;
  $("whoBar").hidden = true;
  showScreen("screenStart");
});
</script>
</body>
</html>
