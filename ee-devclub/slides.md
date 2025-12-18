---
autoplay: 5000
layout: center
highlighter: shiki
css: unocss
colorSchema: dark
transition: fade-out
title: Andromeda - Opinionated Micro-services That Scale at a Bank — our journey in platform engineering
exportFilename: Andromeda - Opinionated Micro-services That Scale at a Bank — our journey in platform engineering
lineNumbers: false
drawings:
  persist: false
mdc: true
clicks: 0
preload: false
glowSeed: 229
routerMode: hash
glowHue: 175
spaceTravel: true
spaceThrottle: 0.005
---

<LaunchCountdown target="2025-12-18T19:00:00" />
<AudioPlaylist :tracks="['/music/20K and Beyond.mp3', '/music/Launch Beyond Limits.mp3', '/music/Observability Star - Tracing the Light.mp3', '/music/You Build It, You Run It — Gravity Break.mp3', '/music/The Andromeda Anthem.mp3']" loop />

<div class="absolute bottom-8 left-10">
  <div class="text-xl font-light opacity-60">Andromeda</div>
  <div class="text-sm opacity-40">Opinionated Micro-services That Scale at a Bank</div>
</div>

<img src="/Swedbank_pos.svg" class="absolute top-8 right-10 h-10">

---
layout: intro
class: px-35
glowSeed: 205
glowHue: 175
spaceTravel: true
spaceThrottle: 0.005
---

<div>
  <div
    flex flex-col items-center transition duration-500 ease-in-out
    class="translate-y-0 opacity-100">
    <img src="/person/me.jpg" w-50 h-50 rounded-full object-cover mb-5>
    <span font-semibold text-3xl >Markus Backman</span>
    <div text-center>
      <div>
        <span text-sm class="opacity-70">Technology Enterprise Domain Architect</span>
      </div>
      <div>
        <span text-xs class="opacity-50">Developer turned Architect</span>
      </div>
      <div text-sm flex items-center justify-center gap-2 mt-4>
        <div i-ri:linkedin-fill text-2xl /><span underline decoration-dashed font-mono decoration-zinc-300>www.linkedin.com/in/markus-backman/</span>
      </div>
    </div>
  </div>
</div>

---
layout: cover
class: text-center
spaceTravel: true
spaceThrottle: 0.2
glowSeed: 66
glowHue: 175
---

<div class="absolute inset-0 flex flex-col items-center justify-center">
  <div i-hugeicons-galaxy text-8xl text-cyan-400 mb-6 />
  <div class="w-full bg-cyan-600/25 py-8">
    <span class="text-white text-5xl font-light">What Andromeda Is</span>
  </div>
  <div class="mt-4 text-lg opacity-70">Definition, tech stack, and the three application types</div>
</div>

---
glowSeed: 100
glowHue: 175
layout: center
class: text-center
spaceTravel: true
spaceThrottle: 0.005
---
# Andromeda <uim-rocket class="text-3xl text-orange-400 mx-2" />

<div
  v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 200, duration: 600 } }"
  max-w-4xl mx-auto
>
  <div text-sm opacity-60 mb-4 tracking-wider uppercase>The platform definition</div>
  <div text-4xl font-light leading-relaxed>
    A <span text-cyan-300 font-semibold>developer-friendly</span> application development platform based on <span text-amber-300 font-semibold>micro services architecture</span> with <span text-violet-300 font-semibold>managed services</span> for developing, deploying and operating <span text-emerald-300 font-semibold>cloud native applications</span>
  </div>
</div>

---
class: py-10
glowHue: 175
glowSeed: 205
---

# Tech 101

  <div class="absolute inset-0 z-[-5]">
    <img src="/background/platform.png" class="w-full h-full object-cover opacity-20" />
  </div>
<div mt-6 />

<div grid grid-cols-3 gap-3 h-75>

<div
  v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 200, duration: 500 } }"
  border="2 solid cyan-500/20" rounded-lg overflow-hidden bg="cyan-500/10" backdrop-blur-sm h-full>
  <div flex items-center bg="cyan-500/20" backdrop-blur px-3 py-2 rounded-md>
    <div i-carbon:container-software text-cyan-300 text-sm mr-2 />
    <div font-semibold text-cyan-100>
      Runtime
    </div>
  </div>
  <div px-4 py-3>
    <div flex flex-col gap-3>
      <div flex items-start gap-2>
        <div i-carbon:kubernetes text-cyan-400 text-lg mt-0.5 w-5 flex-shrink-0 />
        <div>
          <div text-sm font-medium>Deployed on our Container Platform</div>
          <div text-xs opacity-70>OpenShift or AKS</div>
        </div>
      </div>
      <div flex items-start gap-2>
        <div i-carbon:box text-cyan-400 text-lg mt-0.5 w-5 flex-shrink-0 />
        <div>
          <div text-sm font-medium>Runs in a platform provided Container image</div>
          <div text-xs opacity-70>Stripped down to reduce any attack surfaces</div>
        </div>
      </div>
      <div flex items-start gap-2>
        <div i-carbon:cafe text-cyan-400 text-lg mt-0.5 w-5 flex-shrink-0 />
        <div>
          <div text-sm font-medium>Runs inside the JVM</div>
          <div text-xs opacity-70>Latest Java LTS and latest Java version are allowed</div>
        </div>
      </div>
    </div>
  </div>
</div>

<div
  v-click
  v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { duration: 500 } }"
  border="2 solid violet-500/20" rounded-lg overflow-hidden bg="violet-500/10" backdrop-blur-sm h-full>
  <div flex items-center bg="violet-500/20" backdrop-blur px-3 py-2 rounded-md>
    <div i-carbon:code text-violet-300 text-sm mr-2 />
    <div font-semibold text-violet-100>
      Development
    </div>
  </div>
  <div px-4 py-3>
    <div flex flex-col gap-3>
      <div flex items-start gap-2>
        <div i-carbon:growth text-violet-400 text-lg mt-0.5 w-5 flex-shrink-0 />
        <div>
          <div text-sm font-medium>Built on Spring Boot framework</div>
          <div text-xs opacity-70>Open source foundation</div>
        </div>
      </div>
      <div flex items-start gap-2>
        <div i-carbon:code text-violet-400 text-lg mt-0.5 w-5 flex-shrink-0 />
        <div>
          <div text-sm font-medium>You develop in Java or Kotlin</div>
          <div text-xs opacity-70>Java is the standard</div>
        </div>
      </div>
      <div flex items-start gap-2>
        <div i-carbon:application text-violet-400 text-lg mt-0.5 w-5 flex-shrink-0 />
        <div>
          <div text-sm font-medium>Supports Visual Studio Code, IntelliJ, Eclipse, or even Vim or Emacs</div>
          <div text-xs opacity-70>No restrictions what IDE or editor to use</div>
        </div>
      </div>
      <div flex items-start gap-2>
        <div i-carbon:laptop text-violet-400 text-lg mt-0.5 w-5 flex-shrink-0 />
        <div>
          <div text-sm font-medium>Develop on Swedbank managed Windows or Mac computers</div>
        </div>
      </div>
    </div>
  </div>
</div>

<div
  v-click
  v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { duration: 500 } }"
  border="2 solid amber-500/20" rounded-lg overflow-hidden bg="amber-500/10" backdrop-blur-sm h-full>
  <div flex items-center bg="amber-500/20" backdrop-blur px-3 py-2 rounded-md>
    <div i-carbon:tool-box text-amber-300 text-sm mr-2 />
    <div font-semibold text-amber-100>
      Other tools
    </div>
  </div>
  <div px-4 py-3>
    <div flex flex-col gap-3>
      <div flex items-start gap-2>
        <div i-carbon:branch text-amber-400 text-lg mt-0.5 w-5 flex-shrink-0 />
        <div>
          <div text-sm font-medium>Git</div>
          <div text-xs opacity-70>Is there anything else?</div>
        </div>
      </div>
      <div flex items-start gap-2>
        <div i-carbon:flow text-amber-400 text-lg mt-0.5 w-5 flex-shrink-0 />
        <div>
          <div text-sm font-medium>Standard pipeline</div>
          <div text-xs opacity-70>Convential commits, trunk-based, automated tests</div>
        </div>
      </div>
      <div flex items-start gap-2>
        <div i-carbon:archive text-amber-400 text-lg mt-0.5 w-5 flex-shrink-0 />
        <div>
          <div text-sm font-medium>Artifactory</div>
          <div text-xs opacity-70>Stores all produced artifacts</div>
        </div>
      </div>
      <div flex items-start gap-2>
        <div i-carbon:scan text-amber-400 text-lg mt-0.5 w-5 flex-shrink-0 />
        <div>
          <div text-sm font-medium>Sonarqube</div>
          <div text-xs opacity-70>Source code scanning</div>
        </div>
      </div>
    </div>
  </div>
</div>

</div>

<div v-click mt-6 flex justify-center>
  <div
    border="2 solid emerald-500/20" bg="emerald-500/10" backdrop-blur-sm
    rounded-lg px-6 py-3 flex items-center gap-3
  >
    <div i-carbon:checkmark-outline text-emerald-300 text-2xl />
    <span text-lg text-emerald-100>No magic. A set technology and tools that fits the organisation competence and needs</span>
  </div>
</div>

---
layout: center
spaceTravel: true
spaceThrottle: 0.005
glowHue: 175
glowSeed: 80
---

<img
  v-motion
  :initial="{ opacity: 0, scale: 0.95 }"
  :enter="{ opacity: 1, scale: 1, transition: { duration: 500 } }"
  src="/blueprint.png" class="max-w-3xl max-h-128"
/>

---
spaceTravel: true
spaceThrottle: 0.005
glowSeed: 120
glowHue: 175
---

