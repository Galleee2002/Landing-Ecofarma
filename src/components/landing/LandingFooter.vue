<script setup>
import { urlApp } from '../../lib/appUrl';

const plataforma = [
    { etiqueta: 'Inicio', href: '#inicio' },
    { etiqueta: 'Sponsors', href: '#sponsor' },
    { etiqueta: 'Nuestra App', href: '#nuestra-app' },
    { etiqueta: 'Impacto', href: '#impacto' },
    { etiqueta: 'FAQ', href: '#faq' },
];

const legales = [
    { etiqueta: 'Términos y condiciones', href: urlApp('/terminos') },
    { etiqueta: 'Declaración jurada', href: urlApp('/declaracion-jurada') },
];

const claseEnlace = 'w-fit text-sm text-surface/80 underline decoration-transparent underline-offset-4 transition-[color,text-decoration-color] duration-300 ease-[cubic-bezier(0.42,0,0.58,1)] hover:text-surface hover:decoration-surface focus-visible:rounded-sm focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-surface motion-reduce:transition-none';
</script>

<template>
    <footer class="bg-primary text-surface">
        <h2 class="sr-only">Pie de página</h2>
        <div class="mx-auto max-w-7xl px-5 py-12 sm:px-8 lg:py-14">
            <div class="grid gap-10 lg:grid-cols-12 lg:items-start lg:gap-8">
                <div class="lg:col-span-5">
                    <a
                        href="#inicio"
                        class="inline-flex rounded-sm transition-opacity duration-300 ease-[cubic-bezier(0.42,0,0.58,1)] hover:opacity-80 focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-surface motion-reduce:transition-none"
                        aria-label="ecofarma, inicio"
                    >
                        <img src="/logo.webp" alt="ecofarma" width="1280" height="1280" class="size-12 object-contain" loading="lazy" />
                    </a>
                    <p class="mt-4 max-w-[16rem] text-left text-sm text-surface/80">
                        Plataforma gratuita para compartir medicamentos entre personas. La entrega se acuerda en el chat.
                    </p>
                </div>

                <div class="grid gap-8 sm:grid-cols-3 lg:col-span-6 lg:col-start-7">
                    <nav aria-label="Plataforma">
                        <h3 class="font-heading text-sm text-surface">Plataforma</h3>
                        <ul class="mt-4 flex list-none flex-col gap-2.5">
                            <li v-for="enlace in plataforma" :key="enlace.etiqueta">
                                <a :href="enlace.href" :class="claseEnlace">{{ enlace.etiqueta }}</a>
                            </li>
                        </ul>
                    </nav>

                    <nav aria-label="Legales">
                        <h3 class="font-heading text-sm text-surface">Legales</h3>
                        <ul class="mt-4 flex list-none flex-col gap-2.5">
                            <li v-for="enlace in legales" :key="enlace.etiqueta">
                                <a :href="enlace.href" :class="claseEnlace">{{ enlace.etiqueta }}</a>
                            </li>
                        </ul>
                    </nav>

                    <div>
                        <h3 class="font-heading text-sm text-surface">Contacto</h3>
                        <ul class="mt-4 flex list-none flex-col gap-2.5 text-sm text-surface/80">
                            <li>Instagram · @ecofarma</li>
                            <li>Facebook · ecofarma</li>
                        </ul>
                    </div>
                </div>
            </div>

            <div class="mt-12 flex flex-col gap-2 border-t border-surface/20 pt-6 text-xs text-surface/75 lg:mt-16 lg:flex-row lg:items-center lg:justify-between">
                <p class="text-left">© 2026 ecofarma</p>
                <p class="text-left">Intercambio gratuito entre personas. Sin venta de medicamentos.</p>
            </div>
        </div>
    </footer>
</template>
