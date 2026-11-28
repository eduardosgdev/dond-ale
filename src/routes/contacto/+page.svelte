
<script>
    const contactos = [
        {
            titulo: "Contacta por WhatsApp",
            descripcion: "¿Tienes alguna consulta o quieres realizar un pedido? Escríbenos directamente por WhatsApp. Estaremos encantados de atenderte.",
            textoBoton: "Escribir por WhatsApp",
            enlace: "https://wa.me/34641378602",
            icono: "whatsapp",
            color: "bg-green-600",
            fondo: "bg-green-50"
        },
        {
            titulo: "Pide a través de Uber Eats",
            descripcion: "Disfruta de nuestros platos favoritos desde casa. Haz tu pedido cómodamente a través de Uber Eats.",
            textoBoton: "Pedir con Uber Eats",
            enlace: "https://www.ubereats.com/store-browse-uuid/b02d34ab-855f-5e20-b863-fc9b357f395e?diningMode=DELIVERY",
            icono: "motorcycle",
            color: "bg-black",
            fondo: "bg-gray-100"
        },
        {
            titulo: "Déjanos tu reseña en Google",
            descripcion: "Tu opinión es muy importante para nosotros. Comparte tu experiencia y ayúdanos a seguir mejorando cada día.",
            textoBoton: "Escribir una reseña",
            enlace: "https://maps.app.goo.gl/8TJo7ZHvFLwJ1sYg7",
            icono: "star",
            color: "bg-red-600",
            fondo: "bg-red-50"
        }
    ];

    const pollo = "/images/polli.png";
</script>

<svelte:head>
    <title>Contacto | Don D'Ale</title>
    <meta
        name="description"
        content="Contacta con Don D'Ale por WhatsApp, pide a través de Uber Eats o comparte tu opinión en Google."
    />
</svelte:head>

