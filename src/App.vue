<script setup lang="ts">
import {
  projects1,
  projects2,
  projects3,
  projects4,
  projects5,
  projects6,
  projects7,
} from "./data/project.ts";
import { ref } from "vue";

// const title =
</script>

<template>
  <v-row no-gutters>
    <v-col class="text-left py-4" cols="12">
      <h2>Web-Focused React Mini Projects</h2></v-col
    >
    <v-col
      v-for="(name, index) in projects1"
      :key="index"
      :cols="3"
      class="text-left"
    >
      <v-row no-gutters>
        <v-col cols="1">
          <span> {{ index + 1 }} </span><span>.</span>
        </v-col>
        <v-col cols="11">
          <span> {{ name }}</span>
        </v-col>
      </v-row>
    </v-col>
    <v-col cols="12"></v-col>

    <v-col class="text-left py-4" cols="12">
      <h2>Intermediate React Projects</h2></v-col
    >
    <v-col
      v-for="(name, index) in projects2"
      :key="index"
      :cols="3"
      class="text-left"
    >
      <v-row no-gutters>
        <v-col cols="1">
          <span> {{ index + 1 }} </span><span>.</span>
        </v-col>
        <v-col cols="11">
          <span> {{ name }}</span>
        </v-col>
      </v-row>
    </v-col>
    <v-col cols="12"></v-col>

    <v-col class="text-left py-4" cols="12">
      <h2>Unreal Engine Mini Projects (Games/3D)</h2></v-col
    >
    <v-col
      v-for="(name, index) in projects3"
      :key="index"
      :cols="3"
      class="text-left"
    >
      <v-row no-gutters>
        <v-col cols="1">
          <span> {{ index + 1 }} </span><span>.</span>
        </v-col>
        <v-col cols="11">
          <span> {{ name }}</span>
        </v-col>
      </v-row>
    </v-col>
    <v-col cols="12"></v-col>

    <v-col class="text-left py-4" cols="12">
      <h2>React + Unreal Engine Hybrid Ideas</h2></v-col
    >
    <v-col
      v-for="(name, index) in projects4"
      :key="index"
      :cols="3"
      class="text-left"
    >
      <v-row no-gutters>
        <v-col cols="1">
          <span> {{ index + 1 }} </span><span>.</span>
        </v-col>
        <v-col cols="11">
          <span> {{ name }}</span>
        </v-col>
      </v-row>
    </v-col>
    <v-col cols="12"></v-col>

    <v-col class="text-left py-4" cols="12">
      <h2>Creative & Experimental Mini Projects</h2></v-col
    >
    <v-col
      v-for="(name, index) in projects5"
      :key="index"
      :cols="3"
      class="text-left"
    >
      <v-row no-gutters>
        <v-col cols="1">
          <span> {{ index + 1 }} </span><span>.</span>
        </v-col>
        <v-col cols="11">
          <span> {{ name }}</span>
        </v-col>
      </v-row>
    </v-col>
    <v-col cols="12"></v-col>

    <v-col class="text-left py-4" cols="12">
      <h2>Portfolio & Showcase-Oriented Projects</h2></v-col
    >
    <v-col
      v-for="(name, index) in projects6"
      :key="index"
      :cols="3"
      class="text-left"
    >
      <v-row no-gutters>
        <v-col cols="1">
          <span> {{ index + 1 }} </span><span>.</span>
        </v-col>
        <v-col cols="11">
          <span> {{ name }}</span>
        </v-col>
      </v-row>
    </v-col>
    <v-col cols="12"></v-col>

    <v-col class="text-left py-4" cols="12">
      <h2>Fun & Quick Challenges</h2></v-col
    >
    <v-col
      v-for="(name, index) in projects7"
      :key="index"
      :cols="3"
      class="text-left"
    >
      <v-row no-gutters>
        <v-col cols="1">
          <span> {{ index + 1 }} </span><span>.</span>
        </v-col>
        <v-col cols="11">
          <span> {{ name }}</span>
        </v-col>
      </v-row>
    </v-col>
    <v-col cols="12"></v-col>
  </v-row>
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
