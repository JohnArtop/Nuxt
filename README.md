# Nuxt 3 + Contentful Headless Boilerplate

A minimal, high-performance starter template demonstrating a clean integration between Nuxt 3 and Contentful. Designed for developers who need a plug-and-play foundation with a scalable architectural pattern.

## Features
* Nuxt 3 & Vue 3: Leveraging the Composition API and useRuntimeConfig for secure environment handling.
* Component Mapper Pattern: Automatically maps Contentful Content Type IDs to Vue components, allowing for a dynamic, block-based page builder experience.
* Lightweight Client: A custom composable (useContentful) to initialize the Delivery SDK efficiently.

## Quick Start
1. Clone the repo & Install:
   npm install

2. Configure Environment:
   Rename .env.example to .env and provide your credentials:
   NUXT_PUBLIC_CONTENTFUL_SPACE_ID=your_id
   NUXT_PUBLIC_CONTENTFUL_ACCESS_TOKEN=your_token

3. Run Locally:
   npm run dev

## Architecture
This project uses a Dynamic Component Resolver. Instead of hardcoding page layouts, the ContentBlock.vue component acts as a gateway that renders the correct UI based on the CMS payload.