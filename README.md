<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Faisal & Lubna — Wedding Invitation</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Great Vibes, Playfair Display, Plus Jakarta Sans & Amiri for Arabic -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Great+Vibes&family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&family=Plus+Jakarta+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
    <!-- Font Awesome for crisp icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        emeraldRoyal: {
                            950: '#041f18',
                            900: '#063327',
                            800: '#0a4736',
                            700: '#0f5e48',
                            100: '#e6f4ef',
                        },
                        goldAntique: {
                            200: '#f5e6c4',
                            300: '#ebd094',
                            400: '#dfc074',
                            500: '#c9a24b',
                            600: '#a88132',
                            700: '#856221',
                        },
                        ivoryWarm: '#fdfbf7',
                        sandSoft: '#f6f1e7'
                    },
                    fontFamily: {
                        script: ['"Great Vibes"', 'cursive'],
                        serif: ['"Playfair Display"', 'serif'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                        arabic: ['"Amiri"', 'serif']
                    }
                }
            }
        }
    </script>

    <style>
        /* Custom subtle patterns & animations */
        body {
            background-color: #fdfbf7;
            color: #1f2937;
            overflow-x: hidden;
        }

        /* Islamic/Mughal geometric subtle lattice overlay */
        .mughal-pattern {
            background-image: radial-gradient(rgba(201, 162, 75, 0.14) 1px, transparent 1px),
                              radial-gradient(rgba(201, 162, 75, 0.08) 1px, #041f18 1px);
            background-size: 36px 36px;
            background-position: 0 0, 18px 18px;
        }

        .gold-gradient-text {
            background: linear-gradient(135deg, #f5e6c4 0%, #c9a24b 50%, #ebd094 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .gold-border-glow {
            box-shadow: 0 10px 35px -5px rgba(201, 162, 75, 0.18), 0 4px 12px -2px rgba(6, 51, 39, 0.08);
        }

        /* Envelope Overlay Transition */
        #envelope-overlay {
            transition: opacity 0.9s cubic-bezier(0.22, 1, 0.36, 1), transform 0.9s cubic-bezier(0.22, 1, 0.36, 1);
        }
        #envelope-overlay.opened {
            opacity: 0;
            pointer-events: none;
            transform: scale(1.06);
        }

        /* Wax Seal Pulse */
        @keyframes sealPulse {
            0%, 100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(201, 162, 75, 0.5); }
            50% { transform: scale(1.04); box-shadow: 0 0 0 14px rgba(201, 162, 75, 0); }
        }
        .wax-seal {
            animation: sealPulse 2.8s infinite ease-in-out;
        }

        /* Scroll Reveal Utility */
        .reveal {
            opacity: 0;
            transform: translateY(28px);
            transition: all 0.85s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* Canvas particle layer */
        #particle-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 40;
        }
    </style>
