<template>
  <div class="item">
    <div class="top">
      <h3>{{ job.position }}</h3>
      <span class="when">{{ job.startDate }} – {{ job.endDate }}</span>
    </div>
    <div class="where">{{ job.label }} · {{ job.location }}</div>
    <p v-if="job.summary">{{ job.summary }}</p>
    <p v-if="stack" class="small">{{ stack }}</p>
    <details class="fold">
      <summary>What I did</summary>
      <ul>
        <li v-for="(line, index) in lines" :key="index">{{ line }}</li>
      </ul>
    </details>
  </div>
</template>

<script>
export default {
  name: "Job",
  props: {
    job: { type: Object, required: true },
  },
  computed: {
    // the "Tech stack: ..." line stays visible, the rest opens on click
    stack() {
      return this.job.responsibilities.find((line) => line.startsWith("Tech stack: "))?.replace("Tech stack: ", "");
    },
    lines() {
      return this.job.responsibilities.filter((line) => !line.startsWith("Tech stack: "));
    },
  },
};
</script>
