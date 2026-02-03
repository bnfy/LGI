<script lang="ts">
  import { page } from '$app/stores';
  
  let mobileMenuOpen = $state(false);
  let superSessionsOpen = $state(false);
  let useCasesOpen = $state(false);
  
  function toggleMobileMenu() {
    mobileMenuOpen = !mobileMenuOpen;
    if (!mobileMenuOpen) {
      superSessionsOpen = false;
      useCasesOpen = false;
    }
  }
  
  function closeMobileMenu() {
    mobileMenuOpen = false;
    superSessionsOpen = false;
    useCasesOpen = false;
  }
</script>

<header class="header">
  <div class="header-container">
    <a href="/" class="logo" onclick={() => closeMobileMenu()}>
      <svg viewBox="0 0 120 40" class="logo-svg" aria-label="LGI Logo">
        <circle cx="15" cy="20" r="8" fill="currentColor"/>
        <text x="35" y="28" font-family="Figtree, sans-serif" font-weight="700" font-size="24" fill="currentColor">L G I</text>
      </svg>
    </a>
    
    <nav class="nav-desktop">
      <div class="nav-dropdown">
        <button 
          class="nav-link dropdown-trigger"
          onclick={() => superSessionsOpen = !superSessionsOpen}
          aria-expanded={superSessionsOpen}
        >
          SuperSessions
          <svg class="dropdown-arrow" viewBox="0 0 24 24" width="16" height="16">
            <path d="M7 10l5 5 5-5" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
          </svg>
        </button>
        {#if superSessionsOpen}
          <div class="dropdown-menu">
            <a href="/psych-safety" class="dropdown-item" onclick={() => superSessionsOpen = false}>
              <span class="dropdown-item-title">Psychological Safety</span>
              <span class="dropdown-item-date">May 20</span>
              <span class="dropdown-item-desc">Tap into key drivers like resilience, self-awareness, collaboration, and accountability</span>
            </a>
          </div>
        {/if}
      </div>
      
      <div class="nav-dropdown">
        <button 
          class="nav-link dropdown-trigger"
          onclick={() => useCasesOpen = !useCasesOpen}
          aria-expanded={useCasesOpen}
        >
          Use Cases
          <svg class="dropdown-arrow" viewBox="0 0 24 24" width="16" height="16">
            <path d="M7 10l5 5 5-5" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
          </svg>
        </button>
        {#if useCasesOpen}
          <div class="dropdown-menu">
            <a href="/become-a-thought-leader" class="dropdown-item" onclick={() => useCasesOpen = false}>
              <span class="dropdown-item-title">HR Leaders</span>
              <span class="dropdown-item-desc">Boost culture without losing the soul</span>
            </a>
            <a href="/become-a-thought-leader" class="dropdown-item" onclick={() => useCasesOpen = false}>
              <span class="dropdown-item-title">Middle Managers</span>
              <span class="dropdown-item-desc">Ready to lead with impact</span>
            </a>
            <a href="/become-a-thought-leader" class="dropdown-item" onclick={() => useCasesOpen = false}>
              <span class="dropdown-item-title">Execs</span>
              <span class="dropdown-item-desc">Better alignment starts with better conversations</span>
            </a>
          </div>
        {/if}
      </div>
      
      <a href="/contact" class="nav-cta">Get in touch</a>
    </nav>
    
    <button 
      class="mobile-menu-toggle" 
      onclick={toggleMobileMenu}
      aria-label={mobileMenuOpen ? 'Close menu' : 'Open menu'}
      aria-expanded={mobileMenuOpen}
    >
      <span class="hamburger" class:open={mobileMenuOpen}></span>
    </button>
  </div>
  
  {#if mobileMenuOpen}
    <nav class="nav-mobile">
      <div class="mobile-nav-section">
        <button 
          class="mobile-nav-trigger"
          onclick={() => superSessionsOpen = !superSessionsOpen}
        >
          SuperSessions
          <svg class="dropdown-arrow" class:open={superSessionsOpen} viewBox="0 0 24 24" width="20" height="20">
            <path d="M7 10l5 5 5-5" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
          </svg>
        </button>
        {#if superSessionsOpen}
          <div class="mobile-submenu">
            <a href="/psych-safety" onclick={closeMobileMenu}>Psychological Safety · May 20</a>
          </div>
        {/if}
      </div>
      
      <div class="mobile-nav-section">
        <button 
          class="mobile-nav-trigger"
          onclick={() => useCasesOpen = !useCasesOpen}
        >
          Use Cases
          <svg class="dropdown-arrow" class:open={useCasesOpen} viewBox="0 0 24 24" width="20" height="20">
            <path d="M7 10l5 5 5-5" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
          </svg>
        </button>
        {#if useCasesOpen}
          <div class="mobile-submenu">
            <a href="/become-a-thought-leader" onclick={closeMobileMenu}>HR Leaders</a>
            <a href="/become-a-thought-leader" onclick={closeMobileMenu}>Middle Managers</a>
            <a href="/become-a-thought-leader" onclick={closeMobileMenu}>Execs</a>
          </div>
        {/if}
      </div>
      
      <a href="/contact" class="mobile-nav-cta" onclick={closeMobileMenu}>Get in touch</a>
    </nav>
  {/if}
</header>

<style>
  .header {
    position: sticky;
    top: 0;
    z-index: var(--z-sticky);
    background: transparent;
    padding: var(--space-4) 0;
  }
  
  .header-container {
    max-width: var(--container-max);
    margin: 0 auto;
    padding: 0 var(--container-padding);
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
  
  .logo {
    display: flex;
    align-items: center;
    color: var(--color-text-light);
    z-index: 10;
  }
  
  .logo-svg {
    height: 32px;
    width: auto;
  }
  
  /* Desktop Navigation */
  .nav-desktop {
    display: flex;
    align-items: center;
    gap: var(--space-2);
  }
  
  .nav-link {
    color: var(--color-text-light);
    padding: var(--space-2) var(--space-4);
    font-weight: var(--font-weight-medium);
    font-size: var(--font-size-sm);
    border-radius: var(--radius-lg);
    transition: background var(--transition-fast);
    background: none;
    border: none;
    cursor: pointer;
    font-family: inherit;
  }
  
  .nav-link:hover {
    background: rgba(255, 255, 255, 0.1);
    color: var(--color-text-light);
  }
  
  .dropdown-trigger {
    display: flex;
    align-items: center;
    gap: var(--space-1);
  }
  
  .dropdown-arrow {
    transition: transform var(--transition-fast);
  }
  
  .dropdown-arrow.open {
    transform: rotate(180deg);
  }
  
  .nav-dropdown {
    position: relative;
  }
  
  .dropdown-menu {
    position: absolute;
    top: 100%;
    left: 50%;
    transform: translateX(-50%);
    margin-top: var(--space-2);
    background: var(--color-background-light);
    border-radius: var(--radius-xl);
    box-shadow: var(--shadow-xl);
    padding: var(--space-4);
    min-width: 320px;
    z-index: var(--z-dropdown);
  }
  
  .dropdown-item {
    display: block;
    padding: var(--space-3);
    border-radius: var(--radius-lg);
    transition: background var(--transition-fast);
  }
  
  .dropdown-item:hover {
    background: var(--color-background);
    color: inherit;
  }
  
  .dropdown-item-title {
    display: block;
    font-weight: var(--font-weight-semibold);
    color: var(--color-primary-purple);
    margin-bottom: var(--space-1);
  }
  
  .dropdown-item-date {
    display: inline-block;
    font-size: var(--font-size-xs);
    color: var(--color-text-muted);
    margin-bottom: var(--space-1);
  }
  
  .dropdown-item-desc {
    display: block;
    font-size: var(--font-size-sm);
    color: var(--color-text-secondary);
    line-height: var(--line-height-snug);
  }
  
  .nav-cta {
    background: var(--color-background-light);
    color: var(--color-text-primary);
    padding: var(--space-2) var(--space-5);
    border-radius: var(--radius-full);
    font-weight: var(--font-weight-semibold);
    font-size: var(--font-size-sm);
    transition: all var(--transition-fast);
  }
  
  .nav-cta:hover {
    background: var(--color-text-light);
    color: var(--color-primary-purple);
    transform: translateY(-1px);
  }
  
  /* Mobile Menu Toggle */
  .mobile-menu-toggle {
    display: none;
    background: none;
    border: none;
    padding: var(--space-2);
    cursor: pointer;
    z-index: 10;
  }
  
  .hamburger {
    display: block;
    width: 24px;
    height: 2px;
    background: var(--color-text-light);
    position: relative;
    transition: background var(--transition-fast);
  }
  
  .hamburger::before,
  .hamburger::after {
    content: '';
    position: absolute;
    width: 24px;
    height: 2px;
    background: var(--color-text-light);
    left: 0;
    transition: transform var(--transition-fast);
  }
  
  .hamburger::before {
    top: -7px;
  }
  
  .hamburger::after {
    top: 7px;
  }
  
  .hamburger.open {
    background: transparent;
  }
  
  .hamburger.open::before {
    transform: translateY(7px) rotate(45deg);
  }
  
  .hamburger.open::after {
    transform: translateY(-7px) rotate(-45deg);
  }
  
  /* Mobile Navigation */
  .nav-mobile {
    display: none;
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: var(--color-gradient);
    padding: 100px var(--container-padding) var(--space-8);
    z-index: var(--z-sticky);
    overflow-y: auto;
  }
  
  .mobile-nav-section {
    border-bottom: 1px solid rgba(255, 255, 255, 0.2);
    padding: var(--space-4) 0;
  }
  
  .mobile-nav-trigger {
    display: flex;
    align-items: center;
    justify-content: space-between;
    width: 100%;
    color: var(--color-text-light);
    font-size: var(--font-size-xl);
    font-weight: var(--font-weight-semibold);
    background: none;
    border: none;
    cursor: pointer;
    font-family: inherit;
    padding: var(--space-2) 0;
  }
  
  .mobile-submenu {
    padding: var(--space-3) 0 var(--space-2) var(--space-4);
  }
  
  .mobile-submenu a {
    display: block;
    color: rgba(255, 255, 255, 0.85);
    padding: var(--space-2) 0;
    font-size: var(--font-size-base);
  }
  
  .mobile-nav-cta {
    display: inline-block;
    margin-top: var(--space-6);
    background: var(--color-background-light);
    color: var(--color-text-primary);
    padding: var(--space-3) var(--space-6);
    border-radius: var(--radius-full);
    font-weight: var(--font-weight-semibold);
  }
  
  @media (max-width: 768px) {
    .nav-desktop {
      display: none;
    }
    
    .mobile-menu-toggle {
      display: block;
    }
    
    .nav-mobile {
      display: block;
    }
  }
</style>
