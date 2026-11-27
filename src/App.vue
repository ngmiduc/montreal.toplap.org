<template>
  <main class="min-h-screen bg-[#080b10] text-[#e7edf5]">
    <header
      class="border-b border-white/10 bg-[#080b10]/90 px-5 py-4 sm:px-8 lg:px-14"
    >
      <div class="mx-auto flex max-w-[1440px] items-center justify-between gap-5">
        <a
          href="#top"
          class="flex shrink-0 items-center gap-3 font-mono text-sm"
          aria-label="TOPLAP Montreal home"
        >
          <img
            :src="logo"
            alt=""
            class="size-9 rounded border border-white/20 object-cover"
          />
          <span class="font-semibold tracking-wide">
            <span class="text-[#8cff65]">toplap</span><span class="text-white/35">/</span>mtl
          </span>
        </a>

        <nav
          aria-label="Main navigation"
          class="flex items-center gap-3 font-mono text-[11px] text-white/55 sm:gap-7 sm:text-xs"
        >
          <a class="transition hover:text-[#8cff65]" href="#live">[ live output ]</a>
          <a class="hidden transition hover:text-[#8cff65] sm:inline" href="#about">[ about ]</a>
          <a
            class="border border-[#8cff65]/50 px-3 py-2 text-[#8cff65] transition hover:bg-[#8cff65] hover:text-[#080b10] sm:px-4"
            href="#join"
          >&gt; connect</a>
        </nav>
      </div>
    </header>

    <section
      id="top"
      class="mx-auto grid max-w-[1440px] gap-12 px-5 py-14 sm:px-8 md:grid-cols-[0.85fr_1.15fr] md:items-center md:py-20 lg:gap-16 lg:px-14 lg:py-24"
    >
      <div>
        <div
          class="mb-6 flex items-center gap-2 font-mono text-xs text-white/45"
        >
          <span class="text-[#8cff65]">~/toplap-montreal</span>
          <span class="text-white/30">::</span>
          <span class="text-[#c792ea]">TidalCycles / live patterns</span>
          <span class="terminal-caret ml-0.5 text-[#8cff65]">▋</span>
        </div>

        <h1 class="font-mono text-[clamp(2.8rem,7vw,6.4rem)] font-medium leading-[0.92] tracking-[-0.075em]">
          Code is a<br />
          <span class="text-[#8cff65]">live</span>
          <span class="text-[#7dd3fc]"> instrument</span><span class="text-[#ffbd6b]">;</span>
        </h1>

        <p class="mt-7 max-w-lg text-base leading-7 text-white/60 sm:text-lg">
          Musicians, artists and hackers making sound and visuals by writing
          code together. No setlist. No spectators. Just a room full of ideas
          becoming real-time performance.
        </p>

        <div class="mt-8 flex flex-wrap gap-3">
          <a
            href="#live"
            class="inline-flex items-center gap-3 bg-[#8cff65] px-5 py-3 font-mono text-xs font-semibold text-[#080b10] transition hover:bg-white"
          >
            ./see_the_output <span aria-hidden="true">↓</span>
          </a>
          <a
            href="https://www.facebook.com/toplapmontreal"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex items-center gap-2 border border-white/20 px-5 py-3 font-mono text-xs text-white/70 transition hover:border-[#8cff65] hover:text-[#8cff65]"
          >
            ./join_the_collective <span aria-hidden="true">↗</span>
          </a>
        </div>

        <p class="mt-8 font-mono text-[10px] leading-5 text-white/35 sm:text-xs">
          <span class="text-[#8cff65]">●</span>
          node: Montréal, QC
          <span class="mx-2 text-white/15">|</span>
          status: open to everyone
        </p>
      </div>

      <div class="min-w-0 overflow-hidden border border-white/15 bg-[#0d1118] shadow-[0_24px_100px_rgba(0,0,0,0.4)]">
        <div
          class="flex items-center justify-between border-b border-white/10 bg-white/[0.03] px-4 py-3"
        >
          <div class="flex items-center gap-2" aria-hidden="true">
            <span class="size-2.5 rounded-full bg-[#ff5f57]"></span>
            <span class="size-2.5 rounded-full bg-[#febc2e]"></span>
            <span class="size-2.5 rounded-full bg-[#28c840]"></span>
          </div>
          <span class="font-mono text-[10px] text-white/35">patterns.tidal — toplap-mtl</span>
          <span class="font-mono text-[10px] text-[#8cff65]">● TIDALCYCLES</span>
        </div>

        <div class="flex items-center border-b border-white/10 font-mono text-[10px]">
          <span class="border-r border-white/10 border-t-2 border-t-[#8cff65] bg-white/[0.04] px-4 py-3 text-white/85">
            patterns.tidal
          </span>
          <span class="px-4 py-3 text-white/35">README.md</span>
          <span class="ml-auto hidden px-4 text-white/25 sm:inline">TidalCycles · SuperDirt</span>
        </div>

        <div class="overflow-x-auto px-3 py-5 sm:px-5 sm:py-7">
          <div class="min-w-[400px] font-mono text-[11px] leading-[1.9] sm:text-[13px]">
            <div class="code-row"><span>01</span><span class="text-white/35">-- TOPLAP MONTREAL · LIVE CODING SINCE 2004</span></div>
            <div class="code-row"><span>02</span><span><b>d1</b> <strong>$</strong> <i>sound</i> <em>"bd ~ bd sn"</em></span></div>
            <div class="code-row"><span>03</span><span><b>d2</b> <strong>$</strong> <i>sound</i> <em>"arpy*8"</em></span></div>
            <div class="code-row"><span>04</span><span><b>d3</b> <strong>$</strong> <i>sound</i> <em>"hh*16"</em> # <i>gain</i> <strong>0.7</strong></span></div>
            <div class="code-row"><span>05</span><span></span></div>
            <div class="code-row"><span>06</span><span class="text-white/35">-- shift the pattern</span></div>
            <div class="code-row"><span>07</span><span><b>d1</b> <strong>$</strong> <i>every</i> 4 (<i>fast</i> 2) <strong>$</strong> <i>sound</i> <em>"bd ~ bd sn"</em></span></div>
            <div class="code-row"><span>08</span><span><b>d2</b> <strong>$</strong> <i>n</i> (<i>run</i> 8) # <i>sound</i> <em>"superpiano"</em></span></div>
            <div class="code-row"><span>09</span><span></span></div>
            <div class="code-row"><span>10</span><span><strong>hush</strong><span class="terminal-caret ml-1 text-[#8cff65]">▋</span></span></div>
          </div>
        </div>

        <div class="grid border-t border-white/10 sm:grid-cols-2">
          <div class="border-b border-white/10 px-4 py-3 sm:border-b-0 sm:border-r">
            <p class="mb-2 font-mono text-[9px] uppercase tracking-widest text-white/35">
              pattern · output
            </p>
            <p class="font-mono text-[10px] leading-5 text-white/60">
              <span class="text-[#8cff65]">&gt;</span> sound generated<br />
              <span class="text-[#8cff65]">&gt;</span> visuals generated<br />
              <span class="text-[#8cff65]">&gt;</span> community connected
            </p>
          </div>
          <div class="flex items-center justify-between px-4 py-3 font-mono text-[10px] text-white/35">
            <span>45.5019° N<br />73.5674° W</span>
            <span class="text-right">LOCAL NODE<br /><span class="text-[#8cff65]">ALL SYSTEMS GO</span></span>
          </div>
        </div>
      </div>
    </section>

    <div class="border-y border-white/10 bg-[#0d1118] px-5 py-3 font-mono text-[10px] text-white/45 sm:px-8 lg:px-14">
      <div class="mx-auto flex max-w-[1440px] flex-wrap items-center justify-between gap-x-6 gap-y-2">
        <span><span class="text-[#8cff65]">[01]</span> OPEN SOURCE</span>
        <span><span class="text-[#7dd3fc]">[02]</span> IMPROVISED MUSIC</span>
        <span><span class="text-[#c792ea]">[03]</span> GENERATIVE VISUALS</span>
        <span><span class="text-[#ffbd6b]">[04]</span> PEOPLE OVER ALGORITHMS</span>
      </div>
    </div>

    <section id="live" class="scroll-mt-8 px-5 py-16 sm:px-8 md:py-24 lg:px-14">
      <div class="mx-auto max-w-[1440px]">
        <div class="mb-8 flex flex-col justify-between gap-4 border-b border-white/10 pb-6 sm:flex-row sm:items-end">
          <div>
            <p class="mb-3 font-mono text-[10px] text-[#8cff65]">// 01. live output</p>
            <h2 class="font-mono text-3xl tracking-tight sm:text-4xl">The code is running<span class="text-[#ffbd6b]">_</span></h2>
          </div>
          <p class="font-mono text-xs text-white/40">two sketches · infinitely many outcomes</p>
        </div>
        <RouterView />
      </div>
    </section>

    <section id="about" class="scroll-mt-8 border-y border-white/10 bg-[#0d1118] px-5 py-16 sm:px-8 md:py-24 lg:px-14">
      <div class="mx-auto grid max-w-[1440px] gap-10 md:grid-cols-[0.8fr_1.2fr] md:gap-16">
        <div>
          <p class="mb-3 font-mono text-[10px] text-[#c792ea]">// 02. the collective</p>
          <h2 class="font-mono text-3xl leading-tight tracking-tight sm:text-4xl">
            Musicians.<br />Artists.<br /><span class="text-[#8cff65]">Hackers.</span>
          </h2>
        </div>
        <div>
          <p class="text-lg leading-7 text-white/80 sm:text-xl">
            We make the invisible visible: the code, the choices, the happy
            accidents. TOPLAP Montreal is a local node for people exploring live
            coding, generative music, experimental sound and visuals.
          </p>
          <p class="mt-5 max-w-3xl text-sm leading-6 text-white/50">
            Bring the language you know—or the one you are still learning. We
            share tools, trade ideas, and make space for the unexpected. No
            experience required; curiosity is enough.
          </p>
          <div class="mt-7 flex flex-wrap gap-2 font-mono text-[10px] sm:text-xs">
            <span v-for="tag in tags" :key="tag" class="border border-white/15 px-3 py-2 text-white/55">
              #{{ tag }}
            </span>
          </div>
        </div>
      </div>
    </section>

    <section id="join" class="scroll-mt-8 px-5 py-16 sm:px-8 md:py-24 lg:px-14">
      <div class="mx-auto max-w-[1440px] border border-[#8cff65]/30 bg-[#0d1118] p-6 sm:p-10 md:p-14">
        <p class="font-mono text-[10px] text-[#8cff65]">// 03. your turn</p>
        <div class="mt-5 flex flex-col items-start justify-between gap-8 md:flex-row md:items-end">
          <div>
            <h2 class="font-mono text-3xl tracking-tight sm:text-5xl">
              Ready to make a little noise<span class="text-[#ffbd6b]">?</span>
            </h2>
            <p class="mt-4 max-w-xl text-sm leading-6 text-white/50">
              Find a meetup, ask a question, or just come see what happens when
              the code is part of the performance.
            </p>
          </div>
          <a
            href="https://m.me/toplapmontreal"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex shrink-0 items-center gap-3 bg-[#8cff65] px-5 py-3 font-mono text-xs font-semibold text-[#080b10] transition hover:bg-white"
          >
            $ message_toplap <span aria-hidden="true">↗</span>
          </a>
        </div>
      </div>

      <footer class="mx-auto flex max-w-[1440px] flex-col gap-3 pt-6 font-mono text-[10px] text-white/35 sm:flex-row sm:items-center sm:justify-between">
        <span>TOPLAP Montreal · <span class="text-[#8cff65]">open source by design</span></span>
        <div class="flex gap-5">
          <a
            class="transition hover:text-[#8cff65]"
            href="https://www.facebook.com/toplapmontreal"
            target="_blank"
            rel="noopener noreferrer"
          >facebook ↗</a>
          <a
            class="transition hover:text-[#8cff65]"
            href="https://github.com/ngmiduc/montreal.toplap.org"
            target="_blank"
            rel="noopener noreferrer"
          >github ↗</a>
        </div>
      </footer>
    </section>
  </main>
</template>

<script setup>
import { RouterView } from "vue-router"
import logo from "./assets/logo-icon.jpg"

const tags = [
  "live-coding",
  "algorave",
  "pure-data",
  "p5js",
  "creative-coding",
  "generative-art",
]
</script>
