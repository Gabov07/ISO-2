<script>
  import Card from '$lib/components/Card.svelte';

  const posts = [
    { 
      slug: 'mi-primer-post', 
      title: 'Mi Primer Post', 
      excerpt: 'En cada uno hay una curiosidad'
    },
    { 
      slug: 'segundo-post', 
      title: 'Segundo Post', 
      excerpt: 'Una curiosidad'
    },
    { 
      slug: 'tercer-post', 
      title: 'Tercer Post', 
      excerpt: 'Otra curiosidad'
    }
  ];
</script>

<h1>Mi Blog</h1>
<p>Un blog de ejemplo para la evaluación.</p>

<div class="post-list">
  {#each posts as post}
    <Card 
      title={post.title} 
      excerpt={post.excerpt} 
      slug={post.slug}
    />
  {/each}
</div>

<style>
  .post-list {
    display: grid;
    gap: 1rem;
    margin-top: 2rem;
  }
</style>