<script>
  import content from '../../content/page.json';
  import Page from '$lib/Page.svelte';
</script>

<svelte:head>
  <title>{content.title}</title>
  <meta name="description" content={content.description} />
</svelte:head>

<Page {content} />
