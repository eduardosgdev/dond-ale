
<script>
    const pollo = "/images/polli.png";

    const redes = [
        {
            nombre: "Instagram",
            icono: "fa-instagram",
            enlace: "https://www.instagram.com/dondealeenmadrid?hvrq=bzhrcjViNmd4NDJq"
        },
        {
            nombre: "TikTok",
            icono: "fa-tiktok",
            enlace: "https://www.tiktok.com/@dondaleenmadrid?_r=1&_t=ZG-9C2R1S2KUKH"
        }
    ];

    const enlaces = [
        { nombre: "Inicio", ruta: "/" },
        { nombre: "Nuestra carta", ruta: "/menu" },
        { nombre: "Menú semanal", ruta: "/menu-semana" },
        { nombre: "Sobre nosotros", ruta: "/aboutUs" },
        { nombre: "Contacto", ruta: "/contacto" },
        { nombre: "Reseñas", ruta: "/resenas" }
    ];
</script>

<footer class="bg-[#080d12] text-white">

    <div class="max-w-6xl mx-auto px-6 py-12">

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-10">

            <!-- LOGO Y DESCRIPCIÓN -->
            <div class="text-center sm:text-left">

                <img
                    src={pollo}
                    alt="Don D'Ale"
                    class="w-28 h-28 object-contain mx-auto sm:mx-0 mb-4"
                />

                <h2 class="text-2xl font-bold mb-3">
                    DonD <span class="text-red-500">'Ale</span>
                </h2>

                <p class="text-gray-400 leading-relaxed text-sm max-w-xs mx-auto sm:mx-0">
                    Disfruta del auténtico sabor de la gastronomía peruana,
                    con trato familiar, calidad y buenos precios.
                </p>

            </div>

    

            <!-- REDES SOCIALES -->
            <div class="text-center sm:text-left">

                <h3 class="text-lg font-bold mb-5">
                    Síguenos
                </h3>

                <p class="text-gray-400 text-sm mb-5">
                    Descubre nuestros platos, novedades y momentos especiales.
                </p>

                <div class="flex justify-center sm:justify-start gap-4">

                    {#each redes as red}
                        <a
                            href={red.enlace}
                            target="_blank"
                            rel="noopener noreferrer"
                            aria-label={red.nombre}
                            class="w-12 h-12 rounded-xl bg-[#111a22] border border-gray-700 flex items-center justify-center hover:bg-red-600 hover:border-red-600 transition-all"
                        >
                            <i class={`fa-brands ${red.icono} text-xl`}></i>
                        </a>
                    {/each}

                    <a
                        href="https://wa.me/34641378602"
                        target="_blank"
                        rel="noopener noreferrer"
                        aria-label="WhatsApp"
                        class="w-12 h-12 rounded-xl bg-[#111a22] border border-gray-700 flex items-center justify-center hover:bg-green-600 hover:border-green-600 transition-all"
                    >
                        <i class="fa-brands fa-whatsapp text-xl"></i>
                    </a>

                </div>

                <p class="text-gray-400 text-sm mt-6">
                    <i class="fa-solid fa-phone text-red-500 mr-2"></i>
                    +34 641 378 602
                </p>

            </div>

        </div>

        <!-- SEPARADOR -->
        <div class="border-t border-gray-800 mt-12 pt-6">

            <div class="flex flex-col sm:flex-row items-center justify-between gap-4 text-center">

                <p class="text-gray-500 text-xs">
                    © {new Date().getFullYear()} DonD'Ale. Todos los derechos reservados.
                </p>

                <p class="text-gray-500 text-xs">
                    Hecho con <span class="text-red-500">♥</span> para los amantes de la buena comida.
                </p>

            </div>

        </div>

    </div>

</footer>