<div grid grid-cols-3 gap-6 h-full items-center>
  <div
    v-motion
    :initial="{ opacity: 0, x: -50 }"
    :enter="{ opacity: 1, x: 0, transition: { delay: 200, duration: 500 } }"
  >
    <div border="2 solid [#C88DC2]/30" rounded-lg overflow-hidden bg="[#C88DC2]/10" backdrop-blur-sm>
      <div flex items-center bg="[#C88DC2]/20" backdrop-blur px-3 py-2 rounded-md>
        <div i-carbon:cube text="[#C88DC2]" text-sm mr-2 />
        <div font-semibold>
          Core Applications
        </div>
      </div>
      <div px-4 py-3>
        <ul text-sm flex flex-col gap-2>
          <li><span text="[#C88DC2]">Exposes APIs</span> for other systems to consume</li>
          <li>Can have a <span text="[#C88DC2]">data store</span></li>
          <li>Can use <span text="[#C88DC2]">downstream systems</span> APIs</li>
          <li>Can send <span text="[#C88DC2]">events</span></li>
          <li>Uses <span text="[#C88DC2]">Platform Services</span></li>
        </ul>
      </div>
    </div>
  </div>
  <div
    v-motion
    :initial="{ opacity: 0, x: 50 }"
    :enter="{ opacity: 1, x: 0, transition: { duration: 500 } }"
    col-span-2 flex justify-center items-center
  >
    <div border="2 solid [#F0D6D4]/30" bg="[#F0D6D4]/10" backdrop-blur-sm rounded-xl p-3>
      <img src="/core.png" class="max-h-105 object-contain rounded-lg" />
    </div>
  </div>
</div>

---
spaceTravel: true
spaceThrottle: 0.005
glowSeed: 130
glowHue: 175
---

<div grid grid-cols-3 gap-6 h-full items-center>
  <div
    v-motion
    :initial="{ opacity: 0, x: -50 }"
    :enter="{ opacity: 1, x: 0, transition: { delay: 200, duration: 500 } }"
  >
    <div border="2 solid [#E6BAB8]/30" rounded-lg overflow-hidden bg="[#E6BAB8]/10" backdrop-blur-sm>
      <div flex items-center bg="[#E6BAB8]/20" backdrop-blur px-3 py-2 rounded-md>
        <div i-carbon:application-web text="[#E6BAB8]" text-sm mr-2 />
        <div font-semibold>
          Experience Applications
        </div>
      </div>
      <div px-4 py-3>
        <ul text-sm flex flex-col gap-2>
          <li><span text="[#E6BAB8]">Exposes APIs</span> for front-end applications</li>
          <li>Can have a <span text="[#E6BAB8]">data store</span></li>
          <li>Can use <span text="[#E6BAB8]">downstream systems</span> APIs</li>
          <li>Can send <span text="[#E6BAB8]">events</span></li>
          <li>Uses <span text="[#E6BAB8]">Platform Services</span></li>
        </ul>
      </div>
    </div>
  </div>
  <div
    v-motion
    :initial="{ opacity: 0, x: 50 }"
    :enter="{ opacity: 1, x: 0, transition: { delay: 400, duration: 500 } }"
    col-span-2 flex justify-center items-center
  >
    <div border="2 solid [#F0D6D4]/30" bg="[#F0D6D4]/10" backdrop-blur-sm rounded-xl p-3>
      <img src="/experience.png" class="max-h-105 object-contain rounded-lg" />
    </div>
  </div>
</div>

---
spaceTravel: true
spaceThrottle: 0.005
glowSeed: 140
glowHue: 175
---

<div grid grid-cols-3 gap-6 h-full items-center>
  <div
    v-motion
    :initial="{ opacity: 0, x: -50 }"
    :enter="{ opacity: 1, x: 0, transition: { delay: 200, duration: 500 } }"
  >
    <div border="2 solid [#8ACDC3]/30" rounded-lg overflow-hidden bg="[#8ACDC3]/10" backdrop-blur-sm>
      <div flex items-center bg="[#8ACDC3]/20" backdrop-blur px-3 py-2 rounded-md>
        <div i-carbon:batch-job text="[#8ACDC3]" text-sm mr-2 />
        <div font-semibold>
          Worker Applications
        </div>
      </div>
      <div px-4 py-3>
        <ul text-sm flex flex-col gap-2>
          <li>Runs <span text="[#8ACDC3]">asynchronous</span> workload</li>
          <li>Can have a <span text="[#8ACDC3]">data store</span></li>
          <li>Can use <span text="[#8ACDC3]">downstream systems</span> APIs</li>
          <li>Can <span text="[#8ACDC3]">send</span> and <span text="[#8ACDC3]">receive events</span></li>
          <li>Can run <span text="[#8ACDC3]">scheduled tasks</span></li>
          <li>Uses <span text="[#8ACDC3]">Platform Services</span></li>
        </ul>
      </div>
    </div>
  </div>
  <div
    v-motion
    :initial="{ opacity: 0, x: 50 }"
    :enter="{ opacity: 1, x: 0, transition: { delay: 400, duration: 500 } }"
    col-span-2 flex justify-center items-center
  >
    <div border="2 solid [#8ACDC3]/30" bg="[#8ACDC3]/10" backdrop-blur-sm rounded-xl p-3>
      <img src="/worker.png" class="max-h-105 object-contain rounded-lg" />
    </div>
  </div>
</div>

---
layout: cover
class: text-center
spaceTravel: true
spaceThrottle: 0.2
glowSeed: 78
glowHue: 175
---

<div class="absolute inset-0 flex flex-col items-center justify-center">
  <div i-carbon:idea text-8xl text-cyan-400 mb-6 />
  <div class="w-full bg-cyan-600/25 py-8">
    <span class="text-white text-5xl font-light">Why We Built It</span>
  </div>
  <div class="mt-4 text-lg opacity-70">From fragmented landscapes to opinionated platform</div>
</div>

---
spaceTravel: true
spaceThrottle: 0.005
class: py-10
glowSeed: 145
glowHue: 175
---

# Why we built Andromeda

<div mt-6 />

<div grid grid-cols-2 gap-6>

<div
  v-motion
  :initial="{ opacity: 0, x: -50 }"
  :enter="{ opacity: 1, x: 0, transition: { duration: 500 } }"
>
  <div border="2 solid red-500/30" rounded-lg overflow-hidden bg="red-500/10" backdrop-blur-sm h-full>
    <div flex items-center bg="red-500/20" backdrop-blur px-3 py-2 rounded-md>
      <div i-carbon:warning text-red-300 text-xl mr-2 />
      <div font-semibold text-red-100>
        The Challenges We Faced
      </div>
    </div>
    <div px-4 py-3>
      <div flex flex-col gap-3>
        <div flex items-start gap-2>
          <div i-carbon:branch text-red-400 text-lg mt-0.5 w-5 flex-shrink-0 />
          <div>
            <div text-sm font-medium>Fragmented service landscape</div>
            <div text-xs opacity-70>Teams building services in inconsistent ways</div>
          </div>
        </div>
        <div flex items-start gap-2>
          <div i-carbon:document-tasks text-red-400 text-lg mt-0.5 w-5 flex-shrink-0 />
          <div>
            <div text-sm font-medium>Compliance overhead</div>
            <div text-xs opacity-70>Heavy manual processes slowing down delivery</div>
          </div>
        </div>
        <div flex items-start gap-2>
          <div i-carbon:shuffle text-red-400 text-lg mt-0.5 w-5 flex-shrink-0 />
          <div>
            <div text-sm font-medium>Operational inconsistency</div>
            <div text-xs opacity-70>Different monitoring, logging, and deployment patterns</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<div
  v-click
  v-motion
  :initial="{ opacity: 0, x: 50 }"
  :enter="{ opacity: 1, x: 0, transition: { duration: 500 } }"
>
  <div border="2 solid amber-500/30" rounded-lg overflow-hidden bg="amber-500/10" backdrop-blur-sm h-full>
    <div flex items-center bg="amber-500/20" backdrop-blur px-3 py-2 rounded-md>
      <div i-carbon:search text-amber-300 text-xl mr-2 />
      <div font-semibold text-amber-100>
        We Looked at the Market
      </div>
    </div>
    <div px-4 py-3>
      <div flex flex-col gap-3>
        <div flex items-start gap-2>
          <div i-carbon:catalog text-amber-400 text-lg mt-0.5 w-5 flex-shrink-0 />
          <div>
            <div text-sm font-medium>Evaluated existing platforms</div>
            <div text-xs opacity-70>Searched for solutions that fit our organisation</div>
          </div>
        </div>
        <div flex items-start gap-2>
          <div i-carbon:close-outline text-amber-400 text-lg mt-0.5 w-5 flex-shrink-0 />
          <div>
            <div text-sm font-medium>No viable option found</div>
            <div text-xs opacity-70>Nothing matched our compliance, security, and scale needs</div>
          </div>
        </div>
        <div flex items-start gap-2>
          <div i-carbon:tools text-amber-400 text-lg mt-0.5 w-5 flex-shrink-0 />
          <div>
            <div text-sm font-medium>Decision: Build our own</div>
            <div text-xs opacity-70>An opinionated platform tailored to our needs</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

</div>

<div v-click mt-6 flex justify-center>
  <div
    border="2 solid teal-500/20" bg="teal-500/10" backdrop-blur-sm
    rounded-lg px-6 py-3 flex items-center gap-3
  >
    <div i-carbon:rocket text-teal-300 text-2xl />
    <span text-lg text-teal-100>An opinionated platform to regain control and accelerate delivery</span>
  </div>
</div>


---
spaceTravel: true
spaceThrottle: 0.005
class: py-4
glowSeed: 155
glowHue: 175
---

# Operating in 4 EU Countries

<div text-sm opacity-80 mb-4>Means complying with <span text-cyan-300 font-semibold>a lot of regulations</span></div>

