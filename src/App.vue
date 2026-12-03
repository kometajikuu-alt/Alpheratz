<script setup lang="ts">
import Post from './components/Post.vue'
import { ref, onMounted } from 'vue'

interface PostItem {
  id: number
  title: string
  url: string
}

const posts = ref<PostItem[]>([])

onMounted(async () => {
  const res = await fetch('https://jsonplaceholder.typicode.com/photos')
  posts.value = await res.json()
})
</script>

<template>
  <div v-for="post in posts" :key="post.id">
    <Post :title="post.title" :image="post.url" />
  </div>
</template>
