<script lang="ts">
  import { resolve } from "$app/paths";

  interface Props {
    class: string;
  }
  let { class: cls }: Props = $props();
</script>

<ul class={cls}>
  <li><a href={resolve("/")}>Home</a></li>
  <li><a href={resolve("/(centered)/about")}>About</a></li>
  <li><a href={resolve("/(centered)/getting_started")}>Getting Started</a></li>
  <li><a href={resolve("/(centered)/roadmap")}>Roadmap</a></li>
  <li><a href={resolve("/(centered)/developers")}>Developers</a></li>
  <li><a href={resolve("/screenshots")}>Screenshots</a></li>
</ul>