<div grid grid-cols-6 gap-1 text-xs>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 50, duration: 300 } }" bg="red-500/20" border="1 solid red-500/30" rounded px-2 py-1 text-center>DORA</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 80, duration: 300 } }" bg="red-500/20" border="1 solid red-500/30" rounded px-2 py-1 text-center>NIS2</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 110, duration: 300 } }" bg="red-500/20" border="1 solid red-500/30" rounded px-2 py-1 text-center>CER Directive</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 140, duration: 300 } }" bg="violet-500/20" border="1 solid violet-500/30" rounded px-2 py-1 text-center>GDPR</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 170, duration: 300 } }" bg="violet-500/20" border="1 solid violet-500/30" rounded px-2 py-1 text-center>ePrivacy</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 200, duration: 300 } }" bg="violet-500/20" border="1 solid violet-500/30" rounded px-2 py-1 text-center>AI Act</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 230, duration: 300 } }" bg="violet-500/20" border="1 solid violet-500/30" rounded px-2 py-1 text-center>Data Governance</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 260, duration: 300 } }" bg="violet-500/20" border="1 solid violet-500/30" rounded px-2 py-1 text-center>Data Act</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 290, duration: 300 } }" bg="red-500/20" border="1 solid red-500/30" rounded px-2 py-1 text-center>Cybersecurity Act</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 320, duration: 300 } }" bg="amber-500/20" border="1 solid amber-500/30" rounded px-2 py-1 text-center>EBA Outsourcing</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 350, duration: 300 } }" bg="amber-500/20" border="1 solid amber-500/30" rounded px-2 py-1 text-center>ESMA Cloud</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 380, duration: 300 } }" bg="amber-500/20" border="1 solid amber-500/30" rounded px-2 py-1 text-center>EIOPA Guidelines</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 410, duration: 300 } }" bg="cyan-500/20" border="1 solid cyan-500/30" rounded px-2 py-1 text-center>CRR</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 440, duration: 300 } }" bg="cyan-500/20" border="1 solid cyan-500/30" rounded px-2 py-1 text-center>CRD</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 470, duration: 300 } }" bg="cyan-500/20" border="1 solid cyan-500/30" rounded px-2 py-1 text-center>BRRD</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 500, duration: 300 } }" bg="cyan-500/20" border="1 solid cyan-500/30" rounded px-2 py-1 text-center>SRMR</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 530, duration: 300 } }" bg="cyan-500/20" border="1 solid cyan-500/30" rounded px-2 py-1 text-center>DGSD</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 560, duration: 300 } }" bg="cyan-500/20" border="1 solid cyan-500/30" rounded px-2 py-1 text-center>EMIR</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 590, duration: 300 } }" bg="blue-500/20" border="1 solid blue-500/30" rounded px-2 py-1 text-center>MiFID II</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 620, duration: 300 } }" bg="blue-500/20" border="1 solid blue-500/30" rounded px-2 py-1 text-center>MiFIR</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 650, duration: 300 } }" bg="blue-500/20" border="1 solid blue-500/30" rounded px-2 py-1 text-center>MAR</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 680, duration: 300 } }" bg="blue-500/20" border="1 solid blue-500/30" rounded px-2 py-1 text-center>PRIIPs</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 710, duration: 300 } }" bg="green-500/20" border="1 solid green-500/30" rounded px-2 py-1 text-center>PSD2</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 740, duration: 300 } }" bg="green-500/20" border="1 solid green-500/30" rounded px-2 py-1 text-center>PSD3</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 770, duration: 300 } }" bg="green-500/20" border="1 solid green-500/30" rounded px-2 py-1 text-center>EMD2</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 800, duration: 300 } }" bg="green-500/20" border="1 solid green-500/30" rounded px-2 py-1 text-center>SEPA</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 830, duration: 300 } }" bg="green-500/20" border="1 solid green-500/30" rounded px-2 py-1 text-center>Instant Payments</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 860, duration: 300 } }" bg="green-500/20" border="1 solid green-500/30" rounded px-2 py-1 text-center>FIDA</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 890, duration: 300 } }" bg="green-500/20" border="1 solid green-500/30" rounded px-2 py-1 text-center>Consumer Credit</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 920, duration: 300 } }" bg="purple-500/20" border="1 solid purple-500/30" rounded px-2 py-1 text-center>AIFMD</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 950, duration: 300 } }" bg="purple-500/20" border="1 solid purple-500/30" rounded px-2 py-1 text-center>UCITS</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 980, duration: 300 } }" bg="purple-500/20" border="1 solid purple-500/30" rounded px-2 py-1 text-center>ELTIF</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1010, duration: 300 } }" bg="purple-500/20" border="1 solid purple-500/30" rounded px-2 py-1 text-center>MMFR</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1040, duration: 300 } }" bg="purple-500/20" border="1 solid purple-500/30" rounded px-2 py-1 text-center>BMR</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1070, duration: 300 } }" bg="purple-500/20" border="1 solid purple-500/30" rounded px-2 py-1 text-center>Prospectus</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1100, duration: 300 } }" bg="orange-500/20" border="1 solid orange-500/30" rounded px-2 py-1 text-center>IDD</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1130, duration: 300 } }" bg="orange-500/20" border="1 solid orange-500/30" rounded px-2 py-1 text-center>Solvency II</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1160, duration: 300 } }" bg="orange-500/20" border="1 solid orange-500/30" rounded px-2 py-1 text-center>IORP II</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1190, duration: 300 } }" bg="orange-500/20" border="1 solid orange-500/30" rounded px-2 py-1 text-center>PEPP</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1220, duration: 300 } }" bg="teal-500/20" border="1 solid teal-500/30" rounded px-2 py-1 text-center>SFDR</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1250, duration: 300 } }" bg="teal-500/20" border="1 solid teal-500/30" rounded px-2 py-1 text-center>CSRD</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1280, duration: 300 } }" bg="teal-500/20" border="1 solid teal-500/30" rounded px-2 py-1 text-center>EU Taxonomy</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1310, duration: 300 } }" bg="teal-500/20" border="1 solid teal-500/30" rounded px-2 py-1 text-center>CSDDD</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1340, duration: 300 } }" bg="teal-500/20" border="1 solid teal-500/30" rounded px-2 py-1 text-center>Green Bond</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1370, duration: 300 } }" bg="teal-500/20" border="1 solid teal-500/30" rounded px-2 py-1 text-center>SFTR</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1400, duration: 300 } }" bg="teal-500/20" border="1 solid teal-500/30" rounded px-2 py-1 text-center>CSDR</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1430, duration: 300 } }" bg="rose-500/20" border="1 solid rose-500/30" rounded px-2 py-1 text-center>AMLD6</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1460, duration: 300 } }" bg="rose-500/20" border="1 solid rose-500/30" rounded px-2 py-1 text-center>AML Regulation</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1490, duration: 300 } }" bg="rose-500/20" border="1 solid rose-500/30" rounded px-2 py-1 text-center>CTF Framework</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1520, duration: 300 } }" bg="rose-500/20" border="1 solid rose-500/30" rounded px-2 py-1 text-center>EU Sanctions</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1550, duration: 300 } }" bg="rose-500/20" border="1 solid rose-500/30" rounded px-2 py-1 text-center>Whistleblower</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1580, duration: 300 } }" bg="zinc-500/20" border="1 solid zinc-500/30" rounded px-2 py-1 text-center>Consumer Rights</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1610, duration: 300 } }" bg="zinc-500/20" border="1 solid zinc-500/30" rounded px-2 py-1 text-center>Unfair Practices</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1640, duration: 300 } }" bg="zinc-500/20" border="1 solid zinc-500/30" rounded px-2 py-1 text-center>Fit & Proper</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1670, duration: 300 } }" bg="zinc-500/20" border="1 solid zinc-500/30" rounded px-2 py-1 text-center>Company Law</div>
  <div v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 1700, duration: 300 } }" bg="zinc-500/20" border="1 solid zinc-500/30" rounded px-2 py-1 text-center>Accounting</div>
</div>

<div mt-6 flex justify-center>
  <div
    border="2 solid cyan-500/20" bg="cyan-500/10" backdrop-blur-sm
    rounded-lg px-6 py-3 flex items-center gap-3
  >
    <div i-carbon:shield-checkmark text-cyan-300 text-2xl />
    <span text-lg text-cyan-100>And there are even more regulations...</span>
  </div>
</div>

---
spaceTravel: true
spaceThrottle: 0.005
class: py-6
glowSeed: 147
glowHue: 175
---

# What we expect a Platform to provide

<div text-sm opacity-80 mb-4>So developers can focus on <span text-cyan-300 font-semibold>business functionality</span></div>

<div grid grid-cols-4 gap-3>

<div
  v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 100, duration: 400 } }"
  border="2 solid cyan-500/30" rounded-lg bg="cyan-500/10" backdrop-blur-sm p-3>
  <div flex items-center gap-2 mb-1>
    <div i-carbon:change-catalog text-cyan-400 text-lg />
    <div text-sm font-semibold>Change management</div>
  </div>
  <div text-xs opacity-70>Automated and compliant deployment processes</div>
</div>

<div
  v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 200, duration: 400 } }"
  border="2 solid red-500/30" rounded-lg bg="red-500/10" backdrop-blur-sm p-3>
  <div flex items-center gap-2 mb-1>
    <div i-carbon:warning-alt text-red-400 text-lg />
    <div text-sm font-semibold>Incident management</div>
  </div>
  <div text-xs opacity-70>Structured response and resolution workflows</div>
</div>

<div
  v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 300, duration: 400 } }"
  border="2 solid amber-500/30" rounded-lg bg="amber-500/10" backdrop-blur-sm p-3>
  <div flex items-center gap-2 mb-1>
    <div i-carbon:unlocked text-amber-400 text-lg />
    <div text-sm font-semibold>Break the glass</div>
  </div>
  <div text-xs opacity-70>Emergency access procedures</div>
</div>

