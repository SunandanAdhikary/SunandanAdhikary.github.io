---
layout: null
---
&lt;!DOCTYPE html&gt;
&lt;html lang=&quot;en&quot;&gt;
&lt;head&gt;
  &lt;meta charset=&quot;UTF-8&quot; /&gt;
  &lt;meta name=&quot;viewport&quot; content=&quot;width=device-width, initial-scale=1.0&quot; /&gt;
  &lt;title&gt;Sunandan Adhikary — Ph.D. Scholar, IIT Kharagpur&lt;/title&gt;
  &lt;link rel=&quot;preconnect&quot; href=&quot;https://fonts.googleapis.com&quot; /&gt;
  &lt;link rel=&quot;preconnect&quot; href=&quot;https://fonts.gstatic.com&quot; crossorigin /&gt;
  &lt;link href=&quot;https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&amp;display=swap&quot; rel=&quot;stylesheet&quot; /&gt;
  &lt;script src=&quot;\[suspicious link removed\]&quot;&gt;&lt;/script&gt;
  &lt;script src=&quot;https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js&quot;&gt;&lt;/script&gt;
  &lt;style&gt;
    :root {
      --outer-bg: #dcd8ce;
      --chrome-bg: #1e2b28;
      --chrome-text: #f1f5f3;
      --surface: #f7f4ec;
      --surface-subtle: #efeae0;
      --border: #dbd4c6;
      --text: #1f2624;
      --muted: #525e5a;
      --accent: #c85a44;
      --accent-hover: #b24934;
      --accent-soft: #f0dfd9;
      --accent-soft-text: #9d3e2b;
      --shadow: 0 4px 20px rgba(30, 43, 40, 0.07);
    }

    html.dark {
      --outer-bg: #0f1514;
      --chrome-bg: #151f1d;
      --chrome-text: #e8eeec;
      --surface: #182220;
      --surface-subtle: #1f2b28;
      --border: #2c3b37;
      --text: #e8eeec;
      --muted: #9eb0aa;
      --accent: #e6816b;
      --accent-hover: #f09581;
      --accent-soft: #332522;
      --accent-soft-text: #f0a392;
      --shadow: 0 4px 24px rgba(0, 0, 0, 0.35);
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    }

    body {
      margin: 0;
      background-color: var(--outer-bg);
      color: var(--text);
      transition: background-color 0.2s ease, color 0.2s ease;
      line-height: 1.65;
    }

    .site-shell {
      max-width: 980px;
      margin: 0 auto;
      background-color: var(--surface);
      min-height: 100vh;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      transition: background-color 0.2s ease, border-color 0.2s ease;
    }

    .chrome-bar {
      background-color: var(--chrome-bg);
      color: var(--chrome-text);
    }

    .accent-text {
      color: var(--accent);
    }

    .accent-link {
      color: var(--accent);
      text-decoration: none;
      transition: color 0.15s ease;
    }

    .accent-link:hover {
      color: var(--accent-hover);
      text-decoration: underline;
      text-underline-offset: 3px;
    }

    .accent-btn {
      background-color: var(--accent);
      color: #ffffff;
      transition: background-color 0.15s ease, transform 0.15s ease;
    }

    .accent-btn:hover {
      background-color: var(--accent-hover);
    }

    .surface-card {
      background-color: var(--surface-subtle);
      border: 1px solid var(--border);
      transition: border-color 0.15s ease, transform 0.15s ease;
    }

    .surface-card:hover {
      border-color: var(--accent);
    }

    .author-pill {
      background-color: var(--accent-soft);
      color: var(--accent-soft-text);
      padding: 1px 7px;
      border-radius: 9999px;
      font-style: italic;
      font-weight: 500;
    }

    .tab-btn {
      color: var(--muted);
      border-bottom: 2px solid transparent;
      transition: all 0.15s ease;
    }

    .tab-btn:hover {
      color: var(--text);
    }

    .tab-btn.active {
      background-color: var(--accent);
      color: #ffffff;
      border-radius: 6px 6px 0 0;
    }

    .header-tab-btn {
      color: rgba(255, 255, 255, 0.78);
      padding: 4px 10px;
      border-radius: 6px;
      font-size: 0.8125rem;
      font-weight: 500;
      transition: all 0.15s ease;
    }

    .header-tab-btn:hover {
      color: #ffffff;
      background-color: rgba(255, 255, 255, 0.08);
    }

    .header-tab-btn.active {
      background-color: var(--accent);
      color: #ffffff;
    }

    .filter-chip {
      border: 1px solid var(--border);
      color: var(--muted);
      background-color: var(--surface);
      transition: all 0.15s ease;
    }

    .filter-chip:hover {
      border-color: var(--accent);
      color: var(--text);
    }

    .filter-chip.active {
      background-color: var(--accent);
      border-color: var(--accent);
      color: #ffffff;
    }

    .social-btn {
      border: 1px solid var(--border);
      color: var(--accent);
      background-color: var(--surface-subtle);
      transition: all 0.15s ease;
    }

    .social-btn:hover {
      background-color: var(--accent);
      border-color: var(--accent);
      color: #ffffff;
      transform: translateY(-1px);
    }

    .footer-social-btn {
      border: 1px solid rgba(255, 255, 255, 0.18);
      color: var(--accent);
      background-color: rgba(255, 255, 255, 0.04);
      transition: all 0.15s ease;
    }

    .footer-social-btn:hover {
      background-color: var(--accent);
      border-color: var(--accent);
      color: #ffffff;
    }

    .timeline-line {
      border-left: 2px solid var(--border);
    }

    .timeline-dot {
      background-color: var(--accent);
      border: 3px solid var(--surface);
    }
  &lt;/style&gt;
