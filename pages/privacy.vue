<template>
  <div>
    <header class="hero">
      <p class="small">Version 2027-01-01</p>
      <h1>Privacy</h1>
      <p class="muted">This site has no forms, no accounts, no ads and sets no cookies.</p>
    </header>

    <section v-for="part in parts" :key="part.label" class="section">
      <div class="label">{{ part.label }}</div>
      <div class="body"><p>{{ part.text }}</p></div>
    </section>

    <section class="section">
      <div class="label">Who is responsible</div>
      <div class="body">
        <p>
          The owner named in the
          <a href="https://explain.nthlabs.org/legal.html" target="_blank" class="inline">Legal notice</a>.
          You can ask for a copy or deletion of your data at
          <a :href="contacts[0].link" class="inline">{{ contacts[0].label }}</a>, and complain to the Spanish data
          protection authority, <a href="https://www.aepd.es" target="_blank" class="inline">AEPD</a>.
        </p>
      </div>
    </section>
  </div>
</template>

<script setup>
import { contacts } from "~/constants/cv";

useHead({ title: "Privacy — Maksim Kunaev" });

const parts = [
  {
    label: "Visit statistics",
    text: "Cloudflare Web Analytics counts visits: the page, the site you came from, the country, the browser and how fast the page loaded. It uses no cookies and does not follow you to other sites. I use it to see which pages are read.",
  },
  {
    label: "Hosting",
    text: "The site is hosted on GitHub Pages. Like any host, GitHub sees your network address when a page loads. The 3D demo on the Research page loads one code library from jsDelivr, which sees the address too. GitHub and Cloudflare are companies in the USA.",
  },
  {
    label: "If you write to me",
    text: "I use your email only to answer you.",
  },
];
</script>
