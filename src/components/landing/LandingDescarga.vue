<script setup>
import { urlApp } from '../../lib/appUrl';

const hrefApp = urlApp('/');

const tiendas = [
    {
        nombre: 'Google Play',
        src: '/landing/badge-google-play.png',
        ancho: 341,
        alto: 110,
    },
    {
        nombre: 'App Store',
        src: '/landing/badge-app-store.png',
        ancho: 345,
        alto: 110,
    },
];
</script>

<template>
    <section id="descarga" class="scroll-mt-24 bg-surface" aria-labelledby="descarga-titulo">
        <div class="mx-auto max-w-7xl px-5 pt-2 pb-12 sm:px-8 sm:pt-16 sm:pb-16 md:pt-20 md:pb-20">
            <div class="relative mx-auto w-full max-w-5xl overflow-visible rounded-lg bg-primary">
                <div class="pointer-events-none absolute inset-0 overflow-hidden rounded-lg" aria-hidden="true">
                    <img
                        src="/ecofarma_trama_descarga_derecha.svg"
                        alt=""
                        class="absolute top-0 right-0 h-full w-32 select-none sm:w-44 md:w-52"
                    >
                </div>

                <div class="relative z-10 grid items-center gap-6 px-5 py-8 sm:grid-cols-[minmax(0,17rem)_minmax(0,1fr)] sm:justify-center sm:gap-6 sm:px-8 sm:py-10 md:grid-cols-[minmax(0,19rem)_minmax(0,26rem)] md:gap-8 md:py-12 lg:grid-cols-[minmax(0,20.5rem)_minmax(0,27rem)] lg:gap-10 lg:px-10">
                    <div class="order-2 mx-auto w-full max-w-[16rem] sm:order-1 sm:mx-0 sm:max-w-none sm:-mt-24 sm:-mb-16 md:-mb-20">
                        <img
                            src="/landing/descarga-telefonos.png"
                            alt="Dos celulares con el catálogo de medicamentos y el formulario para publicar una donación"
                            width="606"
                            height="728"
                            loading="lazy"
                            class="w-full"
                        >
                    </div>

                    <div class="order-1 flex min-w-0 flex-col items-start gap-3 sm:order-2 sm:gap-4">
                        <h2 id="descarga-titulo" class="font-heading text-2xl leading-[1.15] font-extrabold tracking-tight text-balance text-surface sm:text-3xl md:text-[2.25rem]">
                            Descargá nuestra app
                        </h2>
                        <p class="max-w-md text-left text-sm leading-relaxed text-pretty text-surface/85 sm:text-base">
                            Doná, recibí y sé parte de una comunidad que le da una segunda vida a los medicamentos.
                        </p>
                        <div class="flex flex-row flex-wrap gap-3">
                            <a
                                v-for="tienda in tiendas"
                                :key="tienda.nombre"
                                :href="hrefApp"
                                class="inline-flex rounded-md focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-surface"
                            >
                                <img
                                    :src="tienda.src"
                                    :alt="`Descargar en ${tienda.nombre}`"
                                    :width="tienda.ancho"
                                    :height="tienda.alto"
                                    class="h-11 w-auto sm:h-12"
                                >
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>