&lt;/head&gt;
&lt;body&gt;
  &lt;div id=&quot;top&quot; class=&quot;site-shell&quot;&gt;
    &lt;!-- Sticky Header --&gt;
    &lt;header class=&quot;chrome-bar sticky top-0 z-40 border-b border-white/10&quot;&gt;
      &lt;div class=&quot;px-5 sm:px-8 h-14 flex items-center justify-between gap-4&quot;&gt;
        &lt;a href=&quot;#top&quot; class=&quot;font-semibold text-base tracking-tight flex items-center gap-2 text-white hover:opacity-90 flex-shrink-0&quot;&gt;
          &lt;span class=&quot;w-2.5 h-2.5 rounded-full inline-block&quot; style=&quot;background-color: var(--accent);&quot;&gt;&lt;/span&gt;
          &lt;span&gt;Sunandan’s &lt;span class=&quot;accent-text&quot;&gt;Home&lt;/span&gt;&lt;/span&gt;
        &lt;/a&gt;

        <!-- Sticky Scrolled Tabs (hidden while mid-page tabs are visible) -->
        <nav id="headerTabs" class="hidden md:hidden items-center gap-1.5" aria-label="Scrolled section navigation">
          <button type="button" data-tab="research" class="header-tab-btn active">Research</button>
          <button type="button" data-tab="tools" class="header-tab-btn">Tools Developed</button>
          <button type="button" data-tab="academics" class="header-tab-btn">Academics</button>
          <button type="button" data-tab="experience" class="header-tab-btn">Work Experiences</button>
        </nav>

        <!-- Right Header Controls (always keeps Blogs & Mode) -->
        <div class="hidden md:flex items-center gap-5 text-sm font-medium flex-shrink-0">
          <a href="https://sunandanadhikary.github.io/blogs/" target="_blank" rel="noopener noreferrer" class="accent-text hover:underline underline-offset-4">Blogs</a>
          <button id="themeToggleDesktop" type="button" aria-label="Toggle color mode" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md border border-white/20 text-xs font-medium text-white hover:bg-white/10 transition-colors">
            <i data-lucide="moon" class="w-3.5 h-3.5"></i>
            <span id="themeLabelDesktop">Mode</span>
          </button>
        </div>

        <!-- Mobile Controls -->
        <div class="flex md:hidden items-center gap-2">
          <a href="https://sunandanadhikary.github.io/blogs/" target="_blank" rel="noopener noreferrer" class="text-xs font-medium accent-text px-2 py-1">Blogs</a>
          <button id="themeToggleMobile" type="button" aria-label="Toggle color mode" class="p-2 rounded-md border border-white/20 text-white hover:bg-white/10">
            <i data-lucide="moon" class="w-4 h-4"></i>
          </button>
          <button id="mobileMenuBtn" type="button" aria-label="Open menu" aria-expanded="false" class="p-2 rounded-md border border-white/20 text-white hover:bg-white/10 hidden">
            <i data-lucide="menu" class="w-4 h-4"></i>
          </button>
        </div>
      </div>

      <!-- Mobile Drawer (shown when scrolled past tabs) -->
      <div id="mobileMenu" class="hidden md:hidden px-5 pb-4 pt-2 border-t border-white/10 space-y-1.5 text-sm">
        <button type="button" data-tab="research" class="header-tab-btn block w-full text-left active">Research</button>
        <button type="button" data-tab="tools" class="header-tab-btn block w-full text-left">Tools Developed</button>
        <button type="button" data-tab="academics" class="header-tab-btn block w-full text-left">Academics</button>
        <button type="button" data-tab="experience" class="header-tab-btn block w-full text-left">Work Experiences</button>
      </div>
    </header>

    <!-- Main Content -->
    <main class="flex-1 px-5 sm:px-8 py-8 space-y-8">
      <!-- Hero / Profile Card -->
      <section aria-label="Profile" class="rounded-xl p-5 sm:p-7 border" style="border-color: var(--border); background-color: var(--surface);">
        <div class="flex flex-col md:flex-row gap-6 sm:gap-8 items-start">
          <!-- Left: Avatar & Socials -->
          <div class="w-full md:w-52 flex-shrink-0 flex flex-col items-center">
            <div class="w-40 h-44 rounded-xl overflow-hidden flex items-center justify-center shadow-sm relative" style="border: 2px solid var(--accent); background-color: var(--surface-subtle);">
              <img src="https://sunandanadhikary.github.io/assets/images/me.jpg" alt="Sunandan Adhikary" class="w-full h-full object-cover" onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';" />
              <div style="display:none;" class="w-full h-full items-center justify-center">
                <svg viewBox="0 0 160 176" class="w-full h-full" aria-label="Sunandan Adhikary monogram">
                  <rect width="160" height="176" fill="none" />
                  <circle cx="80" cy="64" r="30" fill="none" stroke="currentColor" stroke-width="2.5" style="color: var(--accent);" opacity="0.85" />
                  <path d="M36 144c4-24 22-36 44-36s40 12 44 36" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" style="color: var(--accent);" opacity="0.85" />
                  <text x="80" y="72" text-anchor="middle" font-size="22" font-weight="700" fill="currentColor" style="color: var(--text); font-family: Inter, sans-serif;">SA</text>
                </svg>
              </div>
            </div>
            <div class="mt-4 flex items-center justify-center gap-1.5">
              <button type="button" id="copyPrimaryEmailBtn" title="Copy primary email" class="social-btn w-8 h-8 rounded-lg flex items-center justify-center" aria-label="Copy email">
                <i data-lucide="mail" class="w-4 h-4"></i>
              </button>
              <a href="https://github.com/SunandanAdhikary" target="_blank" rel="noopener noreferrer" title="GitHub" class="social-btn w-8 h-8 rounded-lg flex items-center justify-center" aria-label="GitHub">
                <i data-lucide="code-2" class="w-4 h-4"></i>
              </a>
              <a href="https://scholar.google.com/citations?user=VsnaXGoAAAAJ&hl=en" target="_blank" rel="noopener noreferrer" title="Google Scholar" class="social-btn w-8 h-8 rounded-lg flex items-center justify-center" aria-label="Google Scholar">
                <i data-lucide="graduation-cap" class="w-4 h-4"></i>
              </a>
              <a href="https://in.linkedin.com/in/sunandan-adhikary" target="_blank" rel="noopener noreferrer" title="LinkedIn" class="social-btn w-8 h-8 rounded-lg flex items-center justify-center" aria-label="LinkedIn">
                <i data-lucide="linkedin" class="w-4 h-4"></i>
              </a>
              <a href="https://www.youtube.com/channel/UCTzpx5WoEU6FYKBzrQEkymg" target="_blank" rel="noopener noreferrer" title="YouTube" class="social-btn w-8 h-8 rounded-lg flex items-center justify-center" aria-label="YouTube">
                <i data-lucide="youtube" class="w-4 h-4"></i>
              </a>
            </div>
          </div>

          <!-- Right: Bio & Metadata -->
          <div class="flex-1 min-w-0">
            <div class="mb-2">
              <h1 class="text-2xl sm:text-3xl font-bold tracking-tight">
                Sunandan <span class="accent-text">Adhikary</span>
              </h1>
            </div>

            <div class="space-y-1.5 text-sm mb-4" style="color: var(--muted);">
              <div class="flex items-center gap-2">
                <i data-lucide="award" class="w-4 h-4 flex-shrink-0 accent-text"></i>
                <span>Ph.D. Scholar</span>
              </div>
              <div class="flex items-center gap-2">
                <i data-lucide="building-2" class="w-4 h-4 flex-shrink-0 accent-text"></i>
                <span>Department of Computer Science and Engineering, Indian Institute of Technology, Kharagpur</span>
              </div>
              <div class="flex flex-wrap items-center gap-x-2 gap-y-1">
                <i data-lucide="at-sign" class="w-4 h-4 flex-shrink-0 accent-text"></i>
                <button type="button" data-copy-email="mesunandan@gmail.com" class="email-copy accent-link font-medium text-left">mesunandan@gmail.com</button>
                <span>/</span>
                <button type="button" data-copy-email="mesunandan@kgpian.iitkgp.ac.in" class="email-copy accent-link font-medium text-left">mesunandan@kgpian.iitkgp.ac.in</button>
              </div>
            </div>

            <p class="text-sm sm:text-[15px]" style="color: var(--text);">
              <strong class="font-semibold">Bio:</strong>
              I am a Ph.D. scholar in the Department of Computer Science and Engineering at IIT Kharagpur (supervised by <a href="https://www.iitkgp.ac.in/department/CS/faculty/cs-soumya" target="_blank" rel="noopener noreferrer" class="accent-link font-medium">Prof. Soumyajit Dey</a>), affiliated with the <a href="https://cse.iitkgp.ac.in/resgrp/hiprc/" target="_blank" rel="noopener noreferrer" class="accent-link font-medium">High-Performance Real-time Computing (HiPRC) Lab</a> and the <a href="https://cse.iitkgp.ac.in/resgrp/fmres/public_html/" target="_blank" rel="noopener noreferrer" class="accent-link font-medium">Formal Methods Research Group</a>. I am a Prime Minister’s Research Fellow. My research explores the intersection of formal methods, control theory, and real-time scheduling to develop safe, secure, and resource-aware cyber-physical system (CPS) design strategies. I received an M.S. (by Research) degree from the department of CSE, IIT Kharagpur, in 2021 (supervised by <a href="https://www.iitkgp.ac.in/department/CS/faculty/cs-soumya" target="_blank" rel="noopener noreferrer" class="accent-link font-medium">Prof. Soumyajit Dey</a> and <a href="https://www.iitkgp.ac.in/department/CS/faculty/cs-aritrah" target="_blank" rel="noopener noreferrer" class="accent-link font-medium">Prof. Aritra Hazra</a>) and a B.Tech. in Electronics and Communication Engineering from Kalyani Government Engineering College in 2015. Before joining IIT Kharagpur, I served as a systems engineer at Tata Consultancy Services for three years. As a research engineer at IIT Kharagpur, I have also worked on several collaborative projects with organisations including Indian Railways and Bosch. [<a href="https://sunandanadhikary.github.io/assets/Sunandan_Adhikary_Resume.pdf" target="_blank" rel="noopener noreferrer" class="accent-link font-medium">Short Resume (1-Page PDF)</a> · <a href="https://sunandanadhikary.github.io/assets/Sunandan_Adhikary_CV.pdf" target="_blank" rel="noopener noreferrer" class="accent-link font-medium">Detailed CV (PDF)</a>]
            </p>
          </div>
        </div>
      </section>

      <!-- Mid-Page Tab Switcher (Observed for Sticky Header Swap) -->
      <div id="midTabSentinel">
        <div class="flex flex-wrap items-center justify-center gap-1 sm:gap-2 border-b-2 pb-0" style="border-color: var(--accent);" role="tablist" aria-label="Profile sections">
          <button type="button" role="tab" data-tab="research" class="tab-btn active px-4 py-2 text-sm font-medium">Research</button>
          <button type="button" role="tab" data-tab="tools" class="tab-btn px-4 py-2 text-sm font-medium">Tools Developed</button>
          <button type="button" role="tab" data-tab="academics" class="tab-btn px-4 py-2 text-sm font-medium">Academics</button>
          <button type="button" role="tab" data-tab="experience" class="tab-btn px-4 py-2 text-sm font-medium">Work Experiences</button>
        </div>
      </div>

      <!-- TAB 1: RESEARCH & RECENT PUBLICATIONS -->
      <section id="section-research" class="tab-panel space-y-8">
        <!-- Research Areas -->
        <div>
          <h2 class="text-xl font-bold mb-3">Research Areas</h2>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1 rounded-full text-xs sm:text-sm font-medium" style="background-color: var(--accent-soft); color: var(--accent-soft-text);">Formal Methods</span>
            <span class="px-3 py-1 rounded-full text-xs sm:text-sm font-medium" style="background-color: var(--accent-soft); color: var(--accent-soft-text);">Control Systems</span>
            <span class="px-3 py-1 rounded-full text-xs sm:text-sm font-medium" style="background-color: var(--accent-soft); color: var(--accent-soft-text);">Safe Reinforcement Learning</span>
            <span class="px-3 py-1 rounded-full text-xs sm:text-sm font-medium" style="background-color: var(--accent-soft); color: var(--accent-soft-text);">CPS Safety &amp; Security</span>
          </div>
        </div>

        <!-- Grouped Research Pillars: Research Domains & Application Areas -->
        <div class="space-y-5">
          <h2 class="text-xl font-bold">Research Pillars</h2>

          <div>
            <h3 class="text-xs font-semibold uppercase tracking-wider mb-2.5" style="color: var(--muted);">Research Domains</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3.5">
              <div class="surface-card rounded-xl p-3.5">
                <div class="flex items-center gap-2 mb-1">
                  <i data-lucide="cpu" class="w-4 h-4 accent-text"></i>
                  <h4 class="font-semibold text-sm">Control Scheduling</h4>
                </div>
                <p class="text-xs sm:text-sm" style="color: var(--muted);">Performance-aware dynamic and multi-rate scheduling for real-time control tasks.</p>
              </div>
              <div class="surface-card rounded-xl p-3.5">
                <div class="flex items-center gap-2 mb-1">
                  <i data-lucide="shield-check" class="w-4 h-4 accent-text"></i>
                  <h4 class="font-semibold text-sm">Formal Verification</h4>
                </div>
                <p class="text-xs sm:text-sm" style="color: var(--muted);">SMT-based safety verification and reachability-based resilience quantification.</p>
              </div>
              <div class="surface-card rounded-xl p-3.5">
                <div class="flex items-center gap-2 mb-1">
                  <i data-lucide="lock" class="w-4 h-4 accent-text"></i>
                  <h4 class="font-semibold text-sm">Timing &amp; CAN Security</h4>
                </div>
                <p class="text-xs sm:text-sm" style="color: var(--muted);">Attack-aware scheduling and CAN message obfuscation against timing and bus-off attacks.</p>
              </div>
              <div class="surface-card rounded-xl p-3.5">
                <div class="flex items-center gap-2 mb-1">
                  <i data-lucide="activity" class="w-4 h-4 accent-text"></i>
                  <h4 class="font-semibold text-sm">Attack Detection</h4>
                </div>
                <p class="text-xs sm:text-sm" style="color: var(--muted);">Adaptive CUSUM residue analysis and RL-based parameterisation for stealthy FDI detection.</p>
              </div>
              <div class="surface-card rounded-xl p-3.5">
                <div class="flex items-center gap-2 mb-1">
                  <i data-lucide="layers" class="w-4 h-4 accent-text"></i>
                  <h4 class="font-semibold text-sm">Safe Control Synthesis</h4>
                </div>
                <p class="text-xs sm:text-sm" style="color: var(--muted);">Lyapunov-barrier fallback controllers with Simplex architecture for timely recovery.</p>
              </div>
              <div class="surface-card rounded-xl p-3.5">
                <div class="flex items-center gap-2 mb-1">
                  <i data-lucide="bot" class="w-4 h-4 accent-text"></i>
                  <h4 class="font-semibold text-sm">Safe Reinforcement Learning</h4>
                </div>
                <p class="text-xs sm:text-sm" style="color: var(--muted);">Real-time attack mitigation and safety assurance in learning-enabled CPS.</p>
              </div>
            </div>
          </div>

          <div>
            <h3 class="text-xs font-semibold uppercase tracking-wider mb-2.5" style="color: var(--muted);">Application Areas</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div class="surface-card rounded-xl p-3.5">
                <div class="flex items-center gap-2 mb-1">
                  <i data-lucide="car" class="w-4 h-4 accent-text"></i>
                  <h4 class="font-semibold text-sm">Connected Vehicles &amp; Platoons</h4>
                </div>
                <p class="text-xs sm:text-sm" style="color: var(--muted);">V2X platoon FDI security evaluation and RSU placement optimization.</p>
              </div>
              <div class="surface-card rounded-xl p-3.5">
                <div class="flex items-center gap-2 mb-1">
                  <i data-lucide="zap" class="w-4 h-4 accent-text"></i>
                  <h4 class="font-semibold text-sm">Smart Grids</h4>
                </div>
                <p class="text-xs sm:text-sm" style="color: var(--muted);">Targeted attack synthesis and adaptive voltage protection against load alterations.</p>
              </div>
            </div>
          </div>
        </div>

        <!-- PhD Research Summary -->
        <div>
          <h2 class="text-xl font-bold mb-2">PhD Research Summary</h2>
          <p class="text-sm sm:text-[15px]" style="color: var(--muted);">
            Modern safety-critical Cyber-Physical Systems (CPS), such as autonomous vehicles and industrial microgrids, require robust designs to guarantee reliable operation despite hardware limitations, runtime faults, and adversarial vulnerabilities. My doctoral research focuses on design-space exploration to quantify and enhance embedded CPS resilience through structured reachability analysis, resource-aware network and task scheduling, stealthy attack detection, secure CAN execution strategies, and Lyapunov-based fallback control architectures.
          </p>
        </div>

        <!-- Recent Publications -->
        <div id="publications-anchor" class="pt-2">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
            <h2 class="text-xl font-bold">Recent Publications</h2>
            <div class="flex flex-wrap items-center gap-1.5">
              <button type="button" data-pub-type="all" class="filter-chip active px-3 py-1 rounded-full text-xs font-medium">All</button>
              <button type="button" data-pub-type="journal" class="filter-chip px-3 py-1 rounded-full text-xs font-medium">Journals</button>
              <button type="button" data-pub-type="conference" class="filter-chip px-3 py-1 rounded-full text-xs font-medium">Conferences</button>
              <button type="button" data-pub-type="preprint" class="filter-chip px-3 py-1 rounded-full text-xs font-medium">Preprints</button>
            </div>
          </div>

          <ol id="publicationsList" class="space-y-3.5 list-none pl-0"></ol>

          <div class="mt-6 text-center">
            <a href="https://scholar.google.com/citations?user=VsnaXGoAAAAJ&hl=en" target="_blank" rel="noopener noreferrer" class="accent-btn inline-flex items-center gap-2 px-5 py-2.5 rounded-lg text-sm font-medium shadow-sm">
              <i data-lucide="external-link" class="w-4 h-4"></i>
              <span>View All Publications on Google Scholar</span>
            </a>
          </div>
        </div>
      </section>

      <!-- TAB 2: TOOLS DEVELOPED -->
      <section id="section-tools" class="tab-panel hidden space-y-6">
        <div>
          <h2 class="text-xl font-bold mb-2">Tools Developed</h2>
          <p class="text-sm" style="color: var(--muted);">Open-source verification and control-scheduling synthesis toolchains developed during my research at IIT Kharagpur.</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <article class="surface-card rounded-xl p-5 flex flex-col justify-between gap-4">
            <div>
              <div class="flex items-center justify-between gap-2 mb-2">
                <h3 class="font-bold text-base">SaVerECS</h3>
                <span class="text-xs font-medium px-2.5 py-0.5 rounded-full" style="background-color: var(--accent-soft); color: var(--accent-soft-text);">IEEE ESL 2020</span>
              </div>
              <p class="text-sm" style="color: var(--muted);">
                Safety Verification of Embedded Control Software: an SMT-based verification toolchain for closed-loop embedded control software running with non-linear plants under environmental noises and timing uncertainties (delays, jitters), developed under an MHRD-funded project led by PIs <a href="https://cse.iitkgp.ac.in/~pallab/" target="_blank" rel="noopener noreferrer" class="accent-link font-medium">Prof. Pallab Dasgupta</a>, <a href="https://www.iitkgp.ac.in/department/CS/faculty/cs-soumya" target="_blank" rel="noopener noreferrer" class="accent-link font-medium">Prof. Soumyajit Dey</a>, and <a href="https://www.iitkgp.ac.in/department/CS/faculty/cs-aritrah" target="_blank" rel="noopener noreferrer" class="accent-link font-medium">Prof. Aritra Hazra</a>.
              </p>
            </div>
            <div class="flex flex-wrap items-center gap-3 text-xs font-medium pt-2 border-t" style="border-color: var(--border);">
              <a href="https://github.com/SunandanAdhikary/SaverECS" target="_blank" rel="noopener noreferrer" class="accent-link inline-flex items-center gap-1">
                <i data-lucide="code-2" class="w-3.5 h-3.5"></i>
                <span>GitHub Repository</span>
              </a>
              <a href="https://saverecs.github.io/" target="_blank" rel="noopener noreferrer" class="accent-link inline-flex items-center gap-1">
                <i data-lucide="globe" class="w-3.5 h-3.5"></i>
                <span>Project Page</span>
              </a>
            </div>
          </article>

          <article class="surface-card rounded-xl p-5 flex flex-col justify-between gap-4">
            <div>
              <div class="flex items-center justify-between gap-2 mb-2">
                <h3 class="font-bold text-base">safe_weaklyHard_synth</h3>
                <span class="text-xs font-medium px-2.5 py-0.5 rounded-full" style="background-color: var(--accent-soft); color: var(--accent-soft-text);">EMSOFT</span>
              </div>
              <p class="text-sm" style="color: var(--muted);">
                Control-scheduling co-design and safe weakly-hard synthesis toolchain for cyber-physical control systems (MIT License).
              </p>
            </div>
            <div class="flex flex-wrap items-center gap-3 text-xs font-medium pt-2 border-t" style="border-color: var(--border);">
              <a href="https://github.com/SunandanAdhikary/safe_weaklyHard_synth" target="_blank" rel="noopener noreferrer" class="accent-link inline-flex items-center gap-1">
                <i data-lucide="code-2" class="w-3.5 h-3.5"></i>
                <span>GitHub Repository</span>
              </a>
            </div>
          </article>
        </div>
      </section>

      <!-- TAB 3: ACADEMICS -->
      <section id="section-academics" class="tab-panel hidden space-y-8">
        <div>
          <h2 class="text-xl font-bold mb-4">Education</h2>
          <div class="timeline-line pl-5 space-y-5 ml-2">
            <div class="relative">
              <span class="timeline-dot w-3 h-3 rounded-full absolute -left-[27px] top-1.5"></span>
              <div class="flex flex-wrap items-baseline justify-between gap-2">
                <h3 class="font-semibold text-base">Ph.D. in Computer Science &amp; Engineering (Ongoing)</h3>
                <span class="text-xs font-medium px-2.5 py-0.5 rounded-full" style="background-color: var(--accent-soft); color: var(--accent-soft-text);">2021 – Present</span>
              </div>
              <p class="text-sm font-medium accent-text">Indian Institute of Technology, Kharagpur</p>
              <p class="text-sm mt-1" style="color: var(--muted);">Thesis: <em>Development of safe and secure control strategies for CPS</em> · Advisor: Prof. Soumyajit Dey</p>
            </div>

            <div class="relative">
              <span class="timeline-dot w-3 h-3 rounded-full absolute -left-[27px] top-1.5"></span>
              <div class="flex flex-wrap items-baseline justify-between gap-2">
                <h3 class="font-semibold text-base">M.S. (by Research) in Computer Science &amp; Engineering</h3>
                <span class="text-xs font-medium px-2.5 py-0.5 rounded-full" style="background-color: var(--surface-subtle); border: 1px solid var(--border); color: var(--muted);">2018 – 2021 · CGPA 9.33/10</span>
              </div>
              <p class="text-sm font-medium accent-text">Indian Institute of Technology, Kharagpur</p>
              <p class="text-sm mt-1" style="color: var(--muted);">Thesis: <em>Exploring Platform Aware Formal Methods for Safe and Secure Cyber-Physical Systems</em> · Advisors: Prof. Soumyajit Dey, Prof. Aritra Hazra</p>
            </div>

            <div class="relative">
              <span class="timeline-dot w-3 h-3 rounded-full absolute -left-[27px] top-1.5"></span>
              <div class="flex flex-wrap items-baseline justify-between gap-2">
                <h3 class="font-semibold text-base">B.Tech. in Electronics &amp; Communication Engineering</h3>
                <span class="text-xs font-medium px-2.5 py-0.5 rounded-full" style="background-color: var(--surface-subtle); border: 1px solid var(--border); color: var(--muted);">2011 – 2015 · CGPA 8.18/10</span>
              </div>
              <p class="text-sm font-medium accent-text">Kalyani Government Engineering College</p>
            </div>

            <div class="relative">
              <span class="timeline-dot w-3 h-3 rounded-full absolute -left-[27px] top-1.5"></span>
              <div class="flex flex-wrap items-baseline justify-between gap-2">
                <h3 class="font-semibold text-base">Higher Secondary (90%) &amp; Secondary (87%)</h3>
                <span class="text-xs font-medium px-2.5 py-0.5 rounded-full" style="background-color: var(--surface-subtle); border: 1px solid var(--border); color: var(--muted);">2004 – 2011</span>
              </div>
              <p class="text-sm font-medium accent-text">Krishnath College School</p>
              <p class="text-sm mt-1" style="color: var(--muted);">Science stream (Mathematics, Physics, Chemistry)</p>
            </div>
          </div>
        </div>

        <!-- Technical Proficiencies -->
        <div>
          <h2 class="text-xl font-bold mb-3">Proficiencies</h2>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div class="surface-card rounded-xl p-4">
              <h3 class="font-semibold text-sm mb-2">Programming Languages</h3>
              <p class="text-sm" style="color: var(--muted);">C, Embedded C, C++, Python, Java, PHP</p>
            </div>
            <div class="surface-card rounded-xl p-4">
              <h3 class="font-semibold text-sm mb-2">Verification &amp; Formal Methods</h3>
              <p class="text-sm" style="color: var(--muted);">Z3, dReal, CBMC, Flow*</p>
            </div>
            <div class="surface-card rounded-xl p-4">
              <h3 class="font-semibold text-sm mb-2">Control, Optimization &amp; ML</h3>
              <p class="text-sm" style="color: var(--muted);">MATLAB, Simulink, Gurobi, Mosek, OpenAI Gym</p>
            </div>
            <div class="surface-card rounded-xl p-4">
              <h3 class="font-semibold text-sm mb-2">Tools &amp; Spoken Languages</h3>
              <p class="text-sm" style="color: var(--muted);">Git, LaTeX, Jekyll · Bengali, English, Hindi</p>
            </div>
          </div>
        </div>

        <!-- Achievements -->
        <div>
          <h2 class="text-xl font-bold mb-3">Honors &amp; Achievements</h2>
          <ul class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-sm list-none pl-0">
            <li class="surface-card rounded-lg px-3.5 py-2.5 flex items-center gap-2"><i data-lucide="award" class="w-4 h-4 accent-text flex-shrink-0"></i><span>Prime Minister’s Research Fellowship (PMRF)</span></li>
            <li class="surface-card rounded-lg px-3.5 py-2.5 flex items-center gap-2"><i data-lucide="award" class="w-4 h-4 accent-text flex-shrink-0"></i><span>National Merit Scholarships</span></li>
            <li class="surface-card rounded-lg px-3.5 py-2.5 flex items-center gap-2"><i data-lucide="trophy" class="w-4 h-4 accent-text flex-shrink-0"></i><span>National Talent Search Medals</span></li>
            <li class="surface-card rounded-lg px-3.5 py-2.5 flex items-center gap-2"><i data-lucide="cpu" class="w-4 h-4 accent-text flex-shrink-0"></i><span>Robotics Competition Rankings</span></li>
            <li class="surface-card rounded-lg px-3.5 py-2.5 flex items-center gap-2"><i data-lucide="sparkles" class="w-4 h-4 accent-text flex-shrink-0"></i><span>National &amp; State Level Drawing Contests</span></li>
            <li class="surface-card rounded-lg px-3.5 py-2.5 flex items-center gap-2"><i data-lucide="help-circle" class="w-4 h-4 accent-text flex-shrink-0"></i><span>State Level Quiz Contests</span></li>
          </ul>
        </div>
      </section>

      <!-- TAB 4: WORK EXPERIENCES -->
      <section id="section-experience" class="tab-panel hidden space-y-6">
        <h2 class="text-xl font-bold">Research, Teaching &amp; Industry Experience</h2>
        <div class="timeline-line pl-5 space-y-6 ml-2">
          <div class="relative">
            <span class="timeline-dot w-3 h-3 rounded-full absolute -left-[27px] top-1.5"></span>
            <div class="flex flex-wrap items-baseline justify-between gap-2">
              <h3 class="font-semibold text-base">Research Engineer &amp; Teaching Assistant</h3>
              <span class="text-xs font-medium px-2.5 py-0.5 rounded-full" style="background-color: var(--accent-soft); color: var(--accent-soft-text);">2021 – Present</span>
            </div>
            <p class="text-sm font-medium accent-text">Indian Institute of Technology, Kharagpur</p>
            <p class="text-sm mt-1.5" style="color: var(--muted);">Worked on collaborative industry-academic projects with Indian Railways and Bosch. Served as Teaching Assistant for 6 CSE courses:</p>
            <div class="flex flex-wrap gap-1.5 mt-2">
              <span class="text-xs px-2.5 py-1 rounded-md surface-card">Compilers Theory &amp; Lab</span>
              <span class="text-xs px-2.5 py-1 rounded-md surface-card">Formal Languages &amp; Automata Theory</span>
              <span class="text-xs px-2.5 py-1 rounded-md surface-card">Computer Organization &amp; Architecture Lab</span>
              <span class="text-xs px-2.5 py-1 rounded-md surface-card">High-Performance Computer Architecture</span>
              <span class="text-xs px-2.5 py-1 rounded-md surface-card">Computational Foundations of CPS</span>
              <span class="text-xs px-2.5 py-1 rounded-md surface-card">Programming &amp; Data Structures Theory</span>
            </div>
          </div>

          <div class="relative">
            <span class="timeline-dot w-3 h-3 rounded-full absolute -left-[27px] top-1.5"></span>
            <div class="flex flex-wrap items-baseline justify-between gap-2">
              <h3 class="font-semibold text-base">Research Consultant</h3>
              <span class="text-xs font-medium px-2.5 py-0.5 rounded-full" style="background-color: var(--surface-subtle); border: 1px solid var(--border); color: var(--muted);">Feb 2018 – 2021</span>
            </div>
            <p class="text-sm font-medium accent-text">Indian Institute of Technology, Kharagpur</p>
            <p class="text-sm mt-1" style="color: var(--muted);">MHRD-funded project under Prof. Pallab Dasgupta, Prof. Soumyajit Dey, and Prof. Aritra Hazra. Built a toolchain for SMT-based verification of closed-loop control software with timing anomalies.</p>
          </div>

          <div class="relative">
            <span class="timeline-dot w-3 h-3 rounded-full absolute -left-[27px] top-1.5"></span>
            <div class="flex flex-wrap items-baseline justify-between gap-2">
              <h3 class="font-semibold text-base">System Engineer</h3>
              <span class="text-xs font-medium px-2.5 py-0.5 rounded-full" style="background-color: var(--surface-subtle); border: 1px solid var(--border); color: var(--muted);">Aug 2015 – Feb 2018</span>
            </div>
            <p class="text-sm font-medium accent-text">Tata Consultancy Services · Kolkata &amp; Chennai</p>
            <p class="text-sm mt-1" style="color: var(--muted);">Analysis and development of Business Intelligence applications for British Airways and Pizza Hut International using Java.</p>
          </div>

          <div class="relative">
            <span class="timeline-dot w-3 h-3 rounded-full absolute -left-[27px] top-1.5"></span>
            <div class="flex flex-wrap items-baseline justify-between gap-2">
              <h3 class="font-semibold text-base">Engineering Intern</h3>
              <span class="text-xs font-medium px-2.5 py-0.5 rounded-full" style="background-color: var(--surface-subtle); border: 1px solid var(--border); color: var(--muted);">Jan 2013 – Aug 2014</span>
            </div>
            <p class="text-sm font-medium accent-text">Bharat Sanchar Nigam Limited (BSNL)</p>
            <p class="text-sm mt-1" style="color: var(--muted);">Employability Enhancement Training Program in communication technologies and tools.</p>
          </div>

          <div class="relative">
            <span class="timeline-dot w-3 h-3 rounded-full absolute -left-[27px] top-1.5"></span>
            <div class="flex flex-wrap items-baseline justify-between gap-2">
              <h3 class="font-semibold text-base">Summer Trainee</h3>
              <span class="text-xs font-medium px-2.5 py-0.5 rounded-full" style="background-color: var(--surface-subtle); border: 1px solid var(--border); color: var(--muted);">Jul – Aug 2013</span>
            </div>
            <p class="text-sm font-medium accent-text">Airport Authority of India, Kolkata</p>
            <p class="text-sm mt-1" style="color: var(--muted);">Hands-on experience with electronics and communication instruments in airport operations.</p>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="chrome-bar px-5 sm:px-8 py-6 text-center space-y-4">
      <p class="text-xs sm:text-sm italic text-white/80 max-w-xl mx-auto">
        “Here’s to the fools who dream, Crazy as they may seem. Here’s to the hearts that ache. Here’s to the mess we make!”
      </p>
      <div class="flex items-center justify-center gap-2.5">
        <button type="button" data-copy-email="mesunandan@gmail.com" class="email-copy footer-social-btn w-8 h-8 rounded-lg flex items-center justify-center" aria-label="Copy email">
          <i data-lucide="mail" class="w-4 h-4"></i>
        </button>
        <a href="https://github.com/SunandanAdhikary" target="_blank" rel="noopener noreferrer" class="footer-social-btn w-8 h-8 rounded-lg flex items-center justify-center" aria-label="GitHub">
          <i data-lucide="code-2" class="w-4 h-4"></i>
        </a>
        <a href="https://scholar.google.com/citations?user=VsnaXGoAAAAJ&hl=en" target="_blank" rel="noopener noreferrer" class="footer-social-btn w-8 h-8 rounded-lg flex items-center justify-center" aria-label="Google Scholar">
          <i data-lucide="graduation-cap" class="w-4 h-4"></i>
        </a>
        <a href="https://in.linkedin.com/in/sunandan-adhikary" target="_blank" rel="noopener noreferrer" class="footer-social-btn w-8 h-8 rounded-lg flex items-center justify-center" aria-label="LinkedIn">
          <i data-lucide="linkedin" class="w-4 h-4"></i>
        </a>
        <a href="https://www.youtube.com/channel/UCTzpx5WoEU6FYKBzrQEkymg" target="_blank" rel="noopener noreferrer" class="footer-social-btn w-8 h-8 rounded-lg flex items-center justify-center" aria-label="YouTube">
          <i data-lucide="youtube" class="w-4 h-4"></i>
        </a>
      </div>
      <div>
        <a href="#top" class="inline-flex items-center gap-1 text-xs font-medium accent-text hover:underline">
          <span>▲ Top</span>
        </a>
      </div>
    </footer>
  &lt;/div&gt;

  &lt;!-- BibTeX Modal --&gt;
  &lt;div id=&quot;bibModal&quot; class=&quot;hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/60&quot;&gt;
    &lt;div class=&quot;w-full max-w-lg rounded-xl p-5 shadow-xl border&quot; style=&quot;background-color: var(--surface); border-color: var(--border);&quot;&gt;
      &lt;div class=&quot;flex items-center justify-between mb-3&quot;&gt;
        &lt;h3 class=&quot;font-semibold text-base&quot;&gt;BibTeX Citation&lt;/h3&gt;
        &lt;button id=&quot;closeBibModal&quot; type=&quot;button&quot; class=&quot;p-1 rounded-md hover:opacity-75&quot; aria-label=&quot;Close BibTeX modal&quot;&gt;
          &lt;i data-lucide=&quot;x&quot; class=&quot;w-4 h-4&quot;&gt;&lt;/i&gt;
        &lt;/button&gt;
      &lt;/div&gt;
      &lt;pre id=&quot;bibContent&quot; class=&quot;p-3 rounded-lg text-xs overflow-x-auto font-mono whitespace-pre-wrap&quot; style=&quot;background-color: var(--surface-subtle); border: 1px solid var(--border); color: var(--text);&quot;&gt;&lt;/pre&gt;
      &lt;div class=&quot;mt-4 flex justify-end gap-2&quot;&gt;
        &lt;button id=&quot;copyBibBtn&quot; type=&quot;button&quot; class=&quot;accent-btn px-4 py-1.5 rounded-lg text-xs font-medium inline-flex items-center gap-1.5&quot;&gt;
          &lt;i data-lucide=&quot;copy&quot; class=&quot;w-3.5 h-3.5&quot;&gt;&lt;/i&gt;
          &lt;span&gt;Copy BibTeX&lt;/span&gt;
        &lt;/button&gt;
      &lt;/div&gt;
    &lt;/div&gt;
  &lt;/div&gt;

  &lt;!-- Toast --&gt;
  &lt;div id=&quot;toast&quot; class=&quot;hidden fixed bottom-5 right-5 z-50 px-4 py-2.5 rounded-lg text-xs font-medium text-white shadow-lg&quot; style=&quot;background-color: var(--chrome-bg);&quot;&gt;&lt;/div&gt;

  &lt;script&gt;
    const RECENT_PUBLICATIONS = [
      {
        id: &#39;adhikary2026lyapunov&#39;,
        title: &#39;Safe Controller Synthesis Using Lyapunov-based Barriers for Linear Hybrid Systems with Simplex Architecture&#39;,
        authors: [&#39;S. Adhikary&#39;, &#39;S. Dey&#39;],
        venue: &#39;arXiv preprint arXiv:2602.12638&#39;,
        year: 2026,
        type: &#39;preprint&#39;,
        url: &#39;https://arxiv.org/abs/2602.12638&#39;,
        bibtex: `@article{adhikary2026safe,\n  title={Safe Controller Synthesis Using Lyapunov-based Barriers for Linear Hybrid Systems with Simplex Architecture},\n  author={Adhikary, Sunandan and Dey, Soumyajit},\n  journal={arXiv preprint arXiv:2602.12638},\n  year={2026}\n}`
      },
      {
        id: &#39;adhikary2026esoc&#39;,
        title: &#39;ESOC: An Attack-Aware Schedule Optimization Strategy for CAN-Based Systems&#39;,
        authors: [&#39;S. Adhikary&#39;, &#39;I. Koley&#39;, &#39;S. Saha&#39;, &#39;S. Das&#39;, &#39;S. Dey&#39;],
        venue: &#39;IEEE Embedded Systems Letters, 18(5): 413–417&#39;,
        year: 2026,
        type: &#39;journal&#39;,
        url: &#39;https://dblp.org/pid/270/3077&#39;,
        bibtex: `@article{adhikary2026esoc,\n  title={ESOC: An Attack-Aware Schedule Optimization Strategy for CAN-Based Systems},\n  author={Adhikary, Sunandan and Koley, Ipsita and Saha, Shuvam and Das, Soumyadeep and Dey, Soumyajit},\n  journal={IEEE Embedded Systems Letters},\n  volume={18},\n  number={5},\n  pages={413--417},\n  year={2026}\n}`
      },
      {
        id: &#39;bhattacharya2026adaptive&#39;,
        title: &#39;Adaptive Parameterisation for Efficient Detection of False Data Injections&#39;,
        authors: [&#39;A. Bhattacharya&#39;, &#39;S. Adhikary&#39;, &#39;I. Koley&#39;, &#39;V. Loya&#39;, &#39;S. Dey&#39;],
        venue: &#39;ACM Transactions on Embedded Computing Systems, 25(1): 1–30&#39;,
        year: 2026,
        type: &#39;journal&#39;,
        url: &#39;https://scholar.google.com/citations?user=VsnaXGoAAAAJ&amp;hl=en&#39;,
        bibtex: `@article{bhattacharya2026adaptive,\n  title={Adaptive Parameterisation for Efficient Detection of False Data Injections},\n  author={Bhattacharya, Akash and Adhikary, Sunandan and Koley, Ipsita and Loya, V. and Dey, Soumyajit},\n  journal={ACM Transactions on Embedded Computing Systems},\n  volume={25},\n  number={1},\n  pages={1--30},\n  year={2026}\n}`
      },
      {
        id: &#39;sain2025maars&#39;,
        title: &#39;MAARS: Multi-Rate Attack-Aware Randomized Scheduling for Securing Real-time Systems&#39;,
        authors: [&#39;A. Sain&#39;, &#39;S. Adhikary&#39;, &#39;I. Koley&#39;, &#39;S. Dey&#39;],
        venue: &#39;ACM/IEEE 16th International Conference on Cyber-Physical Systems (ICCPS)&#39;,
        year: 2025,
        type: &#39;conference&#39;,
        url: &#39;https://scholar.google.com/citations?user=VsnaXGoAAAAJ&amp;hl=en&#39;,
        bibtex: `@inproceedings{sain2025maars,\n  title={MAARS: Multi-Rate Attack-Aware Randomized Scheduling for Securing Real-time Systems},\n  author={Sain, Arkaprava and Adhikary, Sunandan and Koley, Ipsita and Dey, Soumyajit},\n  booktitle={ACM/IEEE 16th International Conference on Cyber-Physical Systems (ICCPS)},\n  year={2025}\n}`
      },
      {
        id: &#39;roy2025rsu&#39;,
        title: &#39;RSU Placement Optimization for Securing Vehicle Platoon Against False Injection Attacks&#39;,
        authors: [&#39;A. Roy&#39;, &#39;I. Koley&#39;, &#39;S. Adhikary&#39;, &#39;A. Sarkar&#39;, &#39;S. Dey&#39;],
        venue: &#39;ACM Transactions on Cyber-Physical Systems, 10(2): 1–30&#39;,
        year: 2025,
        type: &#39;journal&#39;,
        url: &#39;https://scholar.google.com/citations?user=VsnaXGoAAAAJ&amp;hl=en&#39;,
        bibtex: `@article{roy2025rsu,\n  title={RSU Placement Optimization for Securing Vehicle Platoon Against False Injection Attacks},\n  author={Roy, Anik and Koley, Ipsita and Adhikary, Sunandan and Sarkar, A. and Dey, Soumyajit},\n  journal={ACM Transactions on Cyber-Physical Systems},\n  volume={10},\n  number={2},\n  pages={1--30},\n  year={2025}\n}`
      },
      {
        id: &#39;adhikary2024tcad&#39;,
        title: &#39;Revisiting Dynamic Scheduling of Control Tasks: A Performance-Aware Fine-Grained Approach&#39;,
        authors: [&#39;S. Adhikary&#39;, &#39;I. Koley&#39;, &#39;S. K. Ghosh&#39;, &#39;S. Ghosh&#39;, &#39;S. Dey&#39;],
        venue: &#39;IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)&#39;,
        year: 2024,
        type: &#39;journal&#39;,
        url: &#39;https://dblp.org/pid/270/3077&#39;,
        bibtex: `@article{adhikary2024revisiting,\n  title={Revisiting Dynamic Scheduling of Control Tasks: A Performance-Aware Fine-Grained Approach},\n  author={Adhikary, Sunandan and Koley, Ipsita and Ghosh, Saurav Kumar and Ghosh, Sumana and Dey, Soumyajit},\n  journal={IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems},\n  year={2024}\n}`
      }
    ];

    let activeTab = &#39;research&#39;;
    let pubTypeFilter = &#39;all&#39;;

    function showToast(msg) {
      const toast = document.getElementById(&#39;toast&#39;);
      toast.textContent = msg;
      toast.classList.remove(&#39;hidden&#39;);
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() =&gt; {
        toast.classList.add(&#39;hidden&#39;);
      }, 2400);
    }

    function copyText(text, label) {
      if (navigator.clipboard &amp;&amp; navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(() =&gt; showToast(`${label} copied to clipboard`)).catch(() =&gt; fallbackCopy(text, label));
      } else {
        fallbackCopy(text, label);
      }
    }

    function fallbackCopy(text, label) {
      const ta = document.createElement(&#39;textarea&#39;);
      ta.value = text;
      ta.style.position = &#39;fixed&#39;;
      ta.style.opacity = &#39;0&#39;;
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand(&#39;copy&#39;);
        showToast(`${label} copied to clipboard`);
      } catch (e) {
        showToast(&#39;Could not copy automatically&#39;);
      }
      document.body.removeChild(ta);
    }

    function applyTheme(isDark) {
      document.documentElement.classList.toggle(&#39;dark&#39;, isDark);
      try {
        localStorage.setItem(&#39;sunandan_theme&#39;, isDark ? &#39;dark&#39; : &#39;light&#39;);
      } catch (e) {}
      const label = document.getElementById(&#39;themeLabelDesktop&#39;);
      if (label) label.textContent = isDark ? &#39;Light&#39; : &#39;Dark&#39;;
    }

    function switchTab(tabName, scrollToMid) {
      activeTab = tabName;
      document.querySelectorAll(&#39;[data-tab]&#39;).forEach(btn =&gt; {
        btn.classList.toggle(&#39;active&#39;, btn.dataset.tab === tabName);
      });
      const res = document.getElementById(&#39;section-research&#39;);
      const tools = document.getElementById(&#39;section-tools&#39;);
      const aca = document.getElementById(&#39;section-academics&#39;);
      const exp = document.getElementById(&#39;section-experience&#39;);
      res.classList.toggle(&#39;hidden&#39;, tabName !== &#39;research&#39;);
      tools.classList.toggle(&#39;hidden&#39;, tabName !== &#39;tools&#39;);
      aca.classList.toggle(&#39;hidden&#39;, tabName !== &#39;academics&#39;);
      exp.classList.toggle(&#39;hidden&#39;, tabName !== &#39;experience&#39;);
      if (scrollToMid) {
        document.getElementById(&#39;midTabSentinel&#39;).scrollIntoView({ behavior: &#39;smooth&#39;, block: &#39;start&#39; });
      }
    }

    function renderPublications() {
      const list = document.getElementById(&#39;publicationsList&#39;);
      const filtered = RECENT_PUBLICATIONS.filter(pub =&gt; pubTypeFilter === &#39;all&#39; || pub.type === pubTypeFilter);
      list.innerHTML = &#39;&#39;;

      if (filtered.length === 0) {
        const empty = document.createElement(&#39;li&#39;);
        empty.className = &#39;surface-card rounded-xl p-5 text-sm text-center&#39;;
        empty.style.color = &#39;var(--muted)&#39;;
        empty.textContent = &#39;No recent publications in this category.&#39;;
        list.appendChild(empty);
        return;
      }

      filtered.forEach((pub, idx) =&gt; {
        const li = document.createElement(&#39;li&#39;);
        li.className = &#39;surface-card rounded-xl p-4 flex flex-col gap-1.5&#39;;

        const authorsHtml = pub.authors.map(a =&gt;
          a === &#39;S. Adhikary&#39; ? `&lt;span class=&quot;author-pill&quot;&gt;S. Adhikary&lt;/span&gt;` : `&lt;span class=&quot;italic&quot;&gt;${a}&lt;/span&gt;`
        ).join(&#39;, &#39;);

        li.innerHTML = `
          &lt;div class=&quot;flex items-start justify-between gap-3&quot;&gt;
            &lt;a href=&quot;${pub.url}&quot; target=&quot;_blank&quot; rel=&quot;noopener noreferrer&quot; class=&quot;accent-link font-semibold text-sm sm:text-[15px] leading-snug&quot;&gt;
              ${idx + 1}. ${pub.title}
            &lt;/a&gt;
            &lt;button type=&quot;button&quot; data-bib-id=&quot;${pub.id}&quot; class=&quot;bib-open-btn flex-shrink-0 px-2.5 py-1 rounded-md text-xs font-medium border hover:opacity-85&quot; style=&quot;border-color: var(--border); color: var(--muted); background-color: var(--surface);&quot;&gt;
              BibTeX
            &lt;/button&gt;
          &lt;/div&gt;
          &lt;div class=&quot;text-xs sm:text-sm&quot; style=&quot;color: var(--muted);&quot;&gt;${authorsHtml}&lt;/div&gt;
          &lt;div class=&quot;text-xs font-semibold&quot; style=&quot;color: var(--text);&quot;&gt;${pub.venue} · ${pub.year}&lt;/div&gt;
        `;
        list.appendChild(li);
      });

      list.querySelectorAll(&#39;.bib-open-btn&#39;).forEach(btn =&gt; {
        btn.addEventListener(&#39;click&#39;, () =&gt; {
          const pub = RECENT_PUBLICATIONS.find(p =&gt; p.id === btn.dataset.bibId);
          if (pub) {
            document.getElementById(&#39;bibContent&#39;).textContent = pub.bibtex;
            document.getElementById(&#39;bibModal&#39;).classList.remove(&#39;hidden&#39;);
          }
        });
      });
    }

    document.addEventListener(&#39;DOMContentLoaded&#39;, () =&gt; {
      if (window.lucide) window.lucide.createIcons();

      let savedTheme = &#39;light&#39;;
      try {
        savedTheme = localStorage.getItem(&#39;sunandan_theme&#39;) || &#39;light&#39;;
      } catch (e) {}
      applyTheme(savedTheme === &#39;dark&#39;);

      const toggleTheme = () =&gt; {
        const isDark = !document.documentElement.classList.contains(&#39;dark&#39;);
        applyTheme(isDark);
      };
      document.getElementById(&#39;themeToggleDesktop&#39;).addEventListener(&#39;click&#39;, toggleTheme);
      document.getElementById(&#39;themeToggleMobile&#39;).addEventListener(&#39;click&#39;, toggleTheme);

      const mobileMenuBtn = document.getElementById(&#39;mobileMenuBtn&#39;);
      const mobileMenu = document.getElementById(&#39;mobileMenu&#39;);
      const headerTabs = document.getElementById(&#39;headerTabs&#39;);
      const midSentinel = document.getElementById(&#39;midTabSentinel&#39;);

      mobileMenuBtn.addEventListener(&#39;click&#39;, () =&gt; {
        const isHidden = mobileMenu.classList.toggle(&#39;hidden&#39;);
        mobileMenuBtn.setAttribute(&#39;aria-expanded&#39;, String(!isHidden));
      });

      if (&#39;IntersectionObserver&#39; in window) {
        const observer = new IntersectionObserver((entries) =&gt; {
          entries.forEach(entry =&gt; {
            const scrolledPast = !entry.isIntersecting &amp;&amp; entry.boundingClientRect.top &lt; 56;
            headerTabs.classList.toggle(&#39;md:flex&#39;, scrolledPast);
            headerTabs.classList.toggle(&#39;md:hidden&#39;, !scrolledPast);
            mobileMenuBtn.classList.toggle(&#39;hidden&#39;, !scrolledPast);
            if (!scrolledPast) {
              mobileMenu.classList.add(&#39;hidden&#39;);
              mobileMenuBtn.setAttribute(&#39;aria-expanded&#39;, &#39;false&#39;);
            }
          });
        }, { rootMargin: &#39;-56px 0px 0px 0px&#39;, threshold: 0 });
        observer.observe(midSentinel);
      }

      document.querySelectorAll(&#39;[data-tab]&#39;).forEach(btn =&gt; {
        btn.addEventListener(&#39;click&#39;, () =&gt; {
          const fromHeader = btn.classList.contains(&#39;header-tab-btn&#39;);
          mobileMenu.classList.add(&#39;hidden&#39;);
          mobileMenuBtn.setAttribute(&#39;aria-expanded&#39;, &#39;false&#39;);
          switchTab(btn.dataset.tab, fromHeader);
        });
      });

      document.querySelectorAll(&#39;[data-pub-type]&#39;).forEach(btn =&gt; {
        btn.addEventListener(&#39;click&#39;, () =&gt; {
          pubTypeFilter = btn.dataset.pubType;
          document.querySelectorAll(&#39;[data-pub-type]&#39;).forEach(b =&gt; b.classList.toggle(&#39;active&#39;, b === btn));
          renderPublications();
        });
      });

      document.getElementById(&#39;copyPrimaryEmailBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; {
        copyText(&#39;mesunandan@gmail.com&#39;, &#39;Email&#39;);
      });

      document.querySelectorAll(&#39;.email-copy&#39;).forEach(btn =&gt; {
        btn.addEventListener(&#39;click&#39;, () =&gt; copyText(btn.dataset.copyEmail, &#39;Email&#39;));
      });

      document.getElementById(&#39;closeBibModal&#39;).addEventListener(&#39;click&#39;, () =&gt; {
        document.getElementById(&#39;bibModal&#39;).classList.add(&#39;hidden&#39;);
      });
      document.getElementById(&#39;bibModal&#39;).addEventListener(&#39;click&#39;, (e) =&gt; {
        if (e.target.id === &#39;bibModal&#39;) {
          document.getElementById(&#39;bibModal&#39;).classList.add(&#39;hidden&#39;);
        }
      });
      document.getElementById(&#39;copyBibBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; {
        copyText(document.getElementById(&#39;bibContent&#39;).textContent, &#39;BibTeX&#39;);
      });

      renderPublications();

      document.querySelectorAll(&#39;a[href^=&quot;http&quot;]&#39;).forEach(link =&gt; {
        link.setAttribute(&#39;target&#39;, &#39;_blank&#39;);
        link.setAttribute(&#39;rel&#39;, &#39;noopener noreferrer&#39;);
      });
    });
  &lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
