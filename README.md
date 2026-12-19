# rahul-Bhai-x-
Android
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  
  <!-- Google SEO Setup -->
  <title>RAHUL BHAI X | Official Personal Brand & Creator</title>
  <meta name="description" content="Official personal brand website of RAHUL BHAI X. Digital creator, filmmaker, and visual storyteller based in Kalahandi, Odisha, India.">
  <meta name="keywords" content="RAHUL BHAI X, Rahul Bhai X, Kalahandi, Odisha, India, Digital Creator, Personal Brand">
  <meta name="author" content="RAHUL BHAI X">
  <meta name="robots" content="index, follow">
  <link rel="canonical" href="https://rahulbhaix.netlify.app/">

  <!-- Open Graph / Social Media Sharing -->
  <meta property="og:type" content="website">
  <meta property="og:title" content="RAHUL BHAI X | Official Website">
  <meta property="og:description" content="Official personal brand of RAHUL BHAI X from Kalahandi, Odisha, India. Follow on Instagram and YouTube.">
  <meta property="og:image" content="profile.jpg">

  <!-- Structured Data (JSON-LD) for Google Rich Results -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Person",
    "name": "RAHUL BHAI X",
    "address": {
      "@type": "PostalAddress",
      "addressLocality": "Kalahandi",
      "addressRegion": "Odisha",
      "addressCountry": "IN"
    },
    "sameAs": [
      "https://www.instagram.com/rahul_bhai_x______",
      "https://www.youtube.com"
    ]
  }
  </script>

  <!-- Google Fonts: Cinzel & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://googleapis.com">
  <link rel="preconnect" href="https://gstatic.com" crossorigin>
  <link href="https://googleapis.com" rel="stylesheet">

  <!-- Tailwind CSS -->
  <script src="https://tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            obsidian: '#070709',
            charcoal: '#111115',
            gold: {
              light: '#FDE68A',
              DEFAULT: '#D4AF37',
              dark: '#996515',
            }
          },
          fontFamily: {
            cinematic: ['Cinzel', 'serif'],
            sans: ['Plus Jakarta Sans', 'sans-serif'],
          }
        }
      }
    }
  </script>

  <style>
    body {
      background-color: #070709;
      color: #F3F4F6;
      overflow-x: hidden;
    }
    .text-gold-gradient {
      background: linear-gradient(135deg, #FFF3B0 0%, #D4AF37 50%, #996515 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .gold-glow {
      box-shadow: 0 0 45px rgba(212, 175, 55, 0.28);
    }
    .bg-spotlight {
      background: radial-gradient(circle at 50% 25%, rgba(212, 175, 55, 0.16) 0%, rgba(7, 7, 9, 1) 65%);
    }
    .glass-card {
      background: rgba(17, 17, 21, 0.78);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(212, 175, 55, 0.22);
    }
  </style>
</head>
<body class="font-sans antialiased selection:bg-gold selection:text-obsidian">

  <!-- Top Navigation -->
  <header class="fixed top-0 w-full z-50 bg-obsidian/85 backdrop-blur-md border-b border-gold/15">
    <div class="max-w-6xl mx-auto px-6 py-4 flex justify-between items-center">
      <a href="#" class="font-cinematic text-lg md:text-xl font-bold tracking-widest text-gold-gradient">
        RAHUL BHAI X
      </a>
      <nav class="flex items-center gap-6 text-xs md:text-sm uppercase tracking-widest text-gray-300">
        <a href="#about" class="hover:text-gold transition-colors">About</a>
        <a href="#connect" class="px-4 py-2 border border-gold/50 rounded-full text-gold hover:bg-gold hover:text-obsidian font-semibold transition-all">
          Connect
        </a>
      </nav>
    </div>
  </header>

  <!-- Main Content -->
  <main>
    <!-- Hero Section -->
    <section class="min-h-screen flex flex-col justify-center items-center text-center px-6 pt-28 pb-16 bg-spotlight relative">
      
      <!-- Profile Photo Frame -->
      <div class="relative mb-8 group">
        <div class="absolute -inset-2 rounded-full bg-gradient-to-tr from-gold-dark via-gold-light to-gold opacity-75 blur-md group-hover:opacity-100 transition duration-500"></div>
        <div class="relative w-48 h-48 md:w-60 md:h-60 rounded-full p-1 bg-gradient-to-b from-gold-light to-gold-dark gold-glow">
          <img 
            src="profile.jpg" 
            alt="RAHUL BHAI X Profile Photo" 
            class="w-full h-full object-cover object-top rounded-full bg-charcoal contrast-105"
          >
        </div>
      </div>

      <!-- Location Badge -->
      <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full border border-gold/30 bg-charcoal/80 text-gold-light text-xs md:text-sm tracking-widest uppercase mb-5">
        <svg class="w-4 h-4 text-gold" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
        </svg>
        <span>Kalahandi, Odisha, India</span>
      </div>

      <!-- Big Title -->
      <h1 class="font-cinematic text-4xl sm:text-6xl md:text-7xl lg:text-8xl font-black tracking-wider text-gold-gradient uppercase mb-5 drop-shadow-lg">
        RAHUL BHAI X
      </h1>

      <!-- Subtitle -->
      <p class="max-w-xl text-gray-300 text-base md:text-lg font-light leading-relaxed mb-10">
        Digital Creator • Cinematic Visuals • Personal Brand
      </p>

      <!-- Social Media Buttons -->
      <div id="connect" class="flex flex-col sm:flex-row items-center gap-4 w-full max-w-md justify-center">
        <!-- Instagram -->
        <a 
          href="https://www.instagram.com/rahul_bhai_x______" 
          target="_blank" 
          rel="noopener noreferrer"
          class="w-full sm:w-auto flex items-center justify-center gap-3 px-8 py-4 rounded-full bg-gradient-to-r from-gold-dark via-gold to-gold-light text-obsidian font-bold tracking-wider uppercase text-sm hover:scale-105 transition-transform gold-glow"
        >
          <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
            <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
          </svg>
          <span>Instagram</span>
        </a>

        <!-- YouTube (Replace href with your exact channel link) -->
        <a 
          href="https://www.youtube.com" 
          target="_blank" 
          rel="noopener noreferrer"
          class="w-full sm:w-auto flex items-center justify-center gap-3 px-8 py-4 rounded-full border border-gold/60 bg-charcoal/90 text-gold font-bold tracking-wider uppercase text-sm hover:bg-gold/10 hover:scale-105 transition-all"
        >
          <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
            <path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/>
          </svg>
          <span>YouTube</span>
        </a>
      </div>
    </section>

    <!-- About Me Section -->
    <section id="about" class="py-24 px-6 border-t border-gold/15 bg-obsidian">
      <div class="max-w-4xl mx-auto">
        <div class="text-center mb-12">
          <span class="text-gold text-xs uppercase tracking-[0.3em] font-semibold">The Story</span>
          <h2 class="font-cinematic text-3xl md:text-5xl font-bold text-white mt-2">
            About <span class="text-gold-gradient">RAHUL BHAI X</span>
          </h2>
          <div class="w-24 h-0.5 bg-gradient-to-r from-transparent via-gold to-transparent mx-auto mt-4"></div>
        </div>

        <div class="glass-card rounded-2xl p-8 md:p-12 shadow-2xl">
          <p class="text-gray-300 text-base md:text-lg leading-relaxed mb-6">
            Welcome to the official digital home of <strong class="text-gold-light font-semibold">RAHUL BHAI X</strong>. Hailing from <strong class="text-white font-semibold">Kalahandi, Odisha, India</strong>, I am dedicated to crafting bold visual stories, cinematic edits, and engaging digital experiences that leave a lasting impression.
          </p>
          <p class="text-gray-400 text-base md:text-lg leading-relaxed mb-10">
            Driven by passion, creativity, and an unmistakable cinematic aesthetic, every project is built to inspire and connect with audiences across Instagram, YouTube, and beyond.
          </p>

