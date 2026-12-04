<!DOCTYPE html>
<html lang="pt-BR" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Cktoks - Vídeos Curtos & Comunidade</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        ckred: '#FE2C55',
                        ckcyan: '#25F4EE',
                        ckdark: '#0A0A0D',
                        ckcard: '#14141A',
                        ckborder: 'rgba(255, 255, 255, 0.1)'
                    },
                    animation: {
                        'spin-slow': 'spin 5s linear infinite',
                        'pulse-fast': 'pulse 1.5s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                        'heart-pop': 'heartPop 0.65s cubic-bezier(0.17, 0.89, 0.32, 1.49) forwards',
                        'marquee': 'marquee 10s linear infinite',
                    },
                    keyframes: {
                        heartPop: {
                            '0%': { transform: 'scale(0) rotate(-15deg)', opacity: '0' },
                            '40%': { transform: 'scale(1.3) rotate(5deg)', opacity: '1' },
                            '70%': { transform: 'scale(0.95) rotate(-3deg)', opacity: '1' },
                            '100%': { transform: 'scale(1.1) rotate(0deg)', opacity: '0' }
                        },
                        marquee: {
                            '0%': { transform: 'translateX(100%)' },
                            '100%': { transform: 'translateX(-100%)' }
                        }
                    }
                }
            }
        }
    </script>
    <style>
        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }
        body {
            background-color: #050507;
            color: #ffffff;
            font-family: 'Inter', sans-serif;
            overflow: hidden;
            margin: 0;
            padding: 0;
        }
        /* Scrollbar personalizada */
        ::-webkit-scrollbar {
            width: 4px;
            height: 4px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(255, 255, 255, 0.2);
            border-radius: 9999px;
        }
        /* Scroll Snap para Feed estilo TikTok */
        .feed-container {
            scroll-snap-type: y mandatory;
            overflow-y: scroll;
            height: 100%;
            scrollbar-width: none;
        }
        .feed-container::-webkit-scrollbar {
            display: none;
        }
        .video-slide {
            scroll-snap-align: start;
            scroll-snap-stop: always;
            height: 100%;
            width: 100%;
            position: relative;
        }
        .glass {
            background: rgba(20, 20, 28, 0.72);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        .glass-light {
            background: rgba(255, 255, 255, 0.12);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.15);
        }
        .text-shadow {
            text-shadow: 0 2px 8px rgba(0, 0, 0, 0.85);
        }
        .ck-gradient {
            background: linear-gradient(135deg, #FE2C55 0%, #FF0050 50%, #25F4EE 100%);
        }
        .ck-btn-primary {
            background: linear-gradient(90deg, #FE2C55 0%, #FF1744 100%);
            box-shadow: 0 4px 20px rgba(254, 44, 85, 0.4);
        }
        .ck-btn-primary:active {
            transform: scale(0.97);
        }
    </style>
</head>
<body class="flex justify-center items-center h-screen w-screen bg-black select-none">

    <!-- Container Principal Responsivo (Estilo App Mobile Centralizado em Desktop, Tela Cheia em Mobile) -->
    <div id="app-shell" class="relative w-full h-full md:max-w-[440px] md:h-[94vh] md:rounded-[32px] md:border md:border-white/15 bg-ckdark overflow-hidden shadow-2xl flex flex-col">

        <!-- Toast / Notificação Flutuante -->
        <div id="toast" class="fixed top-6 left-1/2 -translate-x-1/2 z-[100] pointer-events-none opacity-0 transition-all duration-300 transform -translate-y-4">
            <div class="glass px-4 py-2.5 rounded-full flex items-center gap-2.5 shadow-xl border border-white/15">
                <span id="toast-icon" class="text-ckred text-sm"><i class="fa-solid fa-circle-check"></i></span>
                <span id="toast-msg" class="text-xs font-semibold text-white whitespace-nowrap">Ação concluída!</span>
            </div>
        </div>

        <!-- ==========================================
             MODAL DE BOAS-VINDAS / CONFIGURAÇÃO SEM CADASTRO
             ========================================== -->
        <div id="onboarding-modal" class="hidden absolute inset-0 z-50 bg-ckdark/95 backdrop-blur-xl flex flex-col overflow-y-auto p-6">
            <div class="mt-2 mb-5 text-center">
                <div class="inline-flex items-center justify-center w-14 h-14 rounded-2xl ck-gradient p-[2px] mb-3 shadow-lg">
                    <div class="w-full h-full bg-ckdark rounded-[14px] flex items-center justify-center">
                        <i class="fa-solid fa-bolt text-2xl text-ckred"></i>
                    </div>
                </div>
                <h1 class="text-2xl font-black tracking-tight">Bem-vindo ao <span class="text-ckred">Cktoks</span></h1>
                <p class="text-xs text-gray-400 mt-1">Sem senha, sem e-mail, sem burocracia. Configure seu perfil agora e tudo fica salvo automaticamente!</p>
            </div>

            <form id="onboarding-form" class="space-y-4 flex-1">
                <!-- Preview Banner + Avatar -->
                <div class="relative rounded-2xl overflow-hidden border border-white/10 bg-ckcard">
                    <div id="onb-banner-preview" class="h-28 w-full bg-gradient-to-r from-rose-600 via-purple-700 to-cyan-500 bg-cover bg-center relative">
                        <label for="onb-banner-input" class="absolute top-2 right-2 glass px-2.5 py-1.5 rounded-full text-[11px] font-semibold cursor-pointer hover:bg-white/20 transition flex items-center gap-1.5">
                            <i class="fa-solid fa-image text-ckcyan"></i> Banner
                        </label>
                        <input type="file" id="onb-banner-input" accept="image/*" class="hidden">
                    </div>
                    <div class="px-4 pb-4 pt-10 relative">
                        <div class="absolute -top-10 left-4">
                            <div class="relative w-20 h-20 rounded-full border-4 border-ckcard overflow-hidden bg-zinc-800 shadow-lg">
                                <img id="onb-avatar-preview" src="" alt="Avatar" class="w-full h-full object-cover">
                                <label for="onb-avatar-input" class="absolute inset-0 bg-black/50 opacity-0 hover:opacity-100 flex items-center justify-center cursor-pointer transition">
                                    <i class="fa-solid fa-camera text-white text-sm"></i>
                                </label>
                            </div>
                            <label for="onb-avatar-input" class="absolute bottom-0 right-0 w-7 h-7 rounded-full bg-ckred flex items-center justify-center text-white text-xs cursor-pointer shadow-md border-2 border-ckcard">
                                <i class="fa-solid fa-camera"></i>
                            </label>
                            <input type="file" id="onb-avatar-input" accept="image/*" class="hidden">
                        </div>
                        <div class="flex justify-end gap-1.5">
                            <button type="button" onclick="cyclePresetBanner('onb')" class="text-[11px] px-2.5 py-1 rounded-lg bg-white/5 hover:bg-white/10 text-gray-300 transition">
                                <i class="fa-solid fa-wand-magic-sparkles mr-1 text-ckred"></i>Trocar Fundo
                            </button>
                            <button type="button" onclick="cyclePresetAvatar('onb')" class="text-[11px] px-2.5 py-1 rounded-lg bg-white/5 hover:bg-white/10 text-gray-300 transition">
                                <i class="fa-solid fa-shuffle mr-1 text-ckcyan"></i>Avatar Aleatório
                            </button>
                        </div>
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-semibold text-gray-300 mb-1">Seu Nome de Exibição *</label>
                    <input type="text" id="onb-name" required maxlength="28" placeholder="Ex: Lucas Silva" class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white placeholder-gray-500 focus:outline-none focus:border-ckred transition">
                </div>

                <div>
                    <label class="block text-xs font-semibold text-gray-300 mb-1">Seu @usuário</label>
                    <div class="relative">
                        <span class="absolute left-3.5 top-1/2 -translate-y-1/2 text-gray-400 text-sm font-bold">@</span>
                        <input type="text" id="onb-handle" maxlength="22" placeholder="lucassilva" class="w-full bg-white/5 border border-white/10 rounded-xl pl-8 pr-3.5 py-2.5 text-sm text-white placeholder-gray-500 focus:outline-none focus:border-ckred transition">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-semibold text-gray-300 mb-1">Bio (Opcional)</label>
                    <textarea id="onb-bio" rows="2" maxlength="100" placeholder="Criando vídeos incríveis no Cktoks ✨" class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2 text-sm text-white placeholder-gray-500 focus:outline-none focus:border-ckred transition resize-none"></textarea>
                </div>

                <button type="submit" class="w-full ck-btn-primary text-white font-bold py-3.5 rounded-xl text-sm tracking-wide transition flex items-center justify-center gap-2 mt-2">
                    <span>Entrar no Cktoks Agora</span>
                    <i class="fa-solid fa-arrow-right"></i>
                </button>
            </form>
        </div>

        <!-- ==========================================
             ÁREA DE CONTEÚDO DAS ABAS
             ========================================== -->
        <main class="flex-1 relative overflow-hidden">

            <!-- 1. ABA INÍCIO (FEED VERTICAL TIKTOK) -->
            <section id="view-home" class="w-full h-full relative">
                <!-- Header Superior Flutuante -->
                <div class="absolute top-0 left-0 right-0 z-20 pt-4 pb-3 px-4 flex items-center justify-between bg-gradient-to-b from-black/80 via-black/30 to-transparent pointer-events-none">
                    <div class="flex items-center gap-1.5 pointer-events-auto">
                        <span class="w-2 h-2 rounded-full bg-ckred animate-pulse"></span>
                        <span class="font-black text-base tracking-tight">Cktoks</span>
                    </div>

                    <!-- Abas do Feed -->
                    <div class="flex items-center gap-4 pointer-events-auto">
                        <button onclick="switchFeedTab('following')" id="tab-feed-following" class="text-sm font-bold text-white/60 hover:text-white transition relative py-1">
                            Seguindo
                        </button>
                        <span class="text-white/20 text-xs">|</span>
                        <button onclick="switchFeedTab('foryou')" id="tab-feed-foryou" class="text-sm font-extrabold text-white transition relative py-1">
                            Para Você
                            <span class="absolute bottom-0 left-1/2 -translate-x-1/2 w-6 h-0.5 bg-ckred rounded-full"></span>
                        </button>
                        <span class="text-white/20 text-xs">|</span>
                        <button onclick="switchFeedTab('reposted')" id="tab-feed-reposted" class="text-sm font-bold text-white/60 hover:text-white transition relative py-1">
                            Republicados
                        </button>
                    </div>

                    <button onclick="toggleMuteAll()" id="btn-global-mute" class="w-8 h-8 rounded-full glass-light flex items-center justify-center text-white text-xs pointer-events-auto" title="Ativar/Desativar Som">
                        <i class="fa-solid fa-volume-high"></i>
                    </button>
                </div>

                <!-- Container de Vídeos com Scroll Snap -->
                <div id="feed-container" class="feed-container w-full h-full">
                    <!-- Slides gerados dinamicamente via JS -->
                </div>
            </section>

            <!-- 2. ABA DESCOBRIR / PESSOAS ONLINE -->
            <section id="view-discover" class="hidden w-full h-full flex flex-col bg-ckdark">
                <div class="p-4 pt-5 border-b border-white/10 glass z-10">
                    <div class="flex items-center justify-between mb-3">
                        <h2 class="text-lg font-extrabold flex items-center gap-2">
                            <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-ping"></span>
                            Pessoas Online Agora
                        </h2>
                        <span id="online-count-badge" class="text-xs font-bold px-2.5 py-1 rounded-full bg-emerald-500/15 text-emerald-400 border border-emerald-500/30">8 online</span>
                    </div>
                    <div class="relative">
                        <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-gray-400 text-xs"></i>
                        <input type="text" id="discover-search" oninput="renderDiscover()" placeholder="Buscar criadores, @usuário ou hashtags..." class="w-full bg-white/5 border border-white/10 rounded-xl pl-9 pr-4 py-2.5 text-xs text-white placeholder-gray-400 focus:outline-none focus:border-ckred">
                    </div>
                </div>

                <div class="flex-1 overflow-y-auto p-4 space-y-5">
                    <!-- Carrossel Horizontal Online -->
                    <div>
                        <h3 class="text-xs font-bold uppercase tracking-wider text-gray-400 mb-3">Ativos no momento — Toque para conversar</h3>
                        <div id="online-users-row" class="flex gap-3 overflow-x-auto pb-2">
                            <!-- Preenchido via JS -->
                        </div>
                    </div>

                    <!-- Lista de Criadores Sugeridos -->
                    <div>
                        <h3 class="text-xs font-bold uppercase tracking-wider text-gray-400 mb-3">Criadores em Alta no Cktoks</h3>
                        <div id="creators-list" class="space-y-3">
                            <!-- Preenchido via JS -->
                        </div>
                    </div>
                </div>
            </section>

            <!-- 3. ABA MENSAGENS / CHAT EM TEMPO REAL -->
            <section id="view-inbox" class="hidden w-full h-full flex flex-col bg-ckdark">
                <!-- Lista de Conversas -->
                <div id="inbox-list-view" class="w-full h-full flex flex-col">
                    <div class="p-4 pt-5 border-b border-white/10 glass flex items-center justify-between">
                        <div>
                            <h2 class="text-lg font-extrabold">Mensagens & Comunidade</h2>
                            <p class="text-[11px] text-gray-400">Converse com pessoas reais — tudo fica salvo</p>
                        </div>
                        <span id="chat-cloud-status" class="text-[11px] font-semibold px-2.5 py-1 rounded-full bg-emerald-500/15 text-emerald-400 border border-emerald-500/30 flex items-center gap-1.5">
                            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span> Ao Vivo
                        </span>
                    </div>

                    <!-- Busca rápida de pessoas para conversar -->
                    <div class="px-4 pt-3 pb-2">
                        <div class="relative">
                            <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-gray-400 text-xs"></i>
                            <input type="text" id="chat-directory-search" oninput="renderInbox()" placeholder="Buscar qualquer pessoa que já entrou no site..." class="w-full bg-white/5 border border-white/10 rounded-xl pl-9 pr-4 py-2 text-xs text-white placeholder-gray-400 focus:outline-none focus:border-ckred">
                        </div>
                    </div>

                    <!-- Carrossel de todas as pessoas que entraram no site -->
                    <div class="px-4 py-2.5 border-b border-white/5">
                        <div class="flex items-center justify-between mb-2">
                            <p class="text-[11px] font-bold text-gray-400 uppercase tracking-wider">Todos no Cktoks (<span id="inbox-total-users">0</span>)</p>
                            <span class="text-[10px] text-emerald-400 font-semibold">● Online / ○ Offline</span>
                        </div>
                        <div id="chat-online-strip" class="flex gap-3 overflow-x-auto pb-1"></div>
                    </div>

                    <!-- Lista de Conversas e Diretório Completo -->
                    <div id="chat-threads-list" class="flex-1 overflow-y-auto divide-y divide-white/5">
                        <!-- Threads via JS -->
                    </div>
                </div>

                <!-- Sala de Chat Individual -->
                <div id="chat-room-view" class="hidden w-full h-full flex flex-col bg-ckdark">
                    <!-- Header do Chat -->
                    <div class="p-3.5 border-b border-white/10 glass flex items-center justify-between">
                        <div class="flex items-center gap-3 min-w-0">
                            <button onclick="closeChatRoom()" class="w-8 h-8 rounded-full hover:bg-white/10 flex items-center justify-center text-white shrink-0">
                                <i class="fa-solid fa-chevron-left"></i>
                            </button>
                            <div class="relative shrink-0">
                                <img id="chat-peer-avatar" src="" alt="" class="w-10 h-10 rounded-full object-cover border border-white/20">
                                <span id="chat-peer-status-dot" class="absolute bottom-0 right-0 w-3 h-3 rounded-full bg-emerald-400 border-2 border-ckdark"></span>
                            </div>
                            <div class="min-w-0">
                                <h3 id="chat-peer-name" class="text-sm font-bold leading-tight truncate">Nome</h3>
                                <p id="chat-peer-status" class="text-[11px] text-emerald-400 font-medium truncate">Online agora</p>
                            </div>
                        </div>
                        <div class="flex items-center gap-1.5 shrink-0">
                            <button id="chat-peer-follow-btn" onclick="toggleFollowChatPeer()" class="text-xs px-3 py-1.5 rounded-full font-bold transition">
                                Seguir
                            </button>
                            <button onclick="viewUserProfileModal(currentChatPeerId)" class="text-xs px-2.5 py-1.5 rounded-full bg-white/10 hover:bg-white/15 font-semibold" title="Ver Perfil">
                                <i class="fa-solid fa-user"></i>
                            </button>
                        </div>
                    </div>

                    <!-- Mensagens -->
                    <div id="chat-messages-box" class="flex-1 overflow-y-auto p-4 space-y-3">
                        <!-- Bolhas de mensagem -->
                    </div>

                    <!-- Barra de Anexos (Site/Link, Imagem URL, Stickers/GIFs) -->
                    <div id="chat-attach-drawer" class="hidden px-3 py-2.5 bg-zinc-900/95 border-t border-white/10 space-y-2">
                        <div class="flex items-center justify-between">
                            <span class="text-[11px] font-bold text-gray-300">Enviar Mídia, Site ou Sticker</span>
                            <button type="button" onclick="toggleChatAttachDrawer()" class="text-gray-400 hover:text-white text-xs"><i class="fa-solid fa-xmark"></i></button>
                        </div>
                        <div class="grid grid-cols-3 gap-2">
                            <label for="chat-photo-input" class="cursor-pointer py-2 px-2 rounded-xl bg-white/5 hover:bg-white/10 border border-white/10 flex flex-col items-center gap-1 text-[11px] font-semibold">
                                <i class="fa-solid fa-image text-ckcyan text-sm"></i>
                                <span>Foto</span>
                            </label>
                            <input type="file" id="chat-photo-input" accept="image/*" class="hidden">

                            <button type="button" onclick="promptSendLinkOrMedia('site')" class="py-2 px-2 rounded-xl bg-white/5 hover:bg-white/10 border border-white/10 flex flex-col items-center gap-1 text-[11px] font-semibold">
                                <i class="fa-solid fa-globe text-emerald-400 text-sm"></i>
                                <span>Enviar Site</span>
                            </button>

                            <button type="button" onclick="promptSendLinkOrMedia('video')" class="py-2 px-2 rounded-xl bg-white/5 hover:bg-white/10 border border-white/10 flex flex-col items-center gap-1 text-[11px] font-semibold">
                                <i class="fa-solid fa-film text-ckred text-sm"></i>
                                <span>Vídeo / GIF</span>
                            </button>
                        </div>
                        <!-- Caixa inline para colar URL de site/imagem/vídeo sem usar prompt() -->
                        <div id="chat-url-box" class="hidden flex items-center gap-1.5 pt-1">
                            <input type="url" id="chat-url-input" placeholder="Cole o link aqui (https://...)" class="flex-1 bg-black/50 border border-white/15 rounded-lg px-2.5 py-1.5 text-xs text-white focus:outline-none focus:border-ckred">
                            <button type="button" onclick="confirmSendUrlAttachment()" class="px-3 py-1.5 rounded-lg bg-ckred text-white text-xs font-bold">Enviar</button>
                        </div>
                        <!-- Stickers Rápidos -->
                        <div class="flex items-center justify-between gap-1 pt-1 overflow-x-auto">
                            <button type="button" onclick="sendStickerMessage('🔥')" class="text-xl hover:scale-125 transition p-1">🔥</button>
                            <button type="button" onclick="sendStickerMessage('😂')" class="text-xl hover:scale-125 transition p-1">😂</button>
                            <button type="button" onclick="sendStickerMessage('❤️')" class="text-xl hover:scale-125 transition p-1">❤️</button>
                            <button type="button" onclick="sendStickerMessage('🚀')" class="text-xl hover:scale-125 transition p-1">🚀</button>
                            <button type="button" onclick="sendStickerMessage('🎬')" class="text-xl hover:scale-125 transition p-1">🎬</button>
                            <button type="button" onclick="sendStickerMessage('😎')" class="text-xl hover:scale-125 transition p-1">😎</button>
                            <button type="button" onclick="sendStickerMessage('👑')" class="text-xl hover:scale-125 transition p-1">👑</button>
                        </div>
                    </div>

                    <!-- Barra de Gravação de Áudio / Voz Ativa -->
                    <div id="chat-voice-recording-bar" class="hidden p-3 border-t border-ckred/40 bg-ckred/15 flex items-center justify-between gap-3">
                        <div class="flex items-center gap-2.5">
                            <span class="w-3 h-3 rounded-full bg-ckred animate-ping"></span>
                            <span class="text-xs font-extrabold text-white">Gravando voz...</span>
                            <span id="voice-rec-timer" class="text-xs font-mono font-bold text-ckcyan">00:00</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <button type="button" onclick="cancelVoiceRecording()" class="px-3 py-1.5 rounded-full bg-white/10 hover:bg-white/20 text-xs font-bold text-gray-300">
                                Cancelar
                            </button>
                            <button type="button" onclick="stopAndSendVoiceRecording()" class="px-3.5 py-1.5 rounded-full ck-btn-primary text-xs font-bold text-white flex items-center gap-1.5">
                                <i class="fa-solid fa-paper-plane"></i> Enviar Voz
                            </button>
                        </div>
                    </div>

                    <!-- Input de Mensagem Completo -->
                    <form id="chat-send-form" class="p-3 border-t border-white/10 flex items-center gap-2">
                        <button type="button" onclick="toggleChatAttachDrawer()" class="w-9 h-9 rounded-full bg-white/10 hover:bg-white/15 flex items-center justify-center text-gray-200 shrink-0" title="Anexar Foto, Site, Vídeo ou Sticker">
                            <i class="fa-solid fa-plus text-sm"></i>
                        </button>
                        <label for="chat-photo-input" class="w-9 h-9 rounded-full bg-white/10 hover:bg-white/15 flex items-center justify-center text-ckcyan cursor-pointer shrink-0" title="Enviar Foto">
                            <i class="fa-solid fa-camera text-sm"></i>
                        </label>
                        <input type="text" id="chat-input" autocomplete="off" placeholder="Mensagem, link de site..." class="flex-1 min-w-0 bg-white/5 border border-white/10 rounded-full px-3.5 py-2 text-sm text-white placeholder-gray-500 focus:outline-none focus:border-ckred">
                        <button type="button" id="btn-start-voice" onclick="startVoiceRecording()" class="w-9 h-9 rounded-full bg-white/10 hover:bg-ckred/25 flex items-center justify-center text-ckred shrink-0 transition" title="Gravar Mensagem de Voz">
                            <i class="fa-solid fa-microphone text-sm"></i>
                        </button>
                        <button type="submit" class="w-10 h-10 rounded-full ck-btn-primary flex items-center justify-center text-white shadow-lg shrink-0" title="Enviar">
                            <i class="fa-solid fa-paper-plane text-sm"></i>
                        </button>
                    </form>
                </div>
            </section>

            <!-- 4. ABA PERFIL ('EU') -->
            <section id="view-profile" class="hidden w-full h-full overflow-y-auto bg-ckdark">
                <!-- Banner -->
                <div id="profile-banner" class="h-36 w-full bg-gradient-to-r from-ckred via-purple-700 to-ckcyan bg-cover bg-center relative">
                    <div class="absolute inset-0 bg-gradient-to-t from-ckdark via-transparent to-black/30"></div>
                    <button onclick="openEditProfileModal()" class="absolute top-3 right-3 glass px-3 py-1.5 rounded-full text-xs font-semibold flex items-center gap-1.5 hover:bg-white/20 transition">
                        <i class="fa-solid fa-pen text-ckred"></i> Editar Perfil
                    </button>
                </div>

                <!-- Info do Usuário -->
                <div class="px-5 pb-4 -mt-12 relative">
                    <div class="flex items-end justify-between">
                        <div class="w-24 h-24 rounded-full border-4 border-ckdark overflow-hidden bg-zinc-800 shadow-xl">
                            <img id="profile-avatar" src="" alt="Meu Perfil" class="w-full h-full object-cover">
                        </div>
                        <div class="flex gap-2 mb-1">
                            <button onclick="openEditProfileModal()" class="px-4 py-2 rounded-xl bg-white/10 hover:bg-white/15 text-xs font-bold transition border border-white/10">
                                Editar Perfil
                            </button>
                            <button onclick="shareMyProfile()" class="w-9 h-9 rounded-xl bg-white/10 hover:bg-white/15 flex items-center justify-center text-xs transition border border-white/10" title="Compartilhar Perfil">
                                <i class="fa-solid fa-share-nodes"></i>
                            </button>
                        </div>
                    </div>

                    <div class="mt-3">
                        <div class="flex items-center gap-1.5">
                            <h1 id="profile-name" class="text-xl font-black">Usuário Cktoks</h1>
                            <i class="fa-solid fa-circle-check text-ckcyan text-sm" title="Perfil Salvo Localmente"></i>
                        </div>
                        <p id="profile-handle" class="text-xs text-gray-400 font-medium">@usuario</p>
                        <p id="profile-bio" class="text-xs text-gray-200 mt-2 leading-relaxed">Criando conteúdo no Cktoks!</p>
                    </div>

                    <!-- Métricas -->
                    <div class="grid grid-cols-3 gap-2 mt-4 py-3 px-2 rounded-2xl bg-white/[0.03] border border-white/5 text-center">
                        <div>
                            <div id="stat-following" class="text-base font-extrabold">0</div>
                            <div class="text-[11px] text-gray-400">Seguindo</div>
                        </div>
                        <div class="border-x border-white/10">
                            <div id="stat-followers" class="text-base font-extrabold">128</div>
                            <div class="text-[11px] text-gray-400">Seguidores</div>
                        </div>
                        <div>
                            <div id="stat-likes" class="text-base font-extrabold">0</div>
                            <div class="text-[11px] text-gray-400">Curtidas</div>
                        </div>
                    </div>
                </div>

                <!-- Abas do Perfil -->
                <div class="sticky top-0 z-10 bg-ckdark border-y border-white/10 grid grid-cols-3">
                    <button onclick="switchProfileTab('videos')" id="ptab-videos" class="py-3 text-xs font-bold text-white border-b-2 border-ckred flex items-center justify-center gap-1.5">
                        <i class="fa-solid fa-table-cells"></i> Meus Vídeos
                    </button>
                    <button onclick="switchProfileTab('reposted')" id="ptab-reposted" class="py-3 text-xs font-bold text-gray-400 border-b-2 border-transparent flex items-center justify-center gap-1.5">
                        <i class="fa-solid fa-repeat"></i> Republicados
                    </button>
                    <button onclick="switchProfileTab('liked')" id="ptab-liked" class="py-3 text-xs font-bold text-gray-400 border-b-2 border-transparent flex items-center justify-center gap-1.5">
                        <i class="fa-solid fa-heart"></i> Curtidos
                    </button>
                </div>

                <!-- Grade de Vídeos do Perfil -->
                <div id="profile-videos-grid" class="grid grid-cols-3 gap-0.5 p-0.5 pb-10">
                    <!-- Miniaturas via JS -->
                </div>
            </section>

        </main>

        <!-- ==========================================
             BARRA DE NAVEGAÇÃO INFERIOR
             ========================================== -->
        <nav class="h-16 bg-black/95 border-t border-white/10 px-2 flex items-center justify-around z-30 shrink-0">
            <button onclick="navigateTo('home')" id="nav-home" class="nav-item flex flex-col items-center justify-center gap-1 text-white w-16 py-1">
                <i class="fa-solid fa-house text-lg"></i>
                <span class="text-[10px] font-bold">Início</span>
            </button>

            <button onclick="navigateTo('discover')" id="nav-discover" class="nav-item flex flex-col items-center justify-center gap-1 text-gray-500 hover:text-gray-300 w-16 py-1 relative">
                <i class="fa-solid fa-compass text-lg"></i>
                <span class="absolute top-1 right-4 w-2 h-2 rounded-full bg-emerald-400"></span>
                <span class="text-[10px] font-semibold">Online</span>
            </button>

            <!-- Botão Central Criar (+) -->
            <button onclick="openCreatorModal()" class="relative group flex items-center justify-center w-14 h-9 rounded-xl transition transform active:scale-90">
                <span class="absolute inset-0 rounded-xl bg-ckcyan -translate-x-1"></span>
                <span class="absolute inset-0 rounded-xl bg-ckred translate-x-1"></span>
                <span class="relative w-full h-full bg-white rounded-xl flex items-center justify-center text-black font-black text-lg shadow">
                    <i class="fa-solid fa-plus"></i>
                </span>
            </button>

            <button onclick="navigateTo('inbox')" id="nav-inbox" class="nav-item flex flex-col items-center justify-center gap-1 text-gray-500 hover:text-gray-300 w-16 py-1 relative">
                <i class="fa-solid fa-comment-dots text-lg"></i>
                <span id="nav-unread-badge" class="hidden absolute top-0.5 right-3 min-w-[16px] h-4 px-1 rounded-full bg-ckred text-white text-[9px] font-extrabold flex items-center justify-center">1</span>
                <span class="text-[10px] font-semibold">Mensagens</span>
            </button>

            <button onclick="navigateTo('profile')" id="nav-profile" class="nav-item flex flex-col items-center justify-center gap-1 text-gray-500 hover:text-gray-300 w-16 py-1">
                <i class="fa-solid fa-user text-lg"></i>
                <span class="text-[10px] font-semibold">Perfil</span>
            </button>
        </nav>

        <!-- ==========================================
             MODAL CRIADOR DE VÍDEOS (UPLOAD + ESTÚDIO CANVAS / WEBCAM)
             ========================================== -->
        <div id="creator-modal" class="hidden absolute inset-0 z-50 bg-ckdark flex flex-col">
            <div class="p-4 border-b border-white/10 flex items-center justify-between glass">
                <button onclick="closeCreatorModal()" class="text-gray-300 hover:text-white text-sm font-semibold flex items-center gap-1.5">
                    <i class="fa-solid fa-xmark text-lg"></i> Cancelar
                </button>
                <h3 class="text-sm font-extrabold">Criar no Cktoks</h3>
                <div class="w-16"></div>
            </div>

            <!-- Seletor de Modo -->
            <div class="grid grid-cols-3 gap-1 p-2 bg-black/40 border-b border-white/5 text-xs font-bold">
                <button onclick="setCreatorMode('studio')" id="cmode-studio" class="py-2 rounded-lg bg-ckred text-white transition">
                    <i class="fa-solid fa-wand-magic-sparkles mr-1"></i> Estúdio Visual
                </button>
                <button onclick="setCreatorMode('upload')" id="cmode-upload" class="py-2 rounded-lg text-gray-400 hover:text-white transition">
                    <i class="fa-solid fa-upload mr-1"></i> Upload Vídeo
                </button>
                <button onclick="setCreatorMode('webcam')" id="cmode-webcam" class="py-2 rounded-lg text-gray-400 hover:text-white transition">
                    <i class="fa-solid fa-video mr-1"></i> Câmera
                </button>
            </div>

            <div class="flex-1 overflow-y-auto p-4 space-y-4">
                <!-- Área de Preview -->
                <div class="relative w-full aspect-[9/14] max-h-[340px] mx-auto rounded-2xl overflow-hidden bg-black border border-white/15 flex items-center justify-center shadow-2xl">
                    <!-- Canvas Estúdio -->
                    <canvas id="studio-preview-canvas" class="w-full h-full object-cover"></canvas>

                    <!-- Video Upload Preview -->
                    <video id="upload-preview-video" class="hidden w-full h-full object-cover" loop playsinline controls></video>

                    <!-- Webcam Preview -->
                    <video id="webcam-preview-video" class="hidden w-full h-full object-cover scale-x-[-1]" autoplay muted playsinline></video>

                    <!-- Controles de Webcam -->
                    <div id="webcam-controls" class="hidden absolute bottom-3 left-0 right-0 flex justify-center items-center gap-4">
                        <button type="button" id="btn-record-webcam" onclick="toggleWebcamRecording()" class="w-14 h-14 rounded-full border-4 border-white bg-ckred flex items-center justify-center shadow-lg transition transform active:scale-90">
                            <span id="record-dot" class="w-5 h-5 rounded-full bg-white"></span>
                        </button>
                    </div>
                    <div id="webcam-timer" class="hidden absolute top-3 left-3 px-2.5 py-1 rounded-full bg-ckred text-white text-xs font-bold">00:00</div>
                </div>

                <!-- Controles específicos do Modo Estúdio -->
                <div id="studio-options" class="space-y-3 bg-white/[0.03] p-3.5 rounded-2xl border border-white/10">
                    <div>
                        <label class="block text-[11px] font-bold text-gray-400 mb-1">Texto em Destaque no Vídeo</label>
                        <input type="text" id="studio-text-input" oninput="updateStudioPreview()" value="Vibe Noturna no Cktoks 🔥" maxlength="45" class="w-full bg-white/5 border border-white/10 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-ckred">
                    </div>
                    <div class="grid grid-cols-2 gap-2">
                        <div>
                            <label class="block text-[11px] font-bold text-gray-400 mb-1">Tema Visual</label>
                            <select id="studio-theme-select" onchange="updateStudioPreview()" class="w-full bg-zinc-900 border border-white/10 rounded-xl px-2.5 py-2 text-xs text-white focus:outline-none">
                                <option value="neon">Cyber Neon Pulse</option>
                                <option value="sunset">Pôr do Sol Retrô</option>
                                <option value="matrix">Chuva Digital</option>
                                <option value="hearts">Chuva de Corações</option>
                                <option value="equalizer">Batida Musical</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-[11px] font-bold text-gray-400 mb-1">Trilha Sonora</label>
                            <select id="studio-music-select" class="w-full bg-zinc-900 border border-white/10 rounded-xl px-2.5 py-2 text-xs text-white focus:outline-none">
                                <option value="Phonk Brasileiro 2026 - DJ Ck">Phonk Brasileiro 2026</option>
                                <option value="Lo-Fi Chill Night Beats">Lo-Fi Chill Night Beats</option>
                                <option value="Synthwave Cyberpunk Drive">Synthwave Drive</option>
                                <option value="Funk Automotivo Viral">Funk Automotivo Viral</option>
                            </select>
                        </div>
                    </div>
                </div>

                <!-- Controles específicos do Modo Upload -->
                <div id="upload-options" class="hidden space-y-2 bg-white/[0.03] p-4 rounded-2xl border border-dashed border-white/20 text-center">
                    <label for="video-file-input" class="cursor-pointer flex flex-col items-center gap-2 py-2">
                        <div class="w-12 h-12 rounded-full bg-ckred/20 text-ckred flex items-center justify-center text-xl">
                            <i class="fa-solid fa-cloud-arrow-up"></i>
                        </div>
                        <span class="text-xs font-bold text-white">Escolher vídeo do celular ou PC</span>
                        <span class="text-[11px] text-gray-400">Suporta MP4, WebM, MOV (salvo na sessão)</span>
                    </label>
                    <input type="file" id="video-file-input" accept="video/*" class="hidden">
                </div>

                <!-- Legenda e Hashtags -->
                <div class="space-y-2">
                    <label class="block text-xs font-bold text-gray-300">Legenda e Hashtags</label>
                    <textarea id="post-caption-input" rows="2" maxlength="140" placeholder="Escreva algo legal sobre seu vídeo... #cktoks #viral #fyp" class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2.5 text-xs text-white placeholder-gray-500 focus:outline-none focus:border-ckred resize-none"></textarea>
                </div>

                <button type="button" onclick="publishVideo()" class="w-full ck-btn-primary text-white font-extrabold py-3.5 rounded-xl text-sm flex items-center justify-center gap-2 shadow-lg">
                    <i class="fa-solid fa-rocket"></i>
                    <span>Publicar no Feed Agora</span>
                </button>
            </div>
        </div>

        <!-- ==========================================
             GAVETA DE COMENTÁRIOS
             ========================================== -->
        <div id="comments-drawer" class="hidden absolute inset-0 z-40 bg-black/60 backdrop-blur-xs flex flex-col justify-end">
            <div class="w-full h-[68%] bg-ckcard rounded-t-3xl border-t border-white/15 flex flex-col shadow-2xl">
                <div class="p-3.5 border-b border-white/10 flex items-center justify-between">
                    <span class="w-8"></span>
                    <h4 id="comments-count-title" class="text-xs font-extrabold">0 comentários</h4>
                    <button onclick="closeCommentsDrawer()" class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center text-gray-300 hover:text-white">
                        <i class="fa-solid fa-xmark text-sm"></i>
                    </button>
                </div>

                <div id="comments-list" class="flex-1 overflow-y-auto p-4 space-y-4">
                    <!-- Comentários via JS -->
                </div>

                <form id="comment-form" class="p-3 border-t border-white/10 bg-ckdark flex items-center gap-2">
                    <img id="comment-my-avatar" src="" alt="" class="w-8 h-8 rounded-full object-cover shrink-0">
                    <input type="text" id="comment-input" placeholder="Adicione um comentário..." class="flex-1 bg-white/5 border border-white/10 rounded-full px-3.5 py-2 text-xs text-white placeholder-gray-500 focus:outline-none focus:border-ckred">
                    <button type="submit" class="px-3.5 py-2 rounded-full bg-ckred text-white text-xs font-bold">
                        Enviar
                    </button>
                </form>
            </div>
        </div>

        <!-- ==========================================
             MODAL EDITAR PERFIL
             ========================================== -->
        <div id="edit-profile-modal" class="hidden absolute inset-0 z-50 bg-ckdark flex flex-col overflow-y-auto">
            <div class="p-4 border-b border-white/10 flex items-center justify-between glass">
                <button onclick="closeEditProfileModal()" class="text-xs font-semibold text-gray-400 hover:text-white">Cancelar</button>
                <h3 class="text-sm font-extrabold">Editar Perfil</h3>
                <button onclick="saveEditedProfile()" class="text-xs font-extrabold text-ckred">Salvar</button>
            </div>

            <div class="p-5 space-y-4">
                <!-- Banner e Avatar -->
                <div class="relative rounded-2xl overflow-hidden border border-white/10 bg-ckcard">
                    <div id="edit-banner-preview" class="h-32 w-full bg-cover bg-center relative">
                        <label for="edit-banner-input" class="absolute top-2.5 right-2.5 glass px-3 py-1.5 rounded-full text-xs font-semibold cursor-pointer flex items-center gap-1.5">
                            <i class="fa-solid fa-image text-ckcyan"></i> Alterar Banner
                        </label>
                        <input type="file" id="edit-banner-input" accept="image/*" class="hidden">
                    </div>
                    <div class="px-4 pb-4 pt-11 relative">
                        <div class="absolute -top-11 left-4">
                            <div class="relative w-22 h-22 rounded-full border-4 border-ckcard overflow-hidden bg-zinc-800">
                                <img id="edit-avatar-preview" src="" alt="" class="w-20 h-20 object-cover">
                            </div>
                            <label for="edit-avatar-input" class="absolute bottom-0 right-0 w-7 h-7 rounded-full bg-ckred flex items-center justify-center text-white text-xs cursor-pointer border-2 border-ckcard">
                                <i class="fa-solid fa-camera"></i>
                            </label>
                            <input type="file" id="edit-avatar-input" accept="image/*" class="hidden">
                        </div>
                        <div class="flex justify-end gap-2">
                            <button type="button" onclick="cyclePresetBanner('edit')" class="text-xs px-2.5 py-1.5 rounded-lg bg-white/5 hover:bg-white/10 text-gray-300">
                                <i class="fa-solid fa-palette mr-1 text-ckred"></i>Banner Preset
                            </button>
                            <button type="button" onclick="cyclePresetAvatar('edit')" class="text-xs px-2.5 py-1.5 rounded-lg bg-white/5 hover:bg-white/10 text-gray-300">
                                <i class="fa-solid fa-shuffle mr-1 text-ckcyan"></i>Avatar Preset
                            </button>
                        </div>
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold text-gray-400 mb-1">Nome</label>
                    <input type="text" id="edit-name" maxlength="28" class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-ckred">
                </div>

                <div>
                    <label class="block text-xs font-bold text-gray-400 mb-1">@Usuário</label>
                    <input type="text" id="edit-handle" maxlength="22" class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-ckred">
                </div>

                <div>
                    <label class="block text-xs font-bold text-gray-400 mb-1">Bio</label>
                    <textarea id="edit-bio" rows="3" maxlength="120" class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-ckred resize-none"></textarea>
                </div>
            </div>
        </div>

        <!-- ==========================================
             LIGHTBOX PARA VISUALIZAR FOTOS DO CHAT EM TELA CHEIA
             ========================================== -->
        <div id="image-lightbox" onclick="this.classList.add('hidden')" class="hidden fixed inset-0 z-[90] bg-black/90 backdrop-blur-md flex items-center justify-center p-4">
            <button class="absolute top-5 right-5 w-10 h-10 rounded-full bg-white/15 text-white flex items-center justify-center text-lg">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <img id="lightbox-img" src="" alt="Visualização" class="max-w-full max-h-[85vh] rounded-2xl shadow-2xl object-contain">
        </div>

    </div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, updateDoc, addDoc, collection, onSnapshot, arrayUnion, arrayRemove, increment } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        /* =========================================================================
           INICIALIZAÇÃO FIREBASE MULTIPLAYER (PESSOAS REAIS, VÍDEOS E CHAT)
           ========================================================================= */
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'cktoks-default-app';
        let db = null;
        let auth = null;
        let firebaseUser = null;
        let cloudEnabled = false;

        async function initCloudSync() {
            try {
                if (typeof __firebase_config === 'undefined' || !__firebase_config) return;
                const firebaseConfig = JSON.parse(__firebase_config);
                const app = initializeApp(firebaseConfig);
                auth = getAuth(app);
                db = getFirestore(app);

                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    const cred = await signInWithCustomToken(auth, __initial_auth_token);
                    firebaseUser = cred.user;
                } else {
                    const cred = await signInAnonymously(auth);
                    firebaseUser = cred.user;
                }

                cloudEnabled = true;
                startRealtimeListeners();
                if (appState.user) {
                    syncMyProfileToCloud();
                    startPresenceHeartbeat();
                }
            } catch (err) {
                console.warn('Modo offline/local ativo:', err);
            }
        }

        // Sincronizar meu perfil na lista pública de todos que entraram no site
        async function syncMyProfileToCloud() {
            if (!cloudEnabled || !firebaseUser || !appState.user) return;
            try {
                const userRef = doc(db, 'artifacts', appId, 'public', 'data', 'cktoks_users', appState.user.id);
                await setDoc(userRef, {
                    id: appState.user.id,
                    name: appState.user.name,
                    handle: appState.user.handle,
                    bio: appState.user.bio,
                    avatar: appState.user.avatar,
                    banner: appState.user.banner,
                    lastSeen: Date.now()
                }, { merge: true });
            } catch (e) {
                console.error('Erro ao sincronizar perfil:', e);
            }
        }

        function startPresenceHeartbeat() {
            setInterval(() => {
                if (cloudEnabled && firebaseUser && appState.user) {
                    syncMyProfileToCloud();
                }
            }, 25000);
        }

        // Ouvintes em tempo real para Usuários Reais, Vídeos e Mensagens
        let cloudUsers = [];
        let cloudVideos = [];
        let activeChatUnsubscribe = null;

        function startRealtimeListeners() {
            if (!cloudEnabled || !firebaseUser) return;

            // 1. Lista de TODAS as pessoas que já entraram no site
            const usersCol = collection(db, 'artifacts', appId, 'public', 'data', 'cktoks_users');
            onSnapshot(usersCol, (snap) => {
                const list = [];
                snap.forEach(d => list.push(d.data()));
                cloudUsers = list;
                if (currentNav === 'discover') renderDiscover();
                if (currentNav === 'inbox') renderInbox();
                if (currentChatPeerId) updateChatRoomHeaderStatus();
            }, (err) => console.error('Erro listener usuários:', err));

            // 2. Feed global de vídeos
            const videosCol = collection(db, 'artifacts', appId, 'public', 'data', 'cktoks_videos');
            onSnapshot(videosCol, (snap) => {
                const list = [];
                snap.forEach(d => list.push({ id: d.id, ...d.data() }));
                list.sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
                cloudVideos = list;
                if (currentNav === 'home') renderFeed();
                if (currentNav === 'profile') renderMyProfile();
            }, (err) => console.error('Erro listener vídeos:', err));
        }

        function getAllVideosCombined() {
            const map = new Map();
            INITIAL_VIDEOS.forEach(v => map.set(v.id, v));
            (appState.videos || []).forEach(v => map.set(v.id, v));
            cloudVideos.forEach(v => map.set(v.id, v));
            return Array.from(map.values()).sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
        }

        function getAllDirectoryUsers() {
            const map = new Map();
            MOCK_USERS.forEach(u => map.set(u.id, { ...u, isMock: true }));
            cloudUsers.forEach(u => {
                if (!appState.user || u.id !== appState.user.id) {
                    const isOnline = (Date.now() - (u.lastSeen || 0)) < 65000;
                    map.set(u.id, {
                        ...u,
                        online: isOnline,
                        followers: u.followers || 'Novo',
                        isReal: true
                    });
                }
            });
            // Ordenar: pessoas reais primeiro, depois online
            return Array.from(map.values()).sort((a, b) => {
                if (a.isReal && !b.isReal) return -1;
                if (!a.isReal && b.isReal) return 1;
                if (a.online && !b.online) return -1;
                if (!a.online && b.online) return 1;
                return (b.lastSeen || 0) - (a.lastSeen || 0);
            });
        }

        function getRoomIdForUsers(uid1, uid2) {
            return [uid1, uid2].sort().join('__');
        }

        /* =========================================================================
           ESTADO GLOBAL E PERSISTÊNCIA COMPLETA NO LOCALSTORAGE
           ========================================================================= */
        const STORAGE_KEY = 'cktoks_app_state_v1';

        const PRESET_AVATARS = [
            'https://api.dicebear.com/7.x/avataaars/svg?seed=Felix&backgroundColor=ffdfbf',
            'https://api.dicebear.com/7.x/avataaars/svg?seed=Luna&backgroundColor=c0aede',
            'https://api.dicebear.com/7.x/avataaars/svg?seed=Kauan&backgroundColor=b6e3f4',
            'https://api.dicebear.com/7.x/avataaars/svg?seed=Maya&backgroundColor=ffd5dc',
            'https://api.dicebear.com/7.x/avataaars/svg?seed=Zeca&backgroundColor=d1d4f9',
            'https://api.dicebear.com/7.x/bottts/svg?seed=CkBot&backgroundColor=ffdfbf'
        ];

        const PRESET_BANNERS = [
            'linear-gradient(135deg, #FE2C55 0%, #6B21A8 50%, #06B6D4 100%)',
            'linear-gradient(135deg, #0F172A 0%, #E11D48 50%, #F59E0B 100%)',
            'linear-gradient(135deg, #111827 0%, #10B981 50%, #3B82F6 100%)',
            'linear-gradient(135deg, #4C1D95 0%, #EC4899 50%, #F43F5E 100%)',
            'linear-gradient(135deg, #1E293B 0%, #0EA5E9 50%, #25F4EE 100%)'
        ];

        const MOCK_USERS = [
            {
                id: 'u_bia',
                name: 'Bia Dance',
                handle: '@biadance',
                avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=BiaDance&backgroundColor=ffd5dc',
                banner: 'linear-gradient(135deg, #EC4899, #8B5CF6)',
                bio: 'Coreografias e trends todos os dias 💃✨',
                online: true,
                followers: '48.2K',
                replies: [
                    'Oi! Que bom te ver por aqui no Cktoks 💖',
                    'Amei seu perfil! Bora gravar uma trend juntos?',
                    'Tô editando um vídeo novo agora mesmo, já já sai no feed! 🔥'
                ]
            },
            {
                id: 'u_kaua',
                name: 'Kauã Beats',
                handle: '@kauabeats',
                avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=KauaBeats&backgroundColor=b6e3f4',
                banner: 'linear-gradient(135deg, #06B6D4, #3B82F6)',
                bio: 'Produtor musical & Phonk BR 🎧🇧🇷',
                online: true,
                followers: '92.5K',
                replies: [
                    'Salve mano! Tamo junto demais 🎧🔥',
                    'Se quiser usar meu beat nos seus vídeos do Cktoks tá liberado!'
                ]
            },
            {
                id: 'u_luma',
                name: 'Luma Tech',
                handle: '@lumatech',
                avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=LumaTech&backgroundColor=c0aede',
                banner: 'linear-gradient(135deg, #6366F1, #14B8A6)',
                bio: 'Dicas de setup, games e tecnologia 🚀',
                online: true,
                followers: '31.9K',
                replies: [
                    'E aí! Curtiu as dicas do último vídeo? 💻',
                    'Valeu pela moral! Sempre bom trocar ideia por aqui.'
                ]
            }
        ];

        const INITIAL_VIDEOS = [
            {
                id: 'vid_1',
                authorId: 'u_kaua',
                authorName: 'Kauã Beats',
                authorHandle: '@kauabeats',
                authorAvatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=KauaBeats&backgroundColor=b6e3f4',
                type: 'canvas',
                theme: 'equalizer',
                overlayText: 'SOM NO MÁXIMO 🎧🔥',
                caption: 'Quando o grave bate na madrugada no Cktoks! #phonk #beats #cktoks #fyp',
                music: 'Phonk Brasileiro 2026 - Kauã Beats',
                likes: 1420,
                reposts: 215,
                comments: [
                    { id: 'c1', user: 'Bia Dance', avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=BiaDance&backgroundColor=ffd5dc', text: 'Esse beat ficou absurdo!! 🔥🔥', time: '2h' }
                ],
                createdAt: 1700000004000
            },
            {
                id: 'vid_2',
                authorId: 'u_bia',
                authorName: 'Bia Dance',
                authorHandle: '@biadance',
                authorAvatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=BiaDance&backgroundColor=ffd5dc',
                type: 'canvas',
                theme: 'neon',
                overlayText: 'NOVA TREND DO CKTOKS ✨',
                caption: 'Quem aí já aprendeu essa vibe? Republicaa se você curtiu! 💃⚡ #dance #trend #viral',
                music: 'Som Original - Bia Dance',
                likes: 3890,
                reposts: 540,
                comments: [],
                createdAt: 1700000003000
            },
            {
                id: 'vid_3',
                authorId: 'u_luma',
                authorName: 'Luma Tech',
                authorHandle: '@lumatech',
                authorAvatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=LumaTech&backgroundColor=c0aede',
                type: 'canvas',
                theme: 'matrix',
                overlayText: 'SETUP CYBERPUNK 2026 💻',
                caption: 'Transformei meu quarto inteiro com iluminação neon! O que acharam? 🚀 #tech #setup #gamer',
                music: 'Synthwave Cyberpunk Drive',
                likes: 945,
                reposts: 112,
                comments: [],
                createdAt: 1700000002000
            }
        ];

        let appState = {
            user: null,
            videos: [],
            likedVideoIds: [],
            repostedVideoIds: [],
            followingUserIds: ['u_bia', 'u_kaua'],
            chats: {
                'u_bia': [
                    { id: 'm0', senderId: 'u_bia', type: 'text', text: 'Oi! Bem-vindo(a) ao Cktoks! ✨ Você pode conversar com pessoas reais, mandar fotos, sites e mensagens de voz!', time: 'Agora' }
                ]
            },
            unreadChats: ['u_bia']
        };

        let currentNav = 'home';
        let currentFeedTab = 'foryou';
        let currentProfileTab = 'videos';
        let activeVideoIdForComments = null;
        let currentChatPeerId = null;
        let currentChatMessages = [];
        let isMuted = false;
        let onbBannerIdx = 0;
        let onbAvatarIdx = 0;
        let onbCustomBanner = null;
        let onbCustomAvatar = null;
        let editBannerValue = '';
        let editAvatarValue = '';

        // Variáveis Criador
        let creatorMode = 'studio';
        let uploadedVideoDataUrl = null;
        let webcamStream = null;
        let mediaRecorder = null;
        let recordedChunks = [];
        let isRecordingWebcam = false;
        let webcamTimerInterval = null;
        let studioAnimFrame = null;

        // Variáveis Áudio/Voz no Chat
        let voiceRecorder = null;
        let voiceChunks = [];
        let voiceStream = null;
        let voiceRecInterval = null;
        let pendingUrlAttachmentType = 'site';

        let audioCtx = null;
        function playPopSound(freq = 520) {
            if (isMuted) return;
            try {
                if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
                osc.frequency.exponentialRampToValueAtTime(freq * 1.5, audioCtx.currentTime + 0.08);
                gain.gain.setValueAtTime(0.08, audioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.09);
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start();
                osc.stop(audioCtx.currentTime + 0.09);
            } catch (e) {}
        }

        /* =========================================================================
           INICIALIZAÇÃO E CARREGAMENTO DO LOCALSTORAGE
           ========================================================================= */
        function loadState() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    appState = { ...appState, ...parsed };
                }
            } catch (e) {
                console.error('Erro ao ler armazenamento local:', e);
            }
            if (!appState.videos || appState.videos.length === 0) {
                appState.videos = [...INITIAL_VIDEOS];
            }
        }

        function saveState() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
            } catch (e) {
                showToast('Aviso: Espaço local limitado para arquivos muito grandes.', 'fa-triangle-exclamation');
            }
        }

        function showToast(msg, icon = 'fa-circle-check') {
            const toast = document.getElementById('toast');
            document.getElementById('toast-msg').textContent = msg;
            document.getElementById('toast-icon').innerHTML = `<i class="fa-solid ${icon}"></i>`;
            toast.classList.remove('opacity-0', '-translate-y-4');
            toast.classList.add('opacity-100', 'translate-y-0');
            clearTimeout(window._toastTimer);
            window._toastTimer = setTimeout(() => {
                toast.classList.add('opacity-0', '-translate-y-4');
                toast.classList.remove('opacity-100', 'translate-y-0');
            }, 2800);
        }

        /* =========================================================================
           ONBOARDING (ENTRADA RÁPIDA SEM CADASTRO)
           ========================================================================= */
        function initOnboarding() {
            const modal = document.getElementById('onboarding-modal');
            modal.classList.remove('hidden');

            document.getElementById('onb-avatar-preview').src = PRESET_AVATARS[0];
            document.getElementById('onb-banner-preview').style.background = PRESET_BANNERS[0];

            document.getElementById('onb-avatar-input').addEventListener('change', (e) => {
                const file = e.target.files[0];
                if (!file) return;
                resizeImageToDataUrl(file, 260, (dataUrl) => {
                    onbCustomAvatar = dataUrl;
                    document.getElementById('onb-avatar-preview').src = dataUrl;
                });
            });

            document.getElementById('onb-banner-input').addEventListener('change', (e) => {
                const file = e.target.files[0];
                if (!file) return;
                resizeImageToDataUrl(file, 640, (dataUrl) => {
                    onbCustomBanner = `url('${dataUrl}')`;
                    const el = document.getElementById('onb-banner-preview');
                    el.style.backgroundImage = `url('${dataUrl}')`;
                });
            });

            document.getElementById('onboarding-form').addEventListener('submit', async (e) => {
                e.preventDefault();
                const name = document.getElementById('onb-name').value.trim() || 'Criador Cktoks';
                let handle = document.getElementById('onb-handle').value.trim().replace(/[^a-zA-Z0-9_.]/g, '');
                if (!handle) {
                    handle = name.toLowerCase().replace(/\s+/g, '') + Math.floor(10 + Math.random() * 89);
                }
                const bio = document.getElementById('onb-bio').value.trim() || 'Explorando e criando no Cktoks ✨';

                appState.user = {
                    id: 'user_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
                    name,
                    handle: '@' + handle.replace(/^@/, ''),
                    bio,
                    avatar: onbCustomAvatar || PRESET_AVATARS[onbAvatarIdx],
                    banner: onbCustomBanner || PRESET_BANNERS[onbBannerIdx]
                };

                saveState();
                await syncMyProfileToCloud();
                startPresenceHeartbeat();
                modal.classList.add('hidden');
                bootApp();
                showToast(`Bem-vindo(a), ${appState.user.name}! Você já está visível para todos.`);
            });
        }

        window.cyclePresetBanner = function(context) {
            onbBannerIdx = (onbBannerIdx + 1) % PRESET_BANNERS.length;
            if (context === 'onb') {
                onbCustomBanner = null;
                const el = document.getElementById('onb-banner-preview');
                el.style.backgroundImage = 'none';
                el.style.background = PRESET_BANNERS[onbBannerIdx];
            } else {
                editBannerValue = PRESET_BANNERS[onbBannerIdx];
                const el = document.getElementById('edit-banner-preview');
                el.style.backgroundImage = 'none';
                el.style.background = editBannerValue;
            }
        };

        window.cyclePresetAvatar = function(context) {
            onbAvatarIdx = (onbAvatarIdx + 1) % PRESET_AVATARS.length;
            if (context === 'onb') {
                onbCustomAvatar = null;
                document.getElementById('onb-avatar-preview').src = PRESET_AVATARS[onbAvatarIdx];
            } else {
                editAvatarValue = PRESET_AVATARS[onbAvatarIdx];
                document.getElementById('edit-avatar-preview').src = editAvatarValue;
            }
        };

        function resizeImageToDataUrl(file, maxWidth, callback) {
            const reader = new FileReader();
            reader.onload = (ev) => {
                const img = new Image();
                img.onload = () => {
                    const canvas = document.createElement('canvas');
                    const scale = Math.min(1, maxWidth / img.width);
                    canvas.width = img.width * scale;
                    canvas.height = img.height * scale;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
                    callback(canvas.toDataURL('image/jpeg', 0.78));
                };
                img.src = ev.target.result;
            };
            reader.readAsDataURL(file);
        }

        /* =========================================================================
           NAVEGAÇÃO ENTRE ABAS
           ========================================================================= */
        window.navigateTo = function(view) {
            currentNav = view;
            ['home', 'discover', 'inbox', 'profile'].forEach(v => {
                document.getElementById(`view-${v}`).classList.add('hidden');
                const navBtn = document.getElementById(`nav-${v}`);
                navBtn.classList.remove('text-white');
                navBtn.classList.add('text-gray-500');
            });

            document.getElementById(`view-${view}`).classList.remove('hidden');
            const activeBtn = document.getElementById(`nav-${view}`);
            activeBtn.classList.remove('text-gray-500');
            activeBtn.classList.add('text-white');

            if (view === 'home') renderFeed();
            if (view === 'discover') renderDiscover();
            if (view === 'inbox') renderInbox();
            if (view === 'profile') renderMyProfile();
        };

        function updateUnreadBadge() {
            const badge = document.getElementById('nav-unread-badge');
            const count = appState.unreadChats ? appState.unreadChats.length : 0;
            if (count > 0) {
                badge.textContent = count;
                badge.classList.remove('hidden');
            } else {
                badge.classList.add('hidden');
            }
        }

        /* =========================================================================
           FEED VERTICAL ESTILO TIKTOK
           ========================================================================= */
        let feedCanvasAnimations = [];

        window.switchFeedTab = function(tab) {
            currentFeedTab = tab;
            ['following', 'foryou', 'reposted'].forEach(t => {
                const btn = document.getElementById(`tab-feed-${t}`);
                btn.className = 'text-sm font-bold text-white/60 hover:text-white transition relative py-1';
                const bar = btn.querySelector('span');
                if (bar) bar.remove();
            });
            const active = document.getElementById(`tab-feed-${tab}`);
            active.className = 'text-sm font-extrabold text-white transition relative py-1';
            active.innerHTML += `<span class="absolute bottom-0 left-1/2 -translate-x-1/2 w-6 h-0.5 bg-ckred rounded-full"></span>`;
            renderFeed();
        };

        window.toggleMuteAll = function() {
            isMuted = !isMuted;
            const icon = document.querySelector('#btn-global-mute i');
            icon.className = isMuted ? 'fa-solid fa-volume-xmark text-ckred' : 'fa-solid fa-volume-high';
            document.querySelectorAll('.feed-real-video').forEach(v => v.muted = isMuted);
            showToast(isMuted ? 'Som desativado' : 'Som ativado', isMuted ? 'fa-volume-xmark' : 'fa-volume-high');
        };

        function renderFeed() {
            feedCanvasAnimations.forEach(id => cancelAnimationFrame(id));
            feedCanvasAnimations = [];

            const container = document.getElementById('feed-container');
            let list = getAllVideosCombined();

            if (currentFeedTab === 'following') {
                list = list.filter(v => appState.followingUserIds.includes(v.authorId) || v.authorId === appState.user.id);
            } else if (currentFeedTab === 'reposted') {
                list = list.filter(v => appState.repostedVideoIds.includes(v.id));
            }

            if (list.length === 0) {
                container.innerHTML = `
                    <div class="w-full h-full flex flex-col items-center justify-center p-8 text-center">
                        <div class="w-16 h-16 rounded-full bg-white/5 flex items-center justify-center text-2xl text-gray-400 mb-3">
                            <i class="fa-solid fa-film"></i>
                        </div>
                        <h3 class="text-base font-bold">Nenhum vídeo nesta aba</h3>
                        <p class="text-xs text-gray-400 mt-1 max-w-xs">
                            ${currentFeedTab === 'reposted' ? 'Toque em Republicar nos vídeos do feed para compartilhá-los aqui!' : 'Siga criadores ou explore o feed Para Você.'}
                        </p>
                        <button onclick="switchFeedTab('foryou')" class="mt-4 px-5 py-2.5 rounded-full ck-btn-primary text-xs font-bold">
                            Ir para Para Você
                        </button>
                    </div>
                `;
                return;
            }

            container.innerHTML = list.map((video, idx) => {
                const isLiked = appState.likedVideoIds.includes(video.id);
                const isReposted = appState.repostedVideoIds.includes(video.id);
                const isFollowing = appState.followingUserIds.includes(video.authorId);
                const isMine = video.authorId === appState.user.id;
                const commentsCount = (video.comments || []).length;

                return `
                <div class="video-slide bg-black flex items-center justify-center overflow-hidden" data-video-id="${video.id}" ondblclick="handleDoubleTapLike('${video.id}', event)">
                    ${video.type === 'video' && video.videoUrl
                        ? `<video src="${video.videoUrl}" class="feed-real-video w-full h-full object-cover" loop playsinline ${idx === 0 ? 'autoplay' : ''} ${isMuted ? 'muted' : ''} onclick="togglePlayPauseVideo(this)"></video>`
                        : `<canvas id="feed-canvas-${video.id}" class="w-full h-full object-cover"></canvas>`
                    }

                    <div class="absolute inset-x-0 bottom-0 h-64 bg-gradient-to-t from-black/90 via-black/40 to-transparent pointer-events-none"></div>

                    ${isReposted ? `
                        <div class="absolute top-16 left-4 z-10 glass px-3 py-1 rounded-full flex items-center gap-1.5 text-[11px] font-bold text-amber-300 border border-amber-400/30">
                            <i class="fa-solid fa-repeat"></i> Você republicou
                        </div>
                    ` : ''}

                    <div class="absolute right-3 bottom-6 z-20 flex flex-col items-center gap-5">
                        <div class="relative mb-1">
                            <img src="${video.authorAvatar}" alt="${video.authorName}" onclick="viewUserProfileModal('${video.authorId}')" class="w-12 h-12 rounded-full object-cover border-2 border-white shadow-lg cursor-pointer">
                            ${!isMine && !isFollowing ? `
                                <button onclick="toggleFollowUser('${video.authorId}')" class="absolute -bottom-2 left-1/2 -translate-x-1/2 w-5 h-5 rounded-full bg-ckred text-white flex items-center justify-center text-[10px] shadow-md border border-black">
                                    <i class="fa-solid fa-plus"></i>
                                </button>
                            ` : ''}
                        </div>

                        <button onclick="toggleLikeVideo('${video.id}')" class="flex flex-col items-center gap-1">
                            <div class="w-11 h-11 rounded-full glass-light flex items-center justify-center transition transform active:scale-125">
                                <i class="fa-solid fa-heart text-xl ${isLiked ? 'text-ckred' : 'text-white'}"></i>
                            </div>
                            <span class="text-[11px] font-bold text-shadow">${formatCount(video.likes)}</span>
                        </button>

                        <button onclick="openCommentsDrawer('${video.id}')" class="flex flex-col items-center gap-1">
                            <div class="w-11 h-11 rounded-full glass-light flex items-center justify-center transition transform active:scale-110">
                                <i class="fa-solid fa-comment-dots text-xl text-white"></i>
                            </div>
                            <span class="text-[11px] font-bold text-shadow">${formatCount(commentsCount)}</span>
                        </button>

                        <button onclick="toggleRepostVideo('${video.id}')" class="flex flex-col items-center gap-1">
                            <div class="w-11 h-11 rounded-full ${isReposted ? 'bg-amber-500/30 border border-amber-400' : 'glass-light'} flex items-center justify-center transition transform active:scale-110">
                                <i class="fa-solid fa-repeat text-lg ${isReposted ? 'text-amber-300' : 'text-white'}"></i>
                            </div>
                            <span class="text-[11px] font-bold text-shadow">${isReposted ? 'Republicado' : formatCount(video.reposts || 0)}</span>
                        </button>

                        <button onclick="shareVideoAction('${video.id}')" class="flex flex-col items-center gap-1">
                            <div class="w-11 h-11 rounded-full glass-light flex items-center justify-center transition transform active:scale-110">
                                <i class="fa-solid fa-share text-lg text-white"></i>
                            </div>
                            <span class="text-[11px] font-bold text-shadow">Enviar</span>
                        </button>

                        <div class="w-11 h-11 rounded-full bg-zinc-900 border-[6px] border-zinc-800 flex items-center justify-center animate-spin-slow shadow-lg overflow-hidden">
                            <img src="${video.authorAvatar}" alt="" class="w-6 h-6 rounded-full object-cover">
                        </div>
                    </div>

                    <div class="absolute left-4 right-20 bottom-6 z-20 space-y-2 pointer-events-none">
                        <div class="flex items-center gap-2 pointer-events-auto">
                            <span onclick="viewUserProfileModal('${video.authorId}')" class="font-extrabold text-sm text-white text-shadow cursor-pointer hover:underline">${video.authorHandle}</span>
                            ${isMine ? '<span class="text-[10px] px-2 py-0.5 rounded-md bg-white/15 font-semibold">Você</span>' : ''}
                        </div>
                        <p class="text-xs text-gray-100 leading-snug text-shadow line-clamp-3">${escapeHtml(video.caption)}</p>
                        <div class="flex items-center gap-2 text-xs text-white/90 pt-1">
                            <i class="fa-solid fa-music text-[11px] text-ckcyan"></i>
                            <div class="overflow-hidden w-48">
                                <p class="text-[11px] font-medium whitespace-nowrap">${escapeHtml(video.music || 'Som Original - Cktoks')}</p>
                            </div>
                        </div>
                    </div>
                </div>
                `;
            }).join('');

            list.forEach(video => {
                if (video.type !== 'video') {
                    const canvas = document.getElementById(`feed-canvas-${video.id}`);
                    if (canvas) startThemeCanvasAnimation(canvas, video.theme || 'neon', video.overlayText || video.caption);
                }
            });

            setupFeedScrollObserver();
        }

        function setupFeedScrollObserver() {
            const slides = document.querySelectorAll('.video-slide');
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    const vid = entry.target.querySelector('video');
                    if (vid) {
                        if (entry.isIntersecting) {
                            vid.play().catch(() => {});
                        } else {
                            vid.pause();
                        }
                    }
                });
            }, { threshold: 0.65 });
            slides.forEach(s => observer.observe(s));
        }

        window.togglePlayPauseVideo = function(videoEl) {
            if (videoEl.paused) videoEl.play();
            else videoEl.pause();
        };

        window.handleDoubleTapLike = function(videoId, event) {
            const heart = document.createElement('div');
            heart.innerHTML = '<i class="fa-solid fa-heart text-ckred text-7xl drop-shadow-2xl"></i>';
            heart.className = 'fixed z-40 pointer-events-none animate-heart-pop';
            heart.style.left = `${event.clientX - 36}px`;
            heart.style.top = `${event.clientY - 36}px`;
            document.body.appendChild(heart);
            setTimeout(() => heart.remove(), 700);

            if (!appState.likedVideoIds.includes(videoId)) {
                toggleLikeVideo(videoId);
            } else {
                playPopSound(660);
            }
        };

        window.toggleLikeVideo = async function(videoId) {
            const allVids = getAllVideosCombined();
            const video = allVids.find(v => v.id === videoId);
            if (!video) return;

            const idx = appState.likedVideoIds.indexOf(videoId);
            const adding = idx === -1;

            if (adding) {
                appState.likedVideoIds.push(videoId);
                video.likes = (video.likes || 0) + 1;
                playPopSound(640);
            } else {
                appState.likedVideoIds.splice(idx, 1);
                video.likes = Math.max(0, (video.likes || 1) - 1);
            }

            const localVid = appState.videos.find(v => v.id === videoId);
            if (localVid) localVid.likes = video.likes;

            saveState();
            renderFeed();

            if (cloudEnabled && firebaseUser && video.isCloud) {
                try {
                    const vRef = doc(db, 'artifacts', appId, 'public', 'data', 'cktoks_videos', videoId);
                    await updateDoc(vRef, { likes: increment(adding ? 1 : -1) });
                } catch (e) {}
            }
        };

        window.toggleRepostVideo = async function(videoId) {
            const allVids = getAllVideosCombined();
            const video = allVids.find(v => v.id === videoId);
            if (!video) return;

            const idx = appState.repostedVideoIds.indexOf(videoId);
            const adding = idx === -1;

            if (adding) {
                appState.repostedVideoIds.push(videoId);
                video.reposts = (video.reposts || 0) + 1;
                playPopSound(750);
                showToast('Vídeo republicado no seu perfil!', 'fa-repeat');
            } else {
                appState.repostedVideoIds.splice(idx, 1);
                video.reposts = Math.max(0, (video.reposts || 1) - 1);
                showToast('Republicação removida', 'fa-repeat');
            }

            const localVid = appState.videos.find(v => v.id === videoId);
            if (localVid) localVid.reposts = video.reposts;

            saveState();
            renderFeed();

            if (cloudEnabled && firebaseUser && video.isCloud) {
                try {
                    const vRef = doc(db, 'artifacts', appId, 'public', 'data', 'cktoks_videos', videoId);
                    await updateDoc(vRef, { reposts: increment(adding ? 1 : -1) });
                } catch (e) {}
            }
        };

        window.toggleFollowUser = function(userId) {
            const idx = appState.followingUserIds.indexOf(userId);
            if (idx === -1) {
                appState.followingUserIds.push(userId);
                playPopSound(580);
                showToast('Você começou a seguir!', 'fa-user-plus');
            } else {
                appState.followingUserIds.splice(idx, 1);
                showToast('Deixou de seguir', 'fa-user-minus');
            }
            saveState();
            if (currentNav === 'home') renderFeed();
            if (currentNav === 'discover') renderDiscover();
            if (currentChatPeerId === userId) updateChatRoomHeaderStatus();
        };

        window.shareVideoAction = function(videoId) {
            const dummyInput = document.createElement('input');
            dummyInput.value = `https://cktoks.app/v/${videoId}`;
            document.body.appendChild(dummyInput);
            dummyInput.select();
            document.execCommand('copy');
            document.body.removeChild(dummyInput);
            showToast('Link do vídeo copiado!', 'fa-link');
        };

        /* =========================================================================
           MOTOR DE ANIMAÇÃO VISUAL PARA VÍDEOS DO ESTÚDIO & DEMO
           ========================================================================= */
        function startThemeCanvasAnimation(canvas, theme, overlayText, isPreview = false) {
            const ctx = canvas.getContext('2d');
            let t = Math.random() * 100;

            const particles = Array.from({ length: 28 }, () => ({
                x: Math.random(),
                y: Math.random(),
                r: 2 + Math.random() * 6,
                speed: 0.002 + Math.random() * 0.006,
                hue: Math.random() * 360
            }));

            function renderFrame() {
                if (!document.body.contains(canvas)) return;
                const w = canvas.width = canvas.offsetWidth || 360;
                const h = canvas.height = canvas.offsetHeight || 640;
                t += 0.03;

                const grad = ctx.createLinearGradient(0, 0, w, h);
                if (theme === 'neon') {
                    grad.addColorStop(0, '#090912');
                    grad.addColorStop(0.5, '#1E092B');
                    grad.addColorStop(1, '#071D26');
                } else if (theme === 'sunset') {
                    grad.addColorStop(0, '#1A0B2E');
                    grad.addColorStop(0.5, '#9D174D');
                    grad.addColorStop(1, '#F59E0B');
                } else if (theme === 'matrix') {
                    grad.addColorStop(0, '#020B08');
                    grad.addColorStop(1, '#06281E');
                } else if (theme === 'hearts') {
                    grad.addColorStop(0, '#1F0714');
                    grad.addColorStop(1, '#4C0519');
                } else {
                    grad.addColorStop(0, '#09090B');
                    grad.addColorStop(0.5, '#270918');
                    grad.addColorStop(1, '#09090B');
                }
                ctx.fillStyle = grad;
                ctx.fillRect(0, 0, w, h);

                if (theme === 'equalizer') {
                    const bars = 22;
                    const barW = (w - 40) / bars;
                    for (let i = 0; i < bars; i++) {
                        const val = Math.abs(Math.sin(t * 2.2 + i * 0.45)) * (h * 0.34) + 20;
                        ctx.fillStyle = i % 2 === 0 ? '#FE2C55' : '#25F4EE';
                        ctx.beginPath();
                        ctx.roundRect(20 + i * barW + 2, h * 0.52 - val / 2, barW - 4, val, 6);
                        ctx.fill();
                    }
                } else {
                    const pulse = 75 + Math.sin(t * 2) * 18;
                    ctx.beginPath();
                    ctx.arc(w / 2, h * 0.43, pulse, 0, Math.PI * 2);
                    ctx.strokeStyle = theme === 'matrix' ? 'rgba(16,185,129,0.45)' : 'rgba(254,44,85,0.45)';
                    ctx.lineWidth = 4;
                    ctx.stroke();

                    ctx.beginPath();
                    ctx.arc(w / 2, h * 0.43, pulse * 0.72, 0, Math.PI * 2);
                    ctx.strokeStyle = 'rgba(37,244,238,0.45)';
                    ctx.lineWidth = 3;
                    ctx.stroke();
                }

                particles.forEach(p => {
                    p.y -= p.speed;
                    if (p.y < -0.05) p.y = 1.05;
                    const px = p.x * w + Math.sin(t + p.y * 10) * 12;
                    const py = p.y * h;

                    if (theme === 'hearts') {
                        ctx.font = `${Math.floor(p.r * 4)}px sans-serif`;
                        ctx.fillText('❤️', px, py);
                    } else if (theme === 'matrix') {
                        ctx.fillStyle = '#10B981';
                        ctx.font = 'bold 14px monospace';
                        ctx.fillText(Math.random() > 0.5 ? '1' : '0', px, py);
                    } else {
                        ctx.beginPath();
                        ctx.arc(px, py, p.r, 0, Math.PI * 2);
                        ctx.fillStyle = p.hue > 180 ? 'rgba(37,244,238,0.6)' : 'rgba(254,44,85,0.6)';
                        ctx.fill();
                    }
                });

                if (overlayText) {
                    ctx.save();
                    ctx.textAlign = 'center';
                    ctx.font = '900 22px Inter, sans-serif';
                    const textY = h * 0.44 + Math.sin(t * 1.5) * 6;
                    ctx.fillStyle = 'rgba(0,0,0,0.65)';
                    ctx.fillText(overlayText.slice(0, 32), w / 2 + 2, textY + 2);
                    ctx.fillStyle = '#FFFFFF';
                    ctx.fillText(overlayText.slice(0, 32), w / 2, textY);
                    ctx.restore();
                }

                const animId = requestAnimationFrame(renderFrame);
                if (isPreview) studioAnimFrame = animId;
                else feedCanvasAnimations.push(animId);
            }

            renderFrame();
        }

        /* =========================================================================
           COMENTÁRIOS SINCRONIZADOS
           ========================================================================= */
        window.openCommentsDrawer = function(videoId) {
            activeVideoIdForComments = videoId;
            const video = getAllVideosCombined().find(v => v.id === videoId);
            if (!video) return;

            document.getElementById('comment-my-avatar').src = appState.user.avatar;
            document.getElementById('comments-drawer').classList.remove('hidden');
            renderCommentsList(video);
        };

        window.closeCommentsDrawer = function() {
            document.getElementById('comments-drawer').classList.add('hidden');
            activeVideoIdForComments = null;
        };

        function renderCommentsList(video) {
            const comments = video.comments || [];
            document.getElementById('comments-count-title').textContent = `${comments.length} comentário${comments.length === 1 ? '' : 's'}`;
            const listEl = document.getElementById('comments-list');

            if (comments.length === 0) {
                listEl.innerHTML = `<div class="text-center py-10 text-xs text-gray-500">Nenhum comentário ainda. Seja o primeiro a comentar! 💬</div>`;
                return;
            }

            listEl.innerHTML = comments.map(c => `
                <div class="flex items-start gap-3">
                    <img src="${c.avatar}" alt="${c.user}" class="w-8 h-8 rounded-full object-cover shrink-0 border border-white/10">
                    <div class="flex-1 bg-white/[0.04] rounded-2xl px-3.5 py-2 border border-white/5">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-bold text-gray-200">${escapeHtml(c.user)}</span>
                            <span class="text-[10px] text-gray-500">${c.time || 'Agora'}</span>
                        </div>
                        <p class="text-xs text-gray-300 mt-1 leading-relaxed">${escapeHtml(c.text)}</p>
                    </div>
                </div>
            `).join('');
        }

        document.getElementById('comment-form').addEventListener('submit', async (e) => {
            e.preventDefault();
            const input = document.getElementById('comment-input');
            const text = input.value.trim();
            if (!text || !activeVideoIdForComments) return;

            const allVids = getAllVideosCombined();
            const video = allVids.find(v => v.id === activeVideoIdForComments);
            if (!video) return;

            const newComment = {
                id: 'c_' + Date.now(),
                user: appState.user.name,
                avatar: appState.user.avatar,
                text,
                time: 'Agora'
            };

            if (!video.comments) video.comments = [];
            video.comments.push(newComment);

            const localVid = appState.videos.find(v => v.id === video.id);
            if (localVid) {
                if (!localVid.comments) localVid.comments = [];
                localVid.comments.push(newComment);
            }

            input.value = '';
            saveState();
            playPopSound(600);
            renderCommentsList(video);
            renderFeed();

            if (cloudEnabled && firebaseUser && video.isCloud) {
                try {
                    const vRef = doc(db, 'artifacts', appId, 'public', 'data', 'cktoks_videos', video.id);
                    await updateDoc(vRef, { comments: arrayUnion(newComment) });
                } catch (e) {}
            }
        });

        /* =========================================================================
           CRIADOR DE VÍDEOS
           ========================================================================= */
        window.openCreatorModal = function() {
            document.getElementById('creator-modal').classList.remove('hidden');
            setCreatorMode('studio');
        };

        window.closeCreatorModal = function() {
            stopWebcam();
            if (studioAnimFrame) cancelAnimationFrame(studioAnimFrame);
            document.getElementById('creator-modal').classList.add('hidden');
        };

        window.setCreatorMode = function(mode) {
            creatorMode = mode;
            ['studio', 'upload', 'webcam'].forEach(m => {
                const btn = document.getElementById(`cmode-${m}`);
                btn.className = m === mode
                    ? 'py-2 rounded-lg bg-ckred text-white transition'
                    : 'py-2 rounded-lg text-gray-400 hover:text-white transition';
            });

            const studioCanvas = document.getElementById('studio-preview-canvas');
            const uploadVid = document.getElementById('upload-preview-video');
            const webcamVid = document.getElementById('webcam-preview-video');
            const studioOpts = document.getElementById('studio-options');
            const uploadOpts = document.getElementById('upload-options');
            const webcamCtrls = document.getElementById('webcam-controls');

            studioCanvas.classList.add('hidden');
            uploadVid.classList.add('hidden');
            webcamVid.classList.add('hidden');
            studioOpts.classList.add('hidden');
            uploadOpts.classList.add('hidden');
            webcamCtrls.classList.add('hidden');
            stopWebcam();

            if (mode === 'studio') {
                studioCanvas.classList.remove('hidden');
                studioOpts.classList.remove('hidden');
                updateStudioPreview();
            } else if (mode === 'upload') {
                uploadVid.classList.remove('hidden');
                uploadOpts.classList.remove('hidden');
            } else if (mode === 'webcam') {
                webcamVid.classList.remove('hidden');
                webcamCtrls.classList.remove('hidden');
                startWebcam();
            }
        };

        window.updateStudioPreview = function() {
            if (studioAnimFrame) cancelAnimationFrame(studioAnimFrame);
            const canvas = document.getElementById('studio-preview-canvas');
            const theme = document.getElementById('studio-theme-select').value;
            const text = document.getElementById('studio-text-input').value;
            startThemeCanvasAnimation(canvas, theme, text, true);
        };

        document.getElementById('video-file-input').addEventListener('change', (e) => {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (ev) => {
                uploadedVideoDataUrl = ev.target.result;
                const vid = document.getElementById('upload-preview-video');
                vid.src = uploadedVideoDataUrl;
                vid.play().catch(() => {});
                showToast('Vídeo carregado! Adicione uma legenda e publique.');
            };
            reader.readAsDataURL(file);
        });

        async function startWebcam() {
            try {
                webcamStream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: 'user' }, audio: true });
                const vid = document.getElementById('webcam-preview-video');
                vid.srcObject = webcamStream;
            } catch (err) {
                showToast('Permissão de câmera negada ou indisponível.', 'fa-video-slash');
            }
        }

        function stopWebcam() {
            if (webcamStream) {
                webcamStream.getTracks().forEach(t => t.stop());
                webcamStream = null;
            }
            clearInterval(webcamTimerInterval);
            isRecordingWebcam = false;
            document.getElementById('webcam-timer').classList.add('hidden');
        }

        window.toggleWebcamRecording = function() {
            if (!webcamStream) {
                showToast('Permita acesso à câmera primeiro.', 'fa-camera');
                return;
            }
            const dot = document.getElementById('record-dot');
            const timerEl = document.getElementById('webcam-timer');

            if (!isRecordingWebcam) {
                recordedChunks = [];
                mediaRecorder = new MediaRecorder(webcamStream);
                mediaRecorder.ondataavailable = e => { if (e.data.size > 0) recordedChunks.push(e.data); };
                mediaRecorder.onstop = () => {
                    const blob = new Blob(recordedChunks, { type: 'video/webm' });
                    const reader = new FileReader();
                    reader.onload = ev => {
                        uploadedVideoDataUrl = ev.target.result;
                        showToast('Gravação pronta! Clique em Publicar.');
                    };
                    reader.readAsDataURL(blob);
                };
                mediaRecorder.start();
                isRecordingWebcam = true;
                dot.className = 'w-4 h-4 rounded-sm bg-white';
                timerEl.classList.remove('hidden');
                let sec = 0;
                timerEl.textContent = '00:00';
                webcamTimerInterval = setInterval(() => {
                    sec++;
                    timerEl.textContent = `00:${sec < 10 ? '0' + sec : sec}`;
                    if (sec >= 15) toggleWebcamRecording();
                }, 1000);
            } else {
                mediaRecorder.stop();
                isRecordingWebcam = false;
                dot.className = 'w-5 h-5 rounded-full bg-white';
                clearInterval(webcamTimerInterval);
                timerEl.classList.add('hidden');
            }
        };

        window.publishVideo = async function() {
            const caption = document.getElementById('post-caption-input').value.trim() || 'Novo vídeo no Cktoks! 🔥 #cktoks #fyp';
            const vidId = 'vid_' + Date.now();

            let newVideo = {
                id: vidId,
                authorId: appState.user.id,
                authorName: appState.user.name,
                authorHandle: appState.user.handle,
                authorAvatar: appState.user.avatar,
                caption,
                likes: 1,
                reposts: 0,
                comments: [],
                createdAt: Date.now(),
                isCloud: true
            };

            if (creatorMode === 'studio') {
                newVideo.type = 'canvas';
                newVideo.theme = document.getElementById('studio-theme-select').value;
                newVideo.overlayText = document.getElementById('studio-text-input').value.trim() || 'CKTOKS VIBES';
                newVideo.music = document.getElementById('studio-music-select').value;
            } else {
                if (!uploadedVideoDataUrl) {
                    showToast('Selecione ou grave um vídeo antes de publicar!', 'fa-circle-exclamation');
                    return;
                }
                newVideo.type = 'video';
                newVideo.videoUrl = uploadedVideoDataUrl;
                newVideo.music = `Som Original - ${appState.user.name}`;
            }

            appState.videos.unshift(newVideo);
            appState.likedVideoIds.push(newVideo.id);
            saveState();

            if (cloudEnabled && firebaseUser && newVideo.type === 'canvas') {
                try {
                    await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'cktoks_videos', vidId), newVideo);
                } catch (e) {}
            }

            uploadedVideoDataUrl = null;
            document.getElementById('post-caption-input').value = '';
            closeCreatorModal();
            navigateTo('home');
            switchFeedTab('foryou');
            playPopSound(780);
            showToast('Seu vídeo foi publicado no Cktoks! 🚀');
        };

        /* =========================================================================
           ABA DESCOBRIR / TODAS AS PESSOAS QUE ENTRARAM NO SITE
           ========================================================================= */
        window.renderDiscover = function() {
            const query = (document.getElementById('discover-search').value || '').toLowerCase();
            const allUsers = getAllDirectoryUsers();
            const filtered = allUsers.filter(u =>
                u.name.toLowerCase().includes(query) ||
                u.handle.toLowerCase().includes(query) ||
                (u.bio || '').toLowerCase().includes(query)
            );

            const onlineCount = allUsers.filter(u => u.online).length;
            document.getElementById('online-count-badge').textContent = `${onlineCount} online • ${allUsers.length} total`;

            document.getElementById('online-users-row').innerHTML = allUsers.map(u => `
                <div onclick="openChatWithUser('${u.id}')" class="flex flex-col items-center gap-1.5 shrink-0 w-20 cursor-pointer group">
                    <div class="relative">
                        <div class="w-15 h-15 rounded-full p-[2px] ${u.online ? 'ck-gradient' : 'bg-white/20'}">
                            <img src="${u.avatar}" alt="${u.name}" class="w-14 h-14 rounded-full object-cover border-2 border-ckdark">
                        </div>
                        <span class="absolute bottom-0.5 right-0.5 w-3.5 h-3.5 rounded-full ${u.online ? 'bg-emerald-400' : 'bg-gray-500'} border-2 border-ckdark"></span>
                    </div>
                    <span class="text-[11px] font-bold text-gray-200 truncate w-full text-center group-hover:text-ckred">${escapeHtml(u.name.split(' ')[0])}</span>
                </div>
            `).join('');

            document.getElementById('creators-list').innerHTML = filtered.map(u => {
                const isFollowing = appState.followingUserIds.includes(u.id);
                return `
                <div class="rounded-2xl bg-white/[0.03] border border-white/10 overflow-hidden">
                    <div class="h-12 w-full bg-cover bg-center opacity-75" style="${u.banner && u.banner.startsWith('url(') ? `background-image:${u.banner}` : `background:${u.banner || PRESET_BANNERS[0]}`}"></div>
                    <div class="p-3.5 -mt-6 flex items-end justify-between gap-3">
                        <div onclick="viewUserProfileModal('${u.id}')" class="flex items-end gap-3 flex-1 min-w-0 cursor-pointer">
                            <div class="relative shrink-0">
                                <img src="${u.avatar}" alt="${u.name}" class="w-13 h-13 w-12 h-12 rounded-full object-cover border-2 border-ckdark bg-zinc-800">
                                <span class="absolute bottom-0 right-0 w-3 h-3 rounded-full ${u.online ? 'bg-emerald-400' : 'bg-gray-500'} border-2 border-ckdark"></span>
                            </div>
                            <div class="min-w-0 pt-5">
                                <div class="flex items-center gap-1.5">
                                    <h4 class="text-sm font-bold truncate">${escapeHtml(u.name)}</h4>
                                    ${u.isReal ? '<span class="text-[9px] px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300 font-bold">REAL</span>' : ''}
                                </div>
                                <p class="text-[11px] text-gray-400 truncate">${escapeHtml(u.handle)} • ${u.online ? 'Online agora' : 'Offline'}</p>
                                <p class="text-[11px] text-gray-300 truncate mt-0.5">${escapeHtml(u.bio || '')}</p>
                            </div>
                        </div>
                        <div class="flex items-center gap-1.5 shrink-0">
                            <button onclick="openChatWithUser('${u.id}')" class="w-9 h-9 rounded-xl bg-white/10 hover:bg-white/15 flex items-center justify-center text-ckcyan text-xs" title="Conversar">
                                <i class="fa-solid fa-paper-plane"></i>
                            </button>
                            <button onclick="toggleFollowUser('${u.id}')" class="px-3.5 py-2 rounded-xl text-xs font-bold transition ${isFollowing ? 'bg-white/10 text-gray-300' : 'ck-btn-primary text-white'}">
                                ${isFollowing ? 'Seguindo' : 'Seguir'}
                            </button>
                        </div>
                    </div>
                </div>
                `;
            }).join('');
        };

        /* =========================================================================
           CHAT EM TEMPO REAL COM PESSOAS REAIS, FOTOS, SITES, VÍDEOS E VOZ
           ========================================================================= */
        window.renderInbox = function() {
            if (activeChatUnsubscribe) {
                activeChatUnsubscribe();
                activeChatUnsubscribe = null;
            }
            document.getElementById('inbox-list-view').classList.remove('hidden');
            document.getElementById('chat-room-view').classList.add('hidden');
            currentChatPeerId = null;

            const query = (document.getElementById('chat-directory-search')?.value || '').toLowerCase();
            const allUsers = getAllDirectoryUsers().filter(u =>
                u.name.toLowerCase().includes(query) ||
                u.handle.toLowerCase().includes(query)
            );

            document.getElementById('inbox-total-users').textContent = allUsers.length;

            // Carrossel de todos os usuários que entraram no site
            document.getElementById('chat-online-strip').innerHTML = allUsers.map(u => `
                <button onclick="openChatWithUser('${u.id}')" class="flex flex-col items-center gap-1 shrink-0 w-16 group">
                    <div class="relative">
                        <img src="${u.avatar}" alt="${u.name}" class="w-12 h-12 rounded-full object-cover border ${u.online ? 'border-emerald-400' : 'border-white/20'}">
                        <span class="absolute bottom-0 right-0 w-3 h-3 rounded-full ${u.online ? 'bg-emerald-400' : 'bg-gray-500'} border-2 border-ckdark"></span>
                    </div>
                    <span class="text-[10px] font-semibold text-gray-300 group-hover:text-white truncate w-full">${escapeHtml(u.name.split(' ')[0])}</span>
                </button>
            `).join('');

            // Lista completa de pessoas para conversar e seguir
            document.getElementById('chat-threads-list').innerHTML = allUsers.map(u => {
                const msgs = appState.chats[u.id] || [];
                const lastMsg = msgs.length > 0 ? msgs[msgs.length - 1] : null;
                const isUnread = appState.unreadChats.includes(u.id);
                const isFollowing = appState.followingUserIds.includes(u.id);

                let previewText = 'Toque para conversar agora 👋';
                if (lastMsg) {
                    const prefix = lastMsg.senderId === appState.user.id ? 'Você: ' : '';
                    if (lastMsg.type === 'voice') previewText = prefix + '🎤 Mensagem de voz';
                    else if (lastMsg.type === 'image') previewText = prefix + '📷 Foto enviada';
                    else if (lastMsg.type === 'video') previewText = prefix + '🎬 Vídeo / GIF';
                    else if (lastMsg.type === 'site') previewText = prefix + '🌐 ' + (lastMsg.url || lastMsg.text);
                    else previewText = prefix + lastMsg.text;
                }

                return `
                <div class="p-3.5 flex items-center gap-3 hover:bg-white/[0.04] transition">
                    <div onclick="openChatWithUser('${u.id}')" class="relative shrink-0 cursor-pointer">
                        <img src="${u.avatar}" alt="${u.name}" class="w-12 h-12 rounded-full object-cover">
                        <span class="absolute bottom-0 right-0 w-3 h-3 rounded-full ${u.online ? 'bg-emerald-400' : 'bg-gray-500'} border-2 border-ckdark"></span>
                    </div>
                    <div onclick="openChatWithUser('${u.id}')" class="flex-1 min-w-0 cursor-pointer">
                        <div class="flex items-center gap-1.5">
                            <h4 class="text-sm font-bold text-white truncate">${escapeHtml(u.name)}</h4>
                            ${u.isReal ? '<span class="text-[9px] px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300 font-bold">REAL</span>' : ''}
                            <span class="text-[10px] text-gray-500 ml-auto">${lastMsg ? lastMsg.time : (u.online ? 'Online' : 'Offline')}</span>
                        </div>
                        <p class="text-xs ${isUnread ? 'text-white font-bold' : 'text-gray-400'} truncate mt-0.5">
                            ${escapeHtml(previewText)}
                        </p>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                        <button onclick="toggleFollowUser('${u.id}'); renderInbox();" class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold transition ${isFollowing ? 'bg-white/10 text-gray-300' : 'bg-ckred text-white'}">
                            ${isFollowing ? 'Seguindo' : 'Seguir'}
                        </button>
                        ${isUnread ? `<span class="w-2.5 h-2.5 rounded-full bg-ckred"></span>` : ''}
                    </div>
                </div>
                `;
            }).join('');
        };

        function updateChatRoomHeaderStatus() {
            if (!currentChatPeerId) return;
            const peer = getAllDirectoryUsers().find(u => u.id === currentChatPeerId);
            if (!peer) return;

            document.getElementById('chat-peer-avatar').src = peer.avatar;
            document.getElementById('chat-peer-name').textContent = peer.name;

            const dot = document.getElementById('chat-peer-status-dot');
            const statusText = document.getElementById('chat-peer-status');
            if (peer.online) {
                dot.className = 'absolute bottom-0 right-0 w-3 h-3 rounded-full bg-emerald-400 border-2 border-ckdark';
                statusText.textContent = peer.isReal ? 'Online agora • Pessoa Real' : 'Online agora';
                statusText.className = 'text-[11px] text-emerald-400 font-medium truncate';
            } else {
                dot.className = 'absolute bottom-0 right-0 w-3 h-3 rounded-full bg-gray-500 border-2 border-ckdark';
                statusText.textContent = 'Offline • Mensagens ficam salvas';
                statusText.className = 'text-[11px] text-gray-400 font-medium truncate';
            }

            const isFollowing = appState.followingUserIds.includes(peer.id);
            const followBtn = document.getElementById('chat-peer-follow-btn');
            followBtn.textContent = isFollowing ? 'Seguindo' : 'Seguir';
            followBtn.className = `text-xs px-3 py-1.5 rounded-full font-bold transition ${isFollowing ? 'bg-white/10 text-gray-200' : 'ck-btn-primary text-white'}`;
        }

        window.toggleFollowChatPeer = function() {
            if (currentChatPeerId) toggleFollowUser(currentChatPeerId);
        };

        window.openChatWithUser = function(userId) {
            const peer = getAllDirectoryUsers().find(u => u.id === userId);
            if (!peer) return;

            if (currentNav !== 'inbox') navigateTo('inbox');

            currentChatPeerId = userId;
            appState.unreadChats = appState.unreadChats.filter(id => id !== userId);
            saveState();
            updateUnreadBadge();

            document.getElementById('inbox-list-view').classList.add('hidden');
            document.getElementById('chat-room-view').classList.remove('hidden');
            document.getElementById('chat-attach-drawer').classList.add('hidden');

            updateChatRoomHeaderStatus();
            currentChatMessages = [...(appState.chats[userId] || [])];
            renderChatMessages();

            // Conectar sala em tempo real no Firebase para mensagens persistentes entre pessoas reais
            if (activeChatUnsubscribe) {
                activeChatUnsubscribe();
                activeChatUnsubscribe = null;
            }
            if (cloudEnabled && firebaseUser && appState.user) {
                const roomId = getRoomIdForUsers(appState.user.id, userId);
                const msgsCol = collection(db, 'artifacts', appId, 'public', 'data', `cktoks_chat_${roomId}`);
                activeChatUnsubscribe = onSnapshot(msgsCol, (snap) => {
                    const cloudList = [];
                    snap.forEach(d => cloudList.push({ id: d.id, ...d.data() }));
                    cloudList.sort((a, b) => (a.createdAt || 0) - (b.createdAt || 0));

                    if (cloudList.length > 0) {
                        currentChatMessages = cloudList;
                        appState.chats[userId] = cloudList;
                        saveState();
                        renderChatMessages();
                    }
                }, (err) => console.error('Erro listener chat:', err));
            }
        };

        window.closeChatRoom = function() {
            cancelVoiceRecording();
            renderInbox();
        };

        function formatMessageContentHtml(m) {
            if (m.type === 'image' && m.mediaUrl) {
                return `
                    <div class="space-y-1.5">
                        <img src="${m.mediaUrl}" alt="Foto" onclick="openImageLightbox('${m.mediaUrl}')" class="rounded-xl max-h-56 w-auto object-cover cursor-pointer border border-white/10">
                        ${m.text ? `<p>${escapeHtml(m.text)}</p>` : ''}
                    </div>
                `;
            }
            if (m.type === 'video' && m.mediaUrl) {
                return `
                    <div class="space-y-1.5">
                        <video src="${m.mediaUrl}" controls playsinline class="rounded-xl max-h-56 w-full bg-black"></video>
                        ${m.text ? `<p>${escapeHtml(m.text)}</p>` : ''}
                    </div>
                `;
            }
            if (m.type === 'voice' && m.mediaUrl) {
                return `
                    <div class="flex items-center gap-2.5 min-w-[200px]">
                        <div class="w-8 h-8 rounded-full bg-white/20 flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-microphone text-xs"></i>
                        </div>
                        <audio src="${m.mediaUrl}" controls class="h-8 w-44 max-w-full"></audio>
                    </div>
                `;
            }
            if (m.type === 'sticker') {
                return `<span class="text-4xl block py-1">${escapeHtml(m.text)}</span>`;
            }

            // Detectar URLs de sites automaticamente no texto
            const rawText = m.url || m.text || '';
            const urlMatch = rawText.match(/(https?:\/\/[^\s]+)/i);
            const escaped = escapeHtml(rawText).replace(/(https?:\/\/[^\s<]+)/gi, '<a href="$1" target="_blank" rel="noopener noreferrer" class="underline font-bold text-ckcyan break-all">$1</a>');

            if (urlMatch) {
                const siteUrl = urlMatch[0];
                let hostname = siteUrl;
                try { hostname = new URL(siteUrl).hostname; } catch (e) {}
                return `
                    <div class="space-y-2">
                        <p class="break-words">${escaped}</p>
                        <a href="${escapeHtml(siteUrl)}" target="_blank" rel="noopener noreferrer" class="block p-2.5 rounded-xl bg-black/35 border border-white/15 hover:bg-black/50 transition">
                            <div class="flex items-center gap-2 text-ckcyan text-[11px] font-bold">
                                <i class="fa-solid fa-globe"></i>
                                <span class="truncate">${escapeHtml(hostname)}</span>
                                <i class="fa-solid fa-arrow-up-right-from-square ml-auto text-[10px]"></i>
                            </div>
                            <p class="text-[10px] text-gray-300 truncate mt-1">${escapeHtml(siteUrl)}</p>
                        </a>
                    </div>
                `;
            }

            return `<p class="break-words">${escaped}</p>`;
        }

        function renderChatMessages() {
            if (!currentChatPeerId) return;
            const box = document.getElementById('chat-messages-box');
            const msgs = currentChatMessages || [];

            if (msgs.length === 0) {
                box.innerHTML = `
                    <div class="text-center py-8 space-y-2">
                        <div class="w-12 h-12 rounded-full bg-white/5 mx-auto flex items-center justify-center text-ckcyan">
                            <i class="fa-solid fa-comments"></i>
                        </div>
                        <p class="text-xs text-gray-300 font-semibold">Inicie a conversa!</p>
                        <p class="text-[11px] text-gray-500 max-w-xs mx-auto">Envie mensagens, links de sites, fotos, vídeos ou grave áudios de voz. Nada se apaga ao sair.</p>
                    </div>
                `;
                return;
            }

            box.innerHTML = msgs.map(m => {
                const isMe = m.senderId === appState.user.id || m.sender === 'me';
                return `
                <div class="flex ${isMe ? 'justify-end' : 'justify-start'}">
                    <div class="max-w-[82%] ${m.type === 'sticker' ? 'bg-transparent' : (isMe ? 'ck-btn-primary text-white rounded-2xl rounded-br-sm px-3.5 py-2.5 shadow' : 'bg-white/10 text-gray-100 rounded-2xl rounded-bl-sm px-3.5 py-2.5 border border-white/10 shadow')} text-xs leading-relaxed">
                        ${formatMessageContentHtml(m)}
                        <span class="block text-[9px] mt-1 opacity-75 text-right">${m.time || ''}</span>
                    </div>
                </div>
                `;
            }).join('');

            box.scrollTop = box.scrollHeight;
        }

        window.openImageLightbox = function(src) {
            document.getElementById('lightbox-img').src = src;
            document.getElementById('image-lightbox').classList.remove('hidden');
        };

        window.toggleChatAttachDrawer = function() {
            const drawer = document.getElementById('chat-attach-drawer');
            drawer.classList.toggle('hidden');
            document.getElementById('chat-url-box').classList.add('hidden');
        };

        window.promptSendLinkOrMedia = function(type) {
            pendingUrlAttachmentType = type;
            const urlBox = document.getElementById('chat-url-box');
            const urlInput = document.getElementById('chat-url-input');
            urlBox.classList.remove('hidden');
            urlInput.value = '';
            urlInput.placeholder = type === 'site'
                ? 'Cole o link do site (ex: https://youtube.com)'
                : 'Cole o link direto do vídeo/GIF (.mp4, .gif)';
            urlInput.focus();
        };

        window.confirmSendUrlAttachment = function() {
            const val = document.getElementById('chat-url-input').value.trim();
            if (!val) return;
            const normalizedUrl = /^https?:\/\//i.test(val) ? val : 'https://' + val;
            document.getElementById('chat-attach-drawer').classList.add('hidden');

            if (pendingUrlAttachmentType === 'video' && /\.(mp4|webm|ogg)(\?.*)?$/i.test(normalizedUrl)) {
                dispatchChatMessage({ type: 'video', mediaUrl: normalizedUrl, text: '' });
            } else if (/\.(jpg|jpeg|png|gif|webp)(\?.*)?$/i.test(normalizedUrl)) {
                dispatchChatMessage({ type: 'image', mediaUrl: normalizedUrl, text: '' });
            } else {
                dispatchChatMessage({ type: 'site', url: normalizedUrl, text: normalizedUrl });
            }
        };

        window.sendStickerMessage = function(emoji) {
            document.getElementById('chat-attach-drawer').classList.add('hidden');
            dispatchChatMessage({ type: 'sticker', text: emoji });
        };

        // Envio de foto do dispositivo
        document.getElementById('chat-photo-input').addEventListener('change', (e) => {
            const file = e.target.files[0];
            if (!file) return;
            resizeImageToDataUrl(file, 540, (dataUrl) => {
                document.getElementById('chat-attach-drawer').classList.add('hidden');
                dispatchChatMessage({ type: 'image', mediaUrl: dataUrl, text: '' });
            });
            e.target.value = '';
        });

        // Gravação de Mensagem de Voz no Chat
        window.startVoiceRecording = async function() {
            if (!currentChatPeerId) return;
            try {
                voiceStream = await navigator.mediaDevices.getUserMedia({ audio: true });
                voiceChunks = [];
                voiceRecorder = new MediaRecorder(voiceStream);
                voiceRecorder.ondataavailable = e => {
                    if (e.data.size > 0) voiceChunks.push(e.data);
                };
                voiceRecorder.start();

                document.getElementById('chat-send-form').classList.add('hidden');
                document.getElementById('chat-voice-recording-bar').classList.remove('hidden');

                let sec = 0;
                const timerEl = document.getElementById('voice-rec-timer');
                timerEl.textContent = '00:00';
                voiceRecInterval = setInterval(() => {
                    sec++;
                    timerEl.textContent = `00:${sec < 10 ? '0' + sec : sec}`;
                    if (sec >= 30) stopAndSendVoiceRecording();
                }, 1000);
            } catch (err) {
                showToast('Permissão de microfone negada ou indisponível.', 'fa-microphone-slash');
            }
        };

        window.cancelVoiceRecording = function() {
            clearInterval(voiceRecInterval);
            if (voiceRecorder && voiceRecorder.state !== 'inactive') {
                voiceRecorder.onstop = null;
                voiceRecorder.stop();
            }
            if (voiceStream) {
                voiceStream.getTracks().forEach(t => t.stop());
                voiceStream = null;
            }
            document.getElementById('chat-voice-recording-bar').classList.add('hidden');
            document.getElementById('chat-send-form').classList.remove('hidden');
        };

        window.stopAndSendVoiceRecording = function() {
            clearInterval(voiceRecInterval);
            if (!voiceRecorder || voiceRecorder.state === 'inactive') return;

            voiceRecorder.onstop = () => {
                const blob = new Blob(voiceChunks, { type: 'audio/webm' });
                const reader = new FileReader();
                reader.onload = ev => {
                    dispatchChatMessage({ type: 'voice', mediaUrl: ev.target.result, text: 'Mensagem de voz' });
                };
                reader.readAsDataURL(blob);

                if (voiceStream) {
                    voiceStream.getTracks().forEach(t => t.stop());
                    voiceStream = null;
                }
            };

            voiceRecorder.stop();
            document.getElementById('chat-voice-recording-bar').classList.add('hidden');
            document.getElementById('chat-send-form').classList.remove('hidden');
        };

        async function dispatchChatMessage(payload) {
            if (!currentChatPeerId || !appState.user) return;
            const peerId = currentChatPeerId;
            const now = new Date();
            const timeStr = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;

            const msgObj = {
                id: 'msg_' + Date.now() + '_' + Math.random().toString(36).slice(2, 5),
                senderId: appState.user.id,
                senderName: appState.user.name,
                type: payload.type || 'text',
                text: payload.text || '',
                url: payload.url || '',
                mediaUrl: payload.mediaUrl || '',
                time: timeStr,
                createdAt: Date.now()
            };

            if (!appState.chats[peerId]) appState.chats[peerId] = [];
            appState.chats[peerId].push(msgObj);
            currentChatMessages = [...appState.chats[peerId]];
            saveState();
            playPopSound(680);
            renderChatMessages();

            // Enviar para o Firebase para que a pessoa real receba e fique salvo para sempre
            if (cloudEnabled && firebaseUser) {
                try {
                    const roomId = getRoomIdForUsers(appState.user.id, peerId);
                    await setDoc(doc(db, 'artifacts', appId, 'public', 'data', `cktoks_chat_${roomId}`, msgObj.id), msgObj);
                } catch (e) {
                    console.error('Erro ao enviar mensagem na nuvem:', e);
                }
            }

            // Se for um dos perfis demonstrativos integrados, responde automaticamente também
            const mockPeer = MOCK_USERS.find(u => u.id === peerId);
            if (mockPeer) {
                setTimeout(() => {
                    const replyText = mockPeer.replies[Math.floor(Math.random() * mockPeer.replies.length)];
                    const rNow = new Date();
                    const rTime = `${String(rNow.getHours()).padStart(2, '0')}:${String(rNow.getMinutes()).padStart(2, '0')}`;
                    const replyMsg = {
                        id: 'msg_' + Date.now(),
                        senderId: peerId,
                        type: 'text',
                        text: replyText,
                        time: rTime,
                        createdAt: Date.now()
                    };
                    appState.chats[peerId].push(replyMsg);
                    saveState();
                    if (currentChatPeerId === peerId) {
                        currentChatMessages = [...appState.chats[peerId]];
                        playPopSound(520);
                        renderChatMessages();
                    }
                }, 1100);
            }
        }

        document.getElementById('chat-send-form').addEventListener('submit', (e) => {
            e.preventDefault();
            const input = document.getElementById('chat-input');
            const text = input.value.trim();
            if (!text || !currentChatPeerId) return;
            input.value = '';
            dispatchChatMessage({ type: 'text', text });
        });

        /* =========================================================================
           PERFIL COMPLETO ('EU') & EDIÇÃO
           ========================================================================= */
        function renderMyProfile() {
            const u = appState.user;
            if (!u) return;

            document.getElementById('profile-name').textContent = u.name;
            document.getElementById('profile-handle').textContent = u.handle;
            document.getElementById('profile-bio').textContent = u.bio;
            document.getElementById('profile-avatar').src = u.avatar;

            const bannerEl = document.getElementById('profile-banner');
            if (u.banner && u.banner.startsWith('url(')) {
                bannerEl.style.background = '';
                bannerEl.style.backgroundImage = u.banner;
            } else {
                bannerEl.style.backgroundImage = 'none';
                bannerEl.style.background = u.banner || PRESET_BANNERS[0];
            }

            const allVids = getAllVideosCombined();
            const myVideos = allVids.filter(v => v.authorId === u.id);
            const totalLikesReceived = myVideos.reduce((acc, v) => acc + (v.likes || 0), 0);

            document.getElementById('stat-following').textContent = appState.followingUserIds.length;
            document.getElementById('stat-followers').textContent = 128 + myVideos.length * 14;
            document.getElementById('stat-likes').textContent = formatCount(totalLikesReceived);

            switchProfileTab(currentProfileTab);
        }

        window.switchProfileTab = function(tab) {
            currentProfileTab = tab;
            ['videos', 'reposted', 'liked'].forEach(t => {
                const btn = document.getElementById(`ptab-${t}`);
                btn.className = t === tab
                    ? 'py-3 text-xs font-bold text-white border-b-2 border-ckred flex items-center justify-center gap-1.5'
                    : 'py-3 text-xs font-bold text-gray-400 border-b-2 border-transparent flex items-center justify-center gap-1.5';
            });

            const allVids = getAllVideosCombined();
            let items = [];
            if (tab === 'videos') {
                items = allVids.filter(v => v.authorId === appState.user.id);
            } else if (tab === 'reposted') {
                items = allVids.filter(v => appState.repostedVideoIds.includes(v.id));
            } else if (tab === 'liked') {
                items = allVids.filter(v => appState.likedVideoIds.includes(v.id));
            }

            const grid = document.getElementById('profile-videos-grid');
            if (items.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-3 py-12 text-center text-xs text-gray-500">
                        <i class="fa-solid fa-film text-2xl mb-2 block opacity-40"></i>
                        Nenhum vídeo aqui ainda.
                    </div>
                `;
                return;
            }

            grid.innerHTML = items.map(v => `
                <div onclick="openSingleVideoFromProfile('${v.id}')" class="aspect-[3/4] bg-zinc-900 relative overflow-hidden cursor-pointer group">
                    <div class="w-full h-full flex items-center justify-center p-2 text-center bg-gradient-to-br from-zinc-800 via-zinc-900 to-black">
                        <span class="text-[10px] font-extrabold text-white/90 line-clamp-3">${escapeHtml(v.overlayText || v.caption)}</span>
                    </div>
                    <div class="absolute bottom-1.5 left-1.5 flex items-center gap-1 text-[10px] font-bold text-white text-shadow">
                        <i class="fa-solid fa-play text-[9px]"></i> ${formatCount((v.likes || 0) * 7 + 42)}
                    </div>
                </div>
            `).join('');
        };

        window.openSingleVideoFromProfile = function(videoId) {
            const idx = appState.videos.findIndex(v => v.id === videoId);
            if (idx > -1) {
                const [vid] = appState.videos.splice(idx, 1);
                appState.videos.unshift(vid);
            }
            navigateTo('home');
            switchFeedTab('foryou');
        };

        window.openEditProfileModal = function() {
            const u = appState.user;
            document.getElementById('edit-name').value = u.name;
            document.getElementById('edit-handle').value = u.handle.replace(/^@/, '');
            document.getElementById('edit-bio').value = u.bio;

            editAvatarValue = u.avatar;
            editBannerValue = u.banner;

            document.getElementById('edit-avatar-preview').src = editAvatarValue;
            const bEl = document.getElementById('edit-banner-preview');
            if (editBannerValue.startsWith('url(')) {
                bEl.style.background = '';
                bEl.style.backgroundImage = editBannerValue;
            } else {
                bEl.style.backgroundImage = 'none';
                bEl.style.background = editBannerValue;
            }

            document.getElementById('edit-profile-modal').classList.remove('hidden');
        };

        window.closeEditProfileModal = function() {
            document.getElementById('edit-profile-modal').classList.add('hidden');
        };

        document.getElementById('edit-avatar-input').addEventListener('change', (e) => {
            const file = e.target.files[0];
            if (!file) return;
            resizeImageToDataUrl(file, 260, (dataUrl) => {
                editAvatarValue = dataUrl;
                document.getElementById('edit-avatar-preview').src = dataUrl;
            });
        });

        document.getElementById('edit-banner-input').addEventListener('change', (e) => {
            const file = e.target.files[0];
            if (!file) return;
            resizeImageToDataUrl(file, 640, (dataUrl) => {
                editBannerValue = `url('${dataUrl}')`;
                const bEl = document.getElementById('edit-banner-preview');
                bEl.style.background = '';
                bEl.style.backgroundImage = editBannerValue;
            });
        });

        window.saveEditedProfile = async function() {
            const name = document.getElementById('edit-name').value.trim() || appState.user.name;
            const handle = '@' + (document.getElementById('edit-handle').value.trim().replace(/[^a-zA-Z0-9_.]/g, '') || 'usuario');
            const bio = document.getElementById('edit-bio').value.trim();

            appState.user.name = name;
            appState.user.handle = handle;
            appState.user.bio = bio;
            appState.user.avatar = editAvatarValue;
            appState.user.banner = editBannerValue;

            appState.videos.forEach(v => {
                if (v.authorId === appState.user.id) {
                    v.authorName = name;
                    v.authorHandle = handle;
                    v.authorAvatar = editAvatarValue;
                }
            });

            saveState();
            await syncMyProfileToCloud();
            closeEditProfileModal();
            renderMyProfile();
            showToast('Perfil atualizado e salvo para todos!');
        };

        window.shareMyProfile = function() {
            const dummy = document.createElement('input');
            dummy.value = `https://cktoks.app/${appState.user.handle}`;
            document.body.appendChild(dummy);
            dummy.select();
            document.execCommand('copy');
            document.body.removeChild(dummy);
            showToast('Link do seu perfil copiado!');
        };

        /* =========================================================================
           MODAL DE PERFIL DE OUTRO CRIADOR
           ========================================================================= */
        window.viewUserProfileModal = function(userId) {
            if (userId === appState.user.id) {
                navigateTo('profile');
                return;
            }
            const user = getAllDirectoryUsers().find(u => u.id === userId);
            if (!user) return;

            document.getElementById('upm-header-name').textContent = user.name;
            document.getElementById('upm-name').textContent = user.name;
            document.getElementById('upm-handle').textContent = user.handle;
            document.getElementById('upm-bio').textContent = user.bio || 'Membro do Cktoks';
            document.getElementById('upm-avatar').src = user.avatar;

            const bannerEl = document.getElementById('upm-banner');
            if (user.banner && user.banner.startsWith('url(')) {
                bannerEl.style.background = '';
                bannerEl.style.backgroundImage = user.banner;
            } else {
                bannerEl.style.backgroundImage = 'none';
                bannerEl.style.background = user.banner || PRESET_BANNERS[0];
            }

            const isFollowing = appState.followingUserIds.includes(user.id);
            const followBtn = document.getElementById('upm-follow-btn');
            followBtn.textContent = isFollowing ? 'Seguindo' : 'Seguir';
            followBtn.className = `flex-1 py-2.5 rounded-xl font-bold text-xs transition ${isFollowing ? 'bg-white/10 text-white' : 'ck-btn-primary text-white'}`;
            followBtn.onclick = () => {
                toggleFollowUser(user.id);
                viewUserProfileModal(user.id);
            };

            document.getElementById('upm-chat-btn').onclick = () => {
                closeUserProfileModal();
                openChatWithUser(user.id);
            };

            const userVids = getAllVideosCombined().filter(v => v.authorId === user.id);
            document.getElementById('upm-videos-grid').innerHTML = userVids.length > 0
                ? userVids.map(v => `
                    <div onclick="closeUserProfileModal(); openSingleVideoFromProfile('${v.id}')" class="aspect-[3/4] bg-zinc-900 rounded-lg p-2 flex items-center justify-center text-center cursor-pointer border border-white/5">
                        <span class="text-[10px] font-bold text-white/90">${escapeHtml(v.overlayText || v.caption)}</span>
                    </div>
                `).join('')
                : `<div class="col-span-3 py-6 text-center text-xs text-gray-500">Nenhum vídeo publicado ainda.</div>`;

            document.getElementById('user-profile-modal').classList.remove('hidden');
        };

        window.closeUserProfileModal = function() {
            document.getElementById('user-profile-modal').classList.add('hidden');
        };

        /* =========================================================================
           UTILITÁRIOS E BOOT
           ========================================================================= */
        function formatCount(num) {
            if (!num) return '0';
            if (num >= 1000000) return (num / 1000000).toFixed(1) + 'M';
            if (num >= 1000) return (num / 1000).toFixed(1) + 'K';
            return String(num);
        }

        function escapeHtml(str) {
            if (!str) return '';
            return String(str).replace(/[&<>"']/g, m => ({
                '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
            })[m]);
        }

        function bootApp() {
            updateUnreadBadge();
            navigateTo('home');
        }

        window.addEventListener('DOMContentLoaded', async () => {
            loadState();
            await initCloudSync();
            if (!appState.user) {
                initOnboarding();
            } else {
                bootApp();
            }
        });
    </script>
</body>
</html>
