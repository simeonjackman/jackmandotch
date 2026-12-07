<script setup>
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'

const emit = defineEmits(['navigate'])
const graphPanel = ref(null)
const text = ref('')
const useStemming = ref(false)
const usePunctuation = ref(false)
const cutoff = ref(0)
const graphData = ref(null)
const errorMessage = ref('')
const fullscreenError = ref('')
const isGraphFullscreen = ref(false)
const selectedWord = ref('')
const sequenceLength = ref(5)
const probabilisticSelection = ref(false)
const generatedSequence = ref('')
const sequenceNotice = ref('')
const punctuationToken = '[punctuation]'
const textTokens = computed(() => tokenizeText(text.value, usePunctuation.value))

const visibleEdges = computed(() =>
  graphData.value
    ? graphData.value.edges.filter((edge) => edge.probability >= cutoff.value)
    : [],
)

const mostLikelyNextEdges = computed(() => {
  if (!selectedWord.value) return []

  const outgoingEdges = visibleEdges.value.filter((edge) => edge.from === selectedWord.value)
  if (outgoingEdges.length === 0) return []

  const highestProbability = outgoingEdges.reduce(
    (highest, edge) => Math.max(highest, edge.probability),
    0,
  )

  return outgoingEdges.filter((edge) => edge.probability === highestProbability)
})
const observedNextEdges = computed(() => {
  if (!selectedWord.value || !graphData.value) return []

  return graphData.value.edges
    .filter((edge) => edge.from === selectedWord.value)
    .sort((first, second) => second.probability - first.probability || first.to.localeCompare(second.to))
})
const mostLikelyEdgesSet = computed(() => new Set(mostLikelyNextEdges.value))
const mostLikelyNextWords = computed(
  () => new Set(mostLikelyNextEdges.value.map((edge) => edge.to)),
)
const highlightedWords = computed(
  () => new Set(selectedWord.value ? [selectedWord.value, ...mostLikelyNextWords.value] : []),
)

watch([sequenceLength, probabilisticSelection], clearGeneratedSequence)

const graphLayout = computed(() => {
  const nodeWords = [...new Set(visibleEdges.value.flatMap((edge) => [edge.from, edge.to]))]
    .sort((a, b) => a.localeCompare(b))
  const radius = Math.max(130, (nodeWords.length * 58) / (Math.PI * 2))
  const size = Math.ceil(radius * 2 + 120)
  const center = size / 2
  const positions = new Map(
    nodeWords.map((word, index) => {
      const angle = (index / nodeWords.length) * Math.PI * 2 - Math.PI / 2
      return [
        word,
        {
          x: center + Math.cos(angle) * radius,
          y: center + Math.sin(angle) * radius,
        },
      ]
    }),
  )

  return { nodeWords, positions, size }
})

const graphStats = computed(() => {
  if (!graphData.value) return null
  return {
    words: graphData.value.wordCount,
    uniqueWords: graphData.value.uniqueWordCount,
    transitions: graphData.value.transitionCount,
    connections: visibleEdges.value.length,
  }
})

function stemWord(word) {
  let stem = word

  if (stem.length > 4 && stem.endsWith('ies')) {
    stem = `${stem.slice(0, -3)}y`
  } else if (stem.length > 4 && stem.endsWith('ied')) {
    stem = `${stem.slice(0, -3)}y`
  } else if (stem.length > 5 && stem.endsWith('sses')) {
    stem = stem.slice(0, -2)
  } else if (stem.length > 4 && stem.endsWith('s') && !/(ss|us|is)$/.test(stem)) {
    stem = stem.slice(0, -1)
  }

  if (stem.length > 5 && stem.endsWith('ly')) {
    stem = stem.slice(0, -2)
  }

  if (stem.length > 4 && /(ingly|edly|ing|ed)$/.test(stem)) {
    const suffix = stem.match(/(ingly|edly|ing|ed)$/)?.[0] ?? ''
    const base = stem.slice(0, -suffix.length)
    if (/[aeiouy]/.test(base)) {
      stem = base
      if (/(.)\1$/.test(stem) && !/(ll|ss|zz)$/.test(stem)) {
        stem = stem.slice(0, -1)
      } else if (/(at|bl|iz)$/.test(stem)) {
        stem += 'e'
      } else if (
        stem.length >= 3 &&
        !/[aeiouy]$/.test(stem) &&
        /[aeiouy]/.test(stem.slice(-2, -1)) &&
        !/[wxy]$/.test(stem)
      ) {
        stem += 'e'
      }
    }
  }

  return stem
}

