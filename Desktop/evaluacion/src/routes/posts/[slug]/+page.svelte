<script lang="ts">

  import { page } from '$app/stores';
  import Button from '$lib/components/Button.svelte';

  interface Post {
    title: string;
    content: string;
  }


  const allPosts: Record<string, Post> = {
    'mi-primer-post': {
      title: 'Mi Primer Post',
      content: 'El animal nacional de Escocia es el unicornio.'
    },
    'segundo-post': {
      title: 'Segundo post',
      content: 'La miel nunca se echa a perder.'
    },
    'tercer-post': {
      title: 'Tercer post',
      content: 'La Torre Eiffel "crece" en verano. Cuando hace calor, el hierro de la torre se expande térmicamente, haciendo que la estructura pueda llegar a ser hasta 15 centímetros más alta que en invierno.'
    }
  };

  const slug = $page.params.slug;

  const post = allPosts[slug];
</script>

{#if post}
  <h1>{post.title}</h1>
  <div class="content">
    <p>{post.content}</p>
  </div>
{:else}
  <h1>Post no encontrado</h1>
  <p>No se pudo encontrar un post con la URL "/posts/{slug}".</p>
{/if}

<hr />
<a href="/">
  <Button type="secondary">
    Volver al Blog
  </Button>
</a>

<style>
  .content {
    line-height: 1.6;
  }
  hr {
    margin: 2rem 0;
  }
</style>