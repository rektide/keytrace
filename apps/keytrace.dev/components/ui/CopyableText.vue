<template>
  <component
    :is="href ? 'a' : 'span'"
    :href="href"
    :target="href ? '_blank' : undefined"
    :rel="href ? 'noopener noreferrer' : undefined"
    :title="copied ? 'Copied!' : title || 'Click to copy'"
    class="cursor-pointer select-all"
    @click="copy"
  >
    <slot>{{ value }}</slot>
  </component>
</template>

<script setup lang="ts">
import { ref } from "vue";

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
  const textToCopy = props.value || (event.target as HTMLElement)?.textContent?.trim() || "";
  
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
