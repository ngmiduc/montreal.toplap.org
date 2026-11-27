<template>
  <div class="grid gap-5 lg:grid-cols-2">
    <article class="min-w-0 overflow-hidden border border-white/15 bg-[#0d1118]">
      <header class="flex items-center justify-between border-b border-white/10 bg-white/[0.03] px-4 py-3">
        <div class="flex items-center gap-2" aria-hidden="true">
          <span class="size-2 rounded-full bg-[#ff5f57]"></span>
          <span class="size-2 rounded-full bg-[#febc2e]"></span>
          <span class="size-2 rounded-full bg-[#28c840]"></span>
        </div>
        <span class="font-mono text-[10px] text-white/50">visual-output-01</span>
        <span class="font-mono text-[9px] text-[#8cff65]">● EXECUTING</span>
      </header>
      <p class="border-b border-white/10 px-4 py-2 font-mono text-[10px] text-white/35">
        noise field / generative visual
      </p>
      <MinhP5 />
      <footer class="flex justify-between border-t border-white/10 px-4 py-2 font-mono text-[9px] text-white/30">
        <span>canvas: 1920 × 600</span>
        <span>frame: live</span>
      </footer>
    </article>

    <article class="min-w-0 overflow-hidden border border-white/15 bg-[#0d1118]">
      <header class="flex items-center justify-between border-b border-white/10 bg-white/[0.03] px-4 py-3">
        <div class="flex items-center gap-2" aria-hidden="true">
          <span class="size-2 rounded-full bg-[#ff5f57]"></span>
          <span class="size-2 rounded-full bg-[#febc2e]"></span>
          <span class="size-2 rounded-full bg-[#28c840]"></span>
        </div>
        <span class="font-mono text-[10px] text-white/50">visual-output-02</span>
        <span class="font-mono text-[9px] text-[#8cff65]">● EXECUTING</span>
      </header>
      <p class="border-b border-white/10 px-4 py-2 font-mono text-[10px] text-white/35">
        chromatic motion / generative visual
      </p>
      <GuillaimeP5 />
      <footer class="flex justify-between border-t border-white/10 px-4 py-2 font-mono text-[9px] text-white/30">
        <span>canvas: 1920 × 600</span>
        <span>frame: live</span>
      </footer>
    </article>
  </div>
</template>

<script setup>
import GuillaimeP5 from "@/components/P5.Guillaime.vue"
import MinhP5 from "@/components/P5.Minh.vue"
</script>
