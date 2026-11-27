
<script>
    import menuSemana from "../../lib/data/menu-semana.json"
    const pollo = "/images/polli.png";

    function formatearPrecio(precio) {
        return new Intl.NumberFormat('es-ES', {
            style: 'currency',
            currency: menuSemana.moneda
        }).format(precio);
    }
</script>

<svelte:head>
    <title>Menú de la semana | Don D'Ale</title>
    <meta
        name="description"
        content="Descubre nuestro menú semanal de lunes a viernes."
    />
</svelte:head>

<div class="max-w-5xl mx-auto px-5 py-10">

    <!-- CABECERA -->
    <header class="text-center mb-10">

        <p class="text-red-600 font-bold text-sm tracking-[0.25em] uppercase">
            Don D'Ale
        </p>
        <img
            src={pollo}
            alt="Pollo Don D'Ale"
            class="w-36 h-36 object-contain mx-auto mt-3"
        />
        <h1 class="text-4xl font-black text-gray-900 mt-3">
            {menuSemana.nombre}
        </h1>

        <p class="text-gray-500 mt-3">
            Disfruta cada día de una propuesta diferente.
        </p>

        <div class="mt-6 flex justify-center flex-wrap gap-3">

            <span class="bg-red-600 text-white px-5 py-2 rounded-full font-black">
                {formatearPrecio(menuSemana.precio)}
            </span>

            <span class="bg-gray-100 text-gray-700 px-5 py-2 rounded-full text-sm font-semibold">
                {menuSemana.horario.desde} - {menuSemana.horario.hasta}
            </span>

        </div>

        <p class="text-gray-500 text-sm mt-4">
            Incluye {menuSemana.incluye.join(' y ').toLowerCase()}.
        </p>

    </header>


    <!-- GRID DE MENÚS -->
    <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">

        {#each menuSemana.dias as dia}

            {#if dia.dia === 'Viernes'}

                <!-- VIERNES: TARJETA HORIZONTAL -->
                <article class="sm:col-span-2 group flex flex-col sm:flex-row
                    overflow-hidden rounded-2xl bg-gray-900 shadow-lg">

                    <div class="sm:w-1/2 h-56 sm:h-64 overflow-hidden">
                        <img
                            src={dia.imagen}
                            alt={dia.plato}
                            class="w-full h-full object-cover
                            group-hover:scale-105 transition-transform duration-500"
                        />
                    </div>

                    <div class="sm:w-1/2 p-6 sm:p-8 flex flex-col justify-center">

                        <span class="text-red-400 font-bold text-sm tracking-widest uppercase">
                            {dia.dia}
                        </span>

                        <h2 class="text-2xl sm:text-3xl font-black text-white mt-3">
                            {dia.plato}
                        </h2>

                        <p class="text-gray-400 text-sm mt-3">
                            Nuestro menú especial para terminar la semana.
                        </p>

                        <div class="mt-6">
                            <span class="text-2xl font-black text-white">
                                {formatearPrecio(menuSemana.precio)}
                            </span>
                        </div>

                        <div class="flex flex-wrap gap-2 mt-4">
                            {#each menuSemana.incluye as extra}
                                <span class="text-xs text-white bg-white/10 px-3 py-2 rounded-full">
                                    {extra}
                                </span>
                            {/each}
                        </div>

                    </div>

                </article>

            {:else}

                <!-- LUNES A JUEVES -->
                <article class="group overflow-hidden rounded-2xl bg-white
                    border border-gray-200 shadow-md
                    hover:shadow-xl transition-shadow duration-300">

                    <div class="relative h-52 overflow-hidden">

                        <img
                            src={dia.imagen}
                            alt={dia.plato}
                            class="w-full h-full object-cover
                            group-hover:scale-105 transition-transform duration-500"
                        />

                        <span class="absolute top-4 left-4 bg-red-600
                            text-white font-bold text-sm px-4 py-2 rounded-full">
                            {dia.dia}
                        </span>

                    </div>

                    <div class="p-5">

                        <h2 class="text-xl font-black text-gray-900">
                            {dia.plato}
                        </h2>

                        <div class="flex justify-between items-center mt-5">

                            <span class="text-xl font-black text-red-600">
                                {formatearPrecio(menuSemana.precio)}
                            </span>

                            <span class="text-xs text-gray-500">
                                Bebida + postre
                            </span>

                        </div>

                    </div>

                </article>

            {/if}

        {/each}

    </div>


    <!-- INFORMACIÓN FINAL -->
    <footer class="mt-8 bg-gray-100 rounded-2xl p-6 text-center">

        <h3 class="font-black text-gray-900 text-lg">
            ¿Qué incluye nuestro menú?
        </h3>

        <div class="flex justify-center gap-4 mt-4 flex-wrap">

            {#each menuSemana.incluye as extra}
                <span class="text-red-600 font-bold">
                    ✓ {extra}
                </span>
            {/each}

        </div>

        <p class="text-gray-500 text-sm mt-4">
            {menuSemana.observaciones[0]}
        </p>

    </footer>

</div>
