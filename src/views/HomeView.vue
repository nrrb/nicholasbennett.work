<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import { useHead } from '@unhead/vue'

const email = 'nicholas@nicholasbennett.work'
const resume = '/resumes/Nicholas_Bennett_Resume_Technical_Customer_Success.pdf'
const linkedin = 'https://www.linkedin.com/in/nicholasrrbennett/'

const specs = [
  { value: '16 yrs', label: 'advising Northwestern faculty' },
  { value: '1.5 yrs', label: 'shipping software at a security company' },
  { value: '4.99', label: 'rating from 4,379 Uber riders' },
]

const facts = [
  { text: 'I’m 6’6” with tattoos, so people expect intimidating. They get friendly and goofy.' },
  { text: 'Three professors wanted a $20K workstation. I asked what happens when the power goes out. They went with the cloud.' },
  { text: 'Uber riders kept asking to buy my Subaru. So I became a Subaru car salesman.' },
  { text: 'I’ve practiced rejection therapy: asking strangers for stuff until “no” lost its edge.' },
  { text: 'I’ve DJed techno in public and made people’s nights.' },
  { text: 'Trader Joe’s customers bought whatever I raved about, and I got a 5-star Google review naming me in my first 3 weeks.' },
  { text: 'I cloned Tinder for fun to show off my portfolio:', link: 'bigfriendlyfunction.com', href: 'https://bigfriendlyfunction.com' },
  { text: 'Kellogg faculty asked for me by name, for 16 years, even when they left for Harvard.' },
  { text: 'I make friends with strangers by showing them hidden iPhone settings.' },
  { text: 'One of my GitHub repos has 498 stars.' },
  { text: 'I learned C at 13, Python at 29, and Node.js at 40.' },
  { text: 'I’ve run two recurring public meetups in Baltimore to build community.' },
  { text: 'I’ve co-authored two peer-reviewed research papers on social network analysis.' },
  { text: 'I held the school record for rope climb when I was 11.' },
  { text: 'My Spotify estimated age is 22.' },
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
  timer = setInterval(nextFact, 7000)
}
onMounted(restart)
onBeforeUnmount(() => clearInterval(timer))

const title = 'Nicholas Bennett | Technical Customer Success & Solutions'
const description = 'Software engineer by trade, customer advocate by nature. 16 years advising Northwestern faculty, then building software at a security company. I’ll learn your product down to the code.'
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
  <main class="home">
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
      <p class="kicker">Technical Customer Success &amp; Solutions Consulting</p>
      <h1 id="name" class="name">Nicholas Bennett</h1>
      <p class="headline">Speaks engineer. Thinks customer.</p>
      <p class="blurb">I’m a software engineer who’d rather be talking to your customers. I’ll learn your product down to the code, ask what they’re really trying to do, and help them get there.</p>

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
          <Transition name="fade" mode="out-in"><span :key="index">{{ facts[index].text }}<template v-if="facts[index].link"> <a class="fact-link" :href="facts[index].href" target="_blank" rel="noopener">{{ facts[index].link }}</a></template></span></Transition>
        </p>
        <button type="button" class="shuffle" @click="shuffle" aria-label="Show another fun fact">Another</button>
      </div>
    </section>
  </main>
</template>

<style scoped>
.home {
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
  width: 104px; height: 104px;
  color: var(--ink);
  font-family: var(--font-display); font-weight: 800; font-size: 15px; line-height: 1.05;
  transform: rotate(12deg);
  filter: drop-shadow(0 6px 10px rgba(27, 24, 48, 0.35));
}
.sticker::before {
  content: ''; position: absolute; inset: 0; z-index: -1;
  background: var(--sun);
  clip-path: polygon(50.0% 0.0%, 55.4% 9.4%, 62.9% 1.7%, 65.7% 12.1%, 75.0% 6.7%, 75.0% 17.5%, 85.4% 14.6%, 82.5% 25.0%, 93.3% 25.0%, 87.9% 34.3%, 98.3% 37.1%, 90.6% 44.6%, 100.0% 50.0%, 90.6% 55.4%, 98.3% 62.9%, 87.9% 65.7%, 93.3% 75.0%, 82.5% 75.0%, 85.4% 85.4%, 75.0% 82.5%, 75.0% 93.3%, 65.7% 87.9%, 62.9% 98.3%, 55.4% 90.6%, 50.0% 100.0%, 44.6% 90.6%, 37.1% 98.3%, 34.3% 87.9%, 25.0% 93.3%, 25.0% 82.5%, 14.6% 85.4%, 17.5% 75.0%, 6.7% 75.0%, 12.1% 65.7%, 1.7% 62.9%, 9.4% 55.4%, 0.0% 50.0%, 9.4% 44.6%, 1.7% 37.1%, 12.1% 34.3%, 6.7% 25.0%, 17.5% 25.0%, 14.6% 14.6%, 25.0% 17.5%, 25.0% 6.7%, 34.3% 12.1%, 37.1% 1.7%, 44.6% 9.4%);
}

