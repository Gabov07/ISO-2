<script>
  import { page } from '$app/stores';
  export let href;
  $: isActive = $page.url.pathname === href;
</script>

<a
  href={href}
  class:active={isActive}
  aria-current={isActive ? 'page' : undefined}
>
  <slot />
</a>

<style>
  a {
    text-decoration: none;
    color: #333;
    font-weight: 500;
    padding: 0.5rem 0;
    position: relative;
    transition: color 0.3s;
  }
  a:hover {
    color: #0070f3;
  }
  a.active {
    color: #0070f3;
  }
  a.active::after {
    content: '';
    position: absolute;
    bottom: -1px;
    left: 0;
    right: 0;
    height: 3px;
    background: #0070f3;
    border-radius: 3px;
  }
</style>