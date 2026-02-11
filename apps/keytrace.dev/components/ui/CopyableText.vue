<template>
  <span class="group/copy inline-flex items-center gap-1">
    <component
      :is="href ? 'a' : 'span'"
      ref="textRef"
      :href="href"
      :target="href ? '_blank' : undefined"
      :rel="href ? 'noopener noreferrer' : undefined"
      :aria-describedby="tooltipId"
      class="cursor-pointer select-all"
      @click="copy"
    >
      <slot>{{ value }}</slot>
    </component>
    <!-- 
      Copy button with popover hint for the tooltip.
      Uses popover="hint" for modern browsers (Chrome 133+) with fallback styling.
      The button is the accessible trigger; the popover provides visual hint on hover.
    -->
    <button
      type="button"
      :aria-label="copied ? 'Copied to clipboard' : 'Copy to clipboard'"
      :aria-pressed="copied"
      class="inline-flex items-center justify-center w-5 h-5 rounded border border-zinc-700 bg-zinc-800/50 opacity-0 group-hover/copy:opacity-100 focus:opacity-100 transition-opacity"
      @click.stop="copy"
      @mouseenter="showTooltip"
      @mouseleave="hideTooltip"
      @focus="showTooltip"
      @blur="hideTooltip"
    >
      <Transition name="fade" mode="out-in">
        <CheckIcon v-if="copied" key="check" class="w-3 h-3 text-verified" aria-hidden="true" />
        <ClipboardIcon v-else key="copy" class="w-3 h-3 text-zinc-400" aria-hidden="true" />
      </Transition>
    </button>
    <!-- Tooltip popover using popover="hint" API -->
    <span
      ref="tooltipRef"
      :id="tooltipId"
      role="tooltip"
      popover="hint"
      class="popover-tooltip rounded border border-zinc-700 bg-zinc-800 px-2 py-1 text-xs text-zinc-300 shadow-lg"
    >
      {{ copied ? 'Copied!' : title || 'Click to copy' }}
    </span>
    <!-- Live region for screen reader announcements -->
    <span 
      aria-live="polite" 
      aria-atomic="true" 
      class="sr-only"
    >
      {{ announcement }}
    </span>
  </span>
</template>

<script setup lang="ts">
import { ref, useId, watch } from "vue";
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

const tooltipId = useId();
const textRef = ref<HTMLElement | null>(null);
const tooltipRef = ref<HTMLElement | null>(null);
const copied = ref(false);
const announcement = ref("");

function showTooltip() {
  tooltipRef.value?.showPopover?.();
}

function hideTooltip() {
  tooltipRef.value?.hidePopover?.();
}

// Watch copied state to announce changes
watch(copied, (isCopied) => {
  if (isCopied) {
    announcement.value = "Copied to clipboard";
  } else {
    announcement.value = "";
  }
});

async function copy(event: MouseEvent) {
  // Don't prevent default - let links still navigate
  const textToCopy = props.value || textRef.value?.textContent?.trim() || "";
  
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

/* Screen reader only - visually hidden but accessible */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

/* Popover tooltip positioning and styling */
.popover-tooltip {
  /* Reset browser popover defaults */
  margin: 0;
  padding: 0.25rem 0.5rem;
  
  /* Position near the button using anchor positioning where supported */
  inset: unset;
  position-area: top;
  position-try-fallbacks: flip-block;
  
  /* Fallback for browsers without anchor positioning */
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  margin-bottom: 0.25rem;
  
  /* Ensure it's above other content */
  z-index: 50;
}

/* Fallback for browsers that don't support popover="hint" - use CSS hover */
@supports not (popover: hint) {
  .popover-tooltip {
    display: none;
    position: absolute;
  }
  
  .group\/copy:hover .popover-tooltip,
  .group\/copy:focus-within .popover-tooltip {
    display: block;
  }
}
</style>
