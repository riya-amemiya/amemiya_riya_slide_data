<script setup lang="ts">
import { computed, onUnmounted, ref } from "vue";
import { useNav } from "@slidev/client";

type SceneName = "register" | "typeof" | "feedback";
type Frame = { html: string; delay: number };
type Counter = [string, number, string];

const props = defineProps<{ scene: SceneName }>();

const headHtml = (title: string, phase: string) =>
  `<div class="aa-head"><div class="aa-title">${title}</div><div class="aa-phase">${phase}</div></div>`;
const counterHtml = (cs: Counter[]) =>
  `<div class="aa-counters">${cs
    .map(
      ([k, v, u]) =>
        `<div><span>${k}</span><span class="aa-v">${v}</span><span class="aa-u">${u}</span></div>`,
    )
    .join("")}</div>`;

type Target = "" | "str" | "obj" | "undef";

const REGISTER_LINES = ["let x = 1;", 'x = "hi";', "x = {};", "x = undefined;"];

const buildRegister = (): Frame[] => {
  const st = {
    phase: "",
    line: -1,
    payload: "",
    tag: "",
    kind: "empty",
    str: false,
    obj: false,
    target: "" as Target,
    count: 0,
  };
  const objHtml = (show: boolean, id: Target, name: string, body: string) =>
    show
      ? `<div class="aa-obj${st.target === id ? " target" : ""}"><div class="aa-obj-name">${name}</div><div class="aa-obj-body">${body}</div></div>`
      : '<div class="aa-obj empty"></div>';
  const draw = () =>
    headHtml("レジスタr0に値を入れる", st.phase) +
    '<div class="aa-reg">' +
    `<div class="aa-code">${REGISTER_LINES.map(
      (l, i) => `<div class="aa-line${i === st.line ? " on" : ""}">${l}</div>`,
    ).join("")}</div>` +
    '<div class="aa-slot"><div class="aa-slot-name">r0</div>' +
    `<div class="aa-word ${st.kind}"><div class="aa-pay">${st.payload}</div><div class="aa-tag">${st.tag}</div></div></div>` +
    `<div class="aa-arrow${st.target ? " on" : ""}">→</div>` +
    '<div class="aa-heap">' +
    '<div class="aa-area"><div class="aa-area-name">ヒープ</div><div class="aa-objs">' +
    objHtml(st.str, "str", "String", '"hi"') +
    objHtml(st.obj, "obj", "JSObject", "{}") +
    "</div></div>" +
    '<div class="aa-area"><div class="aa-area-name">読み取り専用の領域</div><div class="aa-objs">' +
    objHtml(true, "undef", "Oddball", "undefined") +
    "</div></div>" +
    "</div></div>" +
    counterHtml([
      ["r0に入れた値", st.count, "個"],
      ["r0の大きさ", 1, "ワード"],
    ]);
  const frames: Frame[] = [];
  const push = (delay: number) => frames.push({ html: draw(), delay });
  st.phase = "xはr0の1個だけ";
  push(150);
  st.line = 0;
  st.count = 1;
  st.kind = "smi";
  st.payload = "整数 1";
  st.tag = "0";
  st.phase = "1は1ワードの中に入る";
  push(220);
  st.line = 1;
  st.count = 2;
  st.str = true;
  st.target = "str";
  st.kind = "ptr";
  st.payload = '"hi"の位置';
  st.tag = "01";
  st.phase = '"hi"はヒープに置いて、r0にはその位置を入れる';
  push(220);
  st.line = 2;
  st.count = 3;
  st.obj = true;
  st.target = "obj";
  st.payload = "{}の位置";
  st.phase = "{}もヒープに置いて、r0にはその位置を入れる";
  push(220);
  st.line = 3;
  st.count = 4;
  st.target = "undef";
  st.payload = "undefinedの位置";
  st.phase = "undefinedも、r0に入るのは位置";
  push(260);
  st.phase = "完了";
  push(350);
  return frames;
};

type TypeofValue = {
  src: string;
  tag: string;
  map: string;
  hit: number;
  result: string;
  note: string;
};

const CHECKS = [
  "末尾のビットが0か",
  "Mapを読む",
  "HeapNumberのMapか",
  "Oddballか",
  "呼び出せるか",
  "JSReceiverか",
  "Stringか",
];

const CHECK_PHASES = [
  "末尾のビットを見る",
  "Mapを読む",
  "HeapNumberのMapか見る",
  "Oddballか見る",
  "呼び出せるか見る",
  "JSReceiverか見る",
  "Stringか見る",
];

