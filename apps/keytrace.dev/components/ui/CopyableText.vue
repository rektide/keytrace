<template>
  <span class="group/copy inline-flex items-center gap-1">
    <component
      :is="href ? 'a' : 'span'"
      :href="href"
      :target="href ? '_blank' : undefined"
      :rel="href ? 'noopener noreferrer' : undefined"
      class="cursor-pointer select-all"
      @click="copy"
    >
      <slot>{{ value }}</slot>
    </component>
    <span
      class="inline-flex items-center justify-center w-5 h-5 rounded border border-zinc-700 bg-zinc-800/50 opacity-0 group-hover/copy:opacity-100 transition-opacity cursor-pointer"
      :title="copied ? 'Copied!' : title || 'Click to copy'"
      @click="copy"
    >
      <Transition name="fade" mode="out-in">
        <CheckIcon v-if="copied" key="check" class="w-3 h-3 text-verified" />
        <ClipboardIcon v-else key="copy" class="w-3 h-3 text-zinc-400" />
      </Transition>
    </span>
  </span>
</template>

<script setup lang="ts">
import { ref } from "vue";
import { Check as CheckIcon, Clipboard as ClipboardIcon } from "lucide-vue-next";

const props = defineProps<{
  /** The value to copy to clipboard. If not provided, uses slot text content. */
  value?: string;
  /** Optional href to make this a link. Link click will also trigger copy. */
  href?: string;
  /** Custom title tooltip. Defaults to "Click to copy". */
  title?: string;
}>();

const emit = defineEmits<{
  copied: [value: string];
}>();

const copied = ref(false);

async function copy(event: MouseEvent) {
  // Don't prevent default - let links still navigate
  const textToCopy = props.value || (event.target as HTMLElement)?.closest('.group\\/copy')?.querySelector('a, span:first-child')?.textContent?.trim() || "";
  
  if (!textToCopy) return;

  try {
    await navigator.clipboard.writeText(textToCopy);
    copied.value = true;
    emit("copied", textToCopy);
    
    setTimeout(() => {
      copied.value = false;
    }, 2000);
  } catch {
    // Clipboard API may not be available
  }
}
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.15s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
