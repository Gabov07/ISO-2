<script>
  import { createEventDispatcher } from 'svelte';

  export let text = "Botón";
  export let type = "primary";
  export let disabled = false;

  const dispatch = createEventDispatcher();

  function handleClick() {
    if (!disabled) {
      dispatch('buttonclick');
    }
  }
</script>

<button
  class={type}
  on:click={handleClick}
  disabled={disabled}
  aria-disabled={disabled}
>
  <slot>{text}</slot>
</button>

<style>
  button {
    padding: 0.8rem 1.8rem;
    border: none;
    border-radius: 8px;
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
  }
  button:disabled {
    cursor: not-allowed;
    opacity: 0.7;
  }
  .primary {
    background: #00f320;
    color: white;
  }
  .primary:hover:not(:disabled) {
    background: #00d936;
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(0, 112, 243, 0.3);
  }
  .secondary {
    background: #f0f0f0;
    color: #333;
    border: 1px solid #ddd;
  }
  .secondary:hover:not(:disabled) {
    background: #e0e0e0;
    transform: translateY(-2px);
  }
</style>