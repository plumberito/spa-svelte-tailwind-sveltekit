<script lang="ts">
  import '../app.css'
  let { children } = $props()
</script>

<svelte:head>
  <title>PLUMBERITO</title>
</svelte:head>

<main class="min-h-screen">
  {@render children()}
</main>