const TYPEOF_VALUES: TypeofValue[] = [
  { src: "1", tag: "0", map: "", hit: 0, result: '"number"', note: "Smiなので" },
  {
    src: "1.5",
    tag: "01",
    map: "HEAP_NUMBER_TYPE",
    hit: 2,
    result: '"number"',
    note: "HeapNumberのMapなので",
  },
  {
    src: "undefined",
    tag: "01",
    map: "ODDBALL_TYPE",
    hit: 3,
    result: '"undefined"',
    note: "type_ofを読んで",
  },
  {
    src: "null",
    tag: "01",
    map: "ODDBALL_TYPE",
    hit: 3,
    result: '"object"',
    note: "type_ofを読んで",
  },
  {
    src: "() =&gt; {}",
    tag: "01",
    map: "JS_FUNCTION_TYPE",
    hit: 4,
    result: '"function"',
    note: "呼び出せるので",
  },
  {
    src: "{}",
    tag: "01",
    map: "JS_OBJECT_TYPE",
    hit: 5,
    result: '"object"',
    note: "JSReceiverなので",
  },
  {
    src: '"hi"',
    tag: "01",
    map: "INTERNALIZED_ONE_BYTE_STRING_TYPE",
    hit: 6,
    result: '"string"',
    note: "Stringなので",
  },
];

const buildTypeof = (): Frame[] => {
  const st = { phase: "", current: -1, at: -1, done: 0, mapRead: false };
  const checkClass = (i: number) => {
    if (st.current < 0) return "";
    const hit = TYPEOF_VALUES[st.current].hit;
    if (i < st.at) return " passed";
    if (i === st.at) return i === hit && st.done > st.current ? " hit" : " on";
    return "";
  };
  const valueHtml = (v: TypeofValue, i: number) =>
    `<div class="aa-val${i === st.current ? " on" : ""}"><div class="aa-val-src">${v.src}</div>` +
    (i < st.done
      ? `<div class="aa-val-res">${v.result}</div><div class="aa-val-n">${v.hit + 1}回調べた</div>`
      : '<div class="aa-val-res"></div><div class="aa-val-n"></div>') +
    "</div>";
  const detailHtml = () => {
    if (st.current < 0) return '<div class="aa-detail"></div>';
    const v = TYPEOF_VALUES[st.current];
    return (
      '<div class="aa-detail">' +
      `<div><span class="aa-k">末尾のビット</span><span class="aa-mono">${v.tag}</span></div>` +
      `<div><span class="aa-k">Mapのinstance_type</span><span class="aa-mono">${st.mapRead && v.map ? v.map : "-"}</span></div>` +
      `<div><span class="aa-k">結果</span><span class="aa-mono">${st.done > st.current ? v.result : "-"}</span></div>` +
      "</div>"
    );
  };
  const draw = () =>
    headHtml("typeof xの判定", st.phase) +
    `<div class="aa-vals">${TYPEOF_VALUES.map(valueHtml).join("")}</div>` +
    `<div class="aa-checks">${CHECKS.map(
      (c, i) => `<span class="aa-check${checkClass(i)}">${c}</span>`,
    ).join('<span class="aa-sep">→</span>')}</div>` +
    detailHtml() +
    (st.current < 0 ? "" : counterHtml([["調べた回数", st.at + 1, "回"]]));
  const frames: Frame[] = [];
  const push = (delay: number) => frames.push({ html: draw(), delay });
  st.phase = "TypeOf命令が調べる順番";
  push(150);
  TYPEOF_VALUES.forEach((v, vi) => {
    st.current = vi;
    st.mapRead = false;
    CHECK_PHASES.slice(0, v.hit + 1).forEach((p, ci) => {
      st.at = ci;
      st.mapRead = ci >= 1;
      st.phase = `typeof ${v.src}で${p}`;
      push(70);
    });
    st.done = vi + 1;
    st.phase = `${v.note} ${v.result}`;
    push(150);
  });
  st.current = -1;
  st.at = -1;
  st.phase = "完了";
  push(350);
  return frames;
};

const FEEDBACK_CALLS: [string, number][] = [
  ["add(1, 2)", 0],
  ["add(1.5, 2)", 1],
  ['add("a", "b")', 2],
  ["add(1, 2)", 2],
];
const FEEDBACK_KINDS = ["SignedSmall", "Number", "Any"];

