<script>
  let activeSection = $state('executive-summary');
  let mobileOpen = $state(false);
  let scrolled = $state(false);

  const sections = [
    { id: 'hero', num: '▸', title: 'Top' },
    { id: 'executive-summary', num: 1, title: 'Executive Summary' },
    { id: 'issues-solutions', num: '▸', title: 'Issues & Solutions' },
    { id: 'pillar-1', num: 2, title: 'Pillar 1: Water Infrastructure' },
    { id: 'pillar-2', num: 3, title: 'Pillar 2: Port-Led Revolution' },
    { id: 'pillar-3', num: 4, title: 'Pillar 3: Industrial Revival' },
    { id: 'pillar-4', num: 5, title: 'Pillar 4: Urban Transformation' },
    { id: 'pillar-5', num: 6, title: 'Pillar 5: Agriculture' },
    { id: 'pillar-6', num: 7, title: 'Pillar 6: Connectivity & Transport' },
    { id: 'pillar-7', num: 8, title: 'Pillar 7: Tourism' },
    { id: 'pillar-8', num: 9, title: 'Pillar 8: Environment' },
    { id: 'gdp-impact', num: 10, title: 'GDP Impact' },
    { id: 'roadmap', num: 11, title: 'Implementation Roadmap' },
    { id: 'risk-matrix', num: 12, title: 'Risk Matrix' },
  ];

  function scrollTo(id) {
    const el = document.getElementById(id);
    if (el) {
      el.scrollIntoView({ behavior: 'smooth', block: 'start' });
      mobileOpen = false;
    }
  }

  function toggleMobile() {
    mobileOpen = !mobileOpen;
  }

  $effect(() => {
    const handleScroll = () => {
      scrolled = window.scrollY > 100;
    };
    
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            activeSection = entry.target.id;
          }
        });
      },
      { rootMargin: '-20% 0px -70% 0px', threshold: 0 }
    );

    sections.forEach((s) => {
      const el = document.getElementById(s.id);
      if (el) observer.observe(el);
    });

    window.addEventListener('scroll', handleScroll);

    return () => {
      observer.disconnect();
      window.removeEventListener('scroll', handleScroll);
    };
  });
</script>

<button class="mobile-toggle" class:scrolled onclick={toggleMobile} aria-label="Toggle table of contents">
  <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
    <rect y="3" width="20" height="2" rx="1" fill="currentColor"/>
    <rect y="9" width="14" height="2" rx="1" fill="currentColor"/>
    <rect y="15" width="18" height="2" rx="1" fill="currentColor"/>
  </svg>
</button>