<div
  v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 400, duration: 400 } }"
  border="2 solid violet-500/30" rounded-lg bg="violet-500/10" backdrop-blur-sm p-3>
  <div flex items-center gap-2 mb-1>
    <div i-carbon:upgrade text-violet-400 text-lg />
    <div text-sm font-semibold>Patch management</div>
  </div>
  <div text-xs opacity-70>Automated security and dependency updates</div>
</div>

<div
  v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 500, duration: 400 } }"
  border="2 solid orange-500/30" rounded-lg bg="orange-500/10" backdrop-blur-sm p-3>
  <div flex items-center gap-2 mb-1>
    <div i-carbon:security text-orange-400 text-lg />
    <div text-sm font-semibold>Vulnerability management</div>
  </div>
  <div text-xs opacity-70>Continuous scanning and remediation</div>
</div>

<div
  v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 600, duration: 400 } }"
  border="2 solid green-500/30" rounded-lg bg="green-500/10" backdrop-blur-sm p-3>
  <div flex items-center gap-2 mb-1>
    <div i-carbon:renew text-green-400 text-lg />
    <div text-sm font-semibold>Backup and DR</div>
  </div>
  <div text-xs opacity-70>Data protection and disaster recovery</div>
</div>

<div
  v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 700, duration: 400 } }"
  border="2 solid rose-500/30" rounded-lg bg="rose-500/10" backdrop-blur-sm p-3>
  <div flex items-center gap-2 mb-1>
    <div i-carbon:report-data text-rose-400 text-lg />
    <div text-sm font-semibold>Security logging</div>
  </div>
  <div text-xs opacity-70>Audit trails and compliance reporting</div>
</div>

<div
  v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 800, duration: 400 } }"
  border="2 solid teal-500/30" rounded-lg bg="teal-500/10" backdrop-blur-sm p-3>
  <div flex items-center gap-2 mb-1>
    <div i-carbon:activity text-teal-400 text-lg />
    <div text-sm font-semibold>Observability</div>
  </div>
  <div text-xs opacity-70>Logging, monitoring, tracing, alerts</div>
</div>

<div
  v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 900, duration: 400 } }"
  border="2 solid blue-500/30" rounded-lg bg="blue-500/10" backdrop-blur-sm p-3>
  <div flex items-center gap-2 mb-1>
    <div i-carbon:currency text-blue-400 text-lg />
    <div text-sm font-semibold>Financial management</div>
  </div>
  <div text-xs opacity-70>Cost tracking and optimization</div>
</div>

<div
  v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 1000, duration: 400 } }"
  border="2 solid purple-500/30" rounded-lg bg="purple-500/10" backdrop-blur-sm p-3>
  <div flex items-center gap-2 mb-1>
    <div i-carbon:touch-interaction text-purple-400 text-lg />
    <div text-sm font-semibold>Self-service</div>
  </div>
  <div text-xs opacity-70>Developer autonomy with guardrails</div>
</div>

<div
  v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 1100, duration: 400 } }"
  border="2 solid indigo-500/30" rounded-lg bg="indigo-500/10" backdrop-blur-sm p-3>
  <div flex items-center gap-2 mb-1>
    <div i-carbon:network-3 text-indigo-400 text-lg />
    <div text-sm font-semibold>Network zoning</div>
  </div>
  <div text-xs opacity-70>Security boundaries and segmentation</div>
</div>

<div
  v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 1200, duration: 400 } }"
  border="2 solid zinc-500/30" rounded-lg bg="zinc-500/10" backdrop-blur-sm p-3>
  <div flex items-center gap-2 mb-1>
    <div i-carbon:overflow-menu-horizontal text-zinc-400 text-lg />
    <div text-sm font-semibold>And more...</div>
  </div>
  <div text-xs opacity-70>Continuously evolving capabilities</div>
</div>

</div>

---
spaceTravel: true
spaceThrottle: 0.005
class: py-4
glowSeed: 148
glowHue: 175
---

# Platform at Scale

<div text-center mt-4>
  <span text-4xl font-bold text-orange-500>Platform</span>
  <span text-3xl text-orange-500 mx-2>===</span>
  <span text-4xl font-bold text-orange-500>Scale</span>
  <span text-3xl text-orange-500 mx-2>===</span>
  <span text-4xl font-bold text-orange-500>Uniformity</span>
</div>

<div flex gap-3 items-end>
  <!-- Left side: standalone applications -->
  <div flex gap-2 items-end w-55 flex-shrink-0>
    <div border="2 solid rose-400/50" bg="rose-400/30" rounded-lg p-3 flex-1>
      <div font-semibold text-sm mb-2>Application</div>
      <div flex flex-col gap-1>
        <div bg="slate-200" text-slate-700 text-xs px-1 rounded>Automation</div>
        <div bg="slate-200" text-slate-700 text-xs px-1 rounded>Observability</div>
        <div bg="slate-200" text-slate-700 text-xs px-1 rounded>Man..</div>
      </div>
    </div>
    <div border="2 solid blue-400/50" bg="blue-400/30" rounded-lg p-3 flex-1>
      <div font-semibold text-sm mb-2>Application</div>
      <div flex flex-col gap-1>
        <div bg="slate-200" text-slate-700 text-xs px-1 rounded>Auto...</div>
        <div bg="slate-200" text-slate-700 text-xs px-1 rounded>Observability</div>
        <div bg="slate-200" text-slate-700 text-xs px-1 rounded>Manageability</div>
      </div>
    </div>
  </div>

  <!-- Right side: Andromeda platform with many apps -->
  <div flex-1>
    <div relative>
      <!-- Stacked application boxes on top - single row with vertical text -->
      <div flex justify-center gap-1 mb-2>
        <div v-for="i in 20" bg="amber-200" text-amber-900 text-xs py-2 px-1 rounded font-medium style="writing-mode: vertical-rl;">Application</div>
      </div>
      <!-- Andromeda platform box -->
      <div bg="teal-500/80" rounded-lg p-4>
        <div text-center mb-1>
          <span font-bold text-lg>Andromeda</span>
        </div>
        <div text-center text-xs opacity-80 mb-3>(Application Development Platform)</div>
        <div flex flex-col gap-2>
          <div bg="pink-100" text-pink-900 text-sm px-3 py-1 rounded text-center>Automation</div>
          <div bg="pink-100" text-pink-900 text-sm px-3 py-1 rounded text-center>Observability</div>
          <div bg="pink-100" text-pink-900 text-sm px-3 py-1 rounded text-center>Manageability</div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- Container platform layer -->
<div bg="violet-400/40" rounded-lg px-6 py-3 mt-2 text-center>
  <div font-semibold>Container platform</div>
  <div text-xs opacity-70>(Infrastructure Compute Platform)</div>
</div>

<!-- Network/Storage layer -->
<div bg="amber-100/20" border="1 solid amber-200/30" rounded-lg px-6 py-2 mt-2 text-center>
  <span text-sm opacity-80>Network, Storage, ...</span>
</div>

---
layout: cover
class: text-center
spaceTravel: true
spaceThrottle: 0.2
glowSeed: 92
glowHue: 175
---

<div class="absolute inset-0 flex flex-col items-center justify-center">
  <div i-carbon:flow-modeler text-8xl text-cyan-400 mb-6 />
  <div class="w-full bg-cyan-600/25 py-8">
    <span class="text-white text-5xl font-light">How We Do It</span>
  </div>
  <div class="mt-4 text-lg opacity-70">Processes, governance, and compliance-by-design</div>
</div>

---
spaceTravel: true
spaceThrottle: 0.005
class: py-10
glowSeed: 150
glowHue: 175
---

# Our principles

<div mt-20 />

<div flex items-center gap-4>

<div
    v-click
    v-motion
    :initial="{ opacity: 0, x: -20 }"
    :enter="{ opacity: 1, x: 0, transition: { duration: 500 } }"
    rounded-lg
    border="2 solid amber-800" bg="amber-800/20"
    backdrop-blur
    flex-1 h-full
  >
    <div px-2 py-12 flex items-center justify-center>
      <div i-carbon:group text-amber-300 h-20 w-20 />
    </div>
    <div bg="amber-800/30" w-full px-4 py-2 h="5rem" flex items-center justify-center text-center>
      <span>Team Independency</span>
    </div>
  </div>
  <div
    v-click
    v-motion
    :initial="{ opacity: 0, x: -20 }"
    :enter="{ opacity: 1, x: 0, transition: { duration: 500 } }"
    rounded-lg
    border="2 solid blue-800" bg="blue-800/20"
    backdrop-blur
    flex-1 h-full
  >
    <div px-2 py-12 flex items-center justify-center>
      <div i-carbon:code text-blue-300 h-20 w-20 />
    </div>
    <div bg="blue-800/30" w-full px-4 py-2 h="5rem" flex items-center justify-center text-center>
      <span>Developer Experience</span>
    </div>
  </div>
  <div
    v-click
    v-motion
    :initial="{ opacity: 0, x: -20 }"
    :enter="{ opacity: 1, x: 0, transition: { duration: 500 } }"
    rounded-lg
    border="2 solid green-800" bg="green-800/20"
    backdrop-blur
    flex-1 h-full
  >
    <div px-2 py-12 flex items-center justify-center>
      <div i-carbon:rocket text-green-300 h-20 w-20 />
    </div>
    <div bg="green-800/30" w-full px-4 py-2 h="5rem" flex items-center justify-center text-center>
      <span>Daily Deployments</span>
    </div>
  </div>
  <div
    v-click
    v-motion
    :initial="{ opacity: 0, x: -20 }"
    :enter="{ opacity: 1, x: 0, transition: { duration: 500 } }"
    rounded-lg
    border="2 solid purple-800" bg="purple-800/20"
    backdrop-blur
    flex-1 h-full
  >
    <div px-2 py-12 flex items-center justify-center>
      <div i-carbon:scale text-purple-300 h-20 w-20 />
    </div>
    <div bg="purple-800/30" w-full px-4 py-2 h="5rem" flex items-center justify-center text-center>
      <span>Ability to Scale</span>
    </div>
  </div>
  <div
    v-click
    v-motion
    :initial="{ opacity: 0, x: -20 }"
    :enter="{ opacity: 1, x: 0, transition: { duration: 500 } }"
    rounded-lg
    border="2 solid teal-800" bg="teal-800/20"
    backdrop-blur
    flex-1 h-full
  >
    <div px-2 py-12 flex items-center justify-center>
      <div i-carbon:checkmark-outline text-teal-300 h-20 w-20 />
    </div>
    <div bg="teal-800/30" w-full px-4 py-2 h="5rem" flex items-center justify-center text-center>
      <span>Compliant by Design</span>
    </div>
  </div>

