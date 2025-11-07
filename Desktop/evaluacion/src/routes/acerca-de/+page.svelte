<script>
  // Importamos el componente Button
  import Button from '$lib/components/Button.svelte';

  function handleSaludo() {
    alert('Te manda un saludo el alumno :D');
  }
</script>

<h1>Acerca de</h1>
<p>Esta es la página de contenido estático</p>

<p>
  Curiosidad: Los pulpos tienen tres corazones. Dos de ellos bombean sangre a las branquias, 
  mientras que el tercero bombea sangre al resto del cuerpo.
</p>

<Button type="primary" on:buttonclick={handleSaludo}>
  Saludar
</Button>

<Button type="secondary" disabled>
  Opción no disponible
</Button>