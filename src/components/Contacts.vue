<script setup>
defineProps({ locale: String });
const links = [
  { label: "Telegram", href: "https://t.me/Ignidra", external: true },
  { label: "Email", href: "mailto:ignidra0@gmail.com?subject=Portfolio" },
  { label: "GitHub", href: "https://github.com/Zulu002", external: true },
  { label: "Pinterest", href: "https://pin.it/2EtxOo6aR", external: true },
];
</script>

<template>
  <nav class="contact-links" :aria-label="locale === 'ru' ? 'Контакты' : 'Contact links'">
    <a v-for="link in links" :key="link.label" class="contact-link"
       :href="link.href" :target="link.external ? '_blank' : undefined"
       :rel="link.external ? 'noopener noreferrer' : undefined">
      {{ link.label }}
    </a>
  </nav>
</template>

<style scoped>
.contact-links {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 16px;
  font-family: OpenSansBold, sans-serif;
}
.contact-link {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 36px;
  padding: 0 12px;
  border-radius: 5px;
  background: var(--accent);
  color: #060606;
  font-size: 15px;
  line-height: 1;
  text-decoration: underline;
  text-decoration-color: transparent;
  text-decoration-thickness: 2px;
  text-underline-offset: 4px;
  transition: background-color var(--motion-duration) var(--motion-ease),
    text-decoration-color var(--motion-duration) var(--motion-ease),
    transform var(--motion-duration) var(--motion-ease);
}

.contact-link:hover,
.contact-link:focus-visible {
  text-decoration-color: currentColor;
  transform: translateY(-1px);
}

@media (max-width: 620px) {

  .contact-links {
    grid-column: 1 / -1;
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 5px;
    margin: 0;
  }
  .contact-link { padding: 0 2px; font-size: clamp(11px, 3.2vw, 14px); min-height: 40px; }
}
</style>
