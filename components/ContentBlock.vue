<script setup>
import Hero from './blocks/Hero.vue';

const props = defineProps({
  block: { type: Object, required: true }
});

// Add more mappings as you create more components
const componentMap = {
  heroBanner: Hero
};

const contentTypeId = props.block.sys.contentType.sys.id;
const currentComponent = componentMap[contentTypeId];
</script>

<template>
  <component 
    v-if="currentComponent"
    :is="currentComponent" 
    :fields="block.fields" 
  />
  <div v-else style="padding: 10px; border: 1px dashed red;">
    Unknown Component: {{ contentTypeId }}
  </div>
</template>