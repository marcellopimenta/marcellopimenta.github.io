<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Marcello Pimenta | Fotografia de Impacto</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600&family=Playfair+Display:ital,wght@0,700;1,700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; }
        h1, h2, h3 { font-family: 'Playfair Display', serif; }
        .hero-section { height: 80vh; }
        .whatsapp-float {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background-color: #25d366;
            color: #FFF;
            border-radius: 50px;
            padding: 15px;
            box-shadow: 2px 2px 10px rgba(0,0,0,0.2);
            z-index: 100;
        }
    </style>
</head>
<body class="bg-white text-gray-900">

    <nav class="flex justify-between items-center p-8 sticky top-0 bg-white/90 backdrop-blur-sm z-50">
        <div class="text-xl font-bold tracking-tighter">MARCELLO PIMENTA</div>
        <div class="hidden md:flex space-x-8 text-sm uppercase tracking-widest">
            <a href="#portfolio" class="hover:text-gray-500 transition">Portfólio</a>
            <a href="#sobre" class="hover:text-gray-500 transition">Sobre</a>
            <a href="#contato" class="hover:text-gray-500 transition">Contato</a>
        </div>
    </nav>

    <section id="portfolio" class="grid grid-cols-1 md:grid-cols-3 gap-1 px-4">
        <div class="relative group overflow-hidden h-[600px] bg-gray-200">
            <img src="LINK_DA_SUA_FOTO_ESPORTE.jpg" alt="Esportes" class="object-cover h-full w-full transition duration-700 group-hover:scale-105">
            <div class="absolute inset-0 bg-black/30 flex flex-col justify-end p-8 text-white">
                <h2 class="text-3xl mb-2">Esportes</h2>
                <p class="text-sm opacity-0 group-hover:opacity-100 transition duration-500">Ação, movimento e adrenalina na orla.</p>
            </div>
        </div>
        <div class="relative group overflow-hidden h-[600px] bg-gray-200">
            <img src="LINK_DA_SUA_FOTO_CORP.jpg" alt="Corporativo" class="object-cover h-full w-full transition duration-700 group-hover:scale-105">
            <div class="absolute inset-0 bg-black/30 flex flex-col justify-end p-8 text-white">
                <h2 class="text-3xl mb-2">Corporativo</h2>
                <p class="text-sm opacity-0 group-hover:opacity-100 transition duration-500">Posicionamento e imagem profissional.</p>
            </div>
        </div>
        <div class="relative group overflow-hidden h-[600px] bg-gray-200">
            <img src="LINK_DA_SUA_FOTO_EVENTO.jpg" alt="Eventos" class="object-cover h-full w-full transition duration-700 group-hover:scale-105">
            <div class="absolute inset-0 bg-black/30 flex flex-col justify-end p-8 text-white">
                <h2 class="text-3xl mb-2">Eventos</h2>
                <p class="text-sm opacity-0 group-hover:opacity-100 transition duration-500">Momentos únicos e grandes shows.</p>
            </div>
        </div>
    </section>

    <section id="sobre" class="max-w-4xl mx-auto py-24 px-8 grid md:grid-cols-2 gap-12 items-center">
        <div>
            <h2 class="text-4xl mb-6">A história por trás da lente.</h2>
            <p class="text-gray-600 leading-relaxed mb-4">
                Com base na Barra da Tijuca, capturo a essência do movimento. Meu trabalho foca na narrativa técnica e emocional de cada clique, seja no auge de uma competição ou na sobriedade de um retrato executivo.
            </p>
            <p class="text-sm text-gray-500 italic">Equipamento: Sony Alpha Series | Lentes G-Master</p>
        </div>
        <div class="bg-gray-100 aspect-square">
            <img src="SUA_FOTO_PERFIL.jpg" alt="Marcello Pimenta" class="object-cover w-full h-full grayscale">
        </div>
    </section>

    <footer id="contato" class="bg-gray-50 py-16 px-8 text-center">
        <h2 class="text-2xl mb-8 uppercase tracking-widest">Vamos trabalhar juntos?</h2>
        <p class="mb-4">marcellopimenta.com.br</p>
        <div class="flex justify-center space-x-6">
            <a href="#" class="text-gray-400 hover:text-black transition">Instagram</a>
            <a href="#" class="text-gray-400 hover:text-black transition">E-mail</a>
        </div>
    </footer>

    <a href="https://wa.me/SEUNUMERO" class="whatsapp-float" target="_blank">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor"><path d="M12.031 6.172c-2.335 0-4.241 1.91-4.241 4.245 0 .744.194 1.454.547 2.081l-.582 2.106 2.188-.569c.602.319 1.278.498 1.996.498 2.335 0 4.243-1.91 4.243-4.247s-1.908-4.314-4.251-4.314zm0 7.397c-.551 0-1.077-.171-1.521-.472l-.109-.071-.8.208.213-.768-.082-.131c-.347-.549-.53-1.189-.53-1.85 0-1.85 1.516-3.364 3.376-3.364 1.859 0 3.374 1.512 3.374 3.364s-1.513 3.484-3.371 3.484z"/></svg>
    </a>

</body>
</html>
