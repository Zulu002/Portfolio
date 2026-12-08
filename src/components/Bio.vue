<script setup>
defineProps({ locale: String });
</script>

<template>
  <section class="bio">
    <div class="snow" aria-hidden="true">
      <span v-for="n in 28" :key="n" :style="{
        left: (n * 37 % 99) + '%',
        fontSize: (10 + n * 7 % 11) + 'px',
        animationDuration: (9 + n * 5 % 12) + 's',
        animationDelay: -(n * 3.71) + 's'
      }">+</span>
    </div>
    <h2>{{ locale === "ru" ? "Обо мне" : "About me" }}</h2>
    <template v-if="locale === 'ru'">
      <p>С детства увлекаюсь компьютерами и играми. Позже заинтересовался дизайном и начал делать свои первые проекты.</p>
      <p>Окончил РКСИ по специальности «Программирование», сейчас учусь в университете. Продолжаю изучать дизайн и разработку. Хочу создать свою игру.</p>
    </template>
    <template v-else>
      <p>I’ve been into computers and games since childhood. Later, I got interested in design and started working on my own projects.</p>
      <p>I graduated from RKSI with a qualification in programming and now study at university. I’m learning more about design and development, with the goal of creating my own game.</p>
    </template>
  </section>
</template>

<style scoped>
section.bio {
  position: relative;
  isolation: isolate;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 16px;
  padding: clamp(24px, 3vw, 40px);
  border-radius: 5px;
  background: #000;
  color: rgba(255, 255, 255, 0.82);
  font: 20px/1.4 OpenSansBold, sans-serif;
}
h2, p { margin: 0; }
h2 { color: #ffffff; font: 36px/1.1 OpenSansBold, sans-serif; }
@media (max-width: 760px) {
  section.bio { font-size: 17px; }
  h2 { font-size: 28px; }
}
.snow {
  position: absolute;
  inset: 0;
  overflow: hidden;
  border-radius: inherit;
  pointer-events: none;
  z-index: -1;
}
.snow span {
  position: absolute;
  color: var(--accent);
  opacity: .24;
  line-height: 1;
  animation: snowfall linear infinite;
}
@keyframes snowfall {
  from { top: -24px; transform: translateX(-6px); }
  50% { transform: translateX(8px); }
  to { top: 100%; transform: translateX(-6px); }
}
@media (prefers-reduced-motion: reduce) {
  .snow { display: none; }
}
</style>
