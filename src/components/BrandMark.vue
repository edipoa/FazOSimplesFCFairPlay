<script setup lang="ts">
/** Símbolo da marca: escudo em currentColor, check verde. `loop` repete o risco, `once` risca só ao montar. */
withDefaults(defineProps<{ size?: number; draw?: 'loop' | 'once' }>(), { size: 40 });
</script>

<template>
  <svg viewBox="330 315 1360 1035" :width="size" :height="size * 1035 / 1360" :class="['bf-mark', draw && `bf-mark-${draw}`]" aria-hidden="true">
    <path fill="currentColor" d="M490 718L540 390Q550 340 600 337L1458 350L1205 485L673 481L625 785Q570 725 490 718Z" />
    <path fill="currentColor" d="M615 1220L737 1138Q800 1190 885 1188C1010 1183 1135 1070 1147 950L1160 843L1328 722L1290 975C1250 1190 1070 1335 878 1335C770 1335 680 1290 615 1220Z" />
    <path class="bf-check" fill="#00C853" d="M342 812Q400 791 450 794Q555 800 622 930Q1100 610 1675 327Q1200 750 575 1151Z" />
  </svg>
</template>

<style>
.bf-mark { flex-shrink: 0; overflow: visible; }
/* sem fill-mode: parado (ou com movimento reduzido) o check aparece inteiro */
.bf-mark-loop .bf-check { animation: bf-risco 3.2s cubic-bezier(.7,0,.2,1) infinite; }
.bf-mark-once .bf-check { animation: bf-risco-uma .8s .2s cubic-bezier(.7,0,.2,1) backwards; }
@keyframes bf-risco { 0% { clip-path: inset(0 100% 0 0); } 30%, 90% { clip-path: inset(0 0 0 0); } 100% { clip-path: inset(0 0 0 100%); } }
@keyframes bf-risco-uma { from { clip-path: inset(0 100% 0 0); } to { clip-path: inset(0 0 0 0); } }
@media (prefers-reduced-motion: reduce) { .bf-mark .bf-check { animation: none; } }
</style>