function tokenizeText(value, includePunctuation) {
  const pattern = includePunctuation
    ? /[\p{L}\p{N}]+(?:['’][\p{L}\p{N}]+)*|[?.!]+/gu
    : /[\p{L}\p{N}]+(?:['’][\p{L}\p{N}]+)*/gu
  const matches = value.toLocaleLowerCase().match(pattern) ?? []

  return matches.map((token) => (/^[?.!]+$/u.test(token) ? punctuationToken : token))
}

function calculateGraph() {
  errorMessage.value = ''
  selectedWord.value = ''
  clearGeneratedSequence()
  const matches = textTokens.value

  if (matches.length < 2) {
    graphData.value = null
    errorMessage.value = 'Add at least two words or punctuation tokens to calculate a graph.'
    return
  }

  const words = matches.map((word) =>
    word === punctuationToken || !useStemming.value ? word : stemWord(word),
  )
  const followingCounts = new Map()
  const sourceCounts = new Map()

  for (let index = 0; index < words.length - 1; index += 1) {
    const from = words[index]
    const to = words[index + 1]
    const key = `${from}\u0000${to}`

    followingCounts.set(key, (followingCounts.get(key) ?? 0) + 1)
    sourceCounts.set(from, (sourceCounts.get(from) ?? 0) + 1)
  }

  const edges = [...followingCounts].map(([key, count]) => {
    const [from, to] = key.split('\u0000')
    return {
      from,
      to,
      count,
      probability: count / sourceCounts.get(from),
    }
  })

  graphData.value = {
    edges,
    stemming: useStemming.value,
    wordCount: words.length,
    uniqueWordCount: new Set(words).size,
    transitionCount: words.length - 1,
  }
}

function formatProbability(probability) {
  return probability < 0.01 ? probability.toFixed(3) : probability.toFixed(2)
}

function shortLabel(word) {
  if (word === punctuationToken) return punctuationToken
  return word.length > 9 ? `${word.slice(0, 8)}…` : word
}

function selectWord(word) {
  selectedWord.value = selectedWord.value === word ? '' : word
  clearGeneratedSequence()
}

function clearGeneratedSequence() {
  generatedSequence.value = ''
  sequenceNotice.value = ''
}

function pickNextEdge(outgoingEdges) {
  if (probabilisticSelection.value) {
    const selection = Math.random()
    let cumulativeProbability = 0

    for (const edge of outgoingEdges) {
      cumulativeProbability += edge.probability
      if (selection < cumulativeProbability) return edge
    }

    return outgoingEdges[outgoingEdges.length - 1]
  }

  const highestProbability = outgoingEdges.reduce(
    (highest, edge) => Math.max(highest, edge.probability),
    0,
  )

  return outgoingEdges
    .filter((edge) => edge.probability === highestProbability)
    .sort((a, b) => a.to.localeCompare(b.to))[0]
}

function generateSequence() {
  clearGeneratedSequence()

  if (!selectedWord.value || !graphData.value) {
    sequenceNotice.value = 'Select a word in the graph before generating a sequence.'
    return
  }

  const sequence = [selectedWord.value]
  let currentWord = selectedWord.value

  for (let index = 0; index < sequenceLength.value; index += 1) {
    const outgoingEdges = graphData.value.edges.filter((edge) => edge.from === currentWord)

    if (outgoingEdges.length === 0) {
      const generatedCount = sequence.length - 1
      sequenceNotice.value =
        generatedCount === 0
          ? `No following word was observed after “${currentWord}”.`
          : `Stopped after ${generatedCount} generated word${generatedCount === 1 ? '' : 's'}; no following word was observed after “${currentWord}”.`
      break
    }

    currentWord = pickNextEdge(outgoingEdges).to
    sequence.push(currentWord)
  }

  generatedSequence.value = sequence.join(' ')
}

function isMostLikelyEdge(edge) {
  return mostLikelyEdgesSet.value.has(edge)
}

function graphEdgeStyle(edge) {
  const isHighlighted = isMostLikelyEdge(edge)
  return {
    stroke: isHighlighted ? '#c56347' : '#a8b7ae',
    strokeWidth: isHighlighted ? 2.5 : 1.15,
    opacity: selectedWord.value ? (isHighlighted ? 1 : 0.15) : 0.8,
  }
}

function graphLabelStyle(edge) {
  const isHighlighted = isMostLikelyEdge(edge)
  return {
    fill: isHighlighted ? '#ad5036' : '#536c60',
    fontWeight: isHighlighted ? 700 : 400,
    opacity: selectedWord.value ? (isHighlighted ? 1 : 0.2) : 1,
  }
}

function graphNodeStyle(word) {
  const isSelected = word === selectedWord.value
  const isMostLikely = mostLikelyNextWords.value.has(word)

  return {
    fill: isSelected ? '#fff0e9' : isMostLikely ? '#e5f2e8' : '#eff5f0',
    stroke: isSelected ? '#c56347' : isMostLikely ? '#5d9c72' : '#79a28d',
    strokeWidth: isSelected || isMostLikely ? 2.5 : 1.3,
  }
}

function edgeCoordinates(edge) {
  const from = graphLayout.value.positions.get(edge.from)
  const to = graphLayout.value.positions.get(edge.to)
  if (!from || !to) return null

  if (edge.from === edge.to) {
    return {
      loop: true,
      d: `M ${from.x + 23} ${from.y - 28} C ${from.x + 96} ${from.y - 91}, ${from.x + 103} ${from.y + 44}, ${from.x + 30} ${from.y + 18}`,
      labelX: from.x + 72,
      labelY: from.y - 37,
    }
  }

  const dx = to.x - from.x
  const dy = to.y - from.y
  const length = Math.hypot(dx, dy) || 1
  const nodeRadius = 36
  const startX = from.x + (dx / length) * nodeRadius
  const startY = from.y + (dy / length) * nodeRadius
  const endX = to.x - (dx / length) * nodeRadius
  const endY = to.y - (dy / length) * nodeRadius
  const midpointX = (startX + endX) / 2
  const midpointY = (startY + endY) / 2
  const reverseExists = visibleEdges.value.some(
    (other) => other.from === edge.to && other.to === edge.from,
  )
  const curveOffset = reverseExists ? 18 : 0
  const perpendicularX = -dy / length
  const perpendicularY = dx / length
  const controlX = midpointX + perpendicularX * curveOffset
  const controlY = midpointY + perpendicularY * curveOffset
  const labelOffset = reverseExists ? curveOffset / 2 + 8 : 11

  return {
    loop: false,
    d: `M ${startX} ${startY} Q ${controlX} ${controlY} ${endX} ${endY}`,
    labelX: midpointX + perpendicularX * labelOffset,
    labelY: midpointY + perpendicularY * labelOffset,
  }
}

function goHome(event) {
  emit('navigate', event, '/')
}

function updateFullscreenState() {
  isGraphFullscreen.value = document.fullscreenElement === graphPanel.value
}

async function toggleFullscreen() {
  fullscreenError.value = ''
  const panel = graphPanel.value

  if (!panel) {
    fullscreenError.value = 'The graph panel is not available for fullscreen.'
    return
  }

  try {
    if (document.fullscreenElement === panel) {
      await document.exitFullscreen()
    } else if (typeof panel.requestFullscreen === 'function') {
      await panel.requestFullscreen()
    } else {
      fullscreenError.value = 'Fullscreen is not supported in this browser.'
    }
  } catch (error) {
    console.error('Unable to change graph fullscreen mode.', error)
    fullscreenError.value = 'Fullscreen could not be changed. Check your browser permissions and try again.'
  }
}

onMounted(() => {
  document.addEventListener('fullscreenchange', updateFullscreenState)
  updateFullscreenState()
})

onUnmounted(() => {
  document.removeEventListener('fullscreenchange', updateFullscreenState)
})

const exampleText =
  'A little word can lead to another word. Another word can lead to a new idea, and a new idea can lead to another story.'
</script>

<template>
  <main
    class="mx-auto max-w-[1220px] px-[42px] pb-8 pt-[35px] max-[900px]:px-[26px] max-[700px]:px-[18px] max-[700px]:py-[26px]"
  >
    <a
      class="inline-flex items-center gap-2 text-xs font-semibold text-[#73827a] transition-colors hover:text-[#233b37] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#4b826f]"
      href="/"
      @click="goHome"
    ><span class="text-base" aria-hidden="true">←</span> All tools</a>
    <section class="mb-[29px] mt-8 max-[700px]:mb-[22px] max-[700px]:mt-[29px]">
      <div
        class="flex items-center gap-[9px] font-mono text-[10px] uppercase tracking-[0.075em] text-[#77877e]"
      >
        <span
          class="size-[7px] rounded-full bg-[#d1845e] shadow-[0_0_0_4px_rgba(209,132,94,0.12)]"
        ></span>
        Language tool
      </div>
      <h1 class="mt-[13px] font-sans text-[clamp(42px,5vw,56px)] font-semibold leading-[1.08] tracking-[-0.07em] text-[#233b37]">
        Word <span class="text-[#7a9185]">graph</span>
      </h1>
      <p class="mt-2.5 text-[13px] text-[#7b8882]">
        Explore which words tend to follow each other in your text.
      </p>
    </section>

    <div
      class="grid grid-cols-[minmax(320px,0.86fr)_minmax(480px,1.35fr)] items-stretch gap-[18px] max-[900px]:grid-cols-[minmax(280px,0.8fr)_minmax(360px,1.2fr)] max-[900px]:gap-3 max-[700px]:grid-cols-1"
    >
      <section
        class="min-w-0 rounded-[14px] border border-[#e2e8e2] bg-[rgba(255,255,255,0.82)] p-[22px] shadow-[0_8px_30px_rgba(39,59,48,0.035)] max-[900px]:p-[17px] max-[700px]:p-[19px]"
        aria-labelledby="input-title"
      >
        <div class="flex items-start justify-between gap-3">
          <div>
            <span class="block font-mono text-[9px] tracking-[0.075em] text-[#91a098]">01 / YOUR TEXT</span>
            <h2 id="input-title" class="mt-2 font-sans text-[17px] font-bold tracking-[-0.04em] text-[#233b37]">
              Start with words
            </h2>
          </div>
          <button
            class="cursor-pointer border-0 bg-transparent py-[3px] text-[11px] font-semibold text-[#608577] hover:text-[#315d50] hover:underline hover:underline-offset-[3px] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#4b826f]"
            type="button"
            @click="text = exampleText"
          >Load example</button>
        </div>

        <label class="sr-only" for="source-text">Text to analyze</label>
        <textarea
          id="source-text"
          v-model="text"
          placeholder="Paste or type a passage here…"
          spellcheck="false"
          class="mt-5 min-h-[222px] w-full resize-y rounded-[9px] border border-[#e3e9e3] bg-[#fbfcfa] px-4 py-[15px] text-xs leading-[1.75] text-[#334842] outline-none transition placeholder:text-[#aab4ae] focus:border-[#94b5a6] focus:shadow-[0_0_0_3px_rgba(75,135,113,0.1)] max-[700px]:min-h-[185px]"
        ></textarea>
        <div class="mt-2 flex justify-between gap-2.5 text-[10px] text-[#9aa59f] max-[420px]:text-[9px]">
          <span>{{ usePunctuation ? '?, !, and . become [punctuation] tokens.' : 'Punctuation is ignored.' }}</span>
          <span>{{ textTokens.length }} {{ usePunctuation ? 'tokens' : 'words' }}</span>
        </div>

        <label class="mt-[17px] flex min-h-[63px] cursor-pointer items-center gap-[11px] py-2.5">
          <input v-model="usePunctuation" class="peer sr-only" type="checkbox" />
          <span
            class="size-[17px] flex-none rounded border border-[#cbd6ce] bg-white transition peer-checked:border-[#4b826f] peer-checked:bg-[#4b826f] peer-checked:shadow-[inset_0_0_0_3px_#fff] peer-focus-visible:outline-2 peer-focus-visible:outline-offset-2 peer-focus-visible:outline-[#4b826f]"
            aria-hidden="true"
          ></span>
          <span class="grid gap-[3px]">
            <strong class="text-[11px] font-semibold text-[#40564e]">Use punctuation</strong>
            <small class="text-[10px] text-[#929e97]">
              Include ?, !, and . as [punctuation] tokens.
            </small>
          </span>
          <span class="ml-auto font-mono text-[8px] tracking-[0.06em] text-[#a0aaa4]">OPTIONAL</span>
        </label>

        <label class="mt-[17px] flex min-h-[63px] cursor-pointer items-center gap-[11px] py-2.5">
          <input v-model="useStemming" class="peer sr-only" type="checkbox" />
          <span
            class="size-[17px] flex-none rounded border border-[#cbd6ce] bg-white transition peer-checked:border-[#4b826f] peer-checked:bg-[#4b826f] peer-checked:shadow-[inset_0_0_0_3px_#fff] peer-focus-visible:outline-2 peer-focus-visible:outline-offset-2 peer-focus-visible:outline-[#4b826f]"
            aria-hidden="true"
          ></span>
          <span class="grid gap-[3px]">
            <strong class="text-[11px] font-semibold text-[#40564e]">Use stemming</strong>
            <small class="text-[10px] text-[#929e97]">
              Group English word forms together, like “walk” and “walking”.
            </small>
          </span>
          <span class="ml-auto font-mono text-[8px] tracking-[0.06em] text-[#a0aaa4]">OPTIONAL</span>
        </label>

        <button
          class="mt-[13px] flex min-h-11 w-full cursor-pointer items-center justify-between rounded-[7px] border-0 bg-[#315f53] px-[15px] text-xs font-semibold text-white transition hover:-translate-y-px hover:bg-[#264f44] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#4b826f]"
          type="button"
          @click="calculateGraph"
        >
          Calculate graph <span class="text-base font-normal" aria-hidden="true">↗</span>
        </button>
        <p v-if="errorMessage" class="mt-[11px] text-[11px] text-[#a74637]" role="alert">
          {{ errorMessage }}
        </p>
      </section>

      <section
        ref="graphPanel"
        class="graph-panel min-w-0 rounded-[14px] border border-[#e2e8e2] bg-[rgba(255,255,255,0.82)] p-[22px] shadow-[0_8px_30px_rgba(39,59,48,0.035)] max-[900px]:p-[17px] max-[700px]:p-[19px]"
        aria-labelledby="graph-title"
      >
        <div class="flex min-h-[35px] items-start justify-between gap-3">
          <div>
            <span class="block font-mono text-[9px] tracking-[0.075em] text-[#91a098]">02 / THE CONNECTIONS</span>
            <h2 id="graph-title" class="mt-2 font-sans text-[17px] font-bold tracking-[-0.04em] text-[#233b37]">
              Word relationships
            </h2>
          </div>
          <div class="flex items-center gap-3">
            <span
              v-if="graphData"
              class="inline-flex items-center gap-[6px] font-mono text-[9px] text-[#648277]"
            ><span class="size-[6px] rounded-full bg-[#6ba085]"></span> Graph ready</span>
            <button
              v-if="graphData"
              class="cursor-pointer rounded-md border border-[#dce6de] bg-[#f7faf7] px-2.5 py-1.5 text-[10px] font-semibold text-[#4c7060] transition hover:border-[#afc7b7] hover:bg-[#edf4ee] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#4b826f]"
              type="button"
              :aria-pressed="isGraphFullscreen"
              :aria-label="isGraphFullscreen ? 'Exit fullscreen graph' : 'View graph fullscreen'"
              @click="toggleFullscreen"
            >{{ isGraphFullscreen ? 'Exit fullscreen' : 'Fullscreen' }}</button>
          </div>
        </div>
        <p
          v-if="fullscreenError"
          class="mt-2 text-[11px] text-[#a74637]"
          role="alert"
        >{{ fullscreenError }}</p>

        <template v-if="graphData">
          <div class="mt-[22px] rounded-[9px] border border-[#e7ece7] bg-[#fafbf9] px-[14px] pb-[10px] pt-3">
            <div class="flex items-center justify-between">
              <label class="text-[10px] font-semibold text-[#53675e]" for="cutoff-slider">
                Minimum probability
              </label>
              <output
                class="min-w-10 rounded bg-[#e9f1eb] px-[6px] py-1 text-center font-mono text-[10px] text-[#416e5c]"
                for="cutoff-slider"
              >{{ cutoff.toFixed(2) }}</output>
            </div>
            <input
              id="cutoff-slider"
              v-model.number="cutoff"
              class="cutoff-slider mt-2.5 h-[14px] w-full cursor-pointer appearance-none bg-transparent"
              type="range"
              min="0"
              max="1"
              step="0.01"
            />
            <div class="flex justify-between text-[9px] text-[#a0aaa4]">
              <span>Show all</span><span>Only likely words</span>
            </div>
          </div>

          <div class="flex min-h-[46px] items-center gap-[22px] border-b border-[#edf0ec] max-[420px]:gap-3">
            <div class="flex items-baseline gap-1.5 max-[420px]:gap-1">
              <strong class="font-sans text-sm font-bold text-[#40594e]">{{ graphStats.connections }}</strong>
              <span class="text-[9px] text-[#95a099] max-[420px]:text-[8px]">connections shown</span>
            </div>
            <div class="flex items-baseline gap-1.5 max-[420px]:gap-1">
              <strong class="font-sans text-sm font-bold text-[#40594e]">{{ graphStats.uniqueWords }}</strong>
              <span class="text-[9px] text-[#95a099] max-[420px]:text-[8px]">unique tokens</span>
            </div>
            <span
              v-if="graphData.stemming"
              class="ml-auto rounded bg-[#f3eee1] px-1.5 py-1 font-mono text-[8px] tracking-[0.04em] text-[#967e4a]"
            >STEMMED</span>
          </div>

          <div
            v-if="selectedWord"
            class="mt-3 space-y-3"
          >
            <div class="flex flex-wrap items-center gap-2 rounded-lg border border-[#f0dfd3] bg-[#fffaf6] px-3 py-2">
              <div class="flex flex-wrap items-center gap-2" role="status" aria-live="polite">
                <strong class="mr-1 text-[10px] font-semibold text-[#6d574a]">
                  Observed after {{ selectedWord }}:
                </strong>
                <template v-if="observedNextEdges.length">
                  <span
                    v-for="edge in observedNextEdges"
                    :key="`${edge.from}-${edge.to}`"
                    class="inline-flex items-center gap-1 rounded-full bg-[#f7e7dc] px-2 py-1 text-[10px] font-semibold text-[#9b5037]"
                  >
                    {{ edge.to }}
                    <span class="font-mono text-[9px]">{{ formatProbability(edge.probability) }}</span>
                  </span>
                </template>
                <span v-else class="text-[10px] text-[#927f72]">
                  No following words were observed.
                </span>
              </div>
              <button
                class="ml-auto cursor-pointer border-0 bg-transparent text-[10px] font-semibold text-[#8b6754] underline underline-offset-2 hover:text-[#5d4334]"
                type="button"
                @click="selectWord(selectedWord)"
              >Clear</button>
            </div>

            <div class="rounded-lg border border-[#e7ece7] bg-[#fafbf9] p-3">
              <div class="flex flex-wrap items-end gap-3">
                <div class="min-w-[160px] flex-1">
                  <div class="mb-1 flex items-center justify-between">
                    <label class="text-[10px] font-semibold text-[#53675e]" for="sequence-length">
                      Next words
                    </label>
                    <output
                      class="min-w-8 rounded bg-[#e9f1eb] px-1.5 py-0.5 text-center font-mono text-[10px] text-[#416e5c]"
                      for="sequence-length"
                    >{{ sequenceLength }}</output>
                  </div>
                  <input
                    id="sequence-length"
                    v-model.number="sequenceLength"
                    class="cutoff-slider h-[14px] w-full cursor-pointer appearance-none bg-transparent"
                    type="range"
                    min="1"
                    max="20"
                    step="1"
                  />
                </div>
                <label class="flex min-h-9 cursor-pointer items-center gap-2">
                  <input v-model="probabilisticSelection" class="peer sr-only" type="checkbox" />
                  <span
                    class="size-[15px] flex-none rounded border border-[#cbd6ce] bg-white transition peer-checked:border-[#4b826f] peer-checked:bg-[#4b826f] peer-checked:shadow-[inset_0_0_0_3px_#fff] peer-focus-visible:outline-2 peer-focus-visible:outline-offset-2 peer-focus-visible:outline-[#4b826f]"
                    aria-hidden="true"
                  ></span>
                  <span class="text-[10px] font-semibold text-[#53675e]">Probabilistic selection</span>
                </label>
                <button
                  class="flex min-h-9 cursor-pointer items-center gap-2 rounded-[7px] border-0 bg-[#315f53] px-3 text-[10px] font-semibold text-white transition hover:bg-[#264f44] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#4b826f]"
                  type="button"
                  @click="generateSequence"
                >Generate sequence <span aria-hidden="true">↗</span></button>
              </div>
              <p class="mt-1 text-[9px] text-[#98a39c]">
                Generates the selected word followed by up to {{ sequenceLength }}
                {{ sequenceLength === 1 ? 'word' : 'words' }} from observed transitions.
              </p>
              <p class="mt-1 text-[9px] text-[#98a39c]">
                {{
                  probabilisticSelection
                    ? 'Each next word is sampled according to its observed probability.'
                    : 'Each step follows the most likely next word.'
                }}
              </p>

              <div
                v-if="generatedSequence"
                class="mt-3 rounded-md border border-[#dfe8df] bg-white px-3 py-2.5"
                role="region"
                aria-label="Generated text sequence"
                aria-live="polite"
              >
                <p class="text-[9px] font-semibold uppercase tracking-[0.06em] text-[#91a098]">
                  Generated sequence
                </p>
                <p class="mt-1 break-words text-sm leading-relaxed text-[#34594b]">
                  {{ generatedSequence }}
                </p>
                <p v-if="sequenceNotice" class="mt-1 text-[10px] text-[#927f72]">
                  {{ sequenceNotice }}
                </p>
              </div>
              <p v-else-if="sequenceNotice" class="mt-2 text-[10px] text-[#a74637]" role="alert">
                {{ sequenceNotice }}
              </p>
            </div>
          </div>

          <div
            v-if="visibleEdges.length"
            class="graph-viewport flex h-[393px] max-w-full items-start justify-start overflow-auto border-b border-[#edf0ec] max-[700px]:h-[350px]"
            aria-live="polite"
          >
            <svg
              class="graph-svg m-auto flex-none overflow-visible"
              :width="graphLayout.size"
              :height="graphLayout.size"
              :viewBox="`0 0 ${graphLayout.size} ${graphLayout.size}`"
              role="group"
              :aria-label="`Word graph with ${graphStats.connections} connections. Select a word to highlight its most likely next words.`"
            >
              <defs>
                <marker
                  id="arrowhead"
                  markerWidth="8"
                  markerHeight="8"
                  refX="6"
                  refY="4"
                  orient="auto"
                  markerUnits="strokeWidth"
                >
                  <path d="M 0 0 L 8 4 L 0 8 z" fill="#9aa9a5" />
                </marker>
              </defs>
              <g class="graph-edges">
                <g v-for="edge in visibleEdges" :key="`${edge.from}-${edge.to}`">
                  <title>
                    {{ edge.from }} → {{ edge.to }}: probability {{ formatProbability(edge.probability) }}
                    ({{ edge.count }} occurrence{{ edge.count === 1 ? '' : 's' }})
                  </title>
                  <path
                    v-if="edgeCoordinates(edge)"
                    :d="edgeCoordinates(edge).d"
                    class="fill-none stroke-[#a8b7ae] opacity-80 [stroke-width:1.15]"
                    :style="graphEdgeStyle(edge)"
                    marker-end="url(#arrowhead)"
                  />
                  <text
                    v-if="edgeCoordinates(edge)"
                    class="fill-[#536c60] font-mono text-[10px] [dominant-baseline:middle] [paint-order:stroke] [stroke:#fff] [stroke-width:4px] [text-anchor:middle]"
                    :x="edgeCoordinates(edge).labelX"
                    :y="edgeCoordinates(edge).labelY"
                    :style="graphLabelStyle(edge)"
                  >{{ formatProbability(edge.probability) }}</text>
                </g>
              </g>
              <g
                v-for="word in graphLayout.nodeWords"
                :key="word"
                class="graph-node cursor-pointer focus-visible:outline-none focus-visible:[filter:drop-shadow(0_0_4px_#c56347)]"
                role="button"
                tabindex="0"
                :aria-label="`Highlight most likely next words after ${word}`"
                :aria-pressed="selectedWord === word"
                :opacity="selectedWord && !highlightedWords.has(word) ? 0.25 : 1"
                @click="selectWord(word)"
                @keydown.enter.prevent="selectWord(word)"
                @keydown.space.prevent="selectWord(word)"
              >
                <title>{{ word }}</title>
                <circle
                  class="fill-[#eff5f0] stroke-[#79a28d] [stroke-width:1.3]"
                  :cx="graphLayout.positions.get(word).x"
                  :cy="graphLayout.positions.get(word).y"
                  r="36"
                  :style="graphNodeStyle(word)"
                />
                <text
                  class="fill-[#34594b] font-sans text-[10px] font-semibold [dominant-baseline:middle] [text-anchor:middle]"
                  :x="graphLayout.positions.get(word).x"
                  :y="graphLayout.positions.get(word).y + 4"
                  :style="word === punctuationToken ? { fontSize: '8px' } : undefined"
                >{{ shortLabel(word) }}</text>
              </g>
            </svg>
          </div>
          <div
            v-else
            class="flex min-h-[270px] flex-col items-center justify-center text-center"
            aria-live="polite"
          >
            <span class="mb-[13px] grid size-9 place-items-center rounded-full bg-[#eff4ef] text-lg text-[#709080]">
              ↗
            </span>
            <strong class="font-sans text-xs font-bold text-[#52665c]">
              No connections above {{ cutoff.toFixed(2) }}
            </strong>
            <p class="mt-[7px] max-w-[260px] text-[10px] leading-[1.6] text-[#98a39c]">
              Lower the cutoff to bring more word relationships into view.
            </p>
          </div>

          <div class="flex min-h-[34px] items-end justify-between gap-2.5 text-[9px] text-[#9ba69f]">
            <span class="inline-flex items-center gap-[7px]">
              <i class="h-px w-4 bg-[#93aa9c]"></i> Probability of the next word
            </span>
            <span>Arrows show direction</span>
          </div>
        </template>

        <div
          v-else
          class="flex min-h-[477px] flex-col items-center justify-center text-center max-[700px]:min-h-[350px]"
        >
          <div class="relative mb-[15px] h-[155px] w-[210px]" aria-hidden="true">
            <span class="absolute left-[62px] top-[62px] h-px w-[94px] origin-left rotate-[14deg] bg-[#c9d6cd]"></span>
            <span class="absolute left-16 top-[72px] h-px w-[82px] origin-left rotate-[126deg] bg-[#c9d6cd]"></span>
            <span class="absolute bottom-[29px] left-[105px] h-px w-20 origin-left -rotate-[48deg] bg-[#c9d6cd]"></span>
            <span class="absolute left-[18px] top-[27px] grid size-[68px] place-items-center rounded-full border border-[#9bb7a5] bg-[#f4f8f3] text-[10px] text-[#567465]">
              word
            </span>
            <span class="absolute right-3 top-[43px] grid size-[68px] place-items-center rounded-full border border-[#9bb7a5] bg-[#f4f8f3] text-[10px] text-[#567465]">
              next
            </span>
            <span class="absolute bottom-px left-[70px] grid size-[68px] place-items-center rounded-full border border-[#9bb7a5] bg-[#f4f8f3] text-[10px] text-[#567465]">
              again
            </span>
          </div>
          <strong class="font-sans text-xs font-bold text-[#52665c]">Your graph will appear here</strong>
          <p class="mt-[7px] max-w-[260px] text-[10px] leading-[1.6] text-[#98a39c]">
            Add a passage and calculate to see word-to-word probabilities.
          </p>
        </div>
      </section>
    </div>

    <footer class="mt-[22px] flex justify-between gap-3 text-[9px] text-[#9aa59f] max-[700px]:flex-col">
      <span>
        Each connection is the probability that a word or punctuation token follows another, based on the text provided.
      </span>
      <span class="whitespace-nowrap">
        jackman.ch <i class="px-1 not-italic text-[#c28a69]">·</i> Word graph
      </span>
    </footer>
  </main>
</template>
