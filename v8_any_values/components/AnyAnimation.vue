<script setup lang="ts">
import { computed, onUnmounted, ref } from "vue";
import { useNav } from "@slidev/client";

type Frame = { html: string; delay: number };
type Target = "" | "str" | "obj";

const LINES = ["let x = 1;", 'x = "hi";', "x = {};"];

const buildFrames = (): Frame[] => {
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
    `<div class="aa-head"><div class="aa-title">変数xに値を入れる</div><div class="aa-phase">${st.phase}</div></div>` +
    '<div class="aa-reg">' +
    `<div class="aa-code">${LINES.map(
      (l, i) => `<div class="aa-line${i === st.line ? " on" : ""}">${l}</div>`,
    ).join("")}</div>` +
    '<div class="aa-slot"><div class="aa-slot-name">x</div>' +
    `<div class="aa-word ${st.kind}"><div class="aa-pay">${st.payload}</div><div class="aa-tag">${st.tag}</div></div>` +
    '<div class="aa-slot-type">Tagged&lt;Object&gt;</div></div>' +
    `<div class="aa-arrow${st.target ? " on" : ""}">→</div>` +
    '<div class="aa-area"><div class="aa-area-name">メモリ</div><div class="aa-objs">' +
    objHtml(st.str, "str", "String", '"hi"') +
    objHtml(st.obj, "obj", "JSObject", "{}") +
    "</div></div></div>" +
    '<div class="aa-counters">' +
    `<div><span>xに入れた値</span><span class="aa-v">${st.count}</span><span class="aa-u">個</span></div>` +
    '<div><span>C++の型が変わった回数</span><span class="aa-v">0</span><span class="aa-u">回</span></div>' +
    "</div>";
  const frames: Frame[] = [];
  const push = (delay: number) => frames.push({ html: draw(), delay });
  st.phase = "xの箱は1個だけ";
  push(180);
  st.line = 0;
  st.count = 1;
  st.kind = "smi";
  st.payload = "整数 1";
  st.tag = "0";
  st.phase = "1は箱の中にそのまま入る";
  push(260);
  st.line = 1;
  st.count = 2;
  st.str = true;
  st.target = "str";
  st.kind = "ptr";
  st.payload = '"hi"の置き場所';
  st.tag = "1";
  st.phase = '"hi"はメモリに置いて、箱には置き場所を入れる';
  push(260);
  st.line = 2;
  st.count = 3;
  st.obj = true;
  st.target = "obj";
  st.payload = "{}の置き場所";
  st.phase = "{}もメモリに置いて、箱には置き場所を入れる";
  push(260);
  st.phase = "xの型はずっとTagged&lt;Object&gt;";
  push(350);
  return frames;
};

const frames = buildFrames();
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
.any-anim .aa-line {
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
  grid-template-columns: 170px 270px 30px 1fr;
  gap: 14px;
  align-items: center;
  margin-top: 30px;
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
.any-anim .aa-slot-type {
  font:
    700 14px "PT Mono",
    ui-monospace,
    Menlo,
    monospace;
  margin-top: 8px;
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
