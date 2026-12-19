<script lang="ts">
  import { onMount } from 'svelte';
  import { fade, fly, slide } from 'svelte/transition';
  import { quintOut } from 'svelte/easing';
  import '$lib/styles.css';

  let isVisible = false;
  let currentFeature = 0;
  
  const features = [
    {
      title: "Interface Intuitive",
      description: "Une interface utilisateur moderne et intuitive pour créer des sons en quelques clics",
      icon: "🎹"
    },
    {
      title: "Bibliothèque de Sons",
      description: "Accédez à une vaste bibliothèque de sons et d'effets audio de haute qualité",
      icon: "🎵"
    },
    {
      title: "Enregistrement en Temps Réel",
      description: "Enregistrez vos créations audio en temps réel avec une qualité professionnelle",
      icon: "🎙️"
    },
    {
      title: "Partage Facile",
      description: "Partagez vos créations audio directement sur vos réseaux sociaux préférés",
      icon: "📤"
    },
    {
      title: "Mode Collaboration",
      description: "Collaborez avec d'autres musiciens en temps réel sur vos projets",
      icon: "👥"
    }
  ];

  onMount(() => {
    isVisible = true;
    
    // Animation des fonctionnalités au scroll
    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('animate-in');
        }
      });
    }, { threshold: 0.3 });

    document.querySelectorAll('.feature-card').forEach((el) => {
      observer.observe(el);
    });
  });

  function scrollToSection(sectionId: string) {
    const element = document.getElementById(sectionId);
    if (element) {
      element.scrollIntoView({ behavior: 'smooth' });
    }
  }

  function openPlayStore() {
    window.open('https://play.google.com/store/apps/details?id=com.soundpad.app', '_blank');
  }
</script>

<svelte:head>
  <title>Sound Pad - Créez de la musique partout</title>
  <meta name="description" content="Sound Pad - L'application mobile pour créer de la musique de manière intuitive et professionnelle" />
</svelte:head>

<!-- Navigation -->
<nav class="navbar" in:fly={{ y: -50, duration: 800, easing: quintOut }}>
  <div class="nav-container">
    <div class="nav-logo">
      <span class="logo-icon">🎵</span>
      <span class="logo-text">Sound Pad</span>
    </div>
    <div class="nav-links">
      <button class="nav-link" on:click={() => scrollToSection('hero')}>Accueil</button>
      <a href="https://github.com/soundpad" class="nav-link" target="_blank">GitHub</a>
      <button class="nav-link" on:click={() => scrollToSection('about')}>À propos</button>
    </div>
  </div>
</nav>

<!-- Hero Section -->
<section id="hero" class="hero-section" in:fade={{ duration: 1000 }}>
  <div class="hero-content">
    <div class="hero-text">
      <h1 class="hero-title">
        <span class="gradient-text">Sound Pad</span>
      </h1>
      <p class="hero-subtitle">
        Créez de la musique de manière intuitive et professionnelle, où que vous soyez
      </p>
      <div class="hero-buttons">
        <button class="cta-button" on:click={openPlayStore}>
          <span class="button-icon">📱</span>
          Télécharger sur Google Play
        </button>
        <div class="hero-stats">
          <div class="stat">
            <span class="stat-number">50K+</span>
            <span class="stat-label">Téléchargements</span>
          </div>
          <div class="stat">
            <span class="stat-number">4.8★</span>
            <span class="stat-label">Note moyenne</span>
          </div>
        </div>
      </div>
    </div>
    <div class="hero-visual">
      <div class="phone-mockup">
        <div class="phone-screen">
          <div class="app-interface">
            <div class="app-header">
              <span class="app-title">Sound Pad</span>
            </div>
            <div class="sound-pads">
              {#each Array(6) as _, i}
                <div class="sound-pad" class:active={Math.random() > 0.7}></div>
              {/each}
            </div>
            <div class="app-controls">
              <div class="control-btn">🎵</div>
              <div class="control-btn">🎙️</div>
              <div class="control-btn">⚙️</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- Features Section -->
<section class="features-section">
  <div class="container">
    <h2 class="section-title" in:slide={{ duration: 800 }}>
      Fonctionnalités Principales
    </h2>
    <div class="features-grid">
      {#each features as feature, index}
        <div class="feature-card" class:animate-in={isVisible}>
          <div class="feature-icon">{feature.icon}</div>
          <h3 class="feature-title">{feature.title}</h3>
          <p class="feature-description">{feature.description}</p>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- About Section -->
<section id="about" class="about-section">
  <div class="container">
    <div class="about-content">
      <div class="about-text">
        <h2 class="section-title">À propos de Sound Pad</h2>
        <p class="about-description">
          Sound Pad est une application mobile révolutionnaire qui démocratise la création musicale. 
          Conçue pour les musiciens de tous niveaux, elle offre des outils professionnels dans une 
          interface intuitive et accessible.
        </p>
        <div class="about-features">
          <div class="about-feature">
            <span class="feature-bullet">✓</span>
            <span>Interface utilisateur moderne et responsive</span>
          </div>
          <div class="about-feature">
            <span class="feature-bullet">✓</span>
            <span>Bibliothèque de sons de haute qualité</span>
          </div>
          <div class="about-feature">
            <span class="feature-bullet">✓</span>
            <span>Fonctionnalités de collaboration en temps réel</span>
          </div>
        </div>
      </div>
      <div class="about-visual">
        <div class="stats-cards">
          <div class="stat-card">
            <div class="stat-icon">🎵</div>
            <div class="stat-content">
              <h3>1000+</h3>
              <p>Sons disponibles</p>
            </div>
          </div>
          <div class="stat-card">
            <div class="stat-icon">👥</div>
            <div class="stat-content">
              <h3>10K+</h3>
              <p>Utilisateurs actifs</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- Footer -->
<footer class="footer">
  <div class="container">
    <div class="footer-content">
      <div class="footer-section">
        <h3>Sound Pad</h3>
        <p>Créez de la musique partout, tout le temps</p>
      </div>
      <div class="footer-section">
        <h4>Liens</h4>
        <a href="https://github.com/soundpad" target="_blank">GitHub</a>
        <button class="footer-link" on:click={() => scrollToSection('about')}>À propos</button>
      </div>
      <div class="footer-section">
        <h4>Télécharger</h4>
        <button class="footer-cta" on:click={openPlayStore}>
          Google Play Store
        </button>
      </div>
    </div>
    <div class="footer-bottom">
      <p>&copy; 2024 Sound Pad. Tous droits réservés.</p>
    </div>
  </div>
</footer>