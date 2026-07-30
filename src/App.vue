<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from "vue"

import AppIcon from "./AppIcon.vue"
import HandIcon from "./HandIcon.vue"

type Tone = "cyan" | "violet" | "pink"
type Side = "left" | "right"
type IconName =
  | "music"
  | "play"
  | "pause"
  | "reset"
  | "volume"
  | "help"
  | "settings"
  | "metronome"
  | "mic"
  | "replay"
  | "score"
  | "message"
  | "mail"
  | "logout"
  | "wifi"

type Note = {
  lane: number
  top: string
  height: string
  tone: Tone
  delay: string
}

const songs = [
  { name: "Canon in D", artist: "Johann Pachelbel" },
  { name: "River Flows in You", artist: "Yiruma" },
  { name: "小星星", artist: "儿童歌曲" },
  { name: "天空之城", artist: "久石让" },
  { name: "我的钢琴曲五", artist: "石进" },
  { name: "梦中的婚礼", artist: "Richard Clayderman" },
]

const keys = [
  { number: 1, keyName: "A", tone: "cyan" as Tone },
  { number: 2, keyName: "S", tone: "cyan" as Tone },
  { number: 3, keyName: "D", tone: "violet" as Tone },
  { number: 4, keyName: "F", tone: "violet" as Tone },
  { number: 5, keyName: "J", tone: "pink" as Tone },
  { number: 6, keyName: "K", tone: "pink" as Tone },
  { number: 7, keyName: "L", tone: "pink" as Tone },
  { number: 8, keyName: ";", tone: "pink" as Tone },
]

const leftKeys = keys.slice(0, 4)
const rightKeys = keys.slice(4)
const sides: Side[] = ["left", "right"]
const lanes = [0, 1, 2, 3]
const leftLaneNumbers = [1, 2, 3, 4]
const rightLaneNumbers = [5, 6, 7, 8]
const scoreDots = [
  { cx: 0, cy: 43 },
  { cx: 57, cy: 33 },
  { cx: 118, cy: 16 },
  { cx: 143, cy: 19 },
  { cx: 167, cy: 12 },
  { cx: 205, cy: 4 },
]

const tools: { icon: IconName; label: string }[] = [
  { icon: "metronome", label: "节拍器" },
  { icon: "mic", label: "录音" },
  { icon: "replay", label: "回放" },
  { icon: "score", label: "谱面" },
]

const leftNotes: Note[] = [
  { lane: 0, top: "39%", height: "30px", tone: "cyan", delay: "0s" },
  { lane: 1, top: "69%", height: "29px", tone: "cyan", delay: ".8s" },
  { lane: 2, top: "29%", height: "33px", tone: "violet", delay: ".2s" },
  { lane: 2, top: "42%", height: "45%", tone: "violet", delay: "1.1s" },
  { lane: 3, top: "18%", height: "38%", tone: "violet", delay: ".55s" },
]

const rightNotes: Note[] = [
  { lane: 0, top: "58%", height: "30px", tone: "cyan", delay: ".8s" },
  { lane: 1, top: "17%", height: "62px", tone: "cyan", delay: ".2s" },
  { lane: 1, top: "33%", height: "55%", tone: "cyan", delay: "1.1s" },
  { lane: 2, top: "24%", height: "30px", tone: "pink", delay: ".4s" },
  { lane: 2, top: "60%", height: "29px", tone: "pink", delay: "1s" },
  { lane: 3, top: "38%", height: "29px", tone: "pink", delay: ".7s" },
]

const activeSong = ref(0)
const playing = ref(false)
const speed = ref(100)
const volume = ref(58)
const practiceMode = ref("自由练习")
const difficulty = ref("中等")
const activeKeys = ref(new Set<string>())

const allowedKeys = new Set(keys.map((key) => key.keyName))
const normalizeKey = (key: string) => (key === ";" ? ";" : key.toUpperCase())
const notesForLane = (notes: Note[], lane: number) => notes.filter((note) => note.lane === lane)

function setKeyState(key: string, pressed: boolean) {
  const normalizedKey = normalizeKey(key)
  if (!allowedKeys.has(normalizedKey)) return

  const next = new Set(activeKeys.value)
  if (pressed) next.add(normalizedKey)
  else next.delete(normalizedKey)
  activeKeys.value = next
}

function onKeyDown(event: KeyboardEvent) {
  setKeyState(event.key, true)
}

function onKeyUp(event: KeyboardEvent) {
  setKeyState(event.key, false)
}

function keysForSide(side: Side) {
  return side === "left" ? leftKeys : rightKeys
}

function notesForSide(side: Side) {
  return side === "left" ? leftNotes : rightNotes
}

function laneNumbersForSide(side: Side) {
  return side === "left" ? leftLaneNumbers : rightLaneNumbers
}

onMounted(() => {
  window.addEventListener("keydown", onKeyDown)
  window.addEventListener("keyup", onKeyUp)
})

