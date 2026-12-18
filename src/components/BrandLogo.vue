<script setup lang="ts">
import BrandMark from './BrandMark.vue';

withDefaults(defineProps<{
  size?: 'sm' | 'md' | 'lg';
  showTitle?: boolean;
  showSubtitle?: boolean;
  layout?: 'vertical' | 'horizontal';
  titleClass?: string;
}>(), {
  layout: 'vertical',
  showTitle: true,
});
</script>

<template>
  <div
    class="flex items-center justify-center"
    :class="{
      'flex-col': layout === 'vertical',
      'flex-row gap-2': layout === 'horizontal'
    }"
  >
    <div
      class="bg-bf-navy dark:bg-transparent text-white rounded-xl dark:rounded-none flex items-center justify-center flex-shrink-0"
      :class="{
        'h-9 w-9': size === 'sm',
        'h-12 w-12': size === 'md' || !size,
        'h-16 w-16': size === 'lg'
      }"
      role="img"
      aria-label="Faz o Simples"
    >
      <BrandMark :size="size === 'sm' ? 30 : size === 'lg' ? 56 : 42" draw="once" />
    </div>

    <div
      v-if="showTitle || showSubtitle"
      :class="{
        'text-center mt-1': layout === 'vertical',
        'text-left': layout === 'horizontal'
      }"
    >
      <h1
        v-if="showTitle"
        class="font-bold leading-tight"
        :class="[
          titleClass || 'text-foreground',
          {
            'text-sm': size === 'sm',
            'text-xl': size === 'md' || !size,
            'text-2xl': size === 'lg'
          }
        ]"
      >
        Faz o Simples
      </h1>
      <span
        v-if="showSubtitle"
        class="block font-semibold text-bf-green-primary tracking-widest uppercase"
        :class="{
          'text-[10px]': size === 'sm',
          'text-xs': size === 'md' || !size,
          'text-sm': size === 'lg'
        }"
      >
        Fair Play
      </span>
    </div>
  </div>
</template>