</div>

---
spaceTravel: true
spaceThrottle: 0.005
class: py-10
glowSeed: 161
glowHue: 175
---

# Changing the Change Process

<div mt-6 />

<div grid grid-cols-2 gap-6>

<v-clicks>

<div border="2 solid red-800/40" rounded-lg overflow-hidden bg="red-800/20" backdrop-blur-sm h-full>
  <div flex items-center bg="red-800/40" backdrop-blur px-3 py-2 rounded-md>
    <div i-carbon:document text-red-300 text-xl mr-2 />
    <div font-semibold text-red-100>
      Manual Change Requests
    </div>
  </div>
  <div px-4 py-3>
    <div text-sm opacity-80 mb-3>To deploy to production, a change request needs to be created manually:</div>
    <div flex flex-col gap-2>
      <div flex items-start gap-2>
        <div i-carbon:help text-red-300 text-sm mt-1 />
        <span text-sm>What does the change include?</span>
      </div>
      <div flex items-start gap-2>
        <div i-carbon:help text-red-300 text-sm mt-1 />
        <span text-sm>Have you tested, where is your test protocol?</span>
      </div>
      <div flex items-start gap-2>
        <div i-carbon:help text-red-300 text-sm mt-1 />
        <span text-sm>Can this change impact large number of customers?</span>
      </div>
      <div flex items-start gap-2>
        <div i-carbon:help text-red-300 text-sm mt-1 />
        <span text-sm>Does this change depend on other changes?</span>
      </div>
    </div>
  </div>
</div>

<div border="2 solid green-800/40" rounded-lg overflow-hidden bg="green-800/20" backdrop-blur-sm h-full>
  <div flex items-center bg="green-800/40" backdrop-blur px-3 py-2 rounded-md>
    <div i-carbon:flow text-green-300 text-xl mr-2 />
    <div font-semibold text-green-100>
      Automated Changes
    </div>
  </div>
  <div px-4 py-3>
    <div text-sm opacity-80 mb-3>Worked with process office to define a new change type:</div>
    <div flex flex-col gap-2>
      <div flex items-start gap-2>
        <div i-carbon:checkmark text-green-300 text-sm mt-1 />
        <span text-sm>Automated changes created by approved pipelines</span>
      </div>
      <div mt-2>
        <div text-sm opacity-80 mb-2>Requirements for pipeline approval:</div>
        <div flex flex-col gap-1 ml-4>
          <div flex items-center gap-2>
            <div i-carbon:checkmark-outline text-green-300 text-xs />
            <span text-xs>PR approval</span>
          </div>
          <div flex items-center gap-2>
            <div i-carbon:checkmark-outline text-green-300 text-xs />
            <span text-xs>Automated testing</span>
          </div>
          <div flex items-center gap-2>
            <div i-carbon:checkmark-outline text-green-300 text-xs />
            <span text-xs>Security scanning</span>
          </div>
          <div flex items-center gap-2>
            <div i-carbon:checkmark-outline text-green-300 text-xs />
            <span text-xs>Audit trail</span>
          </div>
          <div flex items-center gap-2>
            <div i-carbon:checkmark-outline text-green-300 text-xs />
            <span text-xs>Automatic and manual rollback</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

</v-clicks>

</div>

<div v-click mt-6 flex justify-center>
  <div
    border="2 solid cyan-500/20" bg="cyan-500/10" backdrop-blur-sm
    rounded-lg px-6 py-3 flex items-center gap-3
  >
    <div i-carbon:rocket text-cyan-300 text-2xl />
    <span text-lg text-cyan-100>Goal: Help teams to deploy daily</span>
  </div>
</div>

---
layout: cover
class: text-center
glowSeed: 76
glowHue: 175
---

<div class="absolute inset-0 z-[-5]">
  <img src="/background/meteorit.jpeg" class="w-full h-full object-cover opacity-20" />
</div>

<div class="absolute inset-0 flex items-center justify-center">
  <div class="w-full bg-orange-600/35 py-6">
    <span class="text-white text-5xl text-bold">Unscheduled rapid disassembly</span>
  </div>
</div>

---
spaceTravel: true
spaceThrottle: 0.005
glowSeed: 129
glowHue: 175
---

<div grid grid-cols-3 gap-6 h-full>

<div
  v-motion
  :initial="{ opacity: 0, x: -50 }"
  :enter="{ opacity: 1, x: 0, transition: { duration: 500 } }"
  class="col-span-1"
>
  <img src="/destroyedcity.png" class="w-full h-full object-cover rounded-lg" />
</div>

<div class="col-span-2 flex flex-col gap-4">
  <h1
    v-motion
    :initial="{ opacity: 0, y: -20 }"
    :enter="{ opacity: 1, y: 0, transition: { delay: 200, duration: 400 } }"
    text-3xl font-bold
  >The aftermath</h1>

  <div grid grid-cols-2 gap-4 flex-1>
    <img
      v-motion
      :initial="{ opacity: 0, scale: 0.9 }"
      :enter="{ opacity: 1, scale: 1, transition: { delay: 400, duration: 400 } }"
      src="/fine1.png" class="w-80 h-80 object-cover rounded-lg"
    />
    <img
      v-motion
      :initial="{ opacity: 0, scale: 0.9 }"
      :enter="{ opacity: 1, scale: 1, transition: { delay: 600, duration: 400 } }"
      src="/fine2.png" class="w-80 h-80 object-cover rounded-lg"
    />
  </div>

  <div
    v-motion
    :initial="{ opacity: 0, y: 20 }"
    :enter="{ opacity: 1, y: 0, transition: { delay: 800, duration: 400 } }"
    border="2 solid red/10" rounded-lg bg="red/5" backdrop-blur-sm px-4 py-3
  >
    <span text-sm>FSA said its investigation showed that Swedbank did <span text-red-400 font-semibold>not follow internal procedures</span> when changing its system and that it <span text-red-400 font-semibold>did not have suitable control</span> mechanisms in place to ensure it <span text-red-400 font-semibold>followed internal procedures.</span></span>
  </div>
</div>

</div>

---
layout: cover
class: text-center
glowSeed: 76
glowHue: 175
---

<div class="absolute inset-0 z-[-5]">
  <img src="/background/freeze.png" class="w-full h-full object-cover opacity-20" />
</div>

<div class="absolute inset-0 flex items-center justify-center">
  <div class="w-full bg-orange-600/35 py-6">
    <span class="text-white text-5xl text-bold">Freeze period</span>
  </div>
</div>

---
class: py-6
spaceTravel: true
spaceThrottle: 0.005
glowSeed: 100
glowHue: 175
---

# The conflict

<div grid grid-cols-2 gap-8 mt-4>

<div border="2 solid amber-500/30" rounded-lg overflow-hidden bg="amber-500/10" backdrop-blur-sm>
  <div flex items-center bg="amber-500/20" backdrop-blur px-3 py-2 rounded-md>
    <div i-carbon:face-dissatisfied text-amber-400 text-xl mr-2 />
    <div font-semibold>Evidence vs Wild West</div>
  </div>
  <div px-4 py-3>
    <div flex flex-col gap-3>
      <div flex items-start gap-2>
        <div text-amber-400 font-bold>▶</div>
        <span>I <span text-cyan-400>just want to</span> get my feature out</span>
      </div>
      <div flex items-start gap-2>
        <div text-amber-400 font-bold>▶</div>
        <span><span text-cyan-400>FSA requires</span> us to have good control of changes</span>
      </div>
      <div flex items-start gap-2>
        <div text-amber-400 font-bold>▶</div>
        <span><span text-cyan-400>Trust me</span>, I never introduce any incidents</span>
      </div>
      <div flex items-start gap-2>
        <div text-amber-400 font-bold>▶</div>
        <span>One team failed, <span text-cyan-400>trust no one!</span></span>
      </div>
    </div>
  </div>
</div>

<div relative pl-14>
  <div absolute top-0 left-14 right-0 flex flex-col items-center>
    <div bg-fuchsia-500 rounded-full px-4 py-1 text-center text-white font-semibold text-sm>Governance, Risk, Compliance, and Audit</div>
    <div class="w-0 h-0 border-x-12 border-x-transparent border-t-16 border-t-fuchsia-500"></div>
  </div>
  <div mt-12 grid grid-cols-2 gap-4 relative>
    <div absolute top-0 bottom-0 left="50%" border-l="2 dashed gray-400"></div>
    <div absolute left-0 right-0 top="50%" border-t="2 dashed gray-400"></div>
    <div absolute left--14 top-12 flex items-center>
      <div bg-cyan-500 text-white px-2 py-13 rounded-l-lg text-xs font-semibold style="writing-mode: vertical-rl; text-orientation: mixed;">Software Engineers</div>
      <div class="w-0 h-0 border-y-10 border-y-transparent border-l-14 border-l-cyan-500"></div>
    </div>
    <div v-click="3" flex items-center justify-center p-4>
      <div bg-orange-500 rounded-full w-28 h-28 flex items-center justify-center text-center text-white font-semibold text-sm p-2>Subjective Change Process</div>
    </div>
    <div v-click="2" flex items-center justify-center p-4>
      <div bg-yellow-400 rounded-full w-28 h-28 flex items-center justify-center text-center text-white font-semibold text-sm p-2>Features Wild Wild West</div>
    </div>
    <div v-click="1" flex items-center justify-center p-4>
      <div bg-orange-400 rounded-full w-28 h-28 flex items-center justify-center text-center text-white font-semibold text-sm p-2>12 Week Evidence Review of Change</div>
    </div>
    <div v-click="4" flex items-center justify-center p-4>
      <div bg-teal-400 rounded-full w-28 h-28 flex items-center justify-center text-center text-white font-semibold text-sm p-2>Automated Governance</div>
    </div>
  </div>
