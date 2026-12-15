<script lang="ts">
  import type { AssetPath } from "$app/types";

  import { asset } from "$app/paths";

  type Device = "desktop" | "mobile";

  interface Shot {
    file: string;
    title: string;
    caption: string;
  }

  // Grouped and ordered as in the app's sidebar
  const groups: { name: string; shots: Shot[] }[] = [
    {
      name: "Show",
      shots: [
        {
          file: "dashboard",
          title: "Dashboard",
          caption: "What's playing, what's next and anything that needs attention",
        },
        { file: "sequences", title: "Sequences", caption: "Every sequence, ready to play" },
        { file: "playlists", title: "Playlists", caption: "Sequences and media in order" },
        { file: "schedules", title: "Schedules", caption: "When each playlist runs" },
      ],
    },
    {
      name: "Create",
      shots: [
        { file: "editor", title: "Sequence Editor", caption: "Your projects" },
        {
          file: "sequence-editor",
          title: "Editing a Sequence",
          caption: "Effects on a timeline, with audio and a 3D preview",
        },
        { file: "pictures", title: "Pictures", caption: "Images to use in effects" },
        { file: "audio", title: "Audio", caption: "Songs for the audio lane" },
      ],
    },
    {
      name: "House",
      shots: [
        {
          file: "layout",
          title: "Layout & Groups",
          caption: "The house in 3D, with every model in place",
        },
        { file: "submodels", title: "Submodels", caption: "Picking lights out of a model" },
        { file: "controllers", title: "Controllers", caption: "Where the lights are wired" },
        { file: "test-lights", title: "Test Lights", caption: "Check every light works" },
      ],
    },
    {
      name: "System",
      shots: [
        { file: "buttons", title: "Buttons", caption: "Physical buttons that trigger actions" },
        {
          file: "settings",
          title: "Settings",
          caption: "The system, clock, Bluetooth and audio output",
        },
        { file: "sync", title: "Sync", caption: "Keep several LEDPlayrs in step" },
        { file: "logs", title: "Logs", caption: "What LEDPlayr has been doing" },
        { file: "release-notes", title: "Release Notes", caption: "What's new" },
      ],
    },
  ];

  const all = groups.flatMap((g) => g.shots);

  let device: Device = $state("desktop");
  let modal: HTMLDialogElement;
  let curr = $state(0);

  const src = (shot: Shot): string =>
    asset(`screenshots/${device}/${shot.file}.png` as AssetPath);

  const next = () => {
    curr = (curr + 1) % all.length;
  };

  const prev = () => {
    curr = (curr - 1 + all.length) % all.length;
  };

  const show = (shot: Shot) => {
    curr = all.indexOf(shot);
    modal.showModal();
  };

  const onkeydown = (e: KeyboardEvent) => {
    if (!modal.open) return;
    if (e.key === "ArrowRight") next();
    if (e.key === "ArrowLeft") prev();
  };
</script>

<svelte:head>
  <title>LEDPlayr: Screenshots</title>
</svelte:head>

<svelte:window {onkeydown} />

<dialog bind:this={modal} class="modal">
  <div
    class="modal-box flex max-h-[calc(100vh-2rem)] max-w-[min(100vw-2rem,120rem)] flex-col p-0">
    <div class="flex items-center gap-2 p-3">
      <button onclick={prev} class="btn btn-circle btn-sm" aria-label="Previous">❮</button>
      <div class="flex-grow text-center">
        <h2 class="font-bold">{all[curr]!.title}</h2>
        <p class="text-sm opacity-70">{all[curr]!.caption}</p>
      </div>
      <button onclick={next} class="btn btn-circle btn-sm" aria-label="Next">❯</button>
      <form method="dialog">
        <button class="btn btn-circle btn-ghost btn-sm" aria-label="Close">✕</button>
      </form>
    </div>

    <div class="overflow-y-auto">
      <img
        class="m-auto {device === 'desktop' ? 'w-full' : 'w-[375px] max-w-full'}"
        src={src(all[curr]!)}
        alt="{all[curr]!.title} on {device}" />
    </div>
  </div>

  <form method="dialog" class="modal-backdrop">
    <button>Close popup</button>
  </form>
</dialog>

<div class="container mx-auto p-4">
  <div class="mb-6 flex justify-center">
    <div role="tablist" class="tabs tabs-box">
      <button
        role="tab"
        class="tab"
        class:tab-active={device === "desktop"}
        aria-selected={device === "desktop"}
        onclick={() => (device = "desktop")}>
        Desktop
      </button>
      <button
        role="tab"
        class="tab"
        class:tab-active={device === "mobile"}
        aria-selected={device === "mobile"}
        onclick={() => (device = "mobile")}>
        Mobile
      </button>
    </div>
  </div>

  {#each groups as group (group.name)}
    <section class="mb-10">
      <h2 class="mb-4 text-2xl font-bold">{group.name}</h2>
      <ul
        class="grid gap-4 {device === 'desktop'
          ? 'grid-cols-1 sm:grid-cols-2 xl:grid-cols-3'
          : 'grid-cols-2 sm:grid-cols-3 md:grid-cols-4 xl:grid-cols-6'}">
        {#each group.shots as shot (shot.file)}
          <li>
            <button class="block h-full w-full text-left" onclick={() => show(shot)}>
              <figure
                class="border-base-content/20 hover:border-primary h-full overflow-hidden rounded-lg border transition-colors">
                <img
                  class="w-full object-cover object-top {device === 'desktop'
                    ? 'aspect-[1800/1106]'
                    : 'aspect-[375/800]'}"
                  loading="lazy"
                  src={src(shot)}
                  alt="{shot.title} on {device}" />
                <figcaption class="border-base-content/20 border-t p-2">
                  <div class="font-semibold">{shot.title}</div>
                  <div class="text-sm opacity-70">{shot.caption}</div>
                </figcaption>
              </figure>
            </button>
          </li>
        {/each}
      </ul>
    </section>
  {/each}
</div>
