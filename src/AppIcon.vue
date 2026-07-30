<script setup lang="ts">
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

withDefaults(
  defineProps<{
    name: IconName
    size?: number
  }>(),
  { size: 20 },
)
</script>

<template>
  <svg
    :width="size"
    :height="size"
    viewBox="0 0 24 24"
    :fill="name === 'play' || name === 'pause' ? 'currentColor' : 'none'"
    :stroke="name === 'play' || name === 'pause' ? 'none' : 'currentColor'"
    stroke-width="1.8"
    stroke-linecap="round"
    stroke-linejoin="round"
    aria-hidden="true"
  >
    <template v-if="name === 'play'">
      <path d="m7.5 4.7 11 7.3-11 7.3V4.7Z" />
    </template>
    <template v-else-if="name === 'pause'">
      <rect x="6" y="4" width="4" height="16" rx="1" />
      <rect x="14" y="4" width="4" height="16" rx="1" />
    </template>
    <template v-else-if="name === 'reset'">
      <path d="M20 7v5h-5" />
      <path d="M18.7 16a8 8 0 1 1 .2-8.1L20 12" />
    </template>
    <template v-else-if="name === 'volume'">
      <path d="M11 5 6 9H3v6h3l5 4V5Z" />
      <path d="M15.5 8.5a5 5 0 0 1 0 7" />
      <path d="M18 6a9 9 0 0 1 0 12" />
    </template>
    <template v-else-if="name === 'help'">
      <circle cx="12" cy="12" r="9" />
      <path d="M9.8 9a2.4 2.4 0 1 1 3.7 2c-1 .6-1.5 1.1-1.5 2.4" />
      <path d="M12 17h.01" />
    </template>
    <template v-else-if="name === 'settings'">
      <circle cx="12" cy="12" r="3" />
      <path d="M19.4 15a1.7 1.7 0 0 0 .3 1.9l.1.1-2.8 2.8-.1-.1a1.7 1.7 0 0 0-1.9-.3 1.7 1.7 0 0 0-1 1.6v.2h-4V21a1.7 1.7 0 0 0-1-1.6 1.7 1.7 0 0 0-1.9.3l-.1.1L4.2 17l.1-.1a1.7 1.7 0 0 0 .3-1.9A1.7 1.7 0 0 0 3 14H2.8v-4H3a1.7 1.7 0 0 0 1.6-1 1.7 1.7 0 0 0-.3-1.9L4.2 7 7 4.2l.1.1a1.7 1.7 0 0 0 1.9.3A1.7 1.7 0 0 0 10 3v-.2h4V3a1.7 1.7 0 0 0 1 1.6 1.7 1.7 0 0 0 1.9-.3l.1-.1L19.8 7l-.1.1a1.7 1.7 0 0 0-.3 1.9 1.7 1.7 0 0 0 1.6 1h.2v4H21a1.7 1.7 0 0 0-1.6 1Z" />
    </template>
    <template v-else-if="name === 'metronome'">
      <path d="m8 4-3 16h14L16 4H8Z" />
      <path d="m13 5-2 9" />
      <path d="M9 16h6" />
    </template>
    <template v-else-if="name === 'mic'">
      <rect x="9" y="3" width="6" height="12" rx="3" />
      <path d="M5.5 11a6.5 6.5 0 0 0 13 0" />
      <path d="M12 17.5V21" />
    </template>
    <template v-else-if="name === 'replay'">
      <path d="M5 9V5l-3 3 3 3V9a7 7 0 1 1 1.5 7" />
    </template>
    <template v-else-if="name === 'score'">
      <rect x="4" y="3" width="16" height="18" rx="2" />
      <path d="M8 8h8M8 12h8M8 16h5" />
    </template>
    <template v-else-if="name === 'message'">
      <path d="M4 5h16v12H8l-4 3V5Z" />
      <path d="M8 10h.01M12 10h.01M16 10h.01" />
    </template>
    <template v-else-if="name === 'mail'">
      <rect x="3" y="5" width="18" height="14" rx="2" />
      <path d="m4 7 8 6 8-6" />
    </template>
    <template v-else-if="name === 'logout'">
      <path d="M10 5H5v14h5" />
      <path d="M13 8l4 4-4 4M8 12h9" />
    </template>
    <template v-else-if="name === 'wifi'">
      <path d="M4 10a12 12 0 0 1 16 0M7 13a8 8 0 0 1 10 0M10 16a3 3 0 0 1 4 0" />
      <circle cx="12" cy="19" r=".7" fill="currentColor" stroke="none" />
    </template>
    <template v-else>
      <path d="M9 18V6l10-2v12" />
      <circle cx="6" cy="18" r="3" />
      <circle cx="16" cy="16" r="3" />
    </template>
  </svg>
</template>
