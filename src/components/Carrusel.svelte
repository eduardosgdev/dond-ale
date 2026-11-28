
<script>
    import { onMount } from 'svelte';

    const imagenes = [
        "/images/carrusel/carru1.jpg",
        "/images/carrusel/carru2.jpg",
        "/images/carrusel/carru3.jpg",
        "/images/carrusel/carru4.jpg",
        "/images/carrusel/carru5.jpg",
        "/images/carrusel/carru6.jpg",
        "/images/carrusel/carru7.jpg"
    ];

    let actual = $state(0);
    let intervalo;

    function siguiente() {
        actual = (actual + 1) % imagenes.length;
    }

    function anterior() {
        actual = (actual - 1 + imagenes.length) % imagenes.length;
    }

    function irA(indice) {
        actual = indice;
    }

    onMount(() => {
        intervalo = setInterval(siguiente, 4000);

        return () => clearInterval(intervalo);
    });
</script>

<section class="w-full ">

    <div class="relative w-full h-[120px] sm:h-[380px] md:h-[480px] overflow-hidden shadow-lg">

        <!-- IMÁGENES -->
        {#each imagenes as imagen, i}
            <img
                src={imagen}
                alt={`Galería Don D'Ale ${i + 1}`}
                class={`absolute inset-0 w-full h-full object-cover transition-opacity duration-700 ${
                    actual === i ? 'opacity-100' : 'opacity-0'
                }`}
                loading={i === 0 ? 'eager' : 'lazy'}
            />
        {/each}

        <!-- CAPA OSCURA -->
        <div class="absolute inset-0 bg-black/10 pointer-events-none"></div>

        <!-- FLECHA ANTERIOR -->
        <button
            onclick={anterior}
            aria-label="Imagen anterior"
            class="absolute left-3 top-1/2 -translate-y-1/2 w-11 h-11 rounded-full bg-black/50 text-white hover:bg-red-600 transition flex items-center justify-center"
        >
            <i class="fa-solid fa-chevron-left"></i>
        </button>

        <!-- FLECHA SIGUIENTE -->
        <button
            onclick={siguiente}
            aria-label="Imagen siguiente"
            class="absolute right-3 top-1/2 -translate-y-1/2 w-11 h-11 rounded-full bg-black/50 text-white hover:bg-red-600 transition flex items-center justify-center"
        >
            <i class="fa-solid fa-chevron-right"></i>
        </button>

        <!-- INDICADORES -->
        <div class="absolute bottom-5 left-0 right-0 flex justify-center gap-2">
            {#each imagenes as _, i}
                <button
                    onclick={() => irA(i)}
                    aria-label={`Ir a imagen ${i + 1}`}
                    class={`h-2.5 rounded-full transition-all ${
                        actual === i
                            ? 'w-8 bg-red-500'
                            : 'w-2.5 bg-white/70 hover:bg-white'
                    }`}
                ></button>
            {/each}
        </div>

    </div>

</section>
