
<script>
    let menuAbierto = $state(false);

    const enlaces = [
        { nombre: 'Inicio', ruta: '/' },
        { nombre: 'Carta', ruta: '/menu' },
        { nombre: 'Menú', ruta: '/menudia' },
        { nombre: 'Contacto', ruta: '/contacto' },
        { nombre: 'About Us', ruta: '/nosotros' },
        
    ];

    function cerrarMenu() {
        menuAbierto = false;
    }
</script>

<nav class="w-full bg-white shadow-md border-b-2 border-red-600 relative z-50">

    <div class="max-w-12xl mx-auto p-1 flex items-center justify-between">

        <!-- LOGO -->
        <a href="/" onclick={cerrarMenu} class="flex items-center">
            <img
                src="/images/logo.jpg"
                alt="Logo"
                class="w-22 h-22 object-contain"
            />
        </a>

        <!-- ENLACES ESCRITORIO -->
        <div class="hidden md:flex items-center gap-8">

            {#each enlaces as enlace}
                <a
                    href={enlace.ruta}
                    class="text-red-700 font-bold uppercase text-sm
                    hover:text-red-500 transition-colors duration-200"
                >
                    {enlace.nombre}
                </a>
            {/each}

        </div>

        <!-- BOTÓN HAMBURGUESA -->
        <button
            onclick={() => menuAbierto = !menuAbierto}
            class="md:hidden text-red-700 p-2"
            aria-label={menuAbierto ? 'Cerrar menú' : 'Abrir menú'}
            aria-expanded={menuAbierto}
        >
            {#if menuAbierto}
                <svg
                    xmlns="http://www.w3.org/2000/svg"
                    width="30"
                    height="30"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2.5"
                    stroke-linecap="round"
                >
                    <path d="M18 6 6 18" />
                    <path d="m6 6 12 12" />
                </svg>
            {:else}
                <svg
                    xmlns="http://www.w3.org/2000/svg"
                    width="30"
                    height="30"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2.5"
                    stroke-linecap="round"
                >
                    <path d="M4 6h16" />
                    <path d="M4 12h16" />
                    <path d="M4 18h16" />
                </svg>
            {/if}
        </button>

    </div>

    <!-- MENÚ MÓVIL -->
    {#if menuAbierto}
        <div class="md:hidden absolute top-full left-0 w-full bg-white shadow-lg border-t border-red-100">

            <div class="flex flex-col py-3">

                {#each enlaces as enlace}
                    <a
                        href={enlace.ruta}
                        onclick={cerrarMenu}
                        class="px-6 py-4 text-red-700 font-bold uppercase
                        text-sm hover:bg-red-50 transition-colors"
                    >
                        {enlace.nombre}
                    </a>
                {/each}

            </div>

        </div>
    {/if}

</nav>
