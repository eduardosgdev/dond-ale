
<script>
    import { onMount } from 'svelte';

    let cargando = $state(true);

    const enlaces = [
        {
            nombre: "CARTA",
            ruta: "/menu"
        },
        {
            nombre: "MENÚ DEL DIA",
            ruta: "/menudia"
        },
        {
            nombre: "CONTACTO",
            ruta: "/contacto"
        },
        {
            nombre: "ABOUT US",
            ruta: "/nosotros"
        }
        
    ];

    onMount(() => {
        const timeout = setTimeout(() => {
            cargando = false;
        }, 2000);

        return () => clearTimeout(timeout);
    });
</script>

<svelte:head>
    <title>Inicio | Restaurante</title>
    <meta name="description" content="Bienvenido a nuestro restaurante" />
</svelte:head>

<main class="h-full bg-white flex flex-col items-center justify-center p-3">

    {#if cargando}
    <!-- PANTALLA DE CARGA -->
    <div class="fixed inset-0 z-[9999] flex items-center justify-center bg-white">
        <img
            src="/images/logo1.jpg"
            alt="Logo del restaurante"
            class="w-full h-full xl:object-contain"
        />
    </div>

    {:else}

        <!-- CUADRÍCULA PRINCIPAL -->
        <div class="w-full max-w-12xl mt-2 px-4">

            {#each enlaces as enlace, i}
                <a
                    href={enlace.ruta}
                    class="group flex items-center gap-4 py-6
                    border-b border-gray-200
                    transition-all duration-300"
                >
                    <span class="text-red-500 text-sm font-bold tabular-nums">
                        0{i + 1}
                    </span>
        
                    <span class="flex-1 text-2xl font-bold text-gray-900
                        group-hover:text-red-600 transition-colors">
                        {enlace.nombre}
                    </span>
        
                    <span class="text-red-500 text-xl
                        transition-transform duration-300
                        group-hover:translate-x-2">
                        →
                    </span>
                </a>
            {/each}
        
        </div>

    {/if}

</main>

<style>
    main {
        font-family: Arial, sans-serif;
    }
</style>

