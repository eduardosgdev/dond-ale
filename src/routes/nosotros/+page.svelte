
<script>
    const pollo = "/images/polli.png";

    const valores = [
        {
            icono: "fa-utensils",
            titulo: "Auténtico sabor peruano",
            descripcion: "Preparamos nuestros platos inspirándonos en la rica gastronomía peruana, con sabores tradicionales e ingredientes seleccionados."
        },
        {
            icono: "fa-heart",
            titulo: "Trato familiar",
            descripcion: "Queremos que cada visita sea especial. Te recibimos con cercanía, amabilidad y la ilusión de hacerte sentir como en casa."
        },
        {
            icono: "fa-wallet",
            titulo: "Calidad a buen precio",
            descripcion: "Creemos que disfrutar de una buena comida no tiene por qué ser caro. Ofrecemos platos deliciosos a precios pensados para todos."
        }
    ];
</script>

<svelte:head>
    <title>Sobre nosotros | Don D'Ale</title>
    <meta
        name="description"
        content="Descubre Don D'Ale, un restaurante de comida peruana con sabor tradicional, trato familiar y precios económicos."
    />
</svelte:head>

<section class="bg-white min-h-screen">

    <!-- PRESENTACIÓN -->
    <div class="max-w-5xl mx-auto px-5 pt-14 pb-16 text-center">

        <p class="uppercase tracking-[0.25em] text-red-600 font-bold text-sm mb-3 mt-3">
            Nuestra historia
        </p>

        <h1 class="text-4xl sm:text-5xl font-extrabold text-gray-900 mb-6">
            Bienvenidos a <span class="text-red-600">Don D'Ale</span>
        </h1>

        <img
            src={pollo}
            alt="Don D'Ale"
            class="w-44 h-44 sm:w-56 sm:h-56 object-contain mx-auto mb-6"
        />

        <p class="text-gray-600 text-lg leading-relaxed max-w-3xl mx-auto">
            En Don D'Ale nos apasiona compartir la riqueza de la gastronomía
            peruana. Creemos que una buena comida es mucho más que un plato:
            es sabor, tradición, alegría y momentos especiales alrededor de
            la mesa.
        </p>

        <div class="flex justify-center gap-1 mt-6 text-amber-400 text-3xl">
            {#each Array(5) as _}
                <span>★</span>
            {/each}
        </div>

        <p class="text-gray-500 text-sm mt-2">
            Pasión por la buena comida y atención cercana.
        </p>

    </div>

    <!-- VALORES -->
    <div class="bg-gray-50 py-16 px-5">

        <div class="max-w-5xl mx-auto">

            <div class="text-center mb-10">
                <h2 class="text-3xl font-bold text-gray-900 mb-3">
                    ¿Qué nos hace especiales?
                </h2>

                <p class="text-gray-500 max-w-xl mx-auto">
                    Nuestra esencia está en cuidar cada detalle y ofrecerte
                    una experiencia deliciosa y cercana.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">

                {#each valores as valor}
                    <div class="bg-white rounded-2xl p-7 text-center border border-gray-100 shadow-sm">

                        <div class="w-16 h-16 rounded-full bg-red-50 flex items-center justify-center mx-auto mb-5">
                            <i class={`fa-solid ${valor.icono} text-2xl text-red-600`}></i>
                        </div>

                        <h3 class="text-xl font-bold text-gray-900 mb-3">
                            {valor.titulo}
                        </h3>

                        <p class="text-gray-500 leading-relaxed text-sm">
                            {valor.descripcion}
                        </p>

                    </div>
                {/each}

            </div>

        </div>

    </div>

    <!-- CIERRE -->
    <div class="max-w-4xl mx-auto px-5 py-16 text-center">

        <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 mb-5">
            Mucho sabor, buenos momentos y precios para todos.
        </h2>

        <p class="text-gray-600 text-lg leading-relaxed max-w-2xl mx-auto mb-8">
            Gracias por elegirnos y permitirnos formar parte de tus comidas
            y momentos especiales. En Don D'Ale estaremos encantados de
            recibirte y compartir contigo lo mejor de nuestra cocina.
        </p>

        <a
            href="/menu"
            class="inline-flex items-center gap-3 bg-red-600 hover:bg-red-700 text-white font-bold px-8 py-4 rounded-xl transition-colors"
        >
            Descubre nuestra carta
            <i class="fa-solid fa-arrow-right"></i>
        </a>

    </div>

</section>
