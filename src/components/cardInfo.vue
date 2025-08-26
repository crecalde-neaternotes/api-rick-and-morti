<script setup>
import { defineProps } from 'vue';

const props = defineProps({
  character: {
    type: Object,
    required: true
  }
  
});

</script>

<template>
    <div class="card">
        <img :src="character.image" :alt="character.name" />
        <h2>{{ character.name }}</h2>
        <p>Status: {{ character.status }}</p>
        <p>Species: {{ character.species }}</p>
        <p>Gender: {{ character.gender }}</p>
    </div>
</template>