{#if mobileOpen}
  <div class="mobile-overlay" onclick={toggleMobile}></div>
{/if}

<aside class="toc-sidebar" class:mobile-open={mobileOpen}>
  <div class="sidebar-header">
    <span class="sidebar-title">Contents</span>
    <button class="close-btn" onclick={toggleMobile} aria-label="Close menu">
      <svg width="18" height="18" viewBox="0 0 18 18" fill="none">
        <path d="M4 4L14 14M14 4L4 14" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
      </svg>
    </button>
  </div>
  <nav class="toc-nav">
    {#each sections as section}
      <button class="toc-item" class:active={activeSection === section.id} onclick={() => scrollTo(section.id)}>
        <span class="toc-num">{section.num}</span>
        <span class="toc-text">{section.title}</span>
        {#if activeSection === section.id}
          <span class="toc-indicator"></span>
        {/if}
      </button>
    {/each}
    <div style="margin-top:16px;padding:8px 12px;border-top:1px solid rgba(248,180,0,0.1)">
      <a href="/ideas" style="color:#3282b8;font-size:12px;text-decoration:none;display:block;padding:4px 0">💡 View Ideas</a>
      <a href="/corrections" style="color:#f59e0b;font-size:12px;text-decoration:none;display:block;padding:4px 0">🔧 View Corrections</a>
    </div>
  </nav>
</aside>

<style>
  .mobile-toggle {
    display: none; position: fixed; top: 16px; left: 16px; z-index: 1001;
    width: 44px; height: 44px; border-radius: 12px;
    background: rgba(10, 22, 40, 0.95); color: #f8b400;
    border: 1px solid rgba(248, 180, 0, 0.3); cursor: pointer;
    align-items: center; justify-content: center;
    backdrop-filter: blur(12px); transition: all 0.3s ease;
    box-shadow: 0 4px 16px rgba(0, 0, 0, 0.3);
  }
  .mobile-toggle:hover { background: rgba(15, 76, 117, 0.95); transform: scale(1.05); }
  .mobile-toggle.scrolled { background: rgba(10, 22, 40, 0.98); }

  .mobile-overlay {
    display: none; position: fixed; inset: 0;
    background: rgba(0, 0, 0, 0.5); z-index: 1002;
    backdrop-filter: blur(4px);
  }

  .toc-sidebar {
    position: fixed; top: 0; left: 0; width: 280px; height: 100vh;
    background: linear-gradient(180deg, #0a1628 0%, #0f2440 100%);
    padding: 100px 16px 24px; overflow-y: auto; z-index: 999;
    border-right: 1px solid rgba(248, 180, 0, 0.1);
  }
  .toc-sidebar::-webkit-scrollbar { width: 4px; }
  .toc-sidebar::-webkit-scrollbar-track { background: transparent; }
  .toc-sidebar::-webkit-scrollbar-thumb { background: rgba(50, 130, 184, 0.3); border-radius: 2px; }

  .sidebar-header {
    display: flex; align-items: center; justify-content: space-between;
    margin-bottom: 24px; padding: 0 4px;
  }
  .sidebar-title {
    font-family: 'Inter', sans-serif; font-size: 11px; font-weight: 700;
    text-transform: uppercase; letter-spacing: 2px; color: #f8b400;
  }
  .close-btn {
    display: none; width: 32px; height: 32px; border-radius: 8px;
    background: rgba(248, 180, 0, 0.1); color: #f8b400; border: none;
    cursor: pointer; align-items: center; justify-content: center;
    transition: background 0.2s;
  }
  .close-btn:hover { background: rgba(248, 180, 0, 0.2); }

  .toc-nav { display: flex; flex-direction: column; gap: 2px; }

  .toc-item {
    display: flex; align-items: center; gap: 10px; width: 100%;
    padding: 10px 12px; border-radius: 10px; background: transparent;
    border: none; cursor: pointer; text-align: left; transition: all 0.25s ease;
    position: relative;
  }
  .toc-item:hover { background: rgba(50, 130, 184, 0.12); }
  .toc-item.active { background: rgba(248, 180, 0, 0.08); }

  .toc-num {
    font-family: 'JetBrains Mono', monospace; font-size: 11px; font-weight: 500;
    color: #5a7a9a; min-width: 20px; transition: color 0.25s;
  }
  .toc-item.active .toc-num { color: #f8b400; }

  .toc-text {
    font-family: 'Inter', sans-serif; font-size: 13px; font-weight: 400;
    color: #8ba3be; line-height: 1.4; transition: color 0.25s;
  }
  .toc-item:hover .toc-text { color: #bbe1fa; }
  .toc-item.active .toc-text { color: #f0f4f8; font-weight: 500; }

  .toc-indicator {
    position: absolute; left: 0; top: 50%; transform: translateY(-50%);
    width: 3px; height: 24px; background: #f8b400; border-radius: 0 3px 3px 0;
  }

  @media (max-width: 1024px) {
    .mobile-toggle { display: flex; }
    .mobile-overlay { display: block; }
    .close-btn { display: flex; }
    .toc-sidebar {
      transform: translateX(-100%);
      transition: transform 0.35s cubic-bezier(0.4, 0, 0.2, 1);
      padding-top: 24px; z-index: 1003;
    }
    .toc-sidebar.mobile-open { transform: translateX(0); }
  }
</style>
