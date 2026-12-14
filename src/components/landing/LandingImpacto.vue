<script setup>
import { Heart, Leaf, Plus } from '@lucide/vue';

const ejes = [
    {
        numero: '01',
        titulo: 'Más acceso',
        texto: 'Acercar medicamentos a quienes los necesitan.',
        icono: Plus,
    },
    {
        numero: '02',
        titulo: 'Menos desperdicio',
        texto: 'Promover el aprovechamiento responsable de los recursos.',
        icono: Leaf,
    },
    {
        numero: '03',
        titulo: 'Más comunidad',
        texto: 'Fortalecer los vínculos a través de la solidaridad.',
        icono: Heart,
    },
];
</script>

<template>
    <section id="impacto" class="relative scroll-mt-24 overflow-hidden bg-primary text-surface" aria-labelledby="impacto-titulo">
        <img
            src="/ecofarma_trama_metricas_superior.svg"
            alt=""
            aria-hidden="true"
            class="pointer-events-none absolute top-0 left-0 h-36 w-52 select-none sm:h-48 sm:w-72 md:h-64 md:w-96"
        >
        <img
            src="/ecofarma_trama_metricas_inferior.svg"
            alt=""
            aria-hidden="true"
            class="pointer-events-none absolute right-0 bottom-0 h-32 w-52 select-none sm:h-44 sm:w-72 md:h-56 md:w-96"
        >

        <div class="relative mx-auto max-w-7xl px-5 py-14 text-left sm:px-8 md:py-20">
            <div class="max-w-3xl">
                <h2 id="impacto-titulo" class="font-heading text-2xl leading-[1.15] font-extrabold tracking-tight text-balance text-surface sm:text-3xl md:text-[2.25rem]">
                    Cada medicamento cuenta.<br class="hidden sm:block">
                    Cada acción transforma.
                </h2>
                <p class="mt-3 max-w-2xl text-sm leading-relaxed text-pretty text-surface/80 sm:mt-4 sm:text-base">
                    Queremos que cada donación responsable genere un beneficio real: más acceso a la salud, menos desperdicio y una comunidad que se acompaña.
                </p>
            </div>

            <ul class="mt-10 grid list-none grid-cols-1 gap-5 sm:mt-12 md:grid-cols-3 lg:gap-6">
                <li
                    v-for="eje in ejes"
                    :key="eje.numero"
                    class="flex flex-col rounded-2xl border border-surface/20 bg-surface/10 p-6 text-left sm:p-7"
                >
                    <div class="flex items-center justify-between gap-4">
                        <span class="font-heading text-3xl leading-none font-normal tracking-tighter text-[#b4eed8] sm:text-4xl">
                            {{ eje.numero }}
                        </span>
                        <component
                            :is="eje.icono"
                            class="size-5 shrink-0 text-surface/75"
                            :stroke-width="1.75"
                            aria-hidden="true"
                        />
                    </div>
                    <h3 class="mt-5 font-heading text-lg text-surface">{{ eje.titulo }}</h3>
                    <p class="mt-2 text-left text-sm text-pretty text-surface/75 sm:text-base">{{ eje.texto }}</p>
                </li>
            </ul>
        </div>
    </section>
</template>
