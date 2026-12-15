<script setup>
const colaboradores = [
    { nombre: 'Bayer', src: '/bayer.webp' },
    { nombre: 'Bagó', src: '/bago.svg' },
    { nombre: 'Elea', src: '/elea.png' },
];
</script>

<template>
    <section id="sponsor" class="relative scroll-mt-24 overflow-hidden bg-surface" aria-labelledby="sponsor-titulo">

        <div class="relative mx-auto max-w-7xl px-5 pt-12 pb-8 text-center sm:px-8 lg:pt-16 lg:pb-12">
            <h2 id="sponsor-titulo" class="mx-auto max-w-2xl text-center font-heading text-2xl leading-[1.15] font-bold tracking-tight text-balance text-foreground sm:text-3xl md:text-[2.25rem]">
                Quiénes nos acompañan
            </h2>

            <p class="mx-auto mt-3 max-w-xl text-center text-sm leading-relaxed text-pretty text-muted sm:mt-4 sm:text-base">
                Empresas líderes que confían en nosotros
            </p>

            <div class="mx-auto mt-6 max-w-4xl rounded-full border border-line/70 bg-white px-4 py-3 shadow-[0_8px_30px_rgba(15,23,42,0.06)] sm:mt-8 sm:px-8 sm:py-4">
                <ul class="grid list-none grid-cols-3 divide-x divide-line" aria-label="Colaboradores">
                    <li
                        v-for="(colaborador, indice) in colaboradores"
                        :key="colaborador.nombre ?? `proximo-${indice}`"
                        class="flex min-h-14 items-center justify-center px-3 lg:min-h-16 lg:px-6"
                    >
                        <img
                            v-if="colaborador.src"
                            :src="colaborador.src"
                            :alt="colaborador.nombre"
                            class="h-10 w-full max-w-24 object-contain sm:h-12 sm:max-w-28 lg:h-16 lg:max-w-40"
                        >
                        <span v-else class="text-sm text-muted sm:text-base">Próximamente</span>
                    </li>
                </ul>
            </div>
        </div>
        <img
            src="/ecofarma_trama_sponsors_inferior.svg"
            alt=""
            class="pointer-events-none block h-16 w-full select-none sm:h-24 md:h-28"
        >
    </section>
</template>
