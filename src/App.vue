<script setup lang="ts">
import { computed, ref } from 'vue';
import PolishMenuDock from './components/PolishMenuDock.vue';
import GallerySlide from './components/GallerySlide.vue';
import ServicesSlide from './components/ServicesSlide.vue';
import PoliciesSlide from './components/PoliciesSlide.vue';
import { POLISH_SECTIONS } from './data/polishThemes';
import { useStudioCatalog } from './composables/useStudioCatalog';
import { useParallax25D } from './composables/useParallax25D';

const { loading, error, data, isConfigured } = useStudioCatalog();
const { spotlightPosition, portraitTransform } = useParallax25D();

const demoInstagramUrl = 'https://www.alcestech.dev/proyectos';
function demoWhatsappLink(serviceName?: string): string {
    const text = serviceName
        ? `Hola! Me interesa agendar o recibir información sobre: ${serviceName}.`
        : 'Hola! Quiero consultar disponibilidad para una cita o curso.';
    return `https://wa.me/584120212878?text=${encodeURIComponent(text)}`;
}

const activeIndex = ref<number>(0);
const activeTheme = computed(() => POLISH_SECTIONS[activeIndex.value] ?? POLISH_SECTIONS[0]);

function selectSection(index: number): void {
    activeIndex.value = index;
}
</script>

