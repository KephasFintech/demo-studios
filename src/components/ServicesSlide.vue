<script setup lang="ts">
import type { PublicCatalogResponse } from '../composables/useStudioCatalog';

defineProps<{
    accentColor: string;
    loading: boolean;
    error: string | null;
    isConfigured: boolean;
    catalog: PublicCatalogResponse | null;
    whatsappLink: (serviceName?: string) => string;
}>();

const demoItems = [
    { ulid: 'd1', name: 'Set Acrílico Esculpido', tag: 'Servicio · Medio', duration: '120 min', price: '30', cta: 'Agendar →' },
    { ulid: 'd2', name: 'Cat-Eye / Efecto Perla', tag: 'Servicio · Largo', duration: '120 min', price: '35', cta: 'Agendar →' },
    { ulid: 'd3', name: 'Semipermanente Rubber', tag: 'Servicio · Corto', duration: '60 min', price: '18', cta: 'Agendar →' },
    { ulid: 'd4', name: 'Mantenimiento 21 Días', tag: 'Servicio · Retoque', duration: '90 min', price: '22', cta: 'Agendar →' },
    { ulid: 'd5', name: 'Curso Inicial de Acrílico', tag: 'Curso · 3 días · Certificado', duration: 'Cupos limitados', price: '120', cta: 'Inscribirme →' },
    { ulid: 'd6', name: 'Perfeccionamiento Cat-Eye', tag: 'Curso · 1 día · Intensivo', duration: 'Incluye guía', price: '65', cta: 'Inscribirme →' },
];
</script>

<template>
    <div class="mx-auto w-full max-w-6xl px-4 py-4 pb-6 sm:px-6 lg:flex lg:min-h-full lg:flex-col lg:justify-center lg:py-0">
        <div class="mb-4 flex flex-wrap items-end justify-between gap-2 sm:mb-5 sm:gap-3">
            <div>
                <p class="text-[10px] font-semibold tracking-[0.22em] uppercase" :style="{ color: accentColor }">
                    Catálogo sincronizado en vivo
                </p>
                <h2 class="font-editorial mt-1 text-2xl text-white sm:text-4xl">Servicios y Cursos</h2>
            </div>
            <span class="glass-pill rounded-full px-3 py-1 text-[11px] font-semibold text-white/80 sm:px-3.5 sm:py-1.5">
                Studio Lumière · USD
            </span>
        </div>

        <div class="grid gap-3 sm:grid-cols-2 sm:gap-4 lg:grid-cols-3">
            <article
                v-for="item in demoItems"
                :key="item.ulid"
                class="glass-dark flex flex-col justify-between rounded-[24px] p-5 transition hover:-translate-y-0.5 hover:border-white/30"
            >
                <div>
                    <div class="flex items-start justify-between gap-2">
                        <h3 class="text-base font-bold text-white">{{ item.name }}</h3>
                        <span class="shrink-0 rounded-full bg-white/12 px-2.5 py-0.5 text-[10px] font-semibold text-white/90">
                            {{ item.tag }}
                        </span>
                    </div>
                    <p class="mt-1 text-xs text-white/60">{{ item.duration }}</p>
                </div>

                <div class="mt-5 flex items-end justify-between border-t border-white/10 pt-3.5">
                    <div>
                        <p class="text-[10px] tracking-wider text-white/50 uppercase">Inversión</p>
                        <p class="text-2xl font-bold text-white tabular-nums">
                            ${{ item.price }}
                            <span class="text-xs font-normal text-white/60">USD</span>
                        </p>
                    </div>
                    <a
                        :href="whatsappLink(item.name)"
                        target="_blank"
                        rel="noopener noreferrer"
                        class="rounded-xl bg-white px-3.5 py-2 text-xs font-bold text-[#141218] transition hover:bg-white/90"
                    >
                        {{ item.cta }}
                    </a>
                </div>
            </article>
        </div>
    </div>
</template>
