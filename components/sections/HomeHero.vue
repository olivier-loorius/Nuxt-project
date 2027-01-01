<template>
  <section class="relative h-[85vh] overflow-hidden">
    <div
      v-for="(slide, index) in products"
      :key="index"
      class="transition-opacity duration-800 absolute inset-0"
      :class="currentSlide === index ? 'opacity-100' : 'opacity-0'"
    >
      <div
        class="hero-backdrop absolute inset-0"
        :class="`hero-backdrop-${index + 1}`"
      >
        <picture>
          <source
            media="(orientation: portrait)"
            :srcset="slide.media.portrait.poster"
          />
          <img
            :src="slide.media.landscape.poster"
            alt=""
            class="hero-media"
          />
        </picture>
        <video
          v-if="orientation"
          :key="orientation"
          :ref="(el) => setVideo(index, el)"
          :src="slide.media[orientation].video"
          muted
          playsinline
          :preload="index === 0 ? 'auto' : 'metadata'"
          class="hero-media"
          @ended="onEnded(index)"
          @playing="onPlaying(index)"
          @waiting="onInterrupted(index)"
          @pause="onInterrupted(index)"
        ></video>
      </div>
      <div
        class="absolute inset-0 bg-gradient-to-t from-midnight/80 via-midnight/40 to-transparent z-10"
      ></div>

      <div
        class="hero-copy absolute bottom-0 left-0 right-0 p-6 lg:p-12 z-20"
      >
        <div class="max-w-7xl mx-auto">
          <p
            v-if="slide.eyebrowKey"
            class="text-xs lg:text-sm text-white/90 font-display font-semibold uppercase tracking-wide mb-2"
          >
            {{ t(slide.eyebrowKey) }}
          </p>

          <h2
            class="text-3xl lg:text-5xl font-display font-bold text-white mb-4 whitespace-pre-line"
          >
            {{ t(slide.titleKey) }}
          </h2>

          <p class="text-base lg:text-lg text-white/90 font-body mb-6 max-w-xl">
            {{ t(slide.descKey) }}
          </p>

          <p
            v-if="slide.priceKey"
            class="text-xl lg:text-2xl text-white font-display font-bold mb-6"
          >
            {{ t(slide.priceKey) }}
          </p>

          <div class="hero-actions flex flex-col lg:flex-row gap-6">
            <NuxtLink
              :to="slide.linkTo"
              class="btn-beveled border-2 border-white text-white hover:bg-white hover:text-midnight px-8 py-4 font-display font-semibold uppercase tracking-wide text-sm transition-all duration-300 text-center"
            >
              {{ t(slide.ctaKey) }}
            </NuxtLink>

            <NuxtLink
              :to="slide.linkTo"
              class="btn-beveled border-2 border-white bg-white text-midnight hover:bg-white/90 px-8 py-4 font-display font-semibold uppercase tracking-wide text-sm transition-all duration-300 text-center"
            >
              {{ t(slide.buyKey) }}
            </NuxtLink>
          </div>

          <div
            class="hero-tabs flex gap-3 lg:gap-6 justify-center mt-8 lg:mt-12 text-xs lg:text-sm"
          >
            <button
              v-for="(product, idx) in products"
              :key="idx"
              @click="currentSlide = idx"
              :class="
                currentSlide === idx
                  ? 'font-bold text-white'
                  : 'font-normal text-white/50'
              "
              class="transition-all duration-300"
            >
              {{ product.nameKey ? t(product.nameKey) : product.name }}
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const { t } = useI18n();

const currentSlide = ref(0);

const products = [
  {
    name: "Best Sellers",
    media: {
      landscape: {
        video: "/videos/NewHero1Desktop-clean.mp4",
        poster: "/videos/NewHero1Desktop-clean-poster.webp",
      },
      portrait: {
        video: "/videos/NewHero1Mobile-clean.mp4",
        poster: "/videos/NewHero1Mobile-clean-poster.webp",
      },
    },
    eyebrowKey: "hero.slide1.eyebrow",
    titleKey: "hero.slide1.title",
    descKey: "hero.slide1.subtitle",
    priceKey: "hero.slide1.price",
    ctaKey: "hero.slide1.cta",
    buyKey: "hero.buy",
    linkTo: "/nouveautes",
  },
  {
    nameKey: "hero.slide2.tab",
    media: {
      landscape: {
        video: "/videos/NewHero2Desktop-clean.mp4",
        poster: "/videos/NewHero2Desktop-clean-poster.webp",
      },
      portrait: {
        video: "/videos/NewHero2Mobile-clean.mp4",
        poster: "/videos/NewHero2Mobile-clean-poster.webp",
      },
    },
    eyebrowKey: "hero.slide2.eyebrow",
    titleKey: "hero.slide2.title",
    descKey: "hero.slide2.subtitle",
    priceKey: "hero.slide2.price",
    ctaKey: "hero.slide2.cta",
    buyKey: "hero.buy",
    linkTo: "/nouveautes",
  },
  {
    name: "Nouveautés",
    media: {
      landscape: {
        video: "/videos/NewHero3Desktop-clean.mp4",
        poster: "/videos/NewHero3Desktop-clean-poster.webp",
      },
      portrait: {
        video: "/videos/NewHero3Mobile-clean.mp4",
        poster: "/videos/NewHero3Mobile-clean-poster.webp",
      },
    },
    eyebrowKey: "hero.slide3.eyebrow",
    titleKey: "hero.slide3.title",
    descKey: "hero.slide3.subtitle",
    priceKey: "hero.slide3.price",
    ctaKey: "hero.slide3.cta",
    buyKey: "hero.buy",
    linkTo: "/nouveautes",
  },
];

