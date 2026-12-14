<script setup>
import { computed, ref } from 'vue';

const opcionesModo = [
    { valor: 'donar', etiqueta: 'Donar' },
    { valor: 'recibir', etiqueta: 'Recibir' },
];

const pasosDonar = [
    {
        titulo: 'Elegí el medicamento',
        texto: 'Buscalo en el vademécum y completá envase, lote y vencimiento.',
        imagen: '/landing/tutorial/donar-1.webp?v=4',
        ancho: 690,
        alto: 1462,
    },
    {
        titulo: 'Subí la foto del envase',
        texto: 'Agregá fotos nítidas para que quien lo solicita pueda revisarlo.',
        imagen: '/landing/tutorial/donar-2.webp?v=4',
        ancho: 664,
        alto: 1415,
    },
    {
        titulo: 'Publicá la donación',
        texto: 'Si coincide, queda disponible. Si no, pasa a revisión.',
        imagen: '/landing/tutorial/donar-3.webp?v=4',
        ancho: 664,
        alto: 1402,
    },
];

const pasosRecibir = [
    {
        titulo: 'Mirá lo disponible',
        texto: 'Filtrá el catálogo y abrí la ficha antes de solicitarlo.',
        imagen: '/landing/tutorial/recibir-1.webp?v=4',
        ancho: 873,
        alto: 1877,
    },
    {
        titulo: 'Enviá la solicitud',
        texto: 'Indicá para quién es y, si hace falta, adjuntá la receta.',
        imagen: '/landing/tutorial/recibir-2.webp?v=4',
        ancho: 785,
        alto: 1637,
    },
    {
        titulo: 'Coordiná el encuentro',
        texto: 'Acordá la entrega por el chat y confirmala con tu código.',
        imagen: '/landing/tutorial/recibir-3.webp?v=4',
        ancho: 817,
        alto: 1619,
    },
];

const fondosImagen = ['bg-[#e5f2eb]', 'bg-[#edf5f8]', 'bg-[#e5f2eb]'];

const modo = ref('donar');

const pasos = computed(function () {
    return modo.value === 'donar' ? pasosDonar : pasosRecibir;
});

function elegirModo(valor) {
    modo.value = valor;
}
</script>

<template>
    <section id="nuestra-app" class="scroll-mt-24 overflow-hidden bg-background" aria-labelledby="tutorial-titulo">
        <div class="mx-auto max-w-7xl px-5 pt-4 pb-12 sm:px-8 sm:pt-6 sm:pb-16 md:pt-8 md:pb-20">
            <div class="mx-auto flex max-w-2xl flex-col items-center text-center">
                <h2 id="tutorial-titulo" class="font-heading text-2xl leading-[1.15] font-extrabold tracking-tight text-balance text-foreground sm:text-3xl md:text-[2.25rem]">
                    Cómo funciona nuestra app
                </h2>
                <p class="mt-3 max-w-xl text-center text-sm leading-relaxed text-pretty text-muted sm:mt-4 sm:text-base">
                    Doná o recibí medicamentos en 3 simples pasos.
                </p>

                <div
                    class="mt-6 inline-flex items-center rounded-full bg-primary-soft/65 p-1 sm:mt-8"
                    role="group"
                    aria-label="Elegir recorrido"
                >
                    <button
                        v-for="opcion in opcionesModo"
                        :key="opcion.valor"
                        type="button"
                        class="min-h-10 cursor-pointer rounded-full px-6 py-2 font-sans text-base font-semibold transition-colors duration-200 ease-out focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2 focus-visible:ring-offset-background motion-reduce:transition-none"
                        :class="modo === opcion.valor ? 'bg-primary text-surface shadow-sm' : 'text-foreground/80 hover:text-foreground'"
                        :aria-pressed="modo === opcion.valor"
                        @click="elegirModo(opcion.valor)"
                    >
                        {{ opcion.etiqueta }}
                    </button>
                </div>
            </div>

            <div class="mt-10 sm:mt-12">
                <Transition name="tutorial-modo" mode="out-in">
                    <div :key="modo">
                        <ol class="grid grid-cols-1 gap-6 md:grid-cols-3 lg:gap-8">
                            <li
                                v-for="(paso, i) in pasos"
                                :key="paso.titulo"
                                class="flex flex-col rounded-2xl border border-line/80 bg-surface p-3.5 shadow-sm sm:p-4"
                            >
                                <div
                                    class="flex items-center justify-center rounded-xl px-6 py-5 sm:py-6"
                                    :class="fondosImagen[i]"
                                >
                                    <img
                                        :src="paso.imagen"
                                        :alt="'Paso ' + (i + 1) + ': ' + paso.titulo"
                                        class="h-[19rem] w-auto object-contain sm:h-[21rem] md:h-[18rem] lg:h-[22rem]"
                                        :width="paso.ancho"
                                        :height="paso.alto"
                                        decoding="async"
                                    >
                                </div>

                                <div class="flex flex-1 flex-col items-start px-2 pt-4 pb-2 text-left">
                                    <span
                                        class="inline-flex size-7 items-center justify-center rounded-full bg-[#e1f2ea] font-heading text-xs font-bold text-icon"
                                    >
                                        <span class="sr-only">Paso </span>{{ i + 1 }}
                                    </span>
                                    <h3 class="mt-3 font-heading text-base font-bold text-balance text-foreground sm:text-lg">
                                        {{ paso.titulo }}
                                    </h3>
                                    <p class="mt-1.5 text-left text-sm text-pretty text-muted">
                                        {{ paso.texto }}
                                    </p>
                                </div>
                            </li>
                        </ol>
                    </div>
                </Transition>
            </div>
        </div>
    </section>
</template>

<style scoped>
.tutorial-modo-enter-active,
.tutorial-modo-leave-active {
    transition: opacity 0.25s ease, transform 0.25s ease;
}

.tutorial-modo-enter-from,
.tutorial-modo-leave-to {
    opacity: 0;
    transform: translateY(0.5rem);
}

@media (prefers-reduced-motion: reduce) {
    .tutorial-modo-enter-active,
    .tutorial-modo-leave-active {
        transition: none;
    }

    .tutorial-modo-enter-from,
    .tutorial-modo-leave-to {
        transform: none;
    }
}
</style>