</div>

</div>

---
class: py-6
glowSeed: 145
spaceTravel: true
spaceThrottle: 0.005
glowHue: 175
---

# Automated Governance

<div mt-10 />

<div border="2 solid teal-500/30" bg="teal-500/10" backdrop-blur-sm rounded-xl p-6>
  <div flex items-center justify-center gap-2>
    <div flex flex-col items-center>
      <div bg-purple-800 rounded-full w-24 h-24 flex items-center justify-center text-white font-semibold text-sm text-center p-2>Deployments</div>
      <div text-xs mt-2 opacity-70>In place already</div>
    </div>
    <div text-teal-500 text-2xl>▶</div>
    <div flex flex-col gap-2>
      <div bg-teal-400 rounded-full w-16 h-16 flex items-center justify-center>
        <div flex flex-col items-center>
          <div i-carbon:data-base text-white text-lg />
          <span text-white text-xs>Metrics</span>
        </div>
      </div>
      <div bg-teal-600 rounded-full w-16 h-16 flex items-center justify-center>
        <div flex flex-col items-center>
          <div i-carbon:data-base text-white text-lg />
          <span text-white text-xs>Metrics</span>
        </div>
      </div>
      <div bg-teal-800 rounded-full w-16 h-16 flex items-center justify-center>
        <div flex flex-col items-center>
          <div i-carbon:data-base text-white text-lg />
          <span text-white text-xs>Metrics</span>
        </div>
      </div>
    </div>
    <div text-teal-500 text-2xl>▶</div>
    <div flex flex-col items-center>
      <div bg-teal-700 rounded-full w-28 h-28 flex items-center justify-center text-white font-semibold text-sm text-center p-2>Scoring model</div>
      <div text-xs mt-2 opacity-70>What we added</div>
    </div>
    <div text-teal-500 text-2xl>▶</div>
    <div flex flex-col items-center>
      <div bg-purple-800 rounded-full w-32 h-32 flex items-center justify-center text-white font-semibold text-sm text-center p-2>Impact score</div>
    </div>
    <div flex flex-col items-center ml-4>
      <div text-xs>100</div>
      <div flex flex-col items-center my-1>
        <div i-carbon:chevron-up text-gray-400 text-sm />
        <div border-l="2 solid gray-400" h-20></div>
        <div i-carbon:chevron-down text-gray-400 text-sm />
      </div>
      <div text-xs>0</div>
    </div>
    <div flex flex-col gap-1 ml-2>
      <div bg-orange-600 rounded px-3 py-1 flex items-center gap-1>
        <div i-carbon:close-filled text-white text-xs />
        <span text-white text-xs font-semibold>Critical</span>
      </div>
      <div bg-orange-500 rounded px-3 py-1 flex items-center gap-1>
        <div i-carbon:warning-filled text-white text-xs />
        <span text-white text-xs font-semibold>Major</span>
      </div>
      <div border-b="2 dashed gray-400" my-1></div>
      <div bg-yellow-400 rounded px-3 py-1 flex items-center gap-1>
        <div i-carbon:warning-alt text-yellow-900 text-xs />
        <span text-yellow-900 text-xs font-semibold>Limited</span>
      </div>
      <div bg-green-400 rounded px-3 py-1 flex items-center gap-1>
        <div i-carbon:checkmark-filled text-green-900 text-xs />
        <span text-green-900 text-xs font-semibold>Minor</span>
      </div>
    </div>
    <div flex flex-col items-start ml-4 text-sm>
      <div h-16 flex items-center>CAB meeting</div>
      <div h-16 flex items-center>Go ahead and deploy</div>
    </div>
  </div>
</div>

---
spaceTravel: true
spaceThrottle: 0.005
glowHue: 175
glowSeed: 234
class: py-6
---
# Risk and Impact

<div flex items-center justify-center h-full>
  <img src="/risk.png" class="max-w-4xl max-h-120" />
</div>

---
spaceTravel: true
spaceThrottle: 0.005
glowHue: 175
glowSeed: 236
class: py-6
---

# The change we have seen

<div flex items-center justify-center mt-8>
  <div border="2 solid orange-500/30" rounded-xl bg="orange-500/10" backdrop-blur-sm p-8>
    <div flex flex-col gap-4>
      <div flex items-center justify-center gap-16 text-sm font-semibold>
        <div w-40></div>
        <div text-orange-400 w-40 text-center>% of deployments</div>
        <div text-orange-400 w-32 text-center>2022 vs. 2024</div>
      </div>
      <div flex items-center justify-center gap-16>
        <div flex items-center gap-2 w-40>
          <div bg-orange-600 rounded-lg px-3 py-2 flex items-center gap-2>
            <div i-carbon:close-filled text-white text-lg />
            <span text-white font-semibold>Critical</span>
          </div>
        </div>
        <div text-3xl font-bold w-40 text-center>0.1%</div>
        <div flex items-center gap-2 w-32 justify-center>
          <span text-2xl font-bold>12%</span>
          <div i-carbon:arrow-down text-green-500 text-3xl />
        </div>
      </div>
      <div flex items-center justify-center gap-16>
        <div flex items-center gap-2 w-40>
          <div bg-orange-500 rounded-lg px-3 py-2 flex items-center gap-2>
            <div i-carbon:warning-filled text-white text-lg />
            <span text-white font-semibold>Major</span>
          </div>
        </div>
        <div text-3xl font-bold w-40 text-center>3%</div>
        <div flex items-center gap-2 w-32 justify-center>
          <span text-2xl font-bold>73%</span>
          <div i-carbon:arrow-down text-green-500 text-3xl />
        </div>
      </div>
      <div border-t="2 dashed gray-400" my-2 w-full></div>
      <div flex items-center justify-center gap-16>
        <div flex items-center gap-2 w-40>
          <div bg-yellow-400 rounded-lg px-3 py-2 flex items-center gap-2>
            <div i-carbon:warning-alt text-yellow-900 text-lg />
            <span text-yellow-900 font-semibold>Limited</span>
          </div>
        </div>
        <div text-3xl font-bold w-40 text-center>55%</div>
        <div w-32></div>
      </div>
      <div flex items-center justify-center gap-16>
        <div flex items-center gap-2 w-40>
          <div bg-green-400 rounded-lg px-3 py-2 flex items-center gap-2>
            <div i-carbon:checkmark-filled text-green-900 text-lg />
            <span text-green-900 font-semibold>Minor</span>
          </div>
        </div>
        <div text-3xl font-bold w-40 text-center>42%</div>
        <div w-32></div>
      </div>
    </div>
  </div>
</div>
---
layout: cover
class: text-center
spaceTravel: true
spaceThrottle: 0.2
glowSeed: 88
glowHue: 175
---

<div class="absolute inset-0 flex flex-col items-center justify-center">
  <div i-carbon:group-presentation text-8xl text-cyan-400 mb-6 />
  <div class="w-full bg-cyan-600/25 py-8">
    <span class="text-white text-5xl font-light">The People Behind the Platform</span>
  </div>
  <div class="mt-4 text-lg opacity-70">Changing culture through gamification, recognition, and real feedback</div>
</div>

---
layout: center
spaceTravel: true
spaceThrottle: 0.005
glowHue: 175
glowSeed: 234
clicks: 4
---
# Achievements

<div class="relative flex justify-center">
  <img
    v-motion
    :initial="{ opacity: 0, y: 30 }"
    :enter="{ opacity: 1, y: 0, transition: { duration: 500 } }"
    src="/gamification.png" class="max-w-4xl max-h-110"
  />
  <img v-click="[1, 2]" src="/gamification_digital_security.png" class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 max-h-50 shadow-2xl rounded-lg" />
  <img v-click="[2, 3]" src="/gamification_200.png" class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 max-h-50 shadow-2xl rounded-lg" />
  <img v-click="[3, 4]" src="/gamification_250.png" class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 max-h-50 shadow-2xl rounded-lg" />
  <img v-click="[4, 5]" src="/gamification_300.png" class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 max-h-50 shadow-2xl rounded-lg" />
</div>




---
layout: center
spaceTravel: true
spaceThrottle: 0.05
glowHue: 175
glowSeed: 155
---

# Communicate success

