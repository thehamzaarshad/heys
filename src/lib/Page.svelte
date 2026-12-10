<script>
  export let content;
</script>

<main id="main" class="min-h-screen bg-theme-bg text-theme-text">
  <div class="page-wrap pb-6 pt-4 text-center">
    <h1 class="text-3xl font-bold text-theme-accent">{content.title}</h1>
    {#if content.description}<p class="mx-auto mt-3 max-w-xl text-theme-muted">{content.description}</p>{/if}
    {#each content.sections || [] as s, i (i)}
      <section class="card mx-auto mt-6 max-w-xl p-4 text-start">
        {#if s.heading}<h2 class="text-xl font-semibold">{s.heading}</h2>{/if}
        <p class="mt-2 whitespace-pre-line">{s.text}</p>
      </section>
    {/each}
  </div>
</main>
