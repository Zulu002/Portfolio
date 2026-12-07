<script setup>
import { onMounted, onBeforeUnmount, ref } from "vue";
import Header from "./components/Header.vue";
import About from "./components/About.vue";
import Project from "./components/Project.vue";
import Graphics from "./components/Graphics.vue";
import Stack from "./components/Stack.vue";

const getBrowserLocale = () => {
  const browserLanguages = navigator.languages?.length
    ? navigator.languages
    : [navigator.language];

  return browserLanguages.some((language) =>
    language?.toLowerCase().startsWith("ru")
  )
    ? "ru"
    : "en";
};

const locale = ref(getBrowserLocale());
const card = ref(null);
const width = 1680;
const height = 944;
function fit() {
  card.value.style.zoom = window.innerWidth > 1040
    ? Math.min((document.documentElement.clientWidth - 100) / width,
               (window.innerHeight - 4) / height)
    : "";
}
onMounted(() => {
  window.addEventListener("resize", fit);
  fit();
});
onBeforeUnmount(() => window.removeEventListener("resize", fit));
</script>

<template>
  <Header v-model:locale="locale" />

  <main ref="card" class="container">
    <About :locale="locale" class="section" />
    <Stack :locale="locale" id="stack" class="section" />
    <Project :locale="locale" id="projects" class="section" />
    <Graphics :locale="locale" id="graphics" class="section" />

  </main>

</template>

<style scoped>
@media (min-width: 1041px) {
  :global(#app) {
    display: grid;
    min-height: 100dvh;
    padding-inline: 48px;
    grid-template-columns: minmax(0, 1fr);
    align-items: center;
  }
  #graphics { align-self: stretch; position: relative; }
}
.container {
  margin: auto;
  padding: 12px;
  width: v-bind("width + 'px'");
  box-sizing: border-box;
  display: grid;
  grid-template-columns: minmax(0, 2fr) 368px;
  gap: 16px;
  align-items: start;
}
.section {
  grid-column: 1;
  min-width: 0;
  box-sizing: border-box;
  padding: 0;
}
#graphics {
  grid-column: 2;
  grid-row: 1 / 4;
}
@media (max-width: 1040px) {
  .container {
    width: 100%;
    display: flex;
    flex-direction: column;
    align-items: stretch;
    padding: 12px;
  }
  #about { padding-right: 40px; }
}
</style>
