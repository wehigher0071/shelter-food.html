<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>대피소 식량 맞춤 추천</title>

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
    color-scheme: light;
  }
    @media (prefers-color-scheme: dark) {
    :root:not([data-theme="light"]) {
      --bg: #141A16;
      --card: #1D2620;
      --ink: #E6EEE8;
      --muted: #9DB0A3;
      --line: #33423A;
      --leaf: #6CC48D;
      --leaf-soft: #243A2D;
      --amber: #E0A64A;
      color-scheme: dark;
    }
  }
  :root[data-theme="dark"] {
    --bg: #141A16;
    --card: #1D2620;
    --ink: #E6EEE8;
    --muted: #9DB0A3;
    --line: #33423A;
    --leaf: #6CC48D;
    --leaf-soft: #243A2D;
    --amber: #E0A64A;
    color-scheme: dark;
  }
    :root {
    box-sizing: border-box;
    padding-top: env(safe-area-inset-top, 0px);
    padding-bottom: env(safe-area-inset-bottom, 0px);
  }
  html { scroll-padding-top: env(safe-area-inset-top, 0px); }

  * { box-sizing: border-box; }
  body {
    margin: 0;
    background: var(--bg);
    color: var(--ink);
    font-family: "Noto Sans KR", "Apple SD Gothic Neo", "Malgun Gothic", sans-serif;
    line-height: 1.6;
  }
  main { max-width: 560px; margin: 0 auto; padding: 28px 18px 60px; }
  h1 { font-size: 1.7rem; line-height: 1.25; margin: 0 0 8px; }
  h2 { font-size: 1.05rem; margin: 0 0 10px; }
  p { margin: 0; }
  .intro { color: var(--muted); margin-bottom: 24px; }

  .block { margin-bottom: 22px; }
  .hint { color: var(--muted); font-size: .88rem; margin-bottom: 10px; }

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

  button {
    font: inherit; font-weight: 700; cursor: pointer;
    padding: 14px 20px; border-radius: 10px; border: 0;
  }
  .primary { width: 100%; background: var(--leaf); color: #fff; }
  .primary:disabled { background: var(--line); color: var(--muted); cursor: not-allowed; }
  .ghost { background: transparent; color: var(--leaf); border: 1.5px solid var(--leaf); width: 100%; margin-top: 18px; }
  button:focus-visible { outline: 3px solid var(--amber); outline-offset: 2px; }

    .summary { background: var(--card); border: 1.5px solid var(--line); border-radius: 12px; padding: 16px; margin-bottom: 20px; }
  .summary .who { font-size: 1.15rem; font-weight: 700; margin-bottom: 6px; }
  .summary dl { margin: 10px 0 0; }
  .summary dt { font-size: .82rem; color: var(--muted); margin-top: 8px; }
  .summary dd { margin: 0; }
  .removed { color: var(--amber); font-size: .9rem; margin-bottom: 14px; }

  .plants { list-style: none; margin: 0; padding: 0; display: grid; gap: 10px; }
  .plant { display: flex; gap: 12px; background: var(--card); border: 1.5px solid var(--line); border-radius: 12px; padding: 14px; }
  .plant:first-child { border-color: var(--leaf); }
  .rank { font-size: 1.4rem; font-weight: 700; color: var(--leaf); min-width: 1.6rem; text-align: center; }
  .plant-body { flex: 1; }
  .plant-top { display: flex; justify-content: space-between; align-items: baseline; }
  .plant-top strong { font-size: 1.1rem; }
  .score { color: var(--amber); font-weight: 700; }
  .bar { height: 7px; background: var(--leaf-soft); border-radius: 4px; margin: 6px 0 8px; overflow: hidden; }
  .bar i { display: block; height: 100%; background: var(--leaf); }
  .tags { display: flex; flex-wrap: wrap; gap: 6px; }
  .tags span { font-size: .8rem; color: var(--muted); border: 1px solid var(--line); border-radius: 6px; padding: 1px 8px; }
  .empty { background: var(--card); border: 1.5px dashed var(--line); border-radius: 12px; padding: 18px; color: var(--muted); }

  [hidden] { display: none !important; }
</style>
</head>

<body>
<main>
  <header>
    <h1>내게 맞는 대피소 식량</h1>
    <p class="intro">연령대, 건강 상태, 알레르기에 맞는 작물을 우선순위대로 보여 줍니다. 자신에게 맞는 작물을 선택하세요.</p>
  </header>

    <section id="survey">
    <div class="block">
      <h2>연령대</h2>
      <div class="choices" id="ageBox"></div>
    </div>
    <div class="block">
      <h2>건강 상태</h2>
      <div class="choices" id="condBox"></div>
    </div>
    <div class="block">
      <h2>알레르기</h2>
      <p class="hint">해당하는 항목을 모두 고르세요. 고른 식품이 들어간 작물은 결과에서 빠집니다.</p>
      <div class="choices" id="allergyBox"></div>
    </div>
    <button class="primary" id="goBtn" disabled>결과 보기</button>
  </section>

    <section id="result" hidden>
    <div class="summary" id="summaryBox"></div>
    <p class="removed" id="removedBox" hidden></p>
    <h2>우선 배분할 작물</h2>
    <p class="hint">점수가 높을수록 먼저 배분하는 게 좋을 겁니다ㅎ</p>
    <ol class="plants" id="plantList"></ol>
    <button class="ghost" id="resetBtn">처음부터 다시 하기</button>
  </section>
</main>

<script>

const AGES = [
  { id: "child",  label: "어린이", sub: "0~19세" },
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
  { id: "none",    label: "없음",   sub: "",            plants: [] },
  { id: "bean",    label: "콩류",   sub: "콩, 완두콩",   plants: ["콩", "완두콩"] },
  { id: "peanut",  label: "땅콩",   sub: "",            plants: ["땅콩"] },
  { id: "sesame",  label: "참깨",   sub: "",            plants: ["참깨"] },
  { id: "tomato",  label: "토마토", sub: "방울토마토",   plants: ["방울토마토"] },
];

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
    reason: "수분이 있는 채소와 칼륨 등 무기질을 공급해요. 단, 식수와 전해질 보충이 우선.",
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

function recommend(ageId, condId, allergyIds) {
  const type = TYPES[ageId + "-" + condId];

  const blocked = [];
  for (const id of allergyIds) {
    const allergy = ALLERGIES.find(a => a.id === id);
    blocked.push(...allergy.plants);
  }

  const list = type.plants
    .filter(name => !blocked.includes(name))
    .map(name => ({ name: name, ...PLANTS[name] }))
    .sort((a, b) => b.score - a.score);

  const removed = type.plants.filter(name => blocked.includes(name));

  return { type, list, removed };
}

function makeChoices(box, inputName, inputType, items) {
  box.innerHTML = items.map(item => `
    <label class="chip">
      <input type="${inputType}" name="${inputName}" value="${item.id}">
      <span>${item.label}${item.sub ? `<small>${item.sub}</small>` : ""}</span>
    </label>
  `).join("");
}

const ageBox     = document.getElementById("ageBox");
const condBox    = document.getElementById("condBox");
const allergyBox = document.getElementById("allergyBox");
const goBtn      = document.getElementById("goBtn");
const resetBtn   = document.getElementById("resetBtn");
const survey     = document.getElementById("survey");
const result     = document.getElementById("result");

makeChoices(ageBox, "age", "radio", AGES);
makeChoices(condBox, "cond", "radio", CONDITIONS);
makeChoices(allergyBox, "allergy", "checkbox", ALLERGIES);
allergyBox.querySelector('input[value="none"]').checked = true;

function updateButton() {
  const ok = document.querySelector('input[name="age"]:checked')
          && document.querySelector('input[name="cond"]:checked');
  goBtn.disabled = !ok;
}
ageBox.addEventListener("change", updateButton);
condBox.addEventListener("change", updateButton);

allergyBox.addEventListener("change", (e) => {
  const boxes = [...allergyBox.querySelectorAll("input")];
  const noneBox = boxes.find(b => b.value === "none");

  if (e.target.value === "none" && e.target.checked) {
    boxes.forEach(b => { if (b !== noneBox) b.checked = false; });
  } else if (e.target.checked) {
    noneBox.checked = false;
  }
  if (!boxes.some(b => b.checked)) noneBox.checked = true;
});

goBtn.addEventListener("click", () => {
  const ageId  = document.querySelector('input[name="age"]:checked').value;
  const condId = document.querySelector('input[name="cond"]:checked').value;
  const allergyIds = [...allergyBox.querySelectorAll("input:checked")]
    .map(b => b.value)
    .filter(v => v !== "none");

  showResult(ageId, condId, allergyIds);
});

resetBtn.addEventListener("click", () => {
  result.hidden = true;
  survey.hidden = false;
  window.scrollTo(0, 0);
});

function showResult(ageId, condId, allergyIds) {
  const { type, list, removed } = recommend(ageId, condId, allergyIds);
  const ageLabel  = AGES.find(a => a.id === ageId).label;
  const condLabel = CONDITIONS.find(c => c.id === condId).label;

  document.getElementById("summaryBox").innerHTML = `
    <div class="who">${ageLabel} · ${condLabel} (유형 ${CIRCLED[type.no - 1]})</div>
    <p>${type.reason}</p>
    <dl>
      <dt>우선 공급할 영양소</dt><dd>${type.nutrients}</dd>
      <dt>섭취할 때 참고</dt><dd>${type.caution}</dd>
    </dl>
  `;

  const removedBox = document.getElementById("removedBox");
  if (removed.length > 0) {
    removedBox.textContent = "알레르기로 제외한 작물: " + removed.join(", ");
    removedBox.hidden = false;
  } else {
    removedBox.hidden = true;
  }

  const plantList = document.getElementById("plantList");
  if (list.length === 0) {
    plantList.innerHTML = `<li class="empty">추천할 수 있는 작물이 없습니다. 알레르기 항목을 다시 확인하거나 구조대원에게 알려 주세요.</li>`;
  } else {
    plantList.innerHTML = list.map((p, i) => `
      <li class="plant">
        <div class="rank">${i + 1}</div>
        <div class="plant-body">
          <div class="plant-top"><strong>${p.name}</strong><span class="score">${p.score}점</span></div>
          <div class="bar"><i style="width:${p.score}%"></i></div>
          <div class="tags">${p.nutrients.map(n => `<span>${n}</span>`).join("")}</div>
        </div>
      </li>
    `).join("");
  }

  survey.hidden = true;
  result.hidden = false;
  window.scrollTo(0, 0);
}
</script>
</body>
</html>
