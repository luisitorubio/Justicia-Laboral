<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Justicieros Laborales - Tu Defensa Legal</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;900&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc;
        }

        .fade-in {
            animation: fadeIn 0.5s ease-out forwards;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .swipe-card {
            transition: transform 0.3s ease, opacity 0.3s ease;
        }

        .chat-container {
            height: calc(100vh - 280px);
        }

        .swipe-left { transform: translateX(-150%) rotate(-20deg); opacity: 0; }
        .swipe-right { transform: translateX(150%) rotate(20deg); opacity: 0; }

        .custom-scrollbar::-webkit-scrollbar {
            width: 4px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 10px;
        }
    </style>
</head>
<body class="text-slate-900">

    <!-- Header -->
    <nav class="bg-white border-b border-slate-200 sticky top-0 z-50 shadow-sm">
        <div class="max-w-4xl mx-auto px-4 h-16 flex items-center justify-between">
            <div class="flex items-center gap-2 cursor-pointer" onclick="showView('home')">
                <i data-lucide="gavel" class="text-red-600 w-8 h-8"></i>
                <span class="text-2xl font-black tracking-tighter text-slate-900">JUSTICIEROS <span class="text-red-600">LABORALES</span></span>
            </div>
            <div class="text-xs font-bold text-slate-500 uppercase tracking-widest hidden sm:block">Justicia para el Trabajador</div>
        </div>
    </nav>

    <main id="app-content" class="max-w-4xl mx-auto p-4 pb-32">
        <!-- El contenido se genera dinámicamente aquí -->
    </main>

    <!-- Navegación Inferior -->
    <footer class="fixed bottom-0 left-0 right-0 bg-white border-t border-slate-200 p-4 z-50">
        <div class="max-w-4xl mx-auto flex justify-around text-slate-400">
            <button onclick="showView('home')" class="nav-btn flex flex-col items-center gap-1 hover:text-red-600 transition-colors" id="nav-home">
                <i data-lucide="home" class="w-5 h-5"></i>
                <span class="text-[10px] font-bold uppercase">Inicio</span>
            </button>
            <button onclick="showView('swiper')" class="nav-btn flex flex-col items-center gap-1 hover:text-red-600 transition-colors" id="nav-swiper">
                <i data-lucide="layers" class="w-5 h-5"></i>
                <span class="text-[10px] font-bold uppercase">Expertos</span>
            </button>
            <button onclick="showView('chat')" class="nav-btn flex flex-col items-center gap-1 hover:text-red-600 transition-colors" id="nav-chat">
                <i data-lucide="message-square" class="w-5 h-5"></i>
                <span class="text-[10px] font-bold uppercase">Asesoría</span>
            </button>
        </div>
    </footer>

    <script>
        // Datos de Abogados Especialistas
        const LAWYERS_DATA = [
            {
                id: 1,
                name: "Lic. Roberto Méndez",
                specialty: "Despidos Injustificados",
                bio: "Especialista en rescatar liquidaciones completas. Si te despidieron sin causa, yo recupero lo que te toca.",
                image: "https://images.unsplash.com/photo-1560250097-0b93528c311a?auto=format&fit=crop&q=80&w=400",
                tags: ["Liquidación", "LFT", "CCT"]
            },
            {
                id: 2,
                name: "Dra. Elena García",
                specialty: "Acoso Laboral y Género",
                bio: "Defensora incansable contra el hostigamiento y la discriminación. Tu seguridad en el trabajo es mi prioridad.",
                image: "https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&q=80&w=400",
                tags: ["NOM-035", "Derechos Humanos", "Psicología Jurídica"]
            },
            {
                id: 3,
                name: "Mtro. Sergio Ortiz",
                specialty: "Sindicatos y Reforma",
                bio: "Experto en libertad sindical y la nueva reforma laboral de 2019. Luchamos por contratos justos.",
                image: "https://images.unsplash.com/photo-1519085360753-af0119f7cbe7?auto=format&fit=crop&q=80&w=400",
                tags: ["Colectivo", "Huelgas", "Conciliación"]
            },
            {
                id: 4,
                name: "Lic. Claudia Rivas",
                specialty: "Riesgos de Trabajo e IMSS",
                bio: "¿Sufriste un accidente y el patrón no lo reconoce? Yo te ayudo con la pensión e incapacidad justa.",
                image: "https://images.unsplash.com/photo-1580894732444-8fecef2171c4?auto=format&fit=crop&q=80&w=400",
                tags: ["Pensiones", "Incapacidades", "Seguridad Social"]
            },
            {
                id: 5,
                name: "Lic. Javier Solís",
                specialty: "PTU y Sueldos Caídos",
                bio: "Si la empresa declara cero utilidades falsamente o te debe sueldos, yo audito y demando el pago.",
                image: "https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&q=80&w=400",
                tags: ["Utilidades", "Salarios", "Auditoría"]
            },
            {
                id: 6,
                name: "Mtra. Sofía Luna",
                specialty: "Maternidad y Lactancia",
                bio: "Nadie puede despedirte por estar embarazada. Defiendo tu estabilidad y tus periodos de descanso.",
                image: "https://images.unsplash.com/photo-1567532939604-b6b5b0ad2f01?auto=format&fit=crop&q=80&w=400",
                tags: ["Embarazo", "Lactancia", "Protección"]
            }
        ];

        let currentView = 'home';
        let currentIndex = 0;
        let selectedLawyer = null;
        let chatStep = 0;
        let messages = [];

        // Función para obtener el contenedor de la app
        const getContainer = () => document.getElementById('app-content');

        function showView(view) {
            currentView = view;
            updateNav();
            render();
        }

        function updateNav() {
            document.querySelectorAll('.nav-btn').forEach(btn => btn.classList.replace('text-red-600', 'text-slate-400'));
            const activeBtn = document.getElementById(`nav-${currentView}`);
            if (activeBtn) activeBtn.classList.replace('text-slate-400', 'text-red-600');
        }

        function handleLike() {
            selectedLawyer = LAWYERS_DATA[currentIndex];
            const card = document.querySelector('.swipe-card');
            if (card) card.classList.add('swipe-right');
            setTimeout(() => showView('confirm'), 300);
        }

        function handlePass() {
            const card = document.querySelector('.swipe-card');
            if (card) card.classList.add('swipe-left');
            setTimeout(() => {
                currentIndex = (currentIndex + 1) % LAWYERS_DATA.length;
                render();
            }, 300);
        }

        function startChat() {
            chatStep = 0;
            messages = [{ 
                sender: 'bot', 
                text: `Hola, soy ${selectedLawyer.name}. Me especializo en ${selectedLawyer.specialty}. Para poder ayudarte, cuéntame: ¿Qué situación estás viviendo actualmente en tu trabajo?` 
            }];
            showView('chat');
        }

        function sendMessage(event) {
            event.preventDefault();
            const input = document.getElementById('chat-input');
            const text = input.value.trim();
            if (!text) return;

            messages.push({ sender: 'user', text });
            input.value = '';
            chatStep++;
            render();

            // Simulación de respuesta de abogado profesional
            setTimeout(() => {
                let botResponse = "";
                switch(chatStep) {
                    case 1:
                        botResponse = "Entiendo perfectamente. Es una situación que requiere atención inmediata. Por favor, dame más detalles: ¿Cuándo ocurrió esto? ¿Hubo testigos o algún documento que te obligaran a firmar?";
                        break;
                    case 2:
                        botResponse = "Gracias por la información. Antes de pasar a la estrategia legal, quiero preguntarte: ¿Cómo te sientes emocionalmente con este conflicto? En Justicieros Laborales sabemos que el acoso o el despido afectan más que solo el bolsillo.";
                        break;
                    case 3:
                        botResponse = "Lamento mucho que pases por eso, pero estamos aquí para resolverlo. Para armar tu expediente, ¿tienes evidencia como recibos de nómina, capturas de pantalla de WhatsApp o correos electrónicos?";
                        break;
                    case 4:
                        botResponse = "Excelente, eso será clave. He generado tu reporte preliminar. Un integrante de mi equipo te contactará en los próximos 15 minutos para agendar una cita presencial o videollamada para presentar la demanda ante el Centro de Conciliación.";
                        break;
                    default:
                        botResponse = "Estamos analizando tu caso. Tu justicia está cerca.";
                }
                messages.push({ sender: 'bot', text: botResponse });
                render();
            }, 1200);
        }

        function render() {
            const container = getContainer();
            if (!container) return;
            
            container.innerHTML = '';
            
            if (currentView === 'home') {
                container.innerHTML = `
                    <div class="space-y-8 py-6 fade-in">
                        <header class="text-center space-y-4">
                            <h1 class="text-4xl md:text-6xl font-black text-slate-900 leading-tight">
                                TU TRABAJO VALE, <br><span class="text-red-600 italic">TU VOZ TAMBIÉN.</span>
                            </h1>
                            <p class="text-slate-600 max-w-xl mx-auto">
                                Encuentra al abogado especialista que protegerá tus derechos frente a cualquier abuso patronal.
                            </p>
                            <button onclick="showView('swiper')" class="bg-red-600 text-white px-8 py-4 rounded-2xl font-black text-lg shadow-xl shadow-red-200 hover:bg-red-700 transition-all uppercase tracking-tighter">
                                Iniciar Asesoría Gratis
                            </button>
                        </header>

                        <!-- Datos y Estadísticas -->
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <div class="bg-slate-900 text-white p-6 rounded-3xl">
                                <span class="text-red-500 font-black text-xs uppercase">Dato de la STPS</span>
                                <p class="text-3xl font-black mt-2">8 de cada 10</p>
                                <p class="text-slate-400 text-sm mt-1">Conciliaciones se resuelven en menos de 45 días con asesoría legal adecuada en México.</p>
                            </div>
                            <div class="bg-white border border-slate-200 p-6 rounded-3xl shadow-sm">
                                <span class="text-slate-400 font-black text-xs uppercase">Realidad Laboral</span>
                                <p class="text-3xl font-black mt-2 text-slate-900">40% menos</p>
                                <p class="text-slate-500 text-sm mt-1">Es lo que suelen aceptar los trabajadores que no cuentan con un abogado al negociar su finiquito.</p>
                            </div>
                        </div>

                        <section class="bg-white p-6 rounded-3xl border border-slate-200">
                            <h2 class="text-xl font-black mb-4 flex items-center gap-2 uppercase italic">
                                <i data-lucide="alert-circle" class="text-red-600"></i> Información de Poder
                            </h2>
                            <div class="space-y-4">
                                <div class="p-4 bg-slate-50 rounded-2xl border-l-4 border-red-600">
                                    <h4 class="font-bold text-slate-900">Plazo Crítico</h4>
                                    <p class="text-slate-600 text-sm">Solo tienes <strong>2 meses (60 días)</strong> para demandar un despido injustificado. ¡El tiempo vuela!</p>
                                </div>
                                <div class="p-4 bg-slate-50 rounded-2xl border-l-4 border-red-600">
                                    <h4 class="font-bold text-slate-900">La "Renuncia" Forzada</h4>
                                    <p class="text-slate-600 text-sm">Si te encierran en una oficina y te obligan a firmar una hoja en blanco o una renuncia, <strong>es ilegal</strong>. No firmes y llámanos de inmediato.</p>
                                </div>
                            </div>
                        </section>
                    </div>
                `;
            } else if (currentView === 'swiper') {
                const lawyer = LAWYERS_DATA[currentIndex];
                container.innerHTML = `
                    <div class="flex flex-col items-center justify-center py-4 fade-in">
                        <div class="text-center mb-6">
                            <h2 class="text-2xl font-black text-slate-900 uppercase">Elige tu Defensor</h2>
                            <p class="text-slate-500 text-sm">Desliza para ver más perfiles</p>
                        </div>
                        
                        <div class="swipe-card relative w-full max-w-xs aspect-[3/4.5] bg-white rounded-[2.5rem] shadow-2xl overflow-hidden border border-slate-200">
                            <img src="${lawyer.image}" alt="${lawyer.name}" class="w-full h-1/2 object-cover grayscale-[30%]">
                            <div class="p-6">
                                <div class="flex justify-between items-center mb-1">
                                    <h3 class="text-xl font-black text-slate-900">${lawyer.name}</h3>
                                    <i data-lucide="check-circle" class="text-blue-500 w-4 h-4"></i>
                                </div>
                                <p class="text-red-600 font-bold text-xs uppercase tracking-widest mb-3">${lawyer.specialty}</p>
                                <p class="text-slate-600 text-xs leading-relaxed italic">"${lawyer.bio}"</p>
                                <div class="flex flex-wrap gap-1 mt-4">
                                    ${lawyer.tags.map(tag => `<span class="text-[9px] bg-slate-100 px-2 py-1 rounded text-slate-500 font-bold uppercase">${tag}</span>`).join('')}
                                </div>
                            </div>
                        </div>

                        <div class="flex gap-6 mt-10">
                            <button onclick="handlePass()" class="w-16 h-16 flex items-center justify-center bg-white border-2 border-slate-100 text-slate-300 rounded-full shadow-lg hover:text-slate-500 transition-all hover:scale-105">
                                <i data-lucide="x" class="w-8 h-8"></i>
                            </button>
                            <button onclick="handleLike()" class="w-16 h-16 flex items-center justify-center bg-red-600 text-white rounded-full shadow-lg hover:bg-red-700 transition-all hover:scale-110 shadow-red-200">
                                <i data-lucide="check" class="w-8 h-8"></i>
                            </button>
                        </div>
                    </div>
                `;
            } else if (currentView === 'confirm') {
                container.innerHTML = `
                    <div class="max-w-md mx-auto py-12 text-center space-y-8 fade-in">
                        <div class="relative w-32 h-32 mx-auto">
                            <img src="${selectedLawyer.image}" class="w-full h-full rounded-full object-cover border-4 border-red-600 shadow-xl">
                            <div class="absolute bottom-0 right-0 bg-green-500 p-2 rounded-full border-2 border-white">
                                <i data-lucide="shield" class="text-white w-4 h-4"></i>
                            </div>
                        </div>
                        <div class="space-y-2">
                            <h2 class="text-4xl font-black uppercase text-slate-900">¡Conexión Exitosa!</h2>
                            <p class="text-slate-600">
                                <strong>${selectedLawyer.name}</strong> está listo para escuchar tu caso y defenderte.
                            </p>
                        </div>
                        <div class="pt-6">
                            <button onclick="startChat()" class="w-full bg-slate-900 text-white py-5 rounded-3xl font-black flex items-center justify-center gap-3 hover:bg-black transition-all shadow-xl">
                                <i data-lucide="message-square" class="w-6 h-6"></i> Iniciar Sesión de Asesoría
                            </button>
                        </div>
                    </div>
                `;
            } else if (currentView === 'chat') {
                if (!selectedLawyer) {
                    container.innerHTML = `<div class="text-center py-20 text-slate-400 font-bold uppercase">Busca un abogado primero</div>`;
                } else {
                    container.innerHTML = `
                        <div class="flex flex-col chat-container bg-white rounded-[2rem] shadow-2xl overflow-hidden border border-slate-100 fade-in">
                            <div class="bg-slate-900 p-4 text-white flex items-center justify-between">
                                <div class="flex items-center gap-3">
                                    <img src="${selectedLawyer.image}" class="w-10 h-10 rounded-full object-cover">
                                    <div>
                                        <h4 class="font-black text-xs uppercase leading-none">${selectedLawyer.name}</h4>
                                        <span class="text-[9px] text-green-400 font-bold uppercase tracking-widest">En línea ahora</span>
                                    </div>
                                </div>
                                <div class="flex gap-3 text-slate-400">
                                    <i data-lucide="phone" class="w-4 h-4 cursor-not-allowed"></i>
                                    <i data-lucide="info" class="w-4 h-4 cursor-pointer"></i>
                                </div>
                            </div>
                            
                            <div id="chat-messages" class="flex-1 overflow-y-auto p-4 space-y-4 bg-slate-50 custom-scrollbar">
                                ${messages.map(msg => `
                                    <div class="flex ${msg.sender === 'user' ? 'justify-end' : 'justify-start'}">
                                        <div class="max-w-[85%] p-3 rounded-2xl text-sm ${
                                            msg.sender === 'user' 
                                            ? 'bg-red-600 text-white rounded-tr-none' 
                                            : 'bg-white text-slate-800 rounded-tl-none shadow-sm border border-slate-100'
                                        }">
                                            ${msg.text}
                                        </div>
                                    </div>
                                `).join('')}
                            </div>

                            <form onsubmit="sendMessage(event)" class="p-4 bg-white border-t border-slate-100 flex gap-2">
                                <input id="chat-input" type="text" placeholder="Escribe tu mensaje..." class="flex-1 bg-slate-100 rounded-2xl px-4 py-3 focus:outline-none text-sm">
                                <button type="submit" class="bg-red-600 text-white p-3 rounded-2xl shadow-lg shadow-red-100 transition-transform active:scale-90">
                                    <i data-lucide="send" class="w-5 h-5"></i>
                                </button>
                            </form>
                        </div>
                    `;
                    const chatBox = document.getElementById('chat-messages');
                    if (chatBox) chatBox.scrollTop = chatBox.scrollHeight;
                }
            }
            
            lucide.createIcons();
        }

        // Iniciar la app en Home
        window.onload = () => {
            showView('home');
        };
    </script>
</body>
</html>
