<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy 1st Anniversary, Khushi — Kunal &amp; Khushi</title>

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Google Fonts: Playfair Display, Inter & Dancing Script -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600;700&family=Inter:wght@300;400;500;600&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500;1,600&display=swap" rel="stylesheet">

    <!-- Tailwind Theme Configuration -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        serif: ['"Playfair Display"', 'Georgia', 'serif'],
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                        script: ['"Dancing Script"', 'cursive'],
                    },
                    colors: {
                        cream: '#FFF9F5',
                        blush: '#FCE7EC',
                        deepRose: '#B5485D',
                        roseGold: '#D49A89',
                        espresso: '#3A2328',
                        mutedText: '#6F5258',
                    },
                    boxShadow: {
                        soft: '0 12px 36px -10px rgba(181, 72, 93, 0.16)',
                        card: '0 8px 24px -6px rgba(58, 35, 40, 0.08)',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #FFF9F5;
            color: #3A2328;
            overflow-x: hidden;
            -webkit-tap-highlight-color: transparent;
        }

        /* Warm romantic hero backdrop */
        .hero-gradient {
            background:
                radial-gradient(circle at 18% 18%, rgba(252, 231, 236, 0.95) 0%, rgba(255, 249, 245, 0.45) 55%),
                radial-gradient(circle at 82% 82%, rgba(212, 154, 137, 0.28) 0%, rgba(255, 249, 245, 1) 60%);
        }

        /* Subtle floating background hearts */
        @keyframes floatUp {
            0% {
                transform: translateY(0) scale(0.8) rotate(0deg);
                opacity: 0;
            }
            15% {
                opacity: 0.42;
            }
            85% {
                opacity: 0.3;
            }
            100% {
                transform: translateY(-105vh) scale(1.25) rotate(22deg);
                opacity: 0;
            }
        }

        .floating-heart {
            position: fixed;
            bottom: -40px;
            pointer-events: none;
            z-index: 1;
            animation: floatUp linear infinite;
        }

        /* Entrance animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(18px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .animate-fade-up {
            animation: fadeInUp 0.85s cubic-bezier(0.16, 1, 0.3, 1) forwards;
            opacity: 0;
        }

        .delay-100 { animation-delay: 0.1s; }
        .delay-200 { animation-delay: 0.22s; }
        .delay-300 { animation-delay: 0.35s; }
        .delay-400 { animation-delay: 0.48s; }

        /* Animated Envelope Flap & Letter Reveal */
        .envelope-flap {
            transform-origin: top center;
            transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .envelope-open .envelope-flap {
            transform: rotateX(180deg);
        }

        .letter-content {
            max-height: 0;
            opacity: 0;
            overflow: hidden;
            transition: max-height 0.85s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.55s ease 0.15s, margin-top 0.5s ease;
        }

        .letter-content.is-open {
            max-height: 1500px;
            opacity: 1;
            margin-top: 1.5rem;
        }

        /* Reason card transition */
        .reason-card-body {
            transition: opacity 0.26s ease, transform 0.26s ease;
        }

        .reason-card-body.switching {
            opacity: 0;
            transform: translateY(8px) scale(0.98);
        }
    </style>
</head>
<body class="font-sans antialiased selection:bg-deepRose/20 selection:text-espresso">

    <!-- Full-Screen HTML5 Canvas for Confetti -->
    <canvas id="confetti-canvas" class="fixed inset-0 w-full h-full pointer-events-none z-50"></canvas>

    <!-- Subtle Floating Background Hearts -->
    <div id="floating-hearts-container" class="fixed inset-0 pointer-events-none overflow-hidden z-0" aria-hidden="true"></div>

    <!-- =================================================================== -->
    <!-- HERO SECTION                                                        -->
    <!-- =================================================================== -->
    <header id="hero-section" class="relative min-h-[94vh] flex flex-col items-center justify-center px-5 py-16 text-center hero-gradient overflow-hidden cursor-pointer select-none">
        <div class="relative z-10 max-w-2xl mx-auto w-full flex flex-col items-center">

            <!-- Pill Badge -->
            <div class="animate-fade-up inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/90 backdrop-blur-sm border border-roseGold/35 shadow-sm mb-6">
                <span class="w-2 h-2 rounded-full bg-deepRose animate-pulse"></span>
                <span class="text-xs sm:text-sm font-semibold tracking-widest uppercase text-deepRose">
                    01.01.2026 &bull; 1 YEAR TOGETHER
                </span>
            </div>

            <!-- Headline -->
            <h1 class="animate-fade-up delay-100 font-serif text-4xl sm:text-6xl md:text-7xl font-bold tracking-tight text-espresso leading-tight mb-4">
                Happy 1st Anniversary, <span class="italic font-semibold text-deepRose">Khushi</span>
            </h1>

            <!-- Subtitle -->
            <p class="animate-fade-up delay-200 text-base sm:text-lg text-mutedText max-w-xl leading-relaxed mb-8">
                365 days of laughter, peace, and loving you more every single day.
            </p>

            <!-- Live Time-Together Counter -->
            <div class="animate-fade-up delay-300 w-full max-w-xl bg-white/85 backdrop-blur-md border border-roseGold/30 rounded-3xl p-4 sm:p-6 shadow-soft mb-9">
                <p class="text-[11px] sm:text-xs font-semibold uppercase tracking-widest text-roseGold mb-4">
                    Loving You Since January 1, 2026
                </p>
                <div class="grid grid-cols-4 gap-2 sm:gap-3">
                    <div class="bg-cream/90 border border-blush rounded-2xl py-3 px-1.5 sm:p-4">
                        <div id="counter-days" class="font-serif text-2xl sm:text-3xl font-bold text-deepRose tabular-nums">365</div>
                        <div class="text-[11px] sm:text-xs text-mutedText font-medium mt-0.5">Days</div>
                    </div>
                    <div class="bg-cream/90 border border-blush rounded-2xl py-3 px-1.5 sm:p-4">
                        <div id="counter-hours" class="font-serif text-2xl sm:text-3xl font-bold text-deepRose tabular-nums">00</div>
                        <div class="text-[11px] sm:text-xs text-mutedText font-medium mt-0.5">Hours</div>
                    </div>
                    <div class="bg-cream/90 border border-blush rounded-2xl py-3 px-1.5 sm:p-4">
                        <div id="counter-mins" class="font-serif text-2xl sm:text-3xl font-bold text-deepRose tabular-nums">00</div>
                        <div class="text-[11px] sm:text-xs text-mutedText font-medium mt-0.5">Mins</div>
                    </div>
                    <div class="bg-cream/90 border border-blush rounded-2xl py-3 px-1.5 sm:p-4">
                        <div id="counter-secs" class="font-serif text-2xl sm:text-3xl font-bold text-deepRose tabular-nums">00</div>
                        <div class="text-[11px] sm:text-xs text-mutedText font-medium mt-0.5">Secs</div>
                    </div>
                </div>
            </div>

            <!-- Action Buttons -->
            <div class="animate-fade-up delay-400 flex flex-col sm:flex-row items-center justify-center gap-3.5 w-full sm:w-auto">
                <button id="celebrate-btn" type="button"
                    class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-8 py-3.5 rounded-full bg-gradient-to-r from-deepRose to-roseGold text-white font-medium shadow-md hover:shadow-lg active:scale-95 transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-deepRose/40">
                    <span>Celebrate Us!</span>
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24" aria-hidden="true">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z"/>
                    </svg>
                </button>
                <a href="#love-letter"
                    class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-full bg-white text-espresso border border-roseGold/35 font-medium shadow-sm hover:bg-blush/60 active:scale-95 transition-all duration-200">
                    <span>Read My Letter</span>
                    <svg class="w-4 h-4 text-deepRose" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24" aria-hidden="true">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                    </svg>
                </a>
            </div>

            <p class="mt-6 text-xs text-mutedText/80 tracking-wide">
                Tap anywhere here to pop more confetti
            </p>
        </div>
    </header>

    <main class="relative z-10 max-w-4xl mx-auto px-5 pb-24 space-y-24">

        <!-- =================================================================== -->
        <!-- INTERACTIVE LOVE LETTER (ANIMATED ENVELOPE)                         -->
        <!-- =================================================================== -->
        <section id="love-letter" class="scroll-mt-10 pt-4">
            <div class="text-center mb-8">
                <span class="text-xs font-semibold uppercase tracking-widest text-roseGold">From Kunal to Khushi</span>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-espresso mt-2">A Letter For You</h2>
            </div>

            <div class="max-w-xl mx-auto">
                <div id="envelope-wrapper" class="bg-white rounded-3xl border border-roseGold/25 shadow-soft p-6 sm:p-8 transition-all duration-300">
                    
                    <!-- Tap-to-open Envelope Button -->
                    <button id="envelope-btn" type="button" aria-expanded="false"
                        class="w-full group flex flex-col items-center justify-center py-6 px-4 rounded-2xl bg-blush/65 border border-roseGold/25 hover:bg-blush transition-colors duration-300 focus:outline-none focus:ring-2 focus:ring-deepRose/30">
                        
                        <!-- Envelope SVG with Wax Heart Seal -->
                        <div class="relative w-24 h-16 mb-4">
                            <svg viewBox="0 0 120 84" class="w-full h-full drop-shadow-sm" fill="none" xmlns="http://www.w3.org/2000/svg">
                                <rect x="4" y="10" width="112" height="70" rx="8" fill="#FFF9F5" stroke="#D49A89" stroke-width="2.5"/>
                                <path d="M6 78L48 46M114 78L72 46" stroke="#E9C2B8" stroke-width="2" stroke-linecap="round"/>
                                <path class="envelope-flap" d="M6 12L60 52L114 12" fill="#FCE7EC" stroke="#D49A89" stroke-width="2.5" stroke-linejoin="round"/>
                                <!-- Wax Seal Circle -->
                                <circle cx="60" cy="48" r="11" fill="#B5485D"/>
                                <!-- Heart Inside Seal -->
                                <path d="M60 53.2C60 53.2 54.5 49.7 54.5 46.3C54.5 44.6 55.8 43.3 57.5 43.3C58.6 43.3 59.5 43.9 60 44.8C60.5 43.9 61.4 43.3 62.5 43.3C64.2 43.3 65.5 44.6 65.5 46.3C65.5 49.7 60 53.2 60 53.2Z" fill="#FFF9F5"/>
                            </svg>
                        </div>

                        <span id="envelope-label" class="font-serif text-lg sm:text-xl font-semibold text-espresso group-hover:text-deepRose transition-colors">
                            Tap to Open Your Letter
                        </span>
                        <span class="text-xs text-mutedText mt-1">Sealed with all my love</span>
                    </button>

                    <!-- Love Letter Content -->
                    <div id="letter-content" class="letter-content">
                        <div class="bg-cream rounded-2xl p-6 sm:p-8 border border-roseGold/20 text-left space-y-4 leading-relaxed text-espresso/90 text-[15px] sm:text-base">
                            <p class="font-serif italic text-xl sm:text-2xl text-deepRose font-semibold">
                                My Dearest Khushi,
                            </p>

                            <p>
                                Looking back at January 1, 2026, I still feel so grateful that the year began with you. That single day quietly turned into the start of the best year of my life. Somewhere between our first conversations and all the everyday moments since, you became my true peace and the favorite part of every single day.
                            </p>

                            <p>
                                I adore everything about you—the way your smile softens my whole mood, your cute stubborn side, your playful mischief that always keeps me laughing, and the quiet comfort of just being with you without needing to say a word. Even the most ordinary days feel special simply because I get to share them with you.
                            </p>

                            <p>
                                Thank you for standing by me through every high and low, for understanding me the way no one else does, and for loving me with such a genuine heart. One year down feels like just the beginning, and I promise to keep choosing you, cherishing you, and loving you more with every day ahead.
                            </p>

                            <div class="pt-5 border-t border-roseGold/20 flex items-end justify-between gap-4">
                                <div>
                                    <p class="text-xs uppercase tracking-widest text-mutedText">Always &amp; Forever,</p>
                                    <p class="font-script text-3xl sm:text-4xl text-deepRose mt-1">
                                        Forever yours, Kunal ❤️
                                    </p>
                                </div>
                                <button id="close-letter-btn" type="button"
                                    class="text-xs font-medium text-deepRose hover:bg-blush px-3.5 py-2 rounded-full bg-blush/70 transition-colors">
                                    Close
                                </button>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- =================================================================== -->
        <!-- OUR FIRST YEAR HIGHLIGHTS (NON-TRAVEL TIMELINE)                     -->
        <!-- =================================================================== -->
        <section id="highlights">
            <div class="text-center mb-10">
                <span class="text-xs font-semibold uppercase tracking-widest text-roseGold">01.01.2026 &ndash; 01.01.2027</span>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-espresso mt-2">Our First Year Highlights</h2>
                <p class="text-sm sm:text-base text-mutedText mt-2 max-w-md mx-auto">
                    Every chapter of this past year has been my favorite because it was with you.
                </p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">

                <!-- Milestone 1 -->
                <article class="bg-white rounded-3xl p-6 border border-roseGold/20 shadow-card hover:shadow-soft transition-shadow duration-300 flex flex-col">
                    <div class="flex items-center justify-between mb-4">
                        <div class="w-12 h-12 rounded-2xl bg-blush flex items-center justify-center text-deepRose">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24" aria-hidden="true">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"/>
                            </svg>
                        </div>
                        <span class="text-xs font-semibold px-3 py-1 rounded-full bg-cream border border-roseGold/25 text-deepRose">01.01.2026</span>
                    </div>
                    <h3 class="font-serif text-xl font-bold text-espresso mb-2">January 1, 2026 &mdash; Where It All Began</h3>
                    <p class="text-sm text-mutedText leading-relaxed">
                        Starting the new year&mdash;and our story&mdash;together. The best beginning I could have ever asked for.
                    </p>
                </article>

                <!-- Milestone 2 -->
                <article class="bg-white rounded-3xl p-6 border border-roseGold/20 shadow-card hover:shadow-soft transition-shadow duration-300 flex flex-col">
                    <div class="flex items-center justify-between mb-4">
                        <div class="w-12 h-12 rounded-2xl bg-blush flex items-center justify-center text-deepRose">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24" aria-hidden="true">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/>
                            </svg>
                        </div>
                        <span class="text-xs font-semibold px-3 py-1 rounded-full bg-cream border border-roseGold/25 text-mutedText">Every Day</span>
                    </div>
                    <h3 class="font-serif text-xl font-bold text-espresso mb-2">Endless Talks &amp; Inside Jokes</h3>
                    <p class="text-sm text-mutedText leading-relaxed">
                        Late-night conversations that made hours disappear, silly laughs, and turning the simplest days into my favorite memories.
                    </p>
                </article>

                <!-- Milestone 3 -->
                <article class="bg-white rounded-3xl p-6 border border-roseGold/20 shadow-card hover:shadow-soft transition-shadow duration-300 flex flex-col">
                    <div class="flex items-center justify-between mb-4">
                        <div class="w-12 h-12 rounded-2xl bg-blush flex items-center justify-center text-deepRose">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24" aria-hidden="true">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 
