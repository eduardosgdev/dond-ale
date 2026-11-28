
<script>
    import menu from "../../lib/data/menu.json"
    import Carrusel from "../../components/Carrusel.svelte";

    let seccionActiva = $state('pollo_a_la_brasa');
    const pollo = "/images/polli.png";

    const secciones = Object.entries(menu)
        .filter(([clave]) => clave !== 'moneda');

   const fondosSecciones = {
    // Desayunos y bebidas
    desayunos: 'desayunos.jpg',
    batidos_y_zumo: 'zumos.png',

    // Entrantes
    para_picar: 'picar.jpg',
    complementos: 'platos.png',

    // Platos principales
    platos_criollos_con_pollo: 'platos2.png',
    platos_criollos_con_carne: 'platos1.png',
    recomendaciones: 'recomendaciones.png',

    // Pollo a la brasa
    pollo_a_la_brasa: 'pollobrasa.jpg',

    // Bebidas y postres
    bebidas_naturales: 'chicha.png',
    postres: 'chocolate.jpg',
    refrescos: 'inca.webp',
    cervezas: 'cerveza.webp',
    cocteles: 'cocktail.jpg'
};

    function navegarSeccion(clave) {
        seccionActiva = clave;

        document.getElementById(clave)?.scrollIntoView({
            behavior: 'smooth',
            block: 'start'
        });
    }

    function formatearPrecio(precio) {
        return new Intl.NumberFormat('es-ES', {
            style: 'currency',
            currency: menu.moneda
        }).format(precio);
    }
</script>
<Carrusel />
<svelte:head>
    <title>Nuestra carta | Don D'Ale</title>
    <meta
        name="description"
        content="Descubre nuestra carta de pollo a la brasa y platos personales."
    />
</svelte:head>

<div class="max-w-3xl mx-auto px-5 py-10 ">
    
    <header class="text-center mb-10">

        <p class="text-red-600 font-bold text-sm tracking-[0.25em] uppercase">
            Don D'Ale
        </p>
    
        <img
            src={pollo}
            alt="Pollo Don D'Ale"
            class="w-36 h-36 object-contain mx-auto mt-3"
        />
    
        <h1 class="text-4xl font-black text-gray-900 mt-2">
            Nuestra carta
        </h1>
    
        <p class="text-gray-500 mt-3">
            Descubre nuestros platos y disfruta del auténtico sabor.
        </p>
        
    
    </header>

    <!-- NAVEGACIÓN DE CATEGORÍAS -->
    <nav class="sticky top-0 z-30 bg-white py-4 mb-8 border-b border-gray-200">
        <div class="flex gap-3 overflow-x-auto">
            {#each secciones as [clave, seccion]}
                <button
                    onclick={() => navegarSeccion(clave)}
                    class="shrink-0 px-5 py-3 rounded-full font-bold text-sm
                    transition-all duration-300
                    {seccionActiva === clave
                        ? 'bg-red-600 text-white shadow-md'
                        : 'bg-gray-100 text-gray-700 hover:bg-gray-200'}"
                >
                    {seccion.nombre}
                </button>
            {/each}
        </div>
    </nav>

                    <!-- PRODUCTOS -->
                    <div class="space-y-14">

                        {#each secciones as [clave, seccion]}
                            <section id={clave} class="scroll-mt-28">
                    
                                <div
                                class="mb-6 h-38 rounded-2xl bg-cover bg-no-repeat  bg-center relative overflow-hidden"
                                style:background-image={`url('/images/${fondosSecciones[clave]}')`}
                            >
                                <!-- Capa oscura -->
                                <div class="absolute inset-0 bg-black/50"></div>
                            
                                <div class="relative z-10 p-6">
                                    <h2 class="text-2xl font-black text-white">
                                        {seccion.nombre}
                                    </h2>
                                </div>
                            </div>
    
                <!-- PRODUCTOS CON FONDO SEGÚN CATEGORÍA -->
                <div class="divide-y divide-gray-200">

                    {#each seccion.productos as producto}
                        <article class="py-5 flex justify-between gap-4">
                
                            <div class="flex-1 min-w-0">
                                <h3 class="font-bold text-gray-900 text-lg">
                                    {producto.nombre}
                                </h3>
                
                                <p class="text-gray-500 text-sm mt-1 leading-relaxed">
                                    {producto.descripcion}
                                </p>
                
                                {#if producto.observaciones}
                                    <p class="text-red-600 text-xs font-semibold mt-2">
                                        {producto.observaciones}
                                    </p>
                                {/if}
                            </div>
                
                            <div class="shrink-0">
                                <span class="font-black text-red-600 whitespace-nowrap">
                                    {formatearPrecio(producto.precio)}
                                </span>
                            </div>
                
                        </article>
                    {/each}
                
                </div>
    
            </section>
        {/each}
     
    </div>

</div>
