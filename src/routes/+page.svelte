<script lang="ts">
  import type { Component } from "svelte";

  import PhArrowSquareOut from "virtual:icons/ph/arrow-square-out";
  import PhArrowsClockwise from "virtual:icons/ph/arrows-clockwise";
  import PhCube from "virtual:icons/ph/cube";
  import PhDownloadSimple from "virtual:icons/ph/download-simple";
  import PhFilmStrip from "virtual:icons/ph/film-strip";
  import PhGauge from "virtual:icons/ph/gauge";
  import PhHandPointing from "virtual:icons/ph/hand-pointing";
  import PhImage from "virtual:icons/ph/image";
  import PhSparkle from "virtual:icons/ph/sparkle";

  import { asset, resolve } from "$app/paths";

  const highlights: { icon: Component; title: string; text: string }[] = [
    {
      icon: PhCube,
      title: "A layout of your own",
      text: "Make models from shapes, or draw them on squared paper. Arrange them in 3D in front of a scan of your house, and wire them to controllers as a list, with no channel numbers to work out.",
    },
    {
      icon: PhFilmStrip,
      title: "A sequence editor",
      text: "Layers of effects on models, parts of models and groups, with transitions, audio, undo and a live 3D preview. Split a song into chapters that play as a playlist. It works on a phone too.",
    },
    {
      icon: PhSparkle,
      title: "27 effects",
      text: "From Twinkle and Chase to Fire, Fireworks and effects that follow the music, each running along the wire, across the view or through the space.",
    },
    {
      icon: PhImage,
      title: "Pictures and singing faces",
      text: "Put pictures, GIFs and videos on the lights, and make faces sing the words of a song.",
    },
    {
      icon: PhDownloadSimple,
      title: "Import from xLights",
      text: "Bring a show over once with `ledplayr-import`, which xLights uploads to as if it were FPP, and carry on with it in LEDPlayr.",
    },
    {
      icon: PhArrowsClockwise,
      title: "Sync between LEDPlayrs",
      text: "Build a show on a laptop and play it on a Raspberry Pi.",
    },
    {
      icon: PhHandPointing,
      title: "Buttons",
      text: "Buttons that speak a written-down protocol, over serial or HTTP, set up in the web interface.",
    },
    {
      icon: PhGauge,
      title: "Playlists, schedules and a Dashboard",
      text: "Play sequences and media in order, at the times you choose, and see what's playing, what's next and what needs attention.",
    },
  ];
</script>

<svelte:head>
  <title>LEDPlayr: Home</title>
</svelte:head>

<div class="container mx-auto px-4">
  <section class="py-10 text-center">
    <img class="m-auto w-80 max-w-full" src={asset("logo_full.png")} alt="LEDPlayr logo" />

    <h1 class="mt-6 text-4xl font-bold">A whole light show in one program</h1>
    <p class="mx-auto mt-4 max-w-2xl text-lg opacity-80">
      LEDPlayr has its own layout and its own sequence editor, so a show can be built, played
      and looked after without xLights or FPP. A show made in xLights can still be brought over,
      once, and carried on with in LEDPlayr.
    </p>

    <div class="mt-8 flex flex-wrap justify-center gap-3">
      <a class="btn btn-primary" href={resolve("/(centered)/getting_started")}>Get started</a>
      <a class="btn" href={resolve("/screenshots")}>Screenshots</a>
      <a
        class="btn btn-ghost"
        href="https://github.com/LEDPlayr/ledplayr/blob/main/release_notes.md"
        rel="external noopener"
        target="_blank">
        What's new in 1.2
        <PhArrowSquareOut class="opacity-60" aria-label="Opens in a new tab" />
      </a>
    </div>
  </section>

  <a href={resolve("/screenshots")} class="block">
    <picture>
      <source
        media="(max-width: 639px)"
        srcset={asset("screenshots/mobile/sequence-editor.png")} />
      <img
        class="border-base-content/20 m-auto w-full max-w-[375px] rounded-lg border shadow-xl sm:max-w-5xl"
        src={asset("screenshots/desktop/sequence-editor.png")}
        alt="The sequence editor, with a 3D preview of a house, a timeline of effects and audio" />
    </picture>
  </a>

  <section class="py-12">
    <h2 class="mb-6 text-center text-2xl font-bold">Highlights</h2>
    <ul class="grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
      {#each highlights as h (h.title)}
        <li class="card bg-base-200">
          <div class="card-body">
            <h3 class="card-title items-start text-lg">
              <h.icon class="text-primary mt-1 shrink-0" />
              {h.title}
            </h3>
            <p class="opacity-80">
              <!-- Text in `backticks` is code -->
              {#each h.text.split("`") as part, i (i)}
                {#if i % 2}<code class="whitespace-nowrap">{part}</code>{:else}{part}{/if}
              {/each}
            </p>
          </div>
        </li>
      {/each}
    </ul>
  </section>
</div>