const buildFeedback = (): Frame[] => {
  const st = { phase: "", call: -1, kind: -1, calls: 0, changes: 0 };
  const draw = () =>
    headHtml("a + b のフィードバック", st.phase) +
    '<div class="aa-fb">' +
    `<div class="aa-code">${FEEDBACK_CALLS.map(
      ([c], i) => `<div class="aa-line${i === st.call ? " on" : ""}">${c}</div>`,
    ).join("")}</div>` +
    '<div class="aa-arrow on">→</div>' +
    `<div class="aa-kinds">${FEEDBACK_KINDS.map(
      (k, i) =>
        `<div class="aa-kind${i === st.kind ? " on" : i < st.kind ? " passed" : ""}">${k}</div>`,
    ).join('<div class="aa-kind-sep">↓</div>')}</div>` +
    "</div>" +
    counterHtml([
      ["呼び出し", st.calls, "回"],
      ["広がった回数", st.changes, "回"],
    ]);
  const frames: Frame[] = [];
  const push = (delay: number) => frames.push({ html: draw(), delay });
  st.phase = "まだ何も記録していない";
  push(150);
  FEEDBACK_CALLS.forEach(([c, k], i) => {
    st.call = i;
    st.calls = i + 1;
    const changed = k !== st.kind;
    if (changed && st.kind >= 0) st.changes++;
    st.kind = k;
    st.phase = changed ? `${c}で${FEEDBACK_KINDS[k]}になる` : `${c}でも${FEEDBACK_KINDS[k]}のまま`;
    push(240);
  });
  st.phase = "完了";
  push(350);
  return frames;
};

const builders: Record<SceneName, () => Frame[]> = {
  register: buildRegister,
  typeof: buildTypeof,
  feedback: buildFeedback,
};

const frames = builders[props.scene]();
const ends = frames.reduce<number[]>(
  (acc, f) => [...acc, (acc[acc.length - 1] ?? 0) + f.delay * 10],
  [],
);
const cycle = ends[ends.length - 1];
const { isPrintMode } = useNav();
const elapsed = ref(isPrintMode.value ? cycle : 0);
const html = computed(() => {
  const at = ends.findIndex((end) => elapsed.value < end);
  return frames[at < 0 ? frames.length - 1 : at].html;
});
const timer = ref<ReturnType<typeof setInterval>>();

const play = () => {
  clearInterval(timer.value);
  const start = performance.now();
  timer.value = setInterval(() => {
    elapsed.value = performance.now() - start;
    if (elapsed.value >= cycle) clearInterval(timer.value);
  }, 30);
};
onUnmounted(() => clearInterval(timer.value));
</script>

<template>
  <div class="any-anim" v-html="html" />
  <button v-if="!isPrintMode" class="any-anim-play" @click="play">再生</button>
</template>

