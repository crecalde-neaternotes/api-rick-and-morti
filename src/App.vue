<script setup>
import cardInfo from './components/cardInfo.vue';

/* consumir api */
import { ref, onMounted } from 'vue';

const character = ref(null);

onMounted(async () => {
  const response = await fetch('https://rickandmortyapi.com/api/character/1');
  character.value = await response.json();
  console.log(character.value);
});

</script>

<template>
  <h1>Api Rick and Morti</h1>
  <BR></BR>
  <!-- solicitud -->
   <cardInfo 
    :character="character"
   />
</template>

