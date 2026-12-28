<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import { useHead } from '@unhead/vue'

const email = 'nicholas@nicholasbennett.work'
const resume = '/resumes/Nicholas_Bennett_SDR_Resume.pdf'
const linkedin = 'https://www.linkedin.com/in/nicholasrrbennett/'

const specs = [
  { value: '16 yrs', label: 'advising Northwestern faculty' },
  { value: '1.5 yrs', label: 'shipping software at a security company' },
  { value: '0', label: 'fear of hearing no' },
]

const facts = [
  'I’m 6’6” with tattoos, so people expect intimidating. They get goofy.',
  'Uber riders kept asking how to buy the Subaru I drove. It wasn’t for sale.',
  'I did rejection therapy on purpose: asking strangers for things just to hear no.',
  'I used to DJ hard techno and schranz as SIRVIX. I still dance at the shows.',
  'At Trader Joe’s, customers went back for whatever I recommended at checkout.',
  'When API mocking tools let me down, I built my own in Python and JavaScript.',
  'Kellogg faculty asked for me by name. For 16 years.',
  'I can’t stop showing strangers hidden iPhone settings.',
]

const index = ref(0)
let timer = null
function nextFact() {
  index.value = (index.value + 1) % facts.length
}
function shuffle() {
  nextFact()
  restart()
}
function restart() {
  clearInterval(timer)
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
  timer = setInterval(nextFact, 6000)
}
onMounted(restart)
onBeforeUnmount(() => clearInterval(timer))

const title = 'Nicholas Bennett | SDR for B2B SaaS and Services'
const description = 'Software engineer turned SDR. 4,379 Uber riders rated me 4.99. I’ll learn your product, start real conversations and make you look great for hiring me.'
useHead({
  title,
  link: [{ rel: 'canonical', href: 'https://nicholasbennett.work/' }],
  meta: [
    { name: 'description', content: description },
    { name: 'robots', content: 'index, follow' },
    { property: 'og:title', content: title },
    { property: 'og:description', content: description },
    { property: 'og:image', content: 'https://nicholasbennett.work/portrait-share.jpg' },
    { name: 'twitter:card', content: 'summary_large_image' },
  ],
})
</script>

<template>
  <main class="sdr">
    <figure class="shot">
      <img
        src="/portrait.webp"
        srcset="/portrait-small.webp 360w, /portrait.webp 720w"
        sizes="(max-width: 760px) 112px, 40vw"
        width="720" height="960" fetchpriority="high"
        alt="Nicholas Bennett, smiling"
      />
      <span class="sticker" aria-hidden="true">Available<br />now</span>
    </figure>

    <section class="pitch" aria-labelledby="name">
      <p class="kicker">SDR and BDR for B2B SaaS and services</p>
      <h1 id="name" class="name">Nicholas Bennett</h1>
      <p class="headline">4,379 Uber riders rated me 4.99. Your prospects are next.</p>
      <p class="blurb">I’m a software engineer who’d rather be talking to people. I’ll learn your product down to the API, open doors with real curiosity, and make you look great for hiring me.</p>

      <ul class="specs" aria-label="At a glance">
        <li v-for="s in specs" :key="s.value"><strong>{{ s.value }}</strong><span>{{ s.label }}</span></li>
      </ul>

      <div class="cta">
        <a class="btn primary" :href="resume" target="_blank" rel="noopener">Get my resume</a>
        <a class="btn" :href="`mailto:${email}`">Email me</a>
        <a class="link" :href="linkedin">LinkedIn</a>
      </div>

      <div class="fact">
        <p class="fact-label">Fun fact {{ index + 1 }} of {{ facts.length }}</p>
        <p class="fact-text" aria-live="polite">
          <Transition name="fade" mode="out-in"><span :key="index">{{ facts[index] }}</span></Transition>
        </p>
        <button type="button" class="shuffle" @click="shuffle" aria-label="Show another fun fact">Another</button>
      </div>
    </section>
  </main>
</template>

<style scoped>
.sdr {
  --accent: #ff5a36;
  --accent-ink: #b8321a;
  --sun: #ffd23f;
  min-height: 100svh;
  max-width: 1120px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: minmax(0, 0.9fr) minmax(0, 1.1fr);
  align-items: center;
  gap: clamp(24px, 5vw, 72px);
  padding: clamp(20px, 4vh, 48px) clamp(20px, 5vw, 56px);
}

