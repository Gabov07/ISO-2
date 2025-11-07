<script>
  export let title;
  export let excerpt;
  export let slug;

  const postUrl = `/posts/${slug}`;
</script>

<div class="card">
  <h3>{title}</h3>
  <p>{excerpt}</p>
  <a href={postUrl} class="read-more">
    Leer más
  </a>
</div>

<style>
  .card {
    border: 1px solid #eaeaea;
    border-radius: 8px;
    padding: 1.5rem;
    background: white;
    box-shadow: 0 4px 12px rgba(0,0,0,0.05);
    transition: transform 0.2s;
  }
  .card:hover {
    transform: translateY(-4px);
  }
  h3 {
    margin-top: 0;
    color: #33ff00; 
  }
  .read-more {
    text-decoration: none;
    font-weight: bold;
    color: #0070f3; 
  }
</style>