// null during SSR and hydration: the video is only added once the orientation is known
const orientation = ref<"portrait" | "landscape" | null>(null);
let portraitQuery: MediaQueryList | null = null;

const updateOrientation = () => {
  orientation.value = portraitQuery?.matches ? "portrait" : "landscape";
};

const FALLBACK_DELAY = 10000;
const videos: (HTMLVideoElement | null)[] = [];
let fallbackId: ReturnType<typeof setTimeout> | null = null;

const setVideo = (index: number, el: unknown) => {
  videos[index] = el as HTMLVideoElement | null;
};

const nextSlide = () => {
  currentSlide.value = (currentSlide.value + 1) % products.length;
};

const clearFallback = () => {
  if (fallbackId) clearTimeout(fallbackId);
  fallbackId = null;
};

const startFallback = () => {
  if (!fallbackId) fallbackId = setTimeout(nextSlide, FALLBACK_DELAY);
};

// The fallback runs until the video really plays, which covers blocked, failed and stalled playback
const playActive = () => {
  clearFallback();
  startFallback();

  videos.forEach((video, index) => {
    if (index !== currentSlide.value) video?.pause();
  });

  const video = videos[currentSlide.value];
  if (!video) return;
  video.currentTime = 0;
  video.play().catch(() => {});
};

const onEnded = (index: number) => {
  if (index === currentSlide.value) nextSlide();
};

const onPlaying = (index: number) => {
  if (index === currentSlide.value) clearFallback();
};

const onInterrupted = (index: number) => {
  if (index === currentSlide.value) startFallback();
};

watch(currentSlide, playActive, { flush: "post" });

// Also starts the first slide, once its video is in the DOM
watch(orientation, playActive, { flush: "post" });

onMounted(() => {
  portraitQuery = window.matchMedia("(orientation: portrait)");
  updateOrientation();
  portraitQuery.addEventListener("change", updateOrientation);
});

onUnmounted(() => {
  portraitQuery?.removeEventListener("change", updateOrientation);
  clearFallback();
});
</script>

<style scoped>
.hero-backdrop {
  --side-fade: 14%;
  --bottom-fade: 14%;
  --portrait-width: 51vh;
  --portrait-position: 50% 65%;
}

/* Colors sampled from the edges of each slide's video */
.hero-backdrop-1 {
  --portrait-width: 45vh;
  --portrait-position: 50% 40%;
  background: linear-gradient(to bottom, #151b20, #161c21 50%, #161c1f);
}

.hero-backdrop-2 {
  --side-fade: 10%;
  background: linear-gradient(to bottom, #111111, #101010 60%, #1b1c1b);
}

/* The product fills almost the full video height: narrower box and shorter fade keep it whole */
.hero-backdrop-3 {
  --side-fade: 10%;
  --bottom-fade: 5%;
  --portrait-width: 45vh;
  --portrait-position: 50% 100%;
  background: linear-gradient(
    to bottom,
    #16232b,
    #111f29 40%,
    #141f27 60%,
    #1e2e3a 80%,
    #192631
  );
}

.hero-media {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

@media (min-aspect-ratio: 3/2) {
  .hero-media {
    left: auto;
    width: auto;
    max-width: none;
    aspect-ratio: 16 / 9;
    -webkit-mask-image: linear-gradient(to right, transparent, #000 25%);
    mask-image: linear-gradient(to right, transparent, #000 25%);
  }
}

@media (orientation: portrait) {
  .hero-backdrop-2 {
    background: linear-gradient(
      to bottom,
      #4b4231,
      #625239 15%,
      #625139 30%,
      #463b2b 45%,
      #343028 60%
    );
  }

  .hero-backdrop-3 {
    background: linear-gradient(
      to bottom,
      #253444,
      #2f404f 12%,
      #253341 25%,
      #263542 38%,
      #18232c 50%,
      #1c252e 60%
    );
  }

  .hero-media {
    bottom: auto;
    height: 60%;
    object-position: var(--portrait-position);
    -webkit-mask-image: linear-gradient(to top, transparent, #000 var(--bottom-fade));
    mask-image: linear-gradient(to top, transparent, #000 var(--bottom-fade));
  }

  .hero-copy {
    top: 60%;
    padding: 0 1.5rem 1.5rem;
  }

  .hero-copy > div {
    display: flex;
    flex-direction: column;
    height: 100%;
  }

  .hero-copy > div > p,
  .hero-copy h2 {
    margin-bottom: clamp(0.25rem, 0.9vh, 0.75rem);
  }

  .hero-copy .hero-actions {
    flex-direction: row;
    gap: 0.75rem;
    margin-top: 0.25rem;
  }

  .hero-copy .hero-actions > a {
    flex: 1;
    padding: 0.625rem 0.5rem;
  }

  .hero-copy .hero-tabs {
    margin-top: auto;
  }
}

/* Wider portrait screens: full width would crop the product, so the media box is narrowed (it is 51vh high) */
@media (orientation: portrait) and (min-aspect-ratio: 51/100) {
  .hero-media {
    right: auto;
    left: 50%;
    width: var(--portrait-width);
    max-width: 100%;
    transform: translateX(-50%);
    -webkit-mask-image:
      linear-gradient(to top, transparent, #000 var(--bottom-fade)),
      linear-gradient(to right, transparent, #000 var(--side-fade), #000 calc(100% - var(--side-fade)), transparent);
    mask-image:
      linear-gradient(to top, transparent, #000 var(--bottom-fade)),
      linear-gradient(to right, transparent, #000 var(--side-fade), #000 calc(100% - var(--side-fade)), transparent);
    -webkit-mask-composite: source-in;
    mask-composite: intersect;
  }
}
</style>
