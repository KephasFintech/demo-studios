<script setup lang="ts">
import type { PolishSection } from '../data/polishThemes';

defineProps<{
    sections: PolishSection[];
    activeIndex: number;
}>();

const emit = defineEmits<{ select: [index: number] }>();
</script>

<template>
    <nav aria-label="Navegación principal" class="z-30 flex justify-center px-3 pt-2 pb-[max(0.85rem,env(safe-area-inset-bottom))] sm:px-4 sm:pb-5">
        <div class="glass-dark inline-flex max-w-full items-center gap-0.5 rounded-full p-1 sm:gap-1 sm:p-1.5">
            <button
                v-for="(sec, idx) in sections"
                :key="sec.id"
                type="button"
                class="flex items-center gap-1.5 rounded-full px-2.5 py-1.5 text-[11px] font-semibold transition-all duration-300 sm:gap-2 sm:px-4 sm:py-2 sm:text-xs"
                :class="activeIndex === idx ? 'bg-white text-[#141218] shadow-sm' : 'text-white/70 hover:bg-white/10 hover:text-white'"
                @click="emit('select', idx)"
            >
                <span
                    class="h-1.5 w-1.5 rounded-full transition-transform duration-300 sm:h-2 sm:w-2"
                    :class="activeIndex === idx ? 'scale-110' : 'opacity-80'"
                    :style="{ backgroundColor: sec.color }"
                />
                <span>{{ sec.label }}</span>
            </button>
        </div>
    </nav>
</template>
