<template>
  <section class="page-x pb-28 md:pb-44">
    <div class="mb-10 flex items-end justify-between gap-6 md:mb-16">
      <h2 data-reveal class="text-[clamp(3rem,8vw,8.5rem)] leading-[0.9] tracking-[-0.055em]">
        Selected <span class="serif-i">work</span>
      </h2>
      <a data-reveal="100" href="/work" class="u-link shrink-0 pb-1 text-[15px] md:pb-3">
        All work <sup class="font-mono text-[9px]">{{ total }}</sup> →
      </a>
    </div>

    <!-- One card per project. Narrow and wide cards share a row height and swap sides on every row. -->
    <ul class="grid grid-cols-1 gap-x-4 gap-y-10 md:grid-cols-12 md:gap-y-14">
      <li
        v-for="(work, i) in works"
        :key="work.id"
        :ref="(el) => (cards[i] = el)"
        :data-index="i"
        :data-reveal="(i % 2) * 100"
        :class="isNarrow(i) ? 'md:col-span-5' : 'md:col-span-7'"
      >
        <a
          :href="`/work/${work.id}`"
          :data-transition-label="work.title"
          data-cursor="View"
          class="group block"
          :class="{ 'is-active': active === i }"
        >
          <div class="relative aspect-[5/4] overflow-hidden bg-hairline md:aspect-auto md:h-[34vw]">
            <img
              :src="work.cover.default"
              :alt="work.title"
              loading="lazy"
              decoding="async"
              class="absolute inset-0 h-full w-full object-cover object-[50%_25%] transition-transform duration-[1600ms] ease-out-expo group-hover:scale-[1.04]"
            />
            <img
              v-if="work.cover.hover"
              :src="work.cover.hover"
              alt=""
              loading="lazy"
              decoding="async"
              class="absolute inset-0 h-full w-full object-cover transition-[clip-path] duration-1000 ease-out-expo [clip-path:inset(100%_0_0_0)] group-hover:[clip-path:inset(0_0_0_0)] group-focus-visible:[clip-path:inset(0_0_0_0)] group-[.is-active]:[clip-path:inset(0_0_0_0)] motion-reduce:transition-none"
            />
          </div>

          <div class="mt-4">
            <h3 class="text-[clamp(1.375rem,1.8vw,1.875rem)] leading-tight tracking-[-0.035em]">{{ work.title }}</h3>
            <p class="mt-1 text-[14px] text-graphite md:text-[15px]">{{ work.category }}</p>
          </div>
        </a>
      </li>
    </ul>
  </section>
</template>

<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue';
import allWorks from '../../data/works';

// Only projects with a case study get a card here; the rest live on /work.
const works = allWorks.filter((work) => work.type === 'open').slice(0, 6);
const total = allWorks.length;

// Rows read narrow/wide, wide/narrow, narrow/wide
const isNarrow = (i) => i % 4 === 0 || i % 4 === 3;

const cards = [];
const active = ref(-1);
let observer;

// Touch screens have no hover, so the card in the middle of the screen shows its second cover.
onMounted(() => {
  if (!window.matchMedia('(hover: none)').matches) return;
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        const i = Number(entry.target.dataset.index);
        if (entry.isIntersecting) active.value = i;
        else if (active.value === i) active.value = -1;
      });
    },
    { rootMargin: '-42% 0px -42% 0px' },
  );
  cards.forEach((el) => el && observer.observe(el));
});

onBeforeUnmount(() => observer?.disconnect());
</script>