<template>
    <div class="relative flex h-[100dvh] w-screen flex-col justify-between overflow-hidden bg-[#09080c] text-white">
        <!-- FULL-BLEED DARKENED LUXURY NAIL STUDIO BACKDROP -->
        <div class="pointer-events-none absolute inset-0 z-0 overflow-hidden">
            <img
                src="/images/look-negro.jpg"
                alt="Studio Lumière — Nail Art & Cursos"
                class="h-full w-full object-cover object-center opacity-70 will-change-transform"
                :style="{ transform: portraitTransform(1.04 + activeIndex * 0.012) }"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#09080c]/92 via-[#09080c]/46 to-[#09080c]/78" />
            <div class="absolute inset-0 bg-gradient-to-t from-[#09080c]/90 via-transparent to-[#09080c]/68" />
            <!-- Soft editorial ambient light -->
            <div
                class="absolute inset-0 transition-opacity duration-700"
                :style="{
                    background: `radial-gradient(circle at ${spotlightPosition.x}% ${spotlightPosition.y}%, ${activeTheme.glow} 0%, rgba(255,255,255,0.05) 20%, transparent 58%)`,
                    opacity: 0.72,
                }"
            />
        </div>

        <!-- Anti-theft Preview Ribbon -->
        <div class="relative z-30 flex items-center justify-center gap-2 border-b border-white/10 bg-[#09080c]/80 px-3 py-1.5 text-[10px] font-semibold tracking-[0.16em] text-white/75 uppercase backdrop-blur-md">
            <span class="h-1.5 w-1.5 rounded-full bg-emerald-400" />
            <span>Demo interactiva · Personalizable con tu marca</span>
            <a
                href="https://www.alcestech.dev/proyectos"
                target="_blank"
                rel="noopener noreferrer"
                class="rounded-full bg-white/12 px-2 py-0.5 text-white transition hover:bg-white/20"
            >
                alcestech.dev ↗
            </a>
        </div>

        <!-- Minimal Top Header -->
        <header class="relative z-20 mx-auto flex w-full max-w-6xl items-center justify-between px-4 pt-4 sm:px-6 sm:pt-5">
            <button type="button" class="flex items-center gap-3 text-left" @click="selectSection(0)">
                <div class="flex h-10 w-10 items-center justify-center rounded-2xl bg-white/10 font-editorial text-lg text-white ring-1 ring-white/25">
                    SL
                </div>
                <div class="leading-tight">
                    <p class="text-sm font-bold tracking-tight text-white">Studio Lumière</p>
                    <p class="text-[10px] font-semibold tracking-[0.18em] text-white/60 uppercase">Nail Art &amp; Academia</p>
                </div>
            </button>

            <div class="flex items-center gap-2">
                <a
                    :href="demoInstagramUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="glass-pill hidden rounded-full px-3.5 py-2 text-xs font-semibold text-white/85 transition hover:bg-white/15 sm:inline-flex"
                >
                    @tustudio.nails
                </a>
                <a
                    :href="demoWhatsappLink()"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="rounded-full bg-white px-4 py-2 text-xs font-bold text-[#141218] transition hover:bg-white/90"
                >
                    Agendar cita
                </a>
            </div>
        </header>

        <!-- SMOOTH HORIZONTAL 4-SLIDE CAROUSEL -->
        <main class="relative z-10 min-h-0 flex-1 overflow-hidden">
            <div
                class="carousel-track flex h-full w-full"
                :style="{ transform: `translateX(-${activeIndex * 100}%)` }"
            >
                <!-- SLIDE 0: INICIO -->
                <section class="dark-scroll flex h-full w-full shrink-0 items-center overflow-y-auto py-6">
                    <div class="mx-auto w-full max-w-6xl px-4 sm:px-6">
                        <div class="max-w-xl">
                            <span
                                class="glass-pill inline-flex items-center gap-2 rounded-full px-3.5 py-1 text-[10px] font-semibold tracking-[0.22em] uppercase"
                                :style="{ color: activeTheme.accentSoft }"
                            >
                                <span class="h-1.5 w-1.5 rounded-full" :style="{ backgroundColor: activeTheme.color }" />
                                Nail Studio &amp; Cursos · Vista Previa
                            </span>

                            <h1 class="font-editorial mt-4 text-5xl leading-[1.02] text-white sm:text-7xl">
                                Arte y precisión<br />
                                <span :style="{ color: activeTheme.color }" class="transition-colors duration-500">en cada set.</span>
                            </h1>

                            <p class="mt-4 max-w-md text-sm leading-relaxed text-white/80 sm:text-base">
                                Diseños exclusivos, formación profesional y cuidado real para tus manos. Explora nuestra galería, cursos y precios actualizados.
                            </p>

                            <div class="mt-7 flex flex-wrap gap-3">
                                <button
                                    type="button"
                                    class="rounded-2xl bg-white px-6 py-3.5 text-xs font-bold text-[#141218] transition hover:bg-white/90"
                                    @click="selectSection(1)"
                                >
                                    Ver Galería →
                                </button>
                                <button
                                    type="button"
                                    class="glass-pill rounded-2xl px-6 py-3.5 text-xs font-semibold text-white transition hover:bg-white/15"
                                    @click="selectSection(2)"
                                >
                                    Servicios y Cursos
                                </button>
                            </div>
                        </div>
                    </div>
                </section>

                <!-- SLIDE 1: GALERÍA -->
                <section class="dark-scroll h-full w-full shrink-0 overflow-y-auto">
                    <GallerySlide :accent-color="activeTheme.color" :whatsapp-link="demoWhatsappLink" />
                </section>

                <!-- SLIDE 2: SERVICIOS Y CURSOS -->
                <section class="dark-scroll h-full w-full shrink-0 overflow-y-auto">
                    <ServicesSlide
                        :accent-color="activeTheme.color"
                        :loading="loading"
                        :error="error"
                        :is-configured="isConfigured"
                        :catalog="data"
                        :whatsapp-link="demoWhatsappLink"
                    />
                </section>

                <!-- SLIDE 3: CITAS, POLÍTICAS Y UBICACIÓN -->
                <section class="dark-scroll h-full w-full shrink-0 overflow-y-auto">
                    <PoliciesSlide
                        :accent-color="activeTheme.color"
                        :booking-url="demoWhatsappLink()"
                        :instagram-url="demoInstagramUrl"
                    />
                </section>
            </div>
        </main>

        <!-- SLEEK COMPACT FLOATING BOTTOM PILL MENU -->
        <PolishMenuDock :sections="POLISH_SECTIONS" :active-index="activeIndex" @select="selectSection" />
    </div>
</template>
