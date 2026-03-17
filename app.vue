<script setup>
import { useContentful } from './composables/useContentful';
import ContentBlock from './components/ContentBlock.vue';

const { client } = useContentful();
const entries = ref([]);
const loading = ref(true);
const error = ref(null);

// This fetches all entries of a specific Content Type (e.g., 'page')
// Update 'page' to match your Contentful Content Type ID
const fetchPageData = async () => {
  try {
    const response = await client.getEntries({
      content_type: 'page', 
      include: 2 // Includes linked references
    });
    
    // Assuming you want the first entry of the 'page' type
    if (response.items.length > 0) {
      entries.value = response.items[0].fields.modularBlocks || [];
    }
  } catch (err) {
    console.error('Error fetching from Contentful:', err);
    error.value = "Failed to load content. Check your .env and Content Type ID.";
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  fetchPageData();
});
</script>

<template>
  <div style="font-family: sans-serif; max-width: 1200px; margin: 0 auto; padding: 20px;">
    <header>
      <h1>Nuxt + Contentful Boilerplate</h1>
      <hr />
    </header>

    <main v-if="!loading && !error">
      <ContentBlock 
        v-for="block in entries" 
        :key="block.sys.id" 
        :block="block" 
      />
    </main>

    <div v-else-if="loading">Loading content...</div>
    <div v-else-if="error" style="color: red;">{{ error }}</div>
  </div>
</template>

<style scoped>
.hero {
  /* Add any global hero styles here */
  margin-bottom: 2rem;
}
</style>