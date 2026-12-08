<script setup>
import Contacts from "./Contacts.vue";
import { computed } from "vue";

const props = defineProps({
  locale: {
    type: String,
    default: "en",
  },
});

const content = {
  en: {
    name: "Zulumkhanov",
    surname: "Gadzhi",
    alias: "(ignidra)",
  },
  ru: {
    name: "Зулумханов",
    surname: "Гаджи",
    alias: "(ignidra)",
  },
};

const text = computed(() => content[props.locale] ?? content.en);
</script>

<template>
  <section class="about" id="about">
    <div class="about-row">
      <img class="about-logo" src="../assets/storage/ZulG.png" alt="" />
      <div class="about-panel">
      <div class="about-copy">
        <h1 class="about-title">
          <span class="full-name">{{ text.name }} {{ text.surname }}</span><span class="about-alias">{{ text.alias }}</span>
        </h1>
        <Contacts :locale="locale" />
      </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about {
  width: 100%;
  padding: 16px 10px 10px;
  box-sizing: border-box;
}

.about-row {
  display: grid;
  width: 100%;
  min-width: 0;
  container-type: inline-size;
  grid-template-columns: min(34%, 238px) minmax(0, 1fr);
  gap: 12px;
  margin: 0 auto;
}

.about-panel {
  container-type: inline-size;
  overflow: hidden;
  display: flex;
  align-items: flex-end;
  width: 100%;
  margin: 0 auto;
  padding: 24px 31px;
  background: #000000;
  border-radius: 5px;
  box-sizing: border-box;
}

.about-logo {
  display: block;
  align-self: stretch;
  height: 100%;
  min-height: 0;
  width: 100%;
  object-fit: contain;
  aspect-ratio: 1;
  border-radius: 5px;
  background: white;
}

.about-copy {
  width: 100%;
  min-width: 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.full-name { white-space: nowrap; }

.about-title {
  margin: 0;
  font-family: "Hammersmith One", "OpenSansBold", sans-serif;
  font-size: min(7.7cqw, 72px);
  font-weight: 400;
  line-height: 0.88;
  letter-spacing: 0;
  color: #ffffff;
}

.about-alias {
  display: inline-block;
  margin-left: 7px;
  font-size: 0.5em;
  line-height: 1;
  color: var(--accent);
  vertical-align: baseline;
}

@media (max-width: 620px) {
  .about-row {
    grid-template-columns: 24% minmax(0, 1fr);
    gap: 14px 10px;
    align-items: center;
    background: #000;
    border-radius: 5px;
    padding: 14px;
    box-sizing: border-box;
  }
  .about-panel, .about-copy { display: contents; }
  .about-logo { height: auto; align-self: center; background: #000; }
  .about-title {
    padding-right: 32px;
    font-size: min(34px, calc(6.9cqw - 4px));
    line-height: 1;
  }
  .about-alias { display: block; margin: 5px 0 0; font-size: 0.75em; }
}
</style>
