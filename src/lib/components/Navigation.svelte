<script lang="ts">
  import PhArrowSquareOut from "virtual:icons/ph/arrow-square-out";

  import { resolve } from "$app/paths";

  interface Props {
    class: string;
  }
  let { class: cls }: Props = $props();

  const external = [
    { title: "Docs", href: "https://github.com/LEDPlayr/ledplayr/blob/main/docs/README.md" },
    {
      title: "Release Notes",
      href: "https://github.com/LEDPlayr/ledplayr/blob/main/release_notes.md",
    },
  ];
</script>

<ul class={cls}>
  <li><a href={resolve("/")}>Home</a></li>
  <li><a href={resolve("/(centered)/about")}>About</a></li>
  <li><a href={resolve("/(centered)/getting_started")}>Getting Started</a></li>
  <li><a href={resolve("/(centered)/roadmap")}>Roadmap</a></li>
  <li><a href={resolve("/(centered)/developers")}>Developers</a></li>
  <li><a href={resolve("/screenshots")}>Screenshots</a></li>
  {#each external as link (link.href)}
    <li>
      <a href={link.href} rel="external noopener" target="_blank">
        {link.title}
        <PhArrowSquareOut class="opacity-60" aria-label="Opens in a new tab" />
      </a>
    </li>
  {/each}
</ul>