<style>
.any-anim {
  --aa-blue: #3984fd;
  --aa-navy: #243762;
  --aa-light: #f0f7ff;
  --aa-dash: #b9c6dd;
  --aa-hit: #ffb020;
  --aa-hit-bg: #fff4dc;
  position: relative;
  width: 880px;
  height: 330px;
  padding: 18px 20px;
  margin-bottom: 12px;
  background: #fff;
  color: var(--aa-navy);
  text-align: left;
}
.any-anim,
.any-anim * {
  box-sizing: border-box;
}
.any-anim div,
.any-anim span {
  font-family: "Noto Sans JP", sans-serif;
}
.any-anim .aa-head {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  height: 34px;
}
.any-anim .aa-title {
  font-size: 22px;
  font-weight: 700;
  color: var(--aa-blue);
}
.any-anim .aa-phase {
  font-size: 16px;
  font-weight: 700;
}
.any-anim .aa-mono,
.any-anim .aa-line,
.any-anim .aa-val-src,
.any-anim .aa-val-res {
  font-family: "PT Mono", ui-monospace, Menlo, monospace;
}
.any-anim .aa-counters {
  position: absolute;
  left: 20px;
  right: 20px;
  bottom: 16px;
  display: flex;
  gap: 28px;
  font-size: 15px;
}
.any-anim .aa-counters .aa-v {
  font:
    700 20px "Nunito",
    "Noto Sans JP",
    sans-serif;
  color: var(--aa-blue);
  margin-left: 6px;
}
.any-anim .aa-u {
  font-size: 13px;
  margin-left: 2px;
}
.any-anim .aa-reg {
  display: grid;
  grid-template-columns: 170px 250px 30px 1fr;
  gap: 14px;
  align-items: center;
  margin-top: 22px;
}
.any-anim .aa-line {
  font-size: 15px;
  padding: 5px 10px;
  margin-bottom: 6px;
  border: 2px solid transparent;
  border-radius: 6px;
}
.any-anim .aa-line.on {
  border-color: var(--aa-blue);
  background: var(--aa-light);
  font-weight: 700;
}
.any-anim .aa-slot-name {
  font:
    700 18px "PT Mono",
    ui-monospace,
    Menlo,
    monospace;
  color: var(--aa-blue);
  margin-bottom: 6px;
}
.any-anim .aa-word {
  display: flex;
  height: 52px;
  border: 2px solid var(--aa-blue);
  border-radius: 8px;
  overflow: hidden;
}
.any-anim .aa-word.empty {
  border-style: dashed;
  border-color: var(--aa-dash);
}
.any-anim .aa-pay {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 15px;
  font-weight: 700;
  background: var(--aa-light);
}
.any-anim .aa-tag {
  width: 52px;
  display: flex;
  align-items: center;
  justify-content: center;
  font:
    700 18px "PT Mono",
    ui-monospace,
    Menlo,
    monospace;
}
.any-anim .aa-word.smi .aa-tag,
.any-anim .aa-word.ptr .aa-tag {
  background: var(--aa-blue);
  color: #fff;
}
.any-anim .aa-arrow {
  font-size: 26px;
  font-weight: 700;
  color: var(--aa-dash);
  text-align: center;
}
.any-anim .aa-arrow.on {
  color: var(--aa-blue);
}
.any-anim .aa-area {
  border: 1px dashed var(--aa-dash);
  border-radius: 8px;
  padding: 6px 10px 10px;
  margin-bottom: 10px;
}
.any-anim .aa-area-name {
  font-size: 13px;
  font-weight: 700;
  margin-bottom: 6px;
}
.any-anim .aa-objs {
  display: flex;
  gap: 10px;
  min-height: 58px;
}
.any-anim .aa-obj {
  width: 120px;
  border: 2px solid #b5d0fb;
  border-radius: 8px;
  background: #fff;
  padding: 4px 8px;
  text-align: center;
}
.any-anim .aa-obj.empty {
  border: none;
}
.any-anim .aa-obj.target {
  border-color: var(--aa-hit);
  background: var(--aa-hit-bg);
}
.any-anim .aa-obj-name {
  font-size: 12px;
  font-weight: 700;
  color: var(--aa-blue);
}
.any-anim .aa-obj-body {
  font:
    700 16px "PT Mono",
    ui-monospace,
    Menlo,
    monospace;
  margin-top: 4px;
}
.any-anim .aa-vals {
  display: flex;
  gap: 8px;
  margin-top: 14px;
}
.any-anim .aa-val {
  flex: 1;
  border: 2px solid #b5d0fb;
  border-radius: 8px;
  padding: 6px 4px;
  text-align: center;
  min-height: 78px;
}
.any-anim .aa-val.on {
  border-color: var(--aa-blue);
  background: var(--aa-light);
}
.any-anim .aa-val-src {
  font-size: 15px;
  font-weight: 700;
}
.any-anim .aa-val-res {
  font-size: 13px;
  font-weight: 700;
  color: var(--aa-blue);
  margin-top: 4px;
  min-height: 18px;
}
.any-anim .aa-val-n {
  font-size: 12px;
  min-height: 16px;
}
.any-anim .aa-checks {
  display: flex;
  align-items: center;
  gap: 3px;
  margin-top: 16px;
}
.any-anim .aa-check {
  font-size: 12px;
  font-weight: 700;
  white-space: nowrap;
  padding: 4px 6px;
  border: 1px solid var(--aa-dash);
  border-radius: 6px;
  background: #fff;
}
.any-anim .aa-check.on {
  border-color: var(--aa-blue);
  background: var(--aa-blue);
  color: #fff;
}
.any-anim .aa-check.passed {
  color: var(--aa-dash);
}
.any-anim .aa-check.hit {
  border-color: var(--aa-hit);
  background: var(--aa-hit);
  color: #fff;
}
.any-anim .aa-sep {
  color: var(--aa-blue);
  font-weight: 700;
}
.any-anim .aa-fb {
  display: grid;
  grid-template-columns: 220px 40px 260px;
  gap: 20px;
  align-items: center;
  margin-top: 18px;
}
.any-anim .aa-kind {
  font:
    700 16px "PT Mono",
    ui-monospace,
    Menlo,
    monospace;
  padding: 8px 12px;
  border: 2px dashed var(--aa-dash);
  border-radius: 8px;
  color: var(--aa-dash);
  text-align: center;
}
.any-anim .aa-kind.on {
  border: 2px solid var(--aa-blue);
  background: var(--aa-blue);
  color: #fff;
}
.any-anim .aa-kind.passed {
  border: 2px solid #b5d0fb;
  color: var(--aa-navy);
}
.any-anim .aa-kind-sep {
  text-align: center;
  color: var(--aa-blue);
  font-weight: 700;
  line-height: 1.3;
}
.any-anim .aa-detail {
  display: flex;
  gap: 28px;
  margin-top: 16px;
  font-size: 14px;
  min-height: 24px;
}
.any-anim .aa-k {
  font-weight: 700;
  color: var(--aa-blue);
  margin-right: 8px;
}
.slidev-layout .any-anim-play {
  display: block;
  margin: 0 0 12px 20px;
  padding: 4px 20px;
  border: 2px solid #3984fd;
  border-radius: 8px;
  background: #fff;
  color: #3984fd;
  font:
    700 15px "Noto Sans JP",
    sans-serif;
  cursor: pointer;
}
</style>