</head>
<body class="font-sans antialiased selection:bg-goldAntique-500 selection:text-white">

    <!-- Floating Gold Sparkles & Rose Petals Canvas -->
    <canvas id="particle-canvas"></canvas>

    <!-- =====================================================================
         1. INTERACTIVE ROYAL ENVELOPE REVEAL OVERLAY
         ===================================================================== -->
    <div id="envelope-overlay" class="fixed inset-0 z-50 flex flex-col items-center justify-center bg-emeraldRoyal-950 mughal-pattern px-6 text-center">
        <!-- Decorative Corner Frames -->
        <div class="absolute inset-4 sm:inset-8 border border-goldAntique-500/30 rounded-3xl pointer-events-none"></div>
        <div class="absolute inset-6 sm:inset-10 border border-goldAntique-400/20 rounded-2xl pointer-events-none"></div>

        <div class="relative z-10 max-w-md w-full bg-emeraldRoyal-900/90 backdrop-blur-md border border-goldAntique-500/40 rounded-3xl p-8 sm:p-10 shadow-2xl">
            <p class="font-arabic text-2xl sm:text-3xl text-goldAntique-300 mb-2">بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيم</p>
            <p class="text-xs uppercase tracking-[0.28em] text-goldAntique-400/80 mb-6">You Are Cordially Invited</p>

            <!-- Monogram Crest -->
            <div class="w-24 h-24 mx-auto mb-6 rounded-full border-2 border-goldAntique-400/70 flex items-center justify-center bg-emeraldRoyal-950/70 shadow-inner">
                <span class="font-script text-4xl gold-gradient-text pr-1">A &amp; Z</span>
            </div>

            <h2 class="font-serif text-2xl sm:text-3xl text-ivoryWarm mb-2">The Wedding Celebration of</h2>
            <p class="font-script text-5xl sm:text-6xl gold-gradient-text my-3">Ayan &amp; Zara</p>
            <p class="text-sm text-emerald-100/80 mb-8 font-light">December 19 – 21, 2026 • Islamabad, Pakistan</p>

            <!-- Interactive Open Button -->
            <button id="open-invitation-btn" type="button" class="wax-seal group relative inline-flex items-center justify-center gap-3 px-8 py-4 rounded-full bg-gradient-to-r from-goldAntique-600 via-goldAntique-500 to-goldAntique-400 text-emeraldRoyal-950 font-semibold tracking-wider uppercase text-xs sm:text-sm shadow-xl hover:brightness-110 transition cursor-pointer">
                <i class="fa-solid fa-envelope-open-text text-base"></i>
                <span>Open Invitation</span>
            </button>
            <p class="text-[11px] text-goldAntique-300/60 mt-4">Tap to open with gentle ambient chime</p>
        </div>
    </div>

    <!-- =====================================================================
         FLOATING TOP BAR (AUDIO TOGGLE & QUICK NAV)
         ===================================================================== -->
    <header class="fixed top-0 left-0 right-0 z-30 transition-all duration-300" id="navbar">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 py-3 flex items-center justify-between">
            <a href="#home" class="font-script text-2xl sm:text-3xl text-goldAntique-400 drop-shadow">A &amp; Z</a>

            <nav class="hidden md:flex items-center gap-7 text-xs uppercase tracking-[0.2em] font-medium text-ivoryWarm/90 bg-emeraldRoyal-950/70 backdrop-blur-md px-6 py-2.5 rounded-full border border-goldAntique-500/30">
                <a href="#home" class="hover:text-goldAntique-400 transition">Home</a>
                <a href="#countdown" class="hover:text-goldAntique-400 transition">Countdown</a>
                <a href="#events" class="hover:text-goldAntique-400 transition">Events</a>
                <a href="#family" class="hover:text-goldAntique-400 transition">Hosts</a>
                <a href="#rsvp" class="hover:text-goldAntique-400 transition">RSVP</a>
            </nav>

            <!-- Ambient Music Synthesizer Toggle -->
            <button id="audio-toggle-btn" type="button" aria-label="Toggle Ambient Music" class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-emeraldRoyal-950/80 backdrop-blur-md border border-goldAntique-500/40 text-goldAntique-300 text-xs uppercase tracking-widest hover:bg-emeraldRoyal-900 transition shadow-lg cursor-pointer">
                <i id="audio-icon" class="fa-solid fa-volume-xmark"></i>
                <span id="audio-label" class="hidden sm:inline">Music Off</span>
            </button>
        </div>
    </header>

    <!-- =====================================================================
         2. HERO SECTION (ROYAL EMERALD & GOLD)
         ===================================================================== -->
    <section id="home" class="relative min-h-screen flex items-center justify-center bg-emeraldRoyal-950 mughal-pattern text-ivoryWarm overflow-hidden pt-20 pb-16 px-4">
        <!-- Radial Ambient Glow -->
        <div class="absolute inset-0 bg-[radial-gradient(circle_at_center,rgba(15,94,72,0.45)_0%,rgba(4,31,24,0.95)_75%)] pointer-events-none"></div>

        <!-- Ornamental Gold Frame -->
        <div class="relative z-10 max-w-4xl w-full mx-auto border border-goldAntique-500/35 rounded-[2.5rem] p-6 sm:p-12 md:p-16 text-center bg-emeraldRoyal-950/40 backdrop-blur-sm shadow-2xl">
            <!-- Decorative Top Bismillah & Floral Divider -->
            <p class="font-arabic text-2xl sm:text-4xl text-goldAntique-300 mb-2 tracking-wide">
                بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيم
            </p>
            <p class="text-[11px] sm:text-xs uppercase tracking-[0.3em] text-goldAntique-400/90 mb-6">
                In the name of Allah, the Most Gracious, the Most Merciful
            </p>

            <!-- Ornamental Gold SVG Flourish -->
            <div class="flex items-center justify-center gap-4 my-4 opacity-80">
                <span class="h-[1px] w-16 sm:w-28 bg-gradient-to-r from-transparent to-goldAntique-400"></span>
                <i class="fa-solid fa-spa text-goldAntique-400 text-sm"></i>
                <span class="h-[1px] w-16 sm:w-28 bg-gradient-to-l from-transparent to-goldAntique-400"></span>
            </div>

            <p class="font-serif italic text-base sm:text-lg text-emerald-100/85 max-w-xl mx-auto mt-4 mb-6 leading-relaxed">
                Together with their beloved families, we joyfully request the honour of your presence at the wedding celebrations of
            </p>

            <!-- Couple Names (Edit Here!) -->
            <div class="my-6 sm:my-8">
                <h1 class="font-script text-6xl sm:text-7xl md:text-8xl gold-gradient-text leading-tight py-1">
                    Faisal Zeeshan
                </h1>
                <div class="font-serif italic text-2xl sm:text-3xl text-goldAntique-300 my-1">&amp;</div>
                <h1 class="font-script text-6xl sm:text-7xl md:text-8xl gold-gradient-text leading-tight py-1">
                    Lubna Tahir
                </h1>
            </div>

            <!-- Date & Location Pill -->
            <div class="inline-flex flex-col sm:flex-row items-center justify-center gap-2 sm:gap-5 px-7 py-3.5 rounded-2xl sm:rounded-full bg-emeraldRoyal-900/90 border border-goldAntique-500/40 text-goldAntique-200 text-sm sm:text-base font-serif tracking-wide mt-2">
                <span><i class="fa-regular fa-calendar text-goldAntique-400 mr-2"></i>19th – 21st December, 2026</span>
                <span class="hidden sm:inline text-goldAntique-500">•</span>
                <span><i class="fa-solid fa-location-dot text-goldAntique-400 mr-2"></i>Islamabad, Pakistan</span>
            </div>

            <!-- Smooth Scroll Down Button -->
            <div class="mt-10">
                <a href="#countdown" class="inline-flex flex-col items-center gap-2 text-xs uppercase tracking-[0.25em] text-goldAntique-300/80 hover:text-goldAntique-300 transition group">
                    <span>Scroll to Explore</span>
                    <span class="w-9 h-9 rounded-full border border-goldAntique-400/40 flex items-center justify-center group-hover:translate-y-1 transition-transform">
                        <i class="fa-solid fa-chevron-down text-xs"></i>
                    </span>
                </a>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         3. QURANIC DUA QUOTE & LIVE COUNTDOWN TIMER + .ICS CALENDAR
         ===================================================================== -->
    <section id="countdown" class="py-20 sm:py-24 px-4 sm:px-6 bg-ivoryWarm relative">
        <div class="max-w-5xl mx-auto text-center reveal">
            <!-- Dua / Quranic Verse -->
            <div class="max-w-2xl mx-auto mb-16">
                <p class="font-arabic text-2xl sm:text-3xl text-emeraldRoyal-900 mb-3 leading-relaxed">
                    وَمِنْ آيَاتِهِ أَنْ خَلَقَ لَكُم مِّنْ أَنفُسِكُمْ أَزْوَاجًا لِّتَسْكُنُوا إِلَيْهَا وَجَعَلَ بَيْنَكُم مَّوَدَّةً وَرَحْمَةً
                </p>
                <p class="font-serif italic text-gray-600 text-sm sm:text-base leading-relaxed">
                    "And of His signs is that He created for you from yourselves mates that you may find tranquility in them; and He placed between you affection and mercy."
                </p>
                <p class="text-xs uppercase tracking-[0.22em] text-goldAntique-600 font-semibold mt-2">— Surah Ar-Rum (30:21)</p>
            </div>

            <!-- Countdown Header -->
            <p class="text-xs uppercase tracking-[0.3em] text-goldAntique-600 font-semibold mb-2">Counting Down The Moments</p>
            <h2 class="font-serif text-3xl sm:text-5xl text-emeraldRoyal-950 mb-10">Until The Barat Ceremony</h2>

            <!-- Countdown Boxes -->
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-4 sm:gap-6 max-w-3xl mx-auto mb-10">
                <div class="bg-white border border-goldAntique-400/40 rounded-3xl p-6 gold-border-glow">
                    <span id="cd-days" class="block font-serif text-4xl sm:text-5xl font-bold text-emeraldRoyal-900">00</span>
                    <span class="text-xs uppercase tracking-[0.2em] text-goldAntique-600 mt-2 block font-medium">Days</span>
                </div>
                <div class="bg-white border border-goldAntique-400/40 rounded-3xl p-6 gold-border-glow">
                    <span id="cd-hours" class="block font-serif text-4xl sm:text-5xl font-bold text-emeraldRoyal-900">00</span>
                    <span class="text-xs uppercase tracking-[0.2em] text-goldAntique-600 mt-2 block font-medium">Hours</span>
                </div>
                <div class="bg-white border border-goldAntique-400/40 rounded-3xl p-6 gold-border-glow">
                    <span id="cd-minutes" class="block font-serif text-4xl sm:text-5xl font-bold text-emeraldRoyal-900">00</span>
                    <span class="text-xs uppercase tracking-[0.2em] text-goldAntique-600 mt-2 block font-medium">Minutes</span>
                </div>
                <div class="bg-white border border-goldAntique-400/40 rounded-3xl p-6 gold-border-glow">
                    <span id="cd-seconds" class="block font-serif text-4xl sm:text-5xl font-bold text-emeraldRoyal-900">00</span>
                    <span class="text-xs uppercase tracking-[0.2em] text-goldAntique-600 mt-2 block font-medium">Seconds</span>
                </div>
            </div>

            <!-- Add to Calendar (.ics Download) Button -->
            <button id="download-ics-btn" type="button" class="inline-flex items-center gap-3 px-7 py-3.5 rounded-full bg-emeraldRoyal-900 text-goldAntique-200 border border-goldAntique-500/40 hover:bg-emeraldRoyal-800 transition shadow-lg text-xs sm:text-sm uppercase tracking-widest font-medium cursor-pointer">
                <i class="fa-regular fa-calendar-plus text-goldAntique-400 text-base"></i>
                <span>Save Date to Calendar (.ics)</span>
            </button>
        </div>
    </section>

    <!-- =====================================================================
         4. WEDDING EVENTS TIMELINE / CARDS (MEHNDI, BARAT, WALIMA)
         ===================================================================== -->
    <section id="events" class="py-20 sm:py-24 px-4 sm:px-6 bg-sandSoft border-y border-goldAntique-400/25">
        <div class="max-w-6xl mx-auto">
            <div class="text-center max-w-2xl mx-auto mb-16 reveal">
                <p class="text-xs uppercase tracking-[0.3em] text-goldAntique-600 font-semibold mb-2">Wedding Itinerary</p>
                <h2 class="font-serif text-3xl sm:text-5xl text-emeraldRoyal-950 mb-4">Celebration Events</h2>
                <p class="text-gray-600 text-sm sm:text-base">We warmly invite you to bless us with your presence across our three days of festivities.</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <!-- EVENT 1: MEHNDI -->
                <div class="reveal bg-white rounded-3xl p-8 border border-goldAntique-400/40 gold-border-glow flex flex-col justify-between relative overflow-hidden group hover:-translate-y-1 transition-transform duration-300">
                    <div class="absolute top-0 left-0 right-0 h-1.5 bg-gradient-to-r from-amber-500 via-yellow-400 to-emerald-600"></div>
                    <div>
                        <div class="flex items-center justify-between mb-6">
                            <span class="w-12 h-12 rounded-2xl bg-amber-50 border border-amber-200 flex items-center justify-center text-amber-600 text-xl">
                                <i class="fa-solid fa-hands-holding-circle"></i>
                            </span>
                            <span class="px-3.5 py-1 rounded-full text-xs font-semibold tracking-wider uppercase bg-amber-50 text-amber-800 border border-amber-200">
                                Day 01 • Mehndi
                            </span>
                        </div>

                        <h3 class="font-serif text-2xl sm:text-3xl text-emeraldRoyal-950 mb-1">Rasm-e-Mehndi</h3>
                        <p class="text-xs uppercase tracking-widest text-goldAntique-600 font-semibold mb-6">An Evening of Henna, Music &amp; Colors</p>

                        <ul class="space-y-3.5 text-sm text-gray-700 border-t border-gray-100 pt-5">
                            <li class="flex items-start gap-3">
                                <i class="fa-regular fa-calendar text-goldAntique-600 mt-1 w-4"></i>
                                <span><strong>Friday, December 19, 2026</strong></span>
                            </li>
                            <li class="flex items-start gap-3">
                                <i class="fa-regular fa-clock text-goldAntique-600 mt-1 w-4"></i>
                                <span>7:30 PM Onwards (Dinner at 9:00 PM)</span>
                            </li>
                            <li class="flex items-start gap-3">
                                <i class="fa-solid fa-location-dot text-goldAntique-600 mt-1 w-4"></i>
                                <span><strong>The Royal Marquee Gardens</strong><br><span class="text-gray-500 text-xs">Sector E-11, Islamabad</span></span>
                            </li>
                            <li class="flex items-start gap-3">
                                <i class="fa-solid fa-shirt text-goldAntique-600 mt-1 w-4"></i>
                                <span>Dress Code: <span class="inline-block px-2.5 py-0.5 rounded-md bg-amber-100/80 text-amber-900 text-xs font-medium">Festive Yellow, Mustard &amp; Emerald</span></span>
                            </li>
                        </ul>
                    </div>

                    <div class="mt-8 pt-4 border-t border-gray-100">
                        <a href="https://maps.google.com/?q=Islamabad,Pakistan" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-2xl bg-ivoryWarm hover:bg-emeraldRoyal-900 text-emeraldRoyal-900 hover:text-goldAntique-200 border border-goldAntique-500/40 font-medium text-xs uppercase tracking-widest transition">
                            <i class="fa-solid fa-map-location-dot"></i>
                            <span>View on Google Maps</span>
                        </a>
                    </div>
                </div>

                <!-- EVENT 2: BARAT (FEATURED CENTER CARD) -->
                <div class="reveal bg-emeraldRoyal-950 text-ivoryWarm rounded-3xl p-8 border-2 border-goldAntique-500/70 shadow-2xl flex flex-col justify-between relative overflow-hidden group hover:-translate-y-1 transition-transform duration-300">
                    <div class="absolute top-0 left-0 right-0 h-1.5 bg-gradient-to-r from-goldAntique-600 via-goldAntique-300 to-goldAntique-600"></div>
                    <div>
                        <div class="flex items-center justify-between mb-6">
                            <span class="w-12 h-12 rounded-2xl bg-emeraldRoyal-900 border border-goldAntique-500/40 flex items-center justify-center text-goldAntique-400 text-xl">
                                <i class="fa-solid fa-crown"></i>
                            </span>
                            <span class="px-3.5 py-1 rounded-full text-xs font-semibold tracking-wider uppercase bg-goldAntique-500/20 text-goldAntique-300 border border-goldAntique-500/40">
                                Day 02 • Main Event
                            </span>
                        </div>

                        <h3 class="font-serif text-2xl sm:text-3xl text-goldAntique-200 mb-1">Nikah &amp; Barat</h3>
                        <p class="text-xs uppercase tracking-widest text-goldAntique-400 font-semibold mb-6">The Royal Wedding Procession</p>

                        <ul class="space-y-3.5 text-sm text-emerald-100/90 border-t border-goldAntique-500/20 pt-5">
                            <li class="flex items-start gap-3">
                                <i class="fa-regular fa-calendar text-goldAntique-400 mt-1 w-4"></i>
                                <span><strong>Saturday, December 20, 2026</strong></span>
                            </li>
                            <li class="flex items-start gap-3">
                                <i class="fa-regular fa-clock text-goldAntique-400 mt-1 w-4"></i>
                                <span>Nikah: 6:30 PM • Barat Arrival: 8:00 PM</span>
                            </li>
                            <li class="flex items-start gap-3">
                                <i class="fa-solid fa-location-dot text-goldAntique-400 mt-1 w-4"></i>
                                <span><strong>Serena Grand Ballroom</strong><br><span class="text-emerald-200/70 text-xs">Khayaban-e-Suhrawardy, Islamabad</span></span>
                            </li>
                            <li class="flex items-start gap-3">
                                <i class="fa-solid fa-shirt text-goldAntique-400 mt-1 w-4"></i>
                                <span>Dress Code: <span class="inline-block px-2.5 py-0.5 rounded-md bg-goldAntique-500/20 text-goldAntique-200 border border-goldAntique-500/30 text-xs font-medium">Traditional Formal / Crimson &amp; Gold</span></span>
                            </li>
                        </ul>
                    </div>

                    <div class="mt-8 pt-4 border-t border-goldAntique-500/20">
                        <a href="https://maps.google.com/?q=Islamabad+Serena+Hotel" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-2xl bg-gradient-to-r from-goldAntique-600 to-goldAntique-400 text-emeraldRoyal-950 font-semibold text-xs uppercase tracking-widest hover:brightness-110 transition shadow-md">
                            <i class="fa-solid fa-map-location-dot"></i>
                            <span>View on Google Maps</span>
                        </a>
                    </div>
                </div>

                <!-- EVENT 3: WALIMA -->
                <div class="reveal bg-white rounded-3xl p-8 border border-goldAntique-400/40 gold-border-glow flex flex-col justify-between relative overflow-hidden group hover:-translate-y-1 transition-transform duration-300">
                    <div class="absolute top-0 left-0 right-0 h-1.5 bg-gradient-to-r from-emeraldRoyal-700 via-goldAntique-400 to-emeraldRoyal-700"></div>
                    <div>
                        <div class="flex items-center justify-between mb-6">
                            <span class="w-12 h-12 rounded-2xl bg-emeraldRoyal-100 border border-emerald-200 flex items-center justify-center text-emeraldRoyal-800 text-xl">
                                <i class="fa-solid fa-champagne-glasses"></i>
                            </span>
                            <span class="px-3.5 py-1 rounded-full text-xs font-semibold tracking-wider uppercase bg-emeraldRoyal-100 text-emeraldRoyal-900 border border-emerald-200">
                                Day 03 • Walima
                            </span>
                        </div>

                        <h3 class="font-serif text-2xl sm:text-3xl text-emeraldRoyal-950 mb-1">Reception &amp; Walima</h3>
                        <p class="text-xs uppercase tracking-widest text-goldAntique-600 font-semibold mb-6">A Grand Banquet Hosted by the Groom's Family</p>

                        <ul class="space-y-3.5 text-sm text-gray-700 border-t border-gray-100 pt-5">
                            <li class="flex items-start gap-3">
                                <i class="fa-regular fa-calendar text-goldAntique-600 mt-1 w-4"></i>
                                <span><strong>Sunday, December 21, 2026</strong></span>
                            </li>
                            <li class="flex items-start gap-3">
                                <i class="fa-regular fa-clock text-goldAntique-600 mt-1 w-4"></i>
                                <span>7:30 PM Reception • 9:00 PM Dinner</span>
                            </li>
                            <li class="flex items-start gap-3">
                                <i class="fa-solid fa-location-dot text-goldAntique-600 mt-1 w-4"></i>
                                <span><strong>Aura Grande Convention Hall</strong><br><span class="text-gray-500 text-xs">Constitution Avenue, Islamabad</span></span>
                            </li>
                            <li class="flex items-start gap-3">
                                <i class="fa-solid fa-shirt text-goldAntique-600 mt-1 w-4"></i>
                                <span>Dress Code: <span class="inline-block px-2.5 py-0.5 rounded-md bg-emeraldRoyal-100 text-emeraldRoyal-900 text-xs font-medium">Pastels, Champagne &amp; Formal Suiting</span></span>
                            </li>
                        </ul>
                    </div>

                    <div class="mt-8 pt-4 border-t border-gray-100">
                        <a href="https://maps.google.com/?q=Constitution+Avenue+Islamabad" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-2xl bg-ivoryWarm hover:bg-emeraldRoyal-900 text-emeraldRoyal-900 hover:text-goldAntique-200 border border-goldAntique-500/40 font-medium text-xs uppercase tracking-widest transition">
                            <i class="fa-solid fa-map-location-dot"></i>
                            <span>View on Google Maps</span>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         5. COUPLE NOTE & FAMILY HOSTS ("WITH BEST COMPLIMENTS FROM")
         ===================================================================== -->
    <section id="family" class="py-20 sm:py-24 px-4 sm:px-6 bg-ivoryWarm">
        <div class="max-w-5xl mx-auto">
            <!-- Sweet Couple Note Card -->
            <div class="reveal bg-emeraldRoyal-900 text-ivoryWarm rounded-[2rem] p-8 sm:p-12 text-center mb-16 border border-goldAntique-500/40 shadow-xl relative overflow-hidden">
                <i class="fa-solid fa-quote-left text-4xl text-goldAntique-500/25 mb-4 block"></i>
                <h3 class="font-script text-4xl sm:text-5xl gold-gradient-text mb-4">Two Souls, One Journey</h3>
                <p class="font-serif italic text-base sm:text-lg text-emerald-100/90 max-w-2xl mx-auto leading-relaxed">
                    "What began with a simple conversation and shared values blossomed into a lifelong promise. As we step into this blessed new chapter together, your prayers, love, and presence mean the world to us."
                </p>
                <p class="text-xs uppercase tracking-[0.25em] text-goldAntique-300 mt-6">— Ayan &amp; Zara</p>
            </div>

            <!-- Family Hosts Grid -->
            <div class="text-center mb-12 reveal">
                <p class="text-xs uppercase tracking-[0.3em] text-goldAntique-600 font-semibold mb-2">Looking Forward To Welcoming You</p>
                <h2 class="font-serif text-3xl sm:text-4xl text-emeraldRoyal-950">With Best Compliments From</h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 reveal">
                <!-- Groom's Family -->
                <div class="bg-white rounded-3xl p-8 border border-goldAntique-400/35 text-center gold-border-glow">
                    <span class="inline-block px-4 py-1 rounded-full bg-emeraldRoyal-100 text-emeraldRoyal-900 text-xs font-semibold uppercase tracking-widest mb-4">
                        Groom's Family
                    </span>
                    <h4 class="font-serif text-2xl text-emeraldRoyal-950 mb-2">Mr. &amp; Mrs. Tariq Mahmood</h4>
                    <p class="text-sm text-gray-600 mb-4">Parents of the Groom</p>
                    <div class="h-[1px] w-20 bg-goldAntique-400/50 mx-auto my-4"></div>
                    <p class="text-sm text-gray-700 leading-relaxed">
                        <strong>Grandparents:</strong> Haji Muhammad Bashir &amp; Family<br>
                        <strong>Siblings:</strong> Hamza Ahmed, Bilal Ahmed &amp; Ayesha Tariq
                    </p>
                </div>

                <!-- Bride's Family -->
                <div class="bg-white rounded-3xl p-8 border border-goldAntique-400/35 text-center gold-border-glow">
                    <span class="inline-block px-4 py-1 rounded-full bg-amber-50 text-amber-900 border border-amber-200 text-xs font-semibold uppercase tracking-widest mb-4">
                        Bride's Family
                    </span>
                    <h4 class="font-serif text-2xl text-emeraldRoyal-950 mb-2">Dr. &amp; Mrs. Kamran Siddiqui</h4>
                    <p class="text-sm text-gray-600 mb-4">Parents of the Bride</p>
                    <div class="h-[1px] w-20 bg-goldAntique-400/50 mx-auto my-4"></div>
                    <p class="text-sm text-gray-700 leading-relaxed">
                        <strong>Grandparents:</strong> Prof. Abdul Wahab Siddiqui &amp; Family<br>
                        <strong>Siblings:</strong> Zainab Siddiqui, Omar Siddiqui &amp; Hira Kamran
                    </p>
                </div>
            </div>

            <!-- RSVP Contact Bar -->
            <div class="mt-10 text-center text-sm text-gray-600 reveal">
                <p>For travel assistance or queries, please contact: <strong class="text-emeraldRoyal-900">+92 300 1234567</strong> (Hamza Ahmed)</p>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         6. INTERACTIVE RSVP SECTION
         ===================================================================== -->
    <section id="rsvp" class="py-20 sm:py-24 px-4 sm:px-6 bg-emeraldRoyal-950 mughal-pattern text-ivoryWarm">
        <div class="max-w-2xl mx-auto reveal">
            <div class="text-center mb-10">
                <p class="text-xs uppercase tracking-[0.3em] text-goldAntique-400 font-semibold mb-2">Kindly Respond By Dec 10, 2026</p>
                <h2 class="font-serif text-3xl sm:text-5xl text-ivoryWarm mb-3">RSVP &amp; Blessings</h2>
                <p class="text-emerald-100/80 text-sm sm:text-base">Please let us know which events you will be joining so we can make arrangements accordingly.</p>
            </div>

            <!-- RSVP Card Container -->
            <div class="bg-emeraldRoyal-900/90 backdrop-blur-md border border-goldAntique-500/40 rounded-3xl p-6 sm:p-10 shadow-2xl">
                <!-- Interactive Form -->
                <form id="rsvp-form" class="space-y-6">
                    <!-- Full Name -->
                    <div>
                        <label for="guest-name" class="block text-xs uppercase tracking-widest text-goldAntique-300 mb-2 font-medium">Guest / Family Name *</label>
                        <input type="text" id="guest-name" name="name" required placeholder="e.g., Mr. & Mrs. Usman Ali"
                               class="w-full px-4 py-3.5 rounded-2xl bg-emeraldRoyal-950/80 border border-goldAntique-500/35 text-ivoryWarm placeholder-emerald-200/40 focus:outline-none focus:border-goldAntique-400 transition">
                    </div>

                    <!-- Phone / WhatsApp & Guest Count -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                        <div>
                            <label for="guest-phone" class="block text-xs uppercase tracking-widest text-goldAntique-300 mb-2 font-medium">Phone / WhatsApp</label>
                            <input type="tel" id="guest-phone" name="phone" placeholder="+92 3XX XXXXXXX"
                                   class="w-full px-4 py-3.5 rounded-2xl bg-emeraldRoyal-950/80 border border-goldAntique-500/35 text-ivoryWarm placeholder-emerald-200/40 focus:outline-none focus:border-goldAntique-400 transition">
                        </div>
                        <div>
                            <label for="guest-count" class="block text-xs uppercase tracking-widest text-goldAntique-300 mb-2 font-medium">Number of Guests *</label>
                            <select id="guest-count" name="guests" required
                                    class="w-full px-4 py-3.5 rounded-2xl bg-emeraldRoyal-950/80 border border-goldAntique-500/35 text-ivoryWarm focus:outline-none focus:border-goldAntique-400 transition">
                                <option value="1">1 Guest</option>
                                <option value="2" selected>2 Guests</option>
                                <option value="3">3 Guests</option>
                                <option value="4">4 Guests</option>
                                <option value="5+">5+ (Whole Family)</option>
                            </select>
                        </div>
                    </div>

                    <!-- Events Selection Checkboxes -->
                    <div>
                        <span class="block text-xs uppercase tracking-widest text-goldAntique-300 mb-3 font-medium">Events Attending *</span>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                            <label class="flex items-center gap-3 p-3.5 rounded-2xl bg-emeraldRoyal-950/70 border border-goldAntique-500/30 cursor-pointer hover:border-goldAntique-400 transition">
                                <input type="checkbox" name="events" value="Mehndi (Dec 19)" checked class="w-4 h-4 accent-goldAntique-500 rounded">
                                <span class="text-sm text-ivoryWarm">Mehndi <span class="block text-[11px] text-goldAntique-300/70">Dec 19</span></span>
                            </label>
                            <label class="flex items-center gap-3 p-3.5 rounded-2xl bg-emeraldRoyal-950/70 border border-goldAntique-500/30 cursor-pointer hover:border-goldAntique-400 transition">
                                <input type="checkbox" name="events" value="Barat (Dec 20)" checked class="w-4 h-4 accent-goldAntique-500 rounded">
                                <span class="text-sm text-ivoryWarm">Barat <span class="block text-[11px] text-goldAntique-300/70">Dec 20</span></span>
                            </label>
                            <label class="flex items-center gap-3 p-3.5 rounded-2xl bg-emeraldRoyal-950/70 border border-goldAntique-500/30 cursor-pointer hover:border-goldAntique-400 transition">
                                <input type="checkbox" name="events" value="Walima (Dec 21)" checked class="w-4 h-4 accent-goldAntique-500 rounded">
                                <span class="text-sm text-ivoryWarm">Walima <span class="block text-[11px] text-goldAntique-300/70">Dec 21</span></span>
                            </label>
                        </div>
                        <p id="event-error" class="hidden text-xs text-rose-300 mt-2">Please select at least one event.</p>
                    </div>

                    <!-- Dua / Message -->
                    <div>
                        <label for="guest-message" class="block text-xs uppercase tracking-widest text-goldAntique-300 mb-2 font-medium">Send a Dua or Warm Wish</label>
                        <textarea id="guest-message" name="message" rows="3" placeholder="May Allah bless your union with endless happiness and barakah..."
                                  class="w-full px-4 py-3 rounded-2xl bg-emeraldRoyal-950/80 border border-goldAntique-500/35 text-ivoryWarm placeholder-emerald-200/40 focus:outline-none focus:border-goldAntique-400 transition"></textarea>
                    </div>

                    <!-- Submit Button -->
                    <button type="submit" class="w-full py-4 rounded-2xl bg-gradient-to-r from-goldAntique-600 via-goldAntique-500 to-goldAntique-400 text-emeraldRoyal-950 font-bold uppercase tracking-widest text-xs sm:text-sm hover:brightness-110 transition shadow-xl cursor-pointer">
                        Confirm Attendance
                    </button>
                </form>

                <!-- Instant Confirmation Card (Hidden until submitted) -->
                <div id="rsvp-confirmation" class="hidden text-center py-6 space-y-5">
                    <div class="w-16 h-16 mx-auto rounded-full bg-goldAntique-500/20 border border-goldAntique-400 flex items-center justify-center text-goldAntique-300 text-2xl">
                        <i class="fa-solid fa-check"></i>
                    </div>
                    <h3 class="font-serif text-3xl text-goldAntique-200">JazakAllah Khair!</h3>
                    <p class="text-sm text-emerald-100/90 max-w-md mx-auto leading-relaxed" id="confirmation-summary"></p>

                    <div class="bg-emeraldRoyal-950/80 border border-goldAntique-500/30 rounded-2xl p-4 text-left text-xs text-emerald-100/80 space-y-1.5 max-w-md mx-auto" id="confirmation-details"></div>

                    <div class="pt-3 flex flex-wrap items-center justify-center gap-3">
                        <button id="copy-rsvp-btn" type="button" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-goldAntique-500 text-emeraldRoyal-950 font-semibold text-xs uppercase tracking-wider hover:brightness-110 transition cursor-pointer">
                            <i class="fa-regular fa-copy"></i>
                            <span id="copy-rsvp-text">Copy RSVP Summary</span>
                        </button>
                        <button id="reset-rsvp-btn" type="button" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full border border-goldAntique-500/40 text-goldAntique-300 text-xs uppercase tracking-wider hover:bg-emeraldRoyal-950 transition cursor-pointer">
                            Edit Response
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         FOOTER
         ===================================================================== -->
    <footer class="bg-emeraldRoyal-950 border-t border-goldAntique-500/20 py-10 px-4 text-center text-emerald-100/70">
        <p class="font-script text-4xl gold-gradient-text mb-2">Ayan &amp; Zara</p>
        <p class="text-xs uppercase tracking-[0.25em] text-goldAntique-400/80 mb-4">#AyanKiZara • December 2026</p>
        <p class="text-xs text-emerald-200/50">Crafted with love &amp; prayers • Hosted on GitHub Pages</p>
    </footer>

    <!-- =====================================================================
         JAVASCRIPT LOGIC (COUNTDOWN, PARTICLES, WEB AUDIO CHIME, .ICS, RSVP)
         ===================================================================== -->
    <script>
        /**
         * CONFIGURATION: Easily customize the wedding date and Formspree endpoint here!
         */
        const WEDDING_CONFIG = {
            coupleNames: "Ayan & Zara",
            // Barat Date & Time in ISO format (YYYY-MM-DDTHH:MM:SS)
            baratDateISO: "2026-12-20T20:00:00+05:00",
            // Optional: Paste your Formspree URL here (e.g., "https://formspree.io/f/your_id") to receive email RSVPs
            formspreeEndpoint: ""
        };

        /* ---------------------------------------------------------------------
           1. WEB AUDIO API GENTLE AMBIENT INSTRUMENTAL CHIME / PAD
           Zero external MP3 dependencies — works offline & on GitHub Pages!
           --------------------------------------------------------------------- */
        let audioCtx = null;
        let isMusicPlaying = false;
        let chimeInterval = null;

        function playGentleChord() {
            if (!audioCtx || !isMusicPlaying) return;
            // Warm pentatonic / Raag Yaman inspired frequencies (C4, E4, G4, B4, D5)
            const notes = [261.63, 329.63, 392.00, 493.88, 587.33];
            const freq = notes[Math.floor(Math.random() * notes.length)];

            const now = audioCtx.currentTime;
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();

            osc.type = 'sine';
            osc.frequency.setValueAtTime(freq, now);

            // Soft harp/bell envelope
            gain.gain.setValueAtTime(0.0001, now);
            gain.gain.exponentialRampToValueAtTime(0.035, now + 0.4);
            gain.gain.exponentialRampToValueAtTime(0.0001, now + 3.8);

            osc.connect(gain);
            gain.connect(audioCtx.destination);

            osc.start(now);
            osc.stop(now + 4.0);
        }

        function startAmbientAudio() {
            try {
                if (!audioCtx) {
                    const AudioContext = window.AudioContext || window.webkitAudioContext;
                    audioCtx = new AudioContext();
                }
                if (audioCtx.state === 'suspended') {
                    audioCtx.resume();
                }
                isMusicPlaying = true;
                updateAudioUI();
                playGentleChord();
                if (!chimeInterval) {
                    chimeInterval = setInterval(playGentleChord, 2600);
                }
            } catch (e) {
                console.warn("Web Audio unavailable:", e);
            }
        }

        function stopAmbientAudio() {
            isMusicPlaying = false;
            if (chimeInterval) {
                clearInterval(chimeInterval);
                chimeInterval = null;
            }
            updateAudioUI();
        }

        function updateAudioUI() {
            const icon = document.getElementById('audio-icon');
            const label = document.getElementById('audio-label');
            if (isMusicPlaying) {
                icon.className = 'fa-solid fa-volume-high text-goldAntique-400 animate-pulse';
                label.textContent = 'Music On';
            } else {
                icon.className = 'fa-solid fa-volume-xmark';
                label.textContent = 'Music Off';
            }
        }

        document.getElementById('audio-toggle-btn').addEventListener('click', () => {
            if (isMusicPlaying) {
                stopAmbientAudio();
            } else {
                startAmbientAudio();
            }
        });

        /* ---------------------------------------------------------------------
           2. INTERACTIVE ENVELOPE REVEAL
           --------------------------------------------------------------------- */
        document.getElementById('open-invitation-btn').addEventListener('click', () => {
            const overlay = document.getElementById('envelope-overlay');
            overlay.classList.add('opened');
            startAmbientAudio();
        });

        /* ---------------------------------------------------------------------
           3. LIVE COUNTDOWN TIMER
           --------------------------------------------------------------------- */
        const targetDate = new Date(WEDDING_CONFIG.baratDateISO).getTime();

        function updateCountdown() {
            const now = new Date().getTime();
            const distance = targetDate - now;

            if (distance <= 0) {
                document.getElementById('cd-days').textContent = "00";
                document.getElementById('cd-hours').textContent = "00";
                document.getElementById('cd-minutes').textContent = "00";
                document.getElementById('cd-seconds').textContent = "00";
                return;
            }

            const days = Math.floor(distance / (1000 * 60 * 60 * 24));
            const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((distance % (1000 * 60)) / 1000);

            document.getElementById('cd-days').textContent = String(days).padStart(2, '0');
            document.getElementById('cd-hours').textContent = String(hours).padStart(2, '0');
            document.getElementById('cd-minutes').textContent = String(minutes).padStart(2, '0');
            document.getElementById('cd-seconds').textContent = String(seconds).padStart(2, '0');
        }

        updateCountdown();
        setInterval(updateCountdown, 1000);

        /* ---------------------------------------------------------------------
           4. ADD TO CALENDAR (.ICS FILE GENERATOR)
           --------------------------------------------------------------------- */
        document.getElementById('download-ics-btn').addEventListener('click', () => {
            const icsContent = [
                "BEGIN:VCALENDAR",
                "VERSION:2.0",
                "PRODID:-//Ayan and Zara Wedding//EN",
                "BEGIN:VEVENT",
                "UID:ayan-zara-wedding-2026@github.io",
                "DTSTAMP:20260101T000000Z",
                "DTSTART:20261220T150000Z",
                "DTEND:20261220T190000Z",
                "SUMMARY:Nikah & Barat of Ayan & Zara",
                "DESCRIPTION:You are cordially invited to celebrate the Nikah & Barat of Ayan Ahmed & Zara Siddiqui.",
                "LOCATION:Serena Grand Ballroom, Islamabad, Pakistan",
                "END:VEVENT",
                "END:VCALENDAR"
            ].join("\r\n");

            const blob = new Blob([icsContent], { type: "text/calendar;charset=utf-8" });
            const url = URL.createObjectURL(blob);
            const link = document.createElement("a");
            link.href = url;
            link.setAttribute("download", "Ayan-and-Zara-Wedding.ics");
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
            URL.revokeObjectURL(url);
        });

        /* ---------------------------------------------------------------------
           5. FLOATING GOLD SPARKLES & ROSE PETALS CANVAS
           --------------------------------------------------------------------- */
        const canvas = document.getElementById('particle-canvas');
        const ctx = canvas.getContext('2d');
        let particles = [];

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();

        class Particle {
            constructor() {
                this.reset(true);
            }
            reset(initial = false) {
                this.x = Math.random() * canvas.width;
                this.y = initial ? Math.random() * canvas.height : -20;
                this.size = Math.random() * 4 + 2;
                this.speedY = Math.random() * 0.7 + 0.25;
                this.speedX = (Math.random() - 0.5) * 0.5;
                this.opacity = Math.random() * 0.5 + 0.2;
                this.isPetal = Math.random() > 0.65;
                this.angle = Math.random() * Math.PI * 2;
                this.spin = (Math.random() - 0.5) * 0.02;
            }
            update() {
                this.y += this.speedY;
                this.x += this.speedX + Math.sin(this.angle) * 0.25;
                this.angle += this.spin;
                if (this.y > canvas.height + 20) {
                    this.reset(false);
                }
            }
            draw() {
                ctx.save();
                ctx.translate(this.x, this.y);
                ctx.rotate(this.angle);
                ctx.globalAlpha = this.opacity;

                if (this.isPetal) {
                    // Soft rose-gold petal
                    ctx.fillStyle = '#e5a9a9';
                    ctx.beginPath();
                    ctx.ellipse(0, 0, this.size * 1.4, this.size * 0.8, 0, 0, Math.PI * 2);
                    ctx.fill();
                } else {
                    // Gold shimmer sparkle
                    ctx.fillStyle = '#dfc074';
                    ctx.beginPath();
                    ctx.arc(0, 0, this.size * 0.65, 0, Math.PI * 2);
                    ctx.fill();
                }
                ctx.restore();
            }
        }

        function initParticles() {
            const count = window.innerWidth < 640 ? 24 : 42;
            particles = Array.from({ length: count }, () => new Particle());
        }

        function animateParticles() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            particles.forEach(p => {
                p.update();
                p.draw();
            });
            requestAnimationFrame(animateParticles);
        }

        window.addEventListener('load', () => {
            initParticles();
            animateParticles();
        });

        /* ---------------------------------------------------------------------
           6. SCROLL REVEAL ANIMATIONS
           --------------------------------------------------------------------- */
        const revealObserver = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                }
            });
        }, { threshold: 0.12 });

        document.querySelectorAll('.reveal').forEach(el => revealObserver.observe(el));

        /* ---------------------------------------------------------------------
           7. INTERACTIVE RSVP FORM & CLIPBOARD SUMMARY
           --------------------------------------------------------------------- */
        const rsvpForm = document.getElementById('rsvp-form');
        const rsvpConfirmation = document.getElementById('rsvp-confirmation');
        let lastRsvpSummaryText = "";

        rsvpForm.addEventListener('submit', async (e) => {
            e.preventDefault();

            const name = document.getElementById('guest-name').value.trim();
            const phone = document.getElementById('guest-phone').value.trim();
            const guests = document.getElementById('guest-count').value;
            const message = document.getElementById('guest-message').value.trim();
            const checkedEvents = Array.from(document.querySelectorAll('input[name="events"]:checked')).map(cb => cb.value);

            const errorEl = document.getElementById('event-error');
            if (checkedEvents.length === 0) {
                errorEl.classList.remove('hidden');
                return;
            }
            errorEl.classList.add('hidden');

            // Optional Formspree integration if configured
            if (WEDDING_CONFIG.formspreeEndpoint) {
                try {
                    await fetch(WEDDING_CONFIG.formspreeEndpoint, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify({ name, phone, guests, events: checkedEvents.join(', '), message })
                    });
                } catch (err) {
                    console.warn("Formspree submission error:", err);
                }
            }

            // Populate Confirmation Card
            document.getElementById('confirmation-summary').textContent =
                `Thank you, ${name}! Your RSVP for ${guests} ${guests === '1' ? 'guest' : 'guests'} has been recorded.`;

            document.getElementById('confirmation-details').innerHTML = `
                <p><strong class="text-goldAntique-300">Name:</strong> ${name}</p>
                <p><strong class="text-goldAntique-300">Party Size:</strong> ${guests}</p>
                <p><strong class="text-goldAntique-300">Attending:</strong> ${checkedEvents.join(', ')}</p>
                ${message ? `<p><strong class="text-goldAntique-300">Dua / Note:</strong> "${message}"</p>` : ''}
            `;

            lastRsvpSummaryText = `Wedding RSVP - ${WEDDING_CONFIG.coupleNames}\nName: ${name}\nGuests: ${guests}\nEvents: ${checkedEvents.join(', ')}${message ? `\nNote: ${message}` : ''}`;

            rsvpForm.classList.add('hidden');
            rsvpConfirmation.classList.remove('hidden');
        });

        // Copy RSVP text using execCommand fallback for seamless browser compatibility
        document.getElementById('copy-rsvp-btn').addEventListener('click', () => {
            const tempInput = document.createElement('textarea');
            tempInput.value = lastRsvpSummaryText;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);

            const btnText = document.getElementById('copy-rsvp-text');
            btnText.textContent = "Copied!";
            setTimeout(() => { btnText.textContent = "Copy RSVP Summary"; }, 2000);
        });

        document.getElementById('reset-rsvp-btn').addEventListener('click', () => {
            rsvpConfirmation.classList.add('hidden');
            rsvpForm.classList.remove('hidden');
        });
    </script>
</body>
</html>
