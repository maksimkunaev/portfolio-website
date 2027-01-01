<template>
  <div>
    <header class="hero">
      <h1>{{ headline }} <em>{{ headlineAccent }}</em></h1>
      <p class="muted">{{ aboutFirst }}</p>
      <p class="muted">{{ lab.text }} <a :href="lab.link" target="_blank" class="inline">{{ lab.name }} ↗</a></p>
      <p class="small">{{ bio.location }} · <a :href="bio.contacts[0].link">{{ bio.contacts[0].label }}</a></p>
    </header>

    <section class="section">
      <div class="label">Experience</div>
      <div class="body">
        <div class="rows">
          <NuxtLink v-for="job in companies" :key="job.label + job.startDate" to="/experience/" class="row">
            <span class="title">{{ job.position }} · {{ job.label }}</span>
            <span class="when">{{ job.startDate }} – {{ job.endDate }}</span>
          </NuxtLink>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="label">Projects</div>
      <div class="body">
        <div class="rows">
          <NuxtLink v-for="project in shown" :key="project.title" :to="project.link === '/research/' ? '/research/' : '/projects/'" class="row with-thumb">
            <img :src="project.thumb" alt="" width="160" height="100" loading="lazy" />
            <span class="text">
              <span class="title">{{ project.title }}</span>
              <span class="small">{{ project.headline }}</span>
            </span>
            <span class="when">{{ project.date }}</span>
          </NuxtLink>
        </div>
        <button v-if="!all" type="button" class="show-all" @click="all = true">Show all {{ showcase.length }} projects</button>
      </div>
    </section>

    <section class="section">
      <div class="label">Writing</div>
      <div class="body">
        <div class="rows">
          <NuxtLink to="/writing/" class="row">
            <span class="title">{{ writing.title }}</span>
            <span class="when">article · {{ writing.status.toLowerCase() }}</span>
          </NuxtLink>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="label">Contact</div>
      <div class="body">
        <div class="links">
          <a v-for="contact in bio.contacts" :key="contact.link" :href="contact.link">{{ contact.label }}</a>
          <a v-for="social in bio.socials" :key="social.link" :href="social.link" target="_blank">{{ social.label }} ↗</a>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { bio, lab, linkedin, companies, showcase, SHOWN, writing } from "~/constants/cv";

const all = ref(false);
const shown = computed(() => (all.value ? showcase : showcase.slice(0, SHOWN)));

// The headline is bio.occupation; its last words carry the accent.
const headlineAccent = "end-to-end";
const headline = bio.occupation.replace(headlineAccent, "").trim();
const aboutFirst = linkedin.about.split("\n\n")[0];
</script>
