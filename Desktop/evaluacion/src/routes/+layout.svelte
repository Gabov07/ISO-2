<script>
  import NavLink from '$lib/components/NavLink.svelte';
</script>

<nav>
  <NavLink href="/">Blog</NavLink>
  <NavLink href="/acerca-de">Acerca de</NavLink>
  <NavLink href="/posts/mi-primer-post">Post de Ejemplo</NavLink>
</nav>

<main>
  <slot />
</main>

<footer>
  <p>© 2025 Mi Blog</p>
</footer>

<style>
  nav {
    display: flex;
    gap: 1.5rem;
    padding: 1.5rem;
    background: #f8f9fa;
    border-bottom: 1px solid #eaeaea;
    justify-content: center;
  }
  main {
    max-width: 800px;
    margin: 0 auto;
    padding: 2rem;
  }
  footer {
    text-align: center;
    padding: 2rem;
    margin-top: 3rem;
    border-top: 1px solid #eaeaea;
    color: #666;
  }
</style>