<div flex flex-col gap-4 items-center mt-4>
  <div flex gap-4 justify-center items-start>
    <div border="2 solid teal-500/30" rounded-xl bg="teal-500/10" backdrop-blur-sm p-4 w-80>
      <div text-center font-semibold text-teal-300 mb-2>Your metrics</div>
      <div text-xs opacity-80 mb-3 text-center>We have a strong belief that deploying often leads to amazing results like better code quality, resilient applications, lower risk, fewer incidents, happier teams and much more.</div>
      <div bg="teal-900/30" rounded-lg p-3>
        <div flex gap-2 justify-center>
          <Badge title="DEPLOYMENT FREQUENCY" subtitle="Weekly" color="green" :stars="4" size="sm" autoAnimate />
          <Badge title="LEAD TIME FOR CHANGES" subtitle="One week" color="green" :stars="4" size="sm" autoAnimate />
        </div>
      </div>
    </div>
    <div border="2 solid green-500/30" rounded-xl bg="green-500/10" backdrop-blur-sm p-4 w-80>
      <div text-center font-semibold text-green-300 mb-2>Team of the month</div>
      <div text-xs opacity-80 mb-3 text-center>Team Entitlements is the best team within your area this month. They deployed 108 times to production last month. Please make sure that the team is rewarded for their hard work on changing the way Swedbank develop software!</div>
      <div bg="green-900/30" rounded-lg p-3>
        <div flex gap-2 justify-center>
          <Badge title="DEPLOYMENT<br/>FREQUENCY" subtitle="Daily" color="#166534" :stars="5" size="sm" autoAnimate />
          <Badge title="LEAD TIME<br/>FOR CHANGES" subtitle="One week" color="green" :stars="4" size="sm" autoAnimate />
        </div>
      </div>
    </div>
  </div>
  <div border="2 solid green-500/30" rounded-xl bg="green-500/10" backdrop-blur-sm p-4 w-full max-w-2xl>
    <div text-center font-semibold text-green-300 mb-2>Summary of your organisation</div>
    <div text-sm opacity-80 text-center><span text-amber-400 font-semibold>182 developers</span> have contributed to the <span text-amber-400 font-semibold>226 Andromeda applications</span> your <span text-amber-400 font-semibold>35 teams</span> develop and operate in production. Your teams have deployed <span text-amber-400 font-semibold>1411 times</span> the last month and it takes on average <span text-amber-400 font-semibold>5 days, 8 hours, 8 minutes</span> for any code change to reach production.</div>
  </div>
</div>

---
layout: center
spaceTravel: true
spaceThrottle: 0.005
glowHue: 175
glowSeed: 200
---

<video controls playsinline class="max-h-180 rounded-lg shadow-2xl">
  <source src="/awardvideo.mp4" type="video/mp4" />
</video>

---
spaceTravel: true
spaceThrottle: 0.005
glowSeed: 190
glowHue: 175
class: py-6
---
# Voices from the platform

<div flex flex-col gap-2 mt-12>

<div flex items-center gap-2>
  <div bg-amber-500 rounded-full w-8 h-8 flex items-center justify-center>
    <div i-carbon:user-avatar text-white />
  </div>
  <span text-amber-300 font-semibold>Product Owner</span>
</div>
<div w-full bg="white/10" backdrop-blur-sm rounded-2xl p-4 relative>
  <div i-carbon:quotes text-amber-400 text-2xl absolute top--2 left-3 />
  <div text-lg ml-6>We can make changes faster than the development process allows us.</div>
</div>

<div flex items-center gap-2 mt-2>
  <div bg-cyan-500 rounded-full w-8 h-8 flex items-center justify-center>
    <div i-carbon:code text-white />
  </div>
  <span text-cyan-300 font-semibold>Software Engineer</span>
</div>
<div w-full bg="white/10" backdrop-blur-sm rounded-2xl p-4 relative>
  <div i-carbon:quotes text-cyan-400 text-2xl absolute top--2 left-3 />
  <div text-lg ml-6>I used to look at job listings but now when I develop on Andromeda I don't know where to find more cutting-edge work.</div>
</div>

<div flex items-center gap-2 mt-2>
  <div bg-green-500 rounded-full w-8 h-8 flex items-center justify-center>
    <div i-carbon:group text-white />
  </div>
  <span text-green-300 font-semibold>Manager</span>
</div>
<div w-full bg="white/10" backdrop-blur-sm rounded-2xl p-4 relative>
  <div i-carbon:quotes text-green-400 text-2xl absolute top--2 left-3 />
  <div text-lg ml-6>My team eNPS went from -100 to +100 when Andromeda was introduced to the team.</div>
</div>

</div>

---
layout: center
spaceTravel: true
spaceThrottle: 0.2
glowHue: 30
glowSeed: 185
---

<div flex flex-col items-center gap-6>
  <div text-2xl font-light opacity-80>Deployment Celebrations</div>
  <div text-lg opacity-60>My home version - fires on each deployment</div>
  <video controls playsinline autoplay muted class="max-h-100 rounded-lg shadow-2xl">
    <source src="/rocket_deploy.mov" type="video/mp4" />
  </video>
</div>

---
layout: center
spaceTravel: true
spaceThrottle: 0.2
glowHue: 30
glowSeed: 186
---

<div flex flex-col items-center gap-6>
  <div text-2xl font-light opacity-80>The Real Deal</div>
  <div text-lg opacity-60>Now available at Swedbank's Stockholm HQ</div>
  <img src="/rocket_hq.png" class="max-h-100 rounded-lg shadow-2xl" />
</div>

---
layout: cover
class: text-center
spaceTravel: true
spaceThrottle: 0.2
glowSeed: 95
glowHue: 175
---

<div class="absolute inset-0 flex flex-col items-center justify-center">
  <div i-carbon:dashboard text-8xl text-cyan-400 mb-6 />
  <div class="w-full bg-cyan-600/25 py-8">
    <span class="text-white text-5xl font-light">Where We Are Now</span>
  </div>
  <div class="mt-4 text-lg opacity-70">Lessons learned and how the platform continues to evolve</div>
</div>

---
layout: center
spaceTravel: true
spaceThrottle: 0.005
glowHue: 175
glowSeed: 102
---

<DeploymentCounter :max-count="117" :duration="3000" :start-throttle="0.005" :end-throttle="1" :delay="500" label="Teams in production"/>

<div v-click mt-8 flex justify-center>
  <div
    border="2 solid green-500/30" bg="green-500/10" backdrop-blur-sm
    rounded-lg px-6 py-3 flex items-center gap-3
  >
    <div i-carbon:trend-up text-green-300 text-2xl />
    <span text-lg text-green-100>20% increase from 2024</span>
  </div>
</div>

---
layout: center
spaceTravel: true
spaceThrottle: 0.005
glowHue: 175
glowSeed: 248
---

<DeploymentCounter :max-count="567" :duration="5000" :start-throttle="0.005" :end-throttle="1" :delay="2000" label="Apps in production"/>


<div v-click mt-8 flex justify-center>
  <div
    border="2 solid green-500/30" bg="green-500/10" backdrop-blur-sm
    rounded-lg px-6 py-3 flex items-center gap-3
  >
    <div i-carbon:trend-up text-green-300 text-2xl />
    <span text-lg text-green-100>25% increase from 2024</span>
  </div>
</div>

---
layout: center
spaceTravel: true
spaceThrottle: 0.005
glowHue: 175
glowSeed: 220
---

<DeploymentCounter :max-count="38432" :duration="7000" :start-throttle="0.005" :end-throttle="1" :delay="2000" label="Deployments this year"/>

<div v-click mt-8 flex justify-center>
  <div
    border="2 solid green-500/30" bg="green-500/10" backdrop-blur-sm
    rounded-lg px-6 py-3 flex items-center gap-3
  >
    <div i-carbon:trend-up text-green-300 text-2xl />
    <span text-lg text-green-100>82% increase from 2024</span>
  </div>
</div>

---
layout: center
spaceTravel: true
spaceThrottle: 0.005
glowHue: 175
glowSeed: 52
---

<DeploymentCounter :max-count="157482" :duration="8000" :start-throttle="0.005" :end-throttle="1" :delay="2000" label="PRs opened and merged"/>

<div v-click mt-8 flex justify-center>
  <div
    border="2 solid cyan-500/30" bg="cyan-500/10" backdrop-blur-sm
    rounded-lg px-6 py-3 flex items-center gap-3
  >
    <img src="https://avatars.githubusercontent.com/u/38656520" class="w-8 h-8 rounded-full" />
    <span text-lg text-cyan-100><span text-cyan-300 font-bold>113,961</span> by Renovate bot</span>
  </div>
</div>

---
layout: center
spaceTravel: true
spaceThrottle: 0.005
glowHue: 175
glowSeed: 165
---

<DeploymentCounter :max-count="29099" :duration="5000" :start-throttle="0.005" :end-throttle="1" :delay="2000" label="Requests/second"/>

---
spaceTravel: true
spaceThrottle: 0.005
glowSeed: 160
glowHue: 175
class: py-6
---

# Java Version Adoption

<div grid grid-cols-2 gap-8 mt-10>

<div border="2 solid amber-500/30" rounded-lg overflow-hidden bg="amber-500/10" backdrop-blur-sm>
  <div flex items-center bg="amber-500/20" backdrop-blur px-4 py-3 rounded-md>
    <div i-carbon:calendar text-amber-300 text-xl mr-2 />
    <div font-semibold text-amber-100 text-lg>December 2024</div>
  </div>
  <div px-6 py-4>
    <div flex flex-col gap-4>
      <div>
        <div flex items-center justify-between mb-1>
          <span text-sm>Java 23</span>
          <span text-amber-300 font-bold>59%</span>
        </div>
        <div w-full h-4 bg="white/10" rounded-full overflow-hidden>
          <div w="59%" h-full bg-amber-400 rounded-full></div>
        </div>
      </div>
      <div>
        <div flex items-center justify-between mb-1>
          <span text-sm>Java 22</span>
          <span text-amber-300 font-bold>6%</span>
        </div>
        <div w-full h-4 bg="white/10" rounded-full overflow-hidden>
          <div w="6%" h-full bg-amber-600 rounded-full></div>
        </div>
      </div>
      <div>
        <div flex items-center justify-between mb-1>
          <span text-sm>Java 21</span>
          <span text-amber-300 font-bold>35%</span>
        </div>
        <div w-full h-4 bg="white/10" rounded-full overflow-hidden>
          <div w="35%" h-full bg-amber-500 rounded-full></div>
        </div>
      </div>
    </div>
  </div>
</div>