onBeforeUnmount(() => {
  window.removeEventListener("keydown", onKeyDown)
  window.removeEventListener("keyup", onKeyUp)
})
</script>

<template>
  <main class="neon-app">
    <header class="topbar">
      <div class="brand-area">
        <div class="brand-mark" aria-label="Neon Piano">
          <span>♫</span>
          <i />
        </div>
        <div>
          <div class="brand-name">NEON PIANO</div>
          <div class="brand-tagline">— 让练琴更好玩 —</div>
        </div>
      </div>

      <label class="mode-select">
        <span>练习模式</span>
        <select v-model="practiceMode" aria-label="练习模式">
          <option>自由练习</option>
          <option>节奏训练</option>
          <option>挑战模式</option>
        </select>
      </label>

      <div class="hero-logo">
        <div class="sound-wave left-wave" />
        <div class="neon-title"><em>Neon</em> <strong>Piano</strong></div>
        <div class="hero-sub"><span>▥</span> 指尖钢琴训练 <span>▥</span></div>
      </div>

      <div class="header-controls">
        <div class="compact-control speed-control">
          <span class="control-label">速度</span>
          <div class="stepper">
            <button aria-label="降低速度" @click="speed = Math.max(60, speed - 10)">−</button>
            <b>{{ speed }}%</b>
            <button aria-label="提高速度" @click="speed = Math.min(140, speed + 10)">＋</button>
          </div>
        </div>
        <label class="compact-control difficulty-control">
          <span class="control-label">难度</span>
          <select v-model="difficulty" aria-label="难度">
            <option>简单</option>
            <option>中等</option>
            <option>困难</option>
          </select>
        </label>
        <label class="compact-control volume-control">
          <span class="control-label">音量</span>
          <div>
            <AppIcon name="volume" :size="18" />
            <input v-model.number="volume" type="range" min="0" max="100" aria-label="音量" />
          </div>
        </label>
      </div>

      <div class="top-actions">
        <button aria-label="帮助"><AppIcon name="help" /></button>
        <button aria-label="设置"><AppIcon name="settings" /></button>
        <button class="avatar" aria-label="个人中心"><span>♬</span></button>
      </div>
    </header>

    <div class="dashboard">
      <aside class="left-sidebar">
        <section class="glass-panel song-panel">
          <div class="panel-title">
            <div><b>选择曲目</b><span>/ &nbsp;SONG SELECT</span></div>
            <i />
          </div>
          <div class="song-list">
            <button
              v-for="(song, index) in songs"
              :key="song.name"
              class="song-item"
              :class="{ active: activeSong === index }"
              @click="activeSong = index"
            >
              <span class="song-icon"><AppIcon name="music" :size="22" /></span>
              <span class="song-copy"><b>{{ song.name }}</b><small>{{ song.artist }}</small></span>
              <span class="song-number">{{ index + 1 }}</span>
              <span v-if="activeSong === index" class="equalizer"><i /><i /><i /><i /><i /><i /></span>
            </button>
          </div>
          <button class="more-songs"><AppIcon name="music" :size="16" /> 更多曲目</button>
        </section>

        <section class="glass-panel tools-panel">
          <div class="panel-title">
            <div><b>工具</b><span>/ &nbsp;TOOLS</span></div>
            <i />
          </div>
          <div class="tool-grid">
            <button v-for="tool in tools" :key="tool.label">
              <span><AppIcon :name="tool.icon" :size="20" /></span>
              <small>{{ tool.label }}</small>
            </button>
          </div>
        </section>

        <section class="glass-panel challenge-panel">
          <button class="challenge-close" aria-label="关闭">×</button>
          <div class="challenge-gem"><div>♬</div></div>
          <div class="challenge-copy"><h3>每日挑战</h3><p>完成挑战获得奖励!</p><button>去挑战</button></div>
          <div class="gift">🎁</div>
        </section>
      </aside>

      <section class="center-stage">
        <div class="stage-controls">
          <div class="transport">
            <button class="play-button" :class="{ playing }" @click="playing = !playing">
              <AppIcon :name="playing ? 'pause' : 'play'" :size="19" />
              {{ playing ? "正在演奏" : "开始演奏" }}
            </button>
            <button class="transport-button" @click="playing = false"><AppIcon name="pause" :size="17" /> 暂停</button>
            <button class="transport-button"><AppIcon name="reset" :size="19" /> 重新开始</button>
          </div>
          <div class="track-progress">
            <div><b>{{ songs[activeSong]?.name }}</b><span>00:45 <i>/</i> 03:28</span></div>
            <div class="progress-rail"><span /></div>
          </div>
        </div>

        <div class="playing-stage" :class="{ 'is-playing': playing }">
          <template v-for="side in sides" :key="side">
            <div class="play-side" :class="side">
              <div class="fall-zone" :class="side">
                <div class="lane-heads">
                  <span v-for="number in laneNumbersForSide(side)" :key="number">{{ number }}</span>
                </div>
                <div class="lanes"><i v-for="lane in lanes" :key="lane" /></div>
                <div class="note-grid">
                  <div v-for="lane in lanes" :key="lane" class="note-lane">
                    <span
                      v-for="(note, index) in notesForLane(notesForSide(side), lane)"
                      :key="`${note.lane}-${index}`"
                      class="falling-note"
                      :class="note.tone"
                      :style="{ top: note.top, height: note.height, animationDelay: note.delay }"
                    />
                  </div>
                </div>
                <div class="hit-line"><i /><i /><i /><i /></div>
                <div class="spark-row"><span /><span /><span /><span /></div>
              </div>
              <div class="key-bank">
                <button
                  v-for="item in keysForSide(side)"
                  :key="item.keyName"
                  class="piano-key"
                  :class="[item.tone, { pressed: activeKeys.has(item.keyName) }]"
                  :aria-label="`${item.keyName} 键`"
                >
                  <span class="key-number">{{ item.number }}</span>
                  <b>{{ item.keyName }}</b>
                  <HandIcon :size="25" />
                </button>
              </div>
              <div class="hand-label">
                <i />
                <span><HandIcon :size="19" /> {{ side === "left" ? "左手 / LEFT HAND" : "右手 / RIGHT HAND" }}</span>
                <i />
              </div>
            </div>

            <div v-if="side === 'left'" class="hand-divider">
              <div class="divider-orbit"><span /><span /><span /></div>
              <div class="wave-bars">▥</div>
              <b>双手分区</b>
              <small>DUAL HAND</small>
            </div>
          </template>
        </div>
      </section>

      <aside class="right-sidebar">
        <section class="glass-panel stats-panel">
          <div class="panel-title">
            <div><b>实时数据</b><span>/ &nbsp;REAL TIME</span></div>
            <i />
          </div>
          <div class="stat-card score-card">
            <div class="stat-heading"><span>分数&nbsp; / SCORE</span><em>NEW RECORD!</em></div>
            <strong>128,560</strong>
            <svg class="score-chart" viewBox="0 0 210 50" preserveAspectRatio="none" aria-hidden="true">
              <defs><linearGradient id="chartFill" x1="0" y1="0" x2="0" y2="1"><stop stop-color="#e854ff" stop-opacity=".42" /><stop offset="1" stop-color="#e854ff" stop-opacity="0" /></linearGradient></defs>
              <path d="M0 43L22 43L40 43L57 33L73 40L93 41L108 33L118 16L132 30L143 19L154 31L167 12L178 28L190 24L205 4V50H0Z" fill="url(#chartFill)" />
              <path d="M0 43L22 43L40 43L57 33L73 40L93 41L108 33L118 16L132 30L143 19L154 31L167 12L178 28L190 24L205 4" fill="none" stroke="#e854ff" stroke-width="1.4" />
              <circle v-for="dot in scoreDots" :key="dot.cx" :cx="dot.cx" :cy="dot.cy" r="2" fill="#ff77ff" />
            </svg>
          </div>
          <div class="stat-card combo-card">
            <div class="stat-heading"><span>连击&nbsp; / COMBO</span></div>
            <strong>256</strong><em>PERFECT!</em>
          </div>
          <div class="stat-card accuracy-card">
            <div><div class="stat-heading"><span>准确率&nbsp; / ACCURACY</span></div><strong>98.72%</strong></div>
            <div class="accuracy-ring"><span /></div>
          </div>
          <div class="stat-card bpm-card">
            <div><div class="stat-heading"><span>当前 BPM</span></div><strong>88</strong></div>
            <svg class="bpm-chart" viewBox="0 0 150 55" preserveAspectRatio="none" aria-hidden="true">
              <path d="M0 35h18l7-4 7-22 8 35 8-22 7 13 9-7 8 19 8-31 7 18 9-5 9 9 10-29 10 26 14-8 14 12" fill="none" stroke="url(#bpmLine)" stroke-width="1.5" />
              <defs><linearGradient id="bpmLine"><stop stop-color="#00d9f5" /><stop offset="1" stop-color="#7656ff" /></linearGradient></defs>
            </svg>
          </div>
          <div class="stat-card hits-card">
            <div class="stat-heading"><span>已弹 / 待续</span></div>
            <strong><span>356</span> / <em>892</em></strong>
          </div>
          <div class="stat-card rank-card">
            <div class="stat-heading"><span>评价&nbsp; / RANK</span></div>
            <div class="rank-badge">
              <div class="orbit orbit-one" /><div class="orbit orbit-two" />
              <b>S</b><span class="star one">★</span><span class="star two">★</span>
            </div>
          </div>
        </section>
      </aside>
    </div>

    <footer class="bottom-status">
      <div class="online"><AppIcon name="wifi" :size="18" /> 在线</div>
      <i />
      <button aria-label="消息"><AppIcon name="message" :size="18" /></button>
      <button aria-label="邮件"><AppIcon name="mail" :size="18" /></button>
      <button aria-label="退出"><AppIcon name="logout" :size="18" /></button>
    </footer>
  </main>
</template>