.shot { position: relative; margin: 0; }
.shot img {
  display: block; width: 100%; height: auto;
  max-height: calc(100svh - 96px);
  aspect-ratio: 3 / 4; object-fit: cover; object-position: center 30%;
  border-radius: 28px;
  box-shadow: 0 24px 60px -24px rgba(27, 24, 48, 0.45);
}
.sticker {
  position: absolute; top: 18px; right: -14px;
  display: grid; place-items: center; text-align: center;
  width: 96px; height: 96px; border-radius: 50%;
  background: var(--sun); color: var(--ink);
  font-family: var(--font-display); font-weight: 800; font-size: 15px; line-height: 1.05;
  transform: rotate(12deg);
  box-shadow: 0 8px 20px -8px rgba(27, 24, 48, 0.5);
}

.kicker { font-size: 15px; font-weight: 600; color: var(--accent-ink); }
.name { font-family: var(--font-display); font-weight: 700; font-size: 18px; margin-top: 10px; color: var(--ink-3); }
.headline {
  font-family: var(--font-display); font-weight: 800;
  font-size: clamp(32px, 4.4vw, 54px); line-height: 1.02; letter-spacing: -0.02em;
  margin-top: 6px;
}
.blurb { margin-top: 16px; font-size: clamp(16px, 1.35vw, 18px); line-height: 1.5; color: var(--ink-2); max-width: 34em; }

.specs { list-style: none; padding: 0; margin: 22px 0 0; display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
.specs li { background: var(--surface); border-radius: 14px; padding: 12px 14px; display: flex; flex-direction: column; gap: 2px; }
.specs strong { font-family: var(--font-display); font-weight: 800; font-size: 22px; line-height: 1.1; }
.specs span { font-size: 13px; line-height: 1.3; color: var(--ink-3); }

.cta { display: flex; flex-wrap: wrap; align-items: center; gap: 10px 14px; margin-top: 22px; }
.btn {
  display: inline-flex; align-items: center; min-height: 48px; padding: 0 22px;
  border-radius: 999px; font-weight: 600; font-size: 16px;
  border: 2px solid var(--ink); transition: transform 0.15s ease, background 0.15s ease;
}
.btn:hover { transform: translateY(-2px); }
.btn.primary { background: var(--ink); color: #fff; }
.btn:not(.primary):hover { background: var(--surface); }
.link { font-weight: 600; text-decoration: underline; text-underline-offset: 4px; min-height: 44px; display: inline-flex; align-items: center; }

.fact {
  margin-top: 22px; padding: 14px 16px; border-radius: 16px;
  background: var(--surface); border: 2px dashed rgba(27, 24, 48, 0.18);
  display: grid; grid-template-columns: 1fr auto; align-items: center; gap: 4px 12px;
}
.fact-label { grid-column: 1 / -1; font-size: 13px; font-weight: 600; color: var(--accent-ink); }
.fact-text { font-size: 15px; line-height: 1.4; min-height: 2.8em; display: flex; align-items: center; }
.shuffle {
  font: inherit; font-weight: 600; font-size: 14px; cursor: pointer;
  border: 0; border-radius: 999px; padding: 10px 14px; min-height: 44px;
  background: var(--sun); color: var(--ink);
}
.shuffle:hover { filter: brightness(0.95); }

.fade-enter-active, .fade-leave-active { transition: opacity 0.25s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }

@media (max-width: 760px) {
  .sdr {
    grid-template-columns: 112px 1fr;
    align-items: start; align-content: center;
    gap: 0 16px; padding: 18px 18px 20px;
  }
  .shot { grid-column: 1; grid-row: 1 / span 3; }
  .shot img { border-radius: 20px; max-height: none; }
  .sticker { width: 58px; height: 58px; font-size: 10px; top: -8px; right: -12px; }
  .pitch { display: contents; }
  .kicker { grid-column: 2; grid-row: 1; }
  .name { grid-column: 2; grid-row: 2; }
  .headline { grid-column: 2; grid-row: 3; }
  .kicker { font-size: 13px; margin-top: 2px; }
  .name { font-size: 16px; margin-top: 6px; }
  .headline { font-size: clamp(22px, 6.4vw, 28px); }
  .blurb, .specs, .cta, .fact { grid-column: 1 / -1; }
  .blurb { font-size: 15px; margin-top: 14px; }
  .specs { margin-top: 12px; gap: 8px; }
  .specs li { padding: 9px 10px; border-radius: 12px; }
  .specs strong { font-size: 17px; }
  .specs span { font-size: 11.5px; }
  .cta { margin-top: 14px; gap: 8px 12px; }
  .btn { min-height: 46px; padding: 0 18px; font-size: 15px; }
  .fact { margin-top: 14px; padding: 10px 12px; }
  .fact-text { font-size: 14px; }
}

@media (prefers-reduced-motion: reduce) {
  .btn { transition: none; }
  .btn:hover { transform: none; }
  .fade-enter-active, .fade-leave-active { transition: none; }
}
</style>
