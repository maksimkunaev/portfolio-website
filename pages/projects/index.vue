<template>
  <div>
    <header class="hero">
      <h1>Projects</h1>
    </header>

    <section class="section">
      <div class="label">Projects</div>
      <div class="body">
        <div v-for="project in shown" :key="project.title" class="item project">
          <component :is="project.link ? 'a' : 'div'" :href="project.link || null" :target="target(project.link)" class="shot">
            <img :src="project.thumb" :alt="`Screenshot of ${project.title}`" width="800" height="500" loading="lazy" />
          </component>
          <div class="item">
            <div class="top">
              <h3>{{ project.title }}</h3>
              <span class="when">{{ project.date }}</span>
            </div>
            <p>{{ project.headline }}</p>
            <a v-if="project.link" :href="project.link" :target="target(project.link)" class="more">{{ project.linkLabel || linkLabel(project.link) }}</a>
            <details v-if="project.keyFeatures.length" class="fold">
              <summary>Details</summary>
              <p>{{ project.problemStatement }}</p>
              <ul>
                <li v-for="line in [...project.keyFeatures, ...(project.results || [])]" :key="line">{{ line }}</li>
              </ul>
              <p class="small">{{ project.technologies.join(" · ") }}</p>
            </details>
          </div>
        </div>
        <button v-if="!all" type="button" class="show-all" @click="all = true">Show all {{ showcase.length }} projects</button>
        <p class="small">My products live at <a :href="lab.link" target="_blank" class="inline">{{ lab.name }} ↗</a></p>
      </div>
    </section>
  </div>
</template>

<script setup>
import { lab, showcase, SHOWN } from "~/constants/cv";

useHead({ title: "Projects — Maksim Kunaev" });

const target = (link) => (link && !link.startsWith("/") ? "_blank" : null);
const linkLabel = (link) => (link.includes("github.com") ? "View on GitHub ↗" : "Open it ↗");

const all = ref(false);
const shown = computed(() => (all.value ? showcase : showcase.slice(0, SHOWN)));
</script>
