<script setup>
import { computed } from "vue";
import logo1 from "../assets/storage/logo1.svg";
import logo2 from "../assets/storage/logo2.svg";
import logo3 from "../assets/storage/logo3.svg";
import logo5 from "../assets/storage/logo5.svg";
import logo6 from "../assets/storage/logo6.svg";
import head from "../assets/storage/head.svg";
import logo7 from "../assets/storage/logo7.svg";
import logo9 from "../assets/storage/logo9.svg";
import logo10 from "../assets/storage/logo10.svg";
import logo11 from "../assets/storage/logo11.svg";
import logo12 from "../assets/storage/logo12.svg";
import logo13 from "../assets/storage/logo13.svg";

const props = defineProps({ locale: String });
const logos = [logo9, logo3, logo11, logo5, logo6, logo1, logo12, logo10, logo13, logo7, head, logo2];
const content = {
  en: {
    title: "illustrations",
    aria: "Illustration showcase",
  },
  ru: {
    title: "иллюстрации",
    aria: "Витрина иллюстраций",
  },
};
const text = computed(() => content[props.locale] ?? content.en);
</script>

<template>
  <section class="projects-showcase">
    <div class="showcase-wrapper">
      <div class="gallery" role="group" :aria-label="text.aria">
        <img v-for="(logo, index) in logos" :key="logo" :src="logo"
          :alt="text.title + ' ' + (index + 1)" class="tile" tabindex="0"
          loading="lazy" draggable="false" />
      </div>
    </div>
  </section>
</template>

<style scoped>
.showcase-wrapper {
  width: 100%;
  margin: 0 auto;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  isolation: isolate;
}

.tile {
  display: block;
  width: 100%;
  aspect-ratio: 1;
  object-fit: cover;
  background: #eae9e9;
  border-radius: 5px;
  cursor: zoom-in;
  transition: transform 220ms var(--motion-ease);
}

.tile:nth-child(n+6) { background: #000; }
.tile:nth-child(odd) { transform-origin: left center; }
.tile:nth-child(even) { transform-origin: right center; }

.tile:first-child { transform-origin: left top; }
.tile:nth-child(2) { transform-origin: right top; }

@media (min-width: 1041px) {
  .showcase-wrapper { position: absolute; inset: 0; }
  .gallery {
    height: 100%;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    grid-template-rows: repeat(3, minmax(0, 1fr));
    border-radius: 5px;
  }
  .gallery .tile {
    height: 100%;
    min-height: 0;
    aspect-ratio: auto;
    transform-origin: center top;
  }
  .gallery .tile:nth-child(4n) { transform-origin: right top; }
  .gallery .tile:nth-last-child(-n+4) { transform-origin: center bottom; }
  .gallery .tile:last-child { transform-origin: right bottom; }
}

@media (min-width: 641px) and (max-width: 1040px) {
  .gallery { grid-template-columns: repeat(4, minmax(0, 1fr)); }
  .gallery .tile { transform-origin: center; }
  .gallery .tile:nth-child(4n+1) { transform-origin: left center; }
  .gallery .tile:nth-child(4n) { transform-origin: right center; }
}

@media (max-width: 640px) {
  .gallery { gap: 2px; }
  .tile { object-fit: contain; }
  .tile:nth-child(3) { grid-area: 2 / 2; }
  .tile:nth-child(4) { grid-area: 2 / 1; }
  .tile:nth-child(5) { grid-area: 3 / 2; }
  .tile:nth-child(6) { grid-area: 3 / 1; }
  .tile:nth-child(11) { grid-area: 6 / 2; }
  .tile:nth-child(12) { grid-area: 6 / 1; }
  .gallery .tile { transform-origin: center; }
  .gallery .tile:is(:hover, :focus-visible, :active) { transform: none; }
}

.tile:is(:hover, :focus-visible, :active) {
  z-index: 1;
  transform: scale(1.45);
  box-shadow: 0 8px 28px #0005;
}

@media (prefers-reduced-motion: reduce) {
  .tile { transition: none; }
}
</style>