<div border="2 solid cyan-500/30" rounded-lg overflow-hidden bg="cyan-500/10" backdrop-blur-sm>
  <div flex items-center bg="cyan-500/20" backdrop-blur px-4 py-3 rounded-md>
    <div i-carbon:calendar text-cyan-300 text-xl mr-2 />
    <div font-semibold text-cyan-100 text-lg>December 2025</div>
  </div>
  <div px-6 py-4>
    <div flex flex-col gap-4>
      <div>
        <div flex items-center justify-between mb-1>
          <span text-sm>Java 25</span>
          <span text-cyan-300 font-bold>76%</span>
        </div>
        <div w-full h-4 bg="white/10" rounded-full overflow-hidden>
          <div w="76%" h-full bg-cyan-400 rounded-full></div>
        </div>
      </div>
      <div>
        <div flex items-center justify-between mb-1>
          <span text-sm>Java 24</span>
          <span text-cyan-300 font-bold>11%</span>
        </div>
        <div w-full h-4 bg="white/10" rounded-full overflow-hidden>
          <div w="11%" h-full bg-cyan-800 rounded-full></div>
        </div>
      </div>
      <div>
        <div flex items-center justify-between mb-1>
          <span text-sm>Java 21</span>
          <span text-cyan-300 font-bold>13%</span>
        </div>
        <div w-full h-4 bg="white/10" rounded-full overflow-hidden>
          <div w="13%" h-full bg-cyan-800 rounded-full></div>
        </div>
      </div>
    </div>
  </div>
</div>

</div>

<div v-click mt-8 flex justify-center>
  <div
    border="2 solid green-500/20" bg="green-500/10" backdrop-blur-sm
    rounded-lg px-6 py-3 flex items-center gap-3
  >
    <div i-carbon:upgrade text-green-300 text-2xl />
    <span text-lg text-green-100>Teams upgrades to the latest Java version</span>
  </div>
</div>

---
spaceTravel: true
spaceThrottle: 0.005
glowSeed: 180
glowHue: 175
class: py-6
---

<div class="text-center mb-6">
  <h1 class="text-4xl font-light mb-2">
    Andromeda Spacetime
    <span class="text-sm bg-white/20 px-2 py-1 rounded ml-2 align-middle">latest</span>
  </h1>
  <div class="text-xl opacity-90 mb-4">An Application Development Platform built on modern principles.</div>
  <div class="text-sm opacity-70 flex justify-center gap-4">
    <span>Microservice architecture patterns</span>
    <span>MacOS or Windows!</span>
    <span>Kubernetes, Spring Boot 3.5, Java 25</span>
  </div>
</div>

<div grid grid-cols-3 gap-4 mt-4>

<div class="border-2 border-solid border-white/20 rounded-lg overflow-hidden bg-white/10 backdrop-blur-sm">
  <div class="flex items-center bg-white/15 px-3 py-2">
    <div font-semibold>Join the community!</div>
  </div>
  <div px-4 py-3>
    <div text-sm opacity-80>Join <span text-cyan-300 font-bold>1466</span> other developers currently working on Andromeda.</div>
  </div>
</div>

<div class="border-2 border-solid border-white/20 rounded-lg overflow-hidden bg-white/10 backdrop-blur-sm">
  <div class="flex items-center bg-white/15 px-3 py-2">
    <div font-semibold>Build a microservice</div>
  </div>
  <div px-4 py-3>
    <div text-sm opacity-80>So far, there are <span text-cyan-300 font-bold>1089</span> repositories labeled with spacetime in Bitbucket!</div>
  </div>
</div>

<div class="border-2 border-solid border-white/20 rounded-lg overflow-hidden bg-white/10 backdrop-blur-sm">
  <div class="flex items-center bg-white/15 px-3 py-2">
    <div font-semibold>Ready for production</div>
  </div>
  <div px-4 py-3>
    <div text-sm opacity-80><span text-cyan-300 font-bold>117</span> teams are together running <span text-cyan-300 font-bold>567</span> apps in production!</div>
  </div>
</div>

<div class="border-2 border-solid border-white/20 rounded-lg overflow-hidden bg-white/10 backdrop-blur-sm">
  <div class="flex items-center bg-white/15 px-3 py-2">
    <div font-semibold>Deploy when you want</div>
  </div>
  <div px-4 py-3>
    <div text-sm opacity-80><span text-cyan-300 font-bold>165</span> deploys to prod today, <span text-cyan-300 font-bold>38432</span> this year, the team decides when to deploy!</div>
  </div>
</div>

<div class="border-2 border-solid border-white/20 rounded-lg overflow-hidden bg-white/10 backdrop-blur-sm">
  <div class="flex items-center bg-white/15 px-3 py-2">
    <div font-semibold>Latest deploy</div>
  </div>
  <div px-4 py-3>
    <div text-sm opacity-80><span text-cyan-300 font-bold>worker-push-channel-verifier</span> was deployed <span text-cyan-300 font-bold>10 minutes ago</span> by Mobile App Baltics</div>
  </div>
</div>

<div class="border-2 border-solid border-white/20 rounded-lg overflow-hidden bg-white/10 backdrop-blur-sm">
  <div class="flex items-center bg-white/15 px-3 py-2">
    <div font-semibold>Leaderboard</div>
  </div>
  <div px-4 py-3>
    <div text-sm opacity-80>Well done <span text-cyan-300 font-bold>Savings Backend Integration Team</span> for deploying to prod <span text-cyan-300 font-bold>214 times</span> this month!</div>
  </div>
</div>

</div>

<div flex justify-center gap-4 mt-6>
  <div class="border-2 border-solid border-white/30 rounded-full px-6 py-2 text-sm cursor-pointer hover:bg-white/10 transition">Teams</div>
  <div class="bg-cyan-600 rounded-full px-6 py-2 text-sm cursor-pointer hover:bg-cyan-500 transition">Get started now</div>
</div>

---
spaceTravel: true
spaceThrottle: 0.005
glowSeed: 210
glowHue: 175
class: py-6
---

# What we have learned so far

<div grid grid-cols-3 gap-4 mt-6>

<div
  v-click
  v-motion
  :initial="{ opacity: 0, y: 20 }"
  :enter="{ opacity: 1, y: 0, transition: { duration: 300 } }"
  border="2 solid amber-500/30" rounded-lg bg="amber-500/10" backdrop-blur-sm p-4
>
  <div i-carbon:user-speaker text-amber-400 text-2xl mb-2 />
  <div text-sm>Listen to your customers, but don't accept everything.</div>
</div>

<div
  v-click
  v-motion
  :initial="{ opacity: 0, y: 20 }"
  :enter="{ opacity: 1, y: 0, transition: { duration: 300 } }"
  border="2 solid cyan-500/30" rounded-lg bg="cyan-500/10" backdrop-blur-sm p-4
>
  <div i-carbon:misuse-outline text-cyan-400 text-2xl mb-2 />
  <div text-sm>DevEx <span text-cyan-400 font-bold>≠</span> Total Freedom</div>
</div>

<div
  v-click
  v-motion
  :initial="{ opacity: 0, y: 20 }"
  :enter="{ opacity: 1, y: 0, transition: { duration: 300 } }"
  border="2 solid violet-500/30" rounded-lg bg="violet-500/10" backdrop-blur-sm p-4
>
  <div i-carbon:search text-violet-400 text-2xl mb-2 />
  <div text-sm>Understand the need. Then find the tools to solve the need.</div>
</div>

<div
  v-click
  v-motion
  :initial="{ opacity: 0, y: 20 }"
  :enter="{ opacity: 1, y: 0, transition: { duration: 300 } }"
  border="2 solid green-500/30" rounded-lg bg="green-500/10" backdrop-blur-sm p-4
>
  <div i-carbon:growth text-green-400 text-2xl mb-2 />
  <div text-sm>Push the culture.</div>
</div>

<div
  v-click
  v-motion
  :initial="{ opacity: 0, y: 20 }"
  :enter="{ opacity: 1, y: 0, transition: { duration: 300 } }"
  border="2 solid orange-500/30" rounded-lg bg="orange-500/10" backdrop-blur-sm p-4
>
  <div i-carbon:face-satisfied text-orange-400 text-2xl mb-2 />
  <div text-sm>Being a Platform Provider is Hard! <span opacity-70>But fun!</span></div>
</div>

<div
  v-click
  v-motion
  :initial="{ opacity: 0, y: 20 }"
  :enter="{ opacity: 1, y: 0, transition: { duration: 300 } }"
  border="2 solid red-500/30" rounded-lg bg="red-500/10" backdrop-blur-sm p-4
>
  <div i-carbon:chart-bar-stacked text-red-400 text-2xl mb-2 />
  <div text-sm>Becoming a successful Platform will overrun your backlog!</div>
</div>

<div
  v-click
  v-motion
  :initial="{ opacity: 0, y: 20 }"
  :enter="{ opacity: 1, y: 0, transition: { duration: 300 } }"
  border="2 solid teal-500/30" rounded-lg bg="teal-500/10" backdrop-blur-sm p-4 col-span-3
>
  <div flex items-center gap-3>
    <div i-carbon:scale text-teal-400 text-2xl />
    <div text-sm>Early: many Platform engineers per developer. Now: 1 Platform engineer supports ~20 developers</div>
  </div>
</div>

</div>

---
spaceTravel: true
spaceThrottle: 0.8
glowSeed: 24
glowHue: 175
class: py-6
---

<div flex>
  <div flex-1>
    <div mt-50 />
    <h1 text-5xl font-light>Thank you</h1>
  </div>
  <div text-sm text="zinc-300" text-right flex flex-col gap-3 mt-3>
    <div>
      Slides open sourced at <a href="https://github.com/markusbackman/talks"><div inline-block mr-1 translate-y-0.8 i-ri:github-fill />https://github.com/markusbackman/talks</a>
    </div>
    <div>
      Slides built on top of <a href="https://sli.dev"><div inline-block mr-1 translate-y-0.8 i-logos:slidev />sli.dev</a>
    </div>
    <div self-end mt-16 translate-x-6>
      <img src="/qr.png" w-50 />
    </div>
  </div>
</div>

<div w-full absolute bottom-0 left-0 flex items-center transform="translate-x--10 translate-y--10">
  <div w-full flex items-center justify-end gap-4>
    <img src="/Swedbank_pos.svg" h-10 translate-y-4>
  </div>
</div>
