<script setup>
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'
import WordGraph from './components/WordGraph.vue'

const currentPath = ref(normalizePath(window.location.pathname))
const isWordGraphPage = computed(() => currentPath.value === '/word-graph')

watch(isWordGraphPage, (isGraphPage) => {
  document.title = isGraphPage ? 'Word graph — jackman.ch' : 'jackman.ch'
})

function normalizePath(path) {
  const normalized = path.replace(/\/+$/, '')
  return normalized || '/'
}

function navigate(event, path) {
  if (event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) return
  event.preventDefault()
  window.history.pushState({}, '', path)
  currentPath.value = normalizePath(path)
  window.scrollTo(0, 0)
}

function onPopState() {
  currentPath.value = normalizePath(window.location.pathname)
}

onMounted(() => {
  window.addEventListener('popstate', onPopState)
  document.title = isWordGraphPage.value ? 'Word graph — jackman.ch' : 'jackman.ch'
})

onUnmounted(() => {
  window.removeEventListener('popstate', onPopState)
})
</script>

<template>
  <div class="min-h-screen">
    <header
      class="mx-auto flex h-[78px] max-w-[1220px] items-center justify-between border-b border-[rgba(35,59,55,0.08)] px-[42px] max-[900px]:px-[26px] max-[700px]:h-[68px] max-[700px]:px-5">
      <a class="inline-flex items-center gap-2.5 font-sans text-[15px] font-extrabold tracking-[-0.035em] text-[#233b37] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#4b826f]"
        href="/" @click="navigate($event, '/')">
        <img class="size-[30px] object-contain" src="/favicon.ico" alt="" />
        <span>jackman.ch</span>
      </a>
      <nav
        class="flex items-center gap-[30px] text-xs font-semibold text-[#798680] max-[700px]:gap-[18px] max-[700px]:text-[11px] max-[420px]:gap-[13px] max-[420px]:text-[10px]"
        aria-label="Main navigation">
        <a href="/"
          class="py-2.5 transition-colors hover:text-[#233b37] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#4b826f]"
          :class="{ 'text-[#233b37]': !isWordGraphPage }" @click="navigate($event, '/')">Home</a>
        <a href="/word-graph"
          class="py-2.5 transition-colors hover:text-[#233b37] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#4b826f]"
          :class="{ 'text-[#233b37]': isWordGraphPage }" @click="navigate($event, '/word-graph')">Word graph</a>
      </nav>
    </header>

    <main v-if="!isWordGraphPage"
      class="mx-auto max-w-[812px] px-6 pb-20 pt-[70px] max-[700px]:pt-[55px] max-[420px]:px-5">

      <h1
        class="mb-[40px] font-sans text-[clamp(36px,5vw,48px)] font-semibold leading-[1.1] tracking-[-0.055em] text-[#233b37]"
      >
        Course tools and materials
      </h1>

      <section aria-labelledby="course-materials-heading">
        <h2 id="course-materials-heading"
          class="mb-4 font-mono text-[10px] font-semibold uppercase tracking-[0.075em] text-[#77877e]">
          Course materials
        </h2>
        <div class="grid gap-3">
          <a class="group flex min-h-20 items-center gap-[19px] rounded-[14px] border border-[#e3e8e1] bg-white/[0.78] px-[23px] py-[17px] shadow-[0_7px_24px_rgba(40,60,49,0.035)] transition duration-200 hover:-translate-y-0.5 hover:border-[#b7ccc0] hover:shadow-[0_12px_30px_rgba(40,60,49,0.08)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#4b826f] max-[420px]:gap-[13px] max-[420px]:px-4"
            href="https://algorithms.jackman.ch/" target="_blank" rel="noopener noreferrer">
            <span class="grid size-[46px] flex-none place-items-center rounded-xl bg-[#edf3ee] text-[#518373]"
              aria-hidden="true">
              <span class="font-mono text-lg font-semibold">A</span>
            </span>
            <span class="grid gap-[3px]">
              <span class="font-sans text-[15px] font-bold tracking-[-0.025em] text-[#233b37]">Algorithms</span>
              <span class="text-xs text-[#829089]">Course materials and exercises.</span>
            </span>
            <span
              class="ml-auto text-xl text-[#98a59e] transition group-hover:-translate-y-0.5 group-hover:translate-x-0.5 group-hover:text-[#2f7867]"
              aria-hidden="true">↗</span>
          </a>
          <a class="group flex min-h-20 items-center gap-[19px] rounded-[14px] border border-[#e3e8e1] bg-white/[0.78] px-[23px] py-[17px] shadow-[0_7px_24px_rgba(40,60,49,0.035)] transition duration-200 hover:-translate-y-0.5 hover:border-[#b7ccc0] hover:shadow-[0_12px_30px_rgba(40,60,49,0.08)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#4b826f] max-[420px]:gap-[13px] max-[420px]:px-4"
            href="https://websites.jackman.ch/" target="_blank" rel="noopener noreferrer">
            <span class="grid size-[46px] flex-none place-items-center rounded-xl bg-[#edf3ee] text-[#518373]"
              aria-hidden="true">
              <span class="font-mono text-lg font-semibold">W</span>
            </span>
            <span class="grid gap-[3px]">
              <span class="font-sans text-[15px] font-bold tracking-[-0.025em] text-[#233b37]">Websites</span>
              <span class="text-xs text-[#829089]">Course materials and exercises.</span>
            </span>
            <span
              class="ml-auto text-xl text-[#98a59e] transition group-hover:-translate-y-0.5 group-hover:translate-x-0.5 group-hover:text-[#2f7867]"
              aria-hidden="true">↗</span>
          </a>
        </div>
      </section>

      <section class="mt-[57px]" aria-labelledby="course-tools-heading">
        <h2 id="course-tools-heading"
          class="mb-4 font-mono text-[10px] font-semibold uppercase tracking-[0.075em] text-[#77877e]">
          Course tools
        </h2>
        <a class="group flex min-h-28 items-center gap-[19px] rounded-[14px] border border-[#e3e8e1] bg-white/[0.78] px-[23px] py-[21px] shadow-[0_7px_24px_rgba(40,60,49,0.035)] transition duration-200 hover:-translate-y-0.5 hover:border-[#b7ccc0] hover:shadow-[0_12px_30px_rgba(40,60,49,0.08)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#4b826f] max-[420px]:gap-[13px] max-[420px]:p-4"
          href="/word-graph" @click="navigate($event, '/word-graph')">
          <span class="grid size-[55px] flex-none place-items-center rounded-xl bg-[#edf3ee] max-[420px]:size-[46px]"
            aria-hidden="true">
            <svg class="w-[39px] stroke-[#518373] [stroke-width:1.5] max-[420px]:w-[34px]" viewBox="0 0 48 48"
              fill="none">
              <path d="M12 14.5 24 9l12 6v19L24 39l-12-5.5v-19Z" />
              <path d="m12 14.5 12 6 12-6M24 20.5V39M12 15l12 5.5L36 15" />
              <circle cx="12" cy="14.5" r="2.5" fill="#f7faf6" />
              <circle cx="24" cy="20.5" r="2.5" fill="#f7faf6" />
              <circle cx="36" cy="14.5" r="2.5" fill="#f7faf6" />
            </svg>
          </span>
          <span class="grid gap-[5px]">
            <span class="font-sans text-[15px] font-bold tracking-[-0.025em] text-[#233b37]">Word graph</span>
            <span class="text-xs text-[#829089] max-[420px]:max-w-[195px] max-[420px]:leading-[1.45]">
              See the patterns connecting words in any text.
            </span>
          </span>
          <span
            class="ml-auto text-xl text-[#98a59e] transition group-hover:-translate-y-0.5 group-hover:translate-x-0.5 group-hover:text-[#2f7867]"
            aria-hidden="true">↗</span>
        </a>
      </section>
      <p class="mt-[21px] font-mono text-[10px] text-[#a0aaa4]">More thoughtful tools, in time.</p>
    </main>

    <WordGraph v-else @navigate="navigate" />
  </div>
</template>