.kicker { font-size: 15px; font-weight: 600; color: var(--accent-ink); }
.name { font-family: var(--font-display); font-weight: 700; font-size: 18px; margin-top: 10px; color: var(--ink-3); }
.headline {
  font-family: var(--font-display); font-weight: 800;
  font-size: clamp(30px, min(4.4vw, 6.4vh), 54px); line-height: 1.02; letter-spacing: -0.02em;
  margin-top: 6px;
}
.blurb { margin-top: clamp(10px, 2vh, 16px); font-size: clamp(16px, 1.35vw, 18px); line-height: 1.5; color: var(--ink-2); max-width: 34em; }

.specs { list-style: none; padding: 0; margin: clamp(12px, 2.6vh, 22px) 0 0; display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
.specs li { background: var(--surface); border-radius: 14px; padding: 12px 14px; display: flex; flex-direction: column; gap: 2px; }
.specs strong { font-family: var(--font-display); font-weight: 800; font-size: 22px; line-height: 1.1; }
.specs span { font-size: 13px; line-height: 1.3; color: var(--ink-3); }

.cta { display: flex; flex-wrap: wrap; align-items: center; gap: 10px 14px; margin-top: clamp(12px, 2.6vh, 22px); }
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
  margin-top: clamp(12px, 2.6vh, 22px); padding: 14px 16px; border-radius: 16px;
  background: var(--surface); border: 2px dashed rgba(27, 24, 48, 0.18);
  display: grid; grid-template-columns: 1fr auto; align-items: center; gap: 4px 12px;
}
.fact-label { grid-column: 1 / -1; font-size: 13px; font-weight: 600; color: var(--accent-ink); }
.fact-text { font-size: 15px; line-height: 1.4; min-height: 4.2em; display: flex; align-items: center; }
.fact-link { font-weight: 600; text-decoration: underline; text-underline-offset: 3px; }
.shuffle {
  font: inherit; font-weight: 600; font-size: 14px; cursor: pointer;
  border: 0; border-radius: 999px; padding: 10px 14px; min-height: 44px;
  background: var(--sun); color: var(--ink);
}
.shuffle:hover { filter: brightness(0.95); }

.fade-enter-active, .fade-leave-active { transition: opacity 0.25s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }

@media (max-width: 760px) {
  .home {
    grid-template-columns: 84px 1fr;
    align-items: start; align-content: center;
    gap: 0 14px; padding: 14px 16px 16px;
  }
  .shot { grid-column: 1; grid-row: 1 / span 3; align-self: center; }
  .shot img { border-radius: 16px; max-height: none; }
  .sticker { width: 52px; height: 52px; font-size: 8.5px; top: -12px; right: -14px; }
  .pitch { display: contents; }
  .kicker { grid-column: 2; grid-row: 1; font-size: 12.5px; }
  .name { grid-column: 2; grid-row: 2; font-size: 15px; margin-top: 2px; }
  .headline { grid-column: 2; grid-row: 3; font-size: clamp(20px, 5.9vw, 26px); margin-top: 2px; }
  .blurb, .specs, .cta, .fact { grid-column: 1 / -1; }
  .blurb { font-size: 14.5px; line-height: 1.45; margin-top: 12px; }
  .specs { margin-top: 10px; gap: 6px; }
  .specs li { padding: 8px 9px; border-radius: 12px; }
  .specs strong { font-size: 16px; }
  .specs span { font-size: 11.5px; line-height: 1.25; }
  .cta { margin-top: 12px; gap: 8px 10px; }
  .btn { min-height: 44px; padding: 0 16px; font-size: 14.5px; }
  .link { font-size: 14.5px; }
  .fact { margin-top: 12px; padding: 8px 12px; gap: 2px 10px; }
  .fact-label { font-size: 12px; }
  .fact-text { font-size: 13.5px; min-height: 5.6em; }
  .shuffle { padding: 8px 12px; font-size: 13px; }
}

@media (prefers-reduced-motion: reduce) {
  .btn { transition: none; }
  .btn:hover { transform: none; }
  .fade-enter-active, .fade-leave-active { transition: none; }
}
</style>
