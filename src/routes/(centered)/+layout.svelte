<script lang="ts">
  const { children } = $props();
</script>

<div class="prose prose-stone dark:prose-invert m-auto my-4 p-4 lg:max-w-4xl">
  {@render children()}
</div>
