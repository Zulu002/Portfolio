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
      <div class="about-panel">
      <div class="about-copy">
        <h1 class="about-title">
          {{ text.name }}<br />{{ text.surname }}<span class="about-alias">{{ text.alias }}</span>
        </h1>
        <Contacts :locale="locale" />
      </div>
      </div>
      <img class="about-logo" src="../assets/storage/ZulG.png" alt="" />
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
  grid-template-columns: minmax(0, 1fr) min(34%, 238px);
  gap: 12px;
  margin: 0 auto;
}

.about-panel {
  overflow: hidden;
  display: flex;
  align-items: center;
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

.about-title {
  margin: 0;
  font-family: "Hammersmith One", "OpenSansBold", sans-serif;
  font-size: clamp(32px, 5cqw, 58px);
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
    grid-template-columns: minmax(0, 1fr) 160px;
  }

  .about-panel {
    padding: 12px;
    container-type: inline-size;
  }

  .about-title {
    font-size: min(32px, 14cqw);
  }

}

@media (max-width: 520px) {
  .about {
    padding: 12px 16px 8px;
  }

  .about-row {
    grid-template-columns: minmax(0, 1fr) 30%;
    gap: 8px;
  }

  .about-alias {
    display: block;
    margin: 8px 0 0;
  }

  .about-panel {
    padding-block: 6px;
  }

}
</style>