<section class="min-h-screen bg-white px-5 py-12 sm:py-16">

    <div class="max-w-2xl mx-auto">

        <!-- CABECERA -->
        <div class="text-center mb-10">
            <p class="text-red-600 font-semibold uppercase tracking-[0.2em] text-sm mb-3">
                Don D'Ale
            </p>
            <img
                    src={pollo}
                    alt="Don D'Ale"
                    class="w-28 h-28 object-contain mx-auto sm:mx-0 mb-4"
                />

            <h1 class="text-4xl sm:text-5xl font-bold text-gray-900 mb-4">
                Estamos en contacto
            </h1>

            <p class="text-gray-500 text-base sm:text-lg leading-relaxed">
                Queremos estar cerca de ti. Contacta con nosotros,
                disfruta de nuestros platos o comparte tu experiencia.
            </p>
        </div>

        <!-- TARJETAS -->
        <div class="flex flex-col gap-5">

            {#each contactos as contacto}
                <div class="border border-gray-200 rounded-2xl p-6 sm:p-7 shadow-sm hover:shadow-md transition-shadow">

                    <div class="flex items-start gap-4 mb-5">

                       
<div class={`w-14 h-14 shrink-0 rounded-xl ${contacto.fondo} flex items-center justify-center`}>

    {#if contacto.icono === "whatsapp"}

        <!-- WHATSAPP -->
        <svg viewBox="0 0 24 24" class="w-9 h-9" fill="#25D366">
            <path d="M20.52 3.48A11.78 11.78 0 0 0 12.14 0C5.62 0 .31 5.3.31 11.83c0 2.08.54 4.12 1.57 5.92L.2 24l6.4-1.68a11.8 11.8 0 0 0 5.54 1.41h.01c6.52 0 11.83-5.31 11.83-11.83a11.78 11.78 0 0 0-3.46-8.42ZM12.15 21.7a9.82 9.82 0 0 1-5.01-1.37l-.36-.21-3.8 1 1.02-3.7-.23-.38a9.82 9.82 0 1 1 8.38 4.66Zm5.39-7.36c-.3-.15-1.78-.88-2.06-.98-.28-.1-.48-.15-.68.15-.2.3-.78.98-.95 1.18-.17.2-.35.22-.65.07-.3-.15-1.27-.47-2.42-1.5-.9-.8-1.5-1.78-1.67-2.08-.17-.3-.02-.46.13-.61.13-.13.3-.35.45-.52.15-.17.2-.3.3-.5.1-.2.05-.38-.03-.53-.07-.15-.68-1.63-.93-2.23-.24-.58-.49-.5-.68-.51h-.58c-.2 0-.53.08-.8.38-.28.3-1.05 1.03-1.05 2.51s1.08 2.91 1.23 3.11c.15.2 2.12 3.24 5.14 4.55.72.31 1.28.5 1.72.64.72.23 1.37.2 1.89.12.58-.09 1.78-.73 2.03-1.43.25-.7.25-1.3.18-1.43-.08-.13-.28-.2-.58-.35Z"/>
        </svg>

    {:else if contacto.icono === "motorcycle"}

        <!-- UBER EATS -->
        <svg viewBox="0 0 48 48" class="w-10 h-10" fill="currentColor">
            <path d="M10 10h10v5H10v5h9v5h-9v5h11v5H5V10h5Zm16 5h6v5h-6v10h-6V15h6Zm12 0c-4.4 0-8 3.6-8 8s3.6 8 8 8 8-3.6 8-8-3.6-8-8-8Zm0 11a3 3 0 1 1 0-6 3 3 0 0 1 0 6Z"/>
        </svg>

    {:else}

        <!-- GOOGLE -->
        <svg viewBox="0 0 48 48" class="w-10 h-10">
            <path fill="#4285F4" d="M43.6 24.5c0-1.4-.1-2.8-.4-4.1H24v7.8h11c-.5 2.5-1.9 4.6-4 6v5h6.5c3.8-3.5 6.1-8.6 6.1-14.7Z"/>
            <path fill="#34A853" d="M24 44c5.4 0 10-1.8 13.4-4.8l-6.5-5c-1.8 1.2-4.1 2-6.9 2-5.3 0-9.8-3.6-11.4-8.4H5.9v5.1A20 20 0 0 0 24 44Z"/>
            <path fill="#FBBC05" d="M12.6 27.8a12 12 0 0 1 0-7.6v-5.1H5.9a20 20 0 0 0 0 17.8l6.7-5.1Z"/>
            <path fill="#EA4335" d="M24 11.8c2.9 0 5.5 1 7.5 3l5.6-5.6C33.7 5.8 29.1 4 24 4A20 20 0 0 0 5.9 15.1l6.7 5.1c1.6-4.8 6.1-8.4 11.4-8.4Z"/>
        </svg>

    {/if}

</div>


                        <div>
                            <h2 class="text-xl font-bold text-gray-900 mb-2">
                                {contacto.titulo}
                            </h2>

                            <p class="text-gray-500 leading-relaxed text-sm sm:text-base">
                                {contacto.descripcion}
                            </p>
                        </div>

                    </div>

                    <a
                        href={contacto.enlace}
                        target="_blank"
                        rel="noopener noreferrer"
                        class={`flex items-center justify-center gap-3 w-full ${contacto.color} text-white font-semibold py-3.5 px-5 rounded-xl hover:opacity-90 transition-opacity`}
                    >
                        {contacto.textoBoton}
                        <i class="fa-solid fa-arrow-up-right-from-square"></i>
                    </a>

                </div>
            {/each}

        </div>

        <!-- CIERRE -->
        <div class="text-center mt-10">
            <p class="text-gray-500 text-sm">
                Gracias por confiar en nosotros.
            </p>
            <p class="text-gray-900 font-semibold mt-1">
                ¡Te esperamos en Don D'Ale!
            </p>
        </div>

    </div>

</section>
