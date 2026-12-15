<script lang="ts">
  import { resolve } from "$app/paths";

  const docs = "https://github.com/LEDPlayr/ledplayr/blob/main/docs";
</script>

<svelte:head>
  <title>LEDPlayr: About</title>
</svelte:head>

<h1>About LEDPlayr</h1>

<p>
  LEDPlayr plays light shows. It keeps the layout of your lights, makes sequences for them, and
  plays those sequences to your controllers on a schedule. It runs on anything from a Raspberry
  Pi to a laptop, and everything is done from its web interface, on a computer or a phone.
</p>

<p>
  Since 1.0 it's a whole show in one program: a show can be built, played and looked after
  without xLights or FPP. See the
  <a href="https://github.com/LEDPlayr/ledplayr/blob/main/release_notes.md">release notes</a>
  for everything that's new, and <a href={resolve("/screenshots")}>the screenshots</a> to see it.
</p>

<h2>The layout</h2>

<ul>
  <li>
    Make models from six shapes: paths, arcs, round shapes such as trees, grids for matrices,
    icicles, and drawings on squared paper.
  </li>
  <li>
    Place them in 3D, in metres, in front of one or more meshes, such as a scan of your house.
  </li>
  <li>Pick submodels in 3D, by light or by strand, and make groups of models and submodels.</li>
  <li>
    Wire controllers with a list of models, in order. Moving a model or changing the order never
    changes a sequence.
  </li>
  <li>Test every model, submodel or group with solid, chase and pattern tests.</li>
</ul>

<h2>The sequence editor</h2>

<ul>
  <li>
    Layers of effects on everything, a model, a submodel or a group, with blend modes and
    opacity.
  </li>
  <li>
    27 effects, in Basic, Movement, Nature, Music, Celebration and Pictures. Music effects
    follow the audio's bass, middle, treble and beats.
  </li>
  <li>
    Audio clips with a waveform, and a live 3D preview that can pop out to a second screen.
  </li>
  <li>Pictures, GIFs and videos on the lights.</li>
  <li>
    Lyrics that turn into mouth shapes, and faces that sing them. xLights' faces work as they
    are.
  </li>
  <li>Transitions in and out of clips: fades, wipes and dissolves.</li>
  <li>
    Select many clips at once to move, resize, copy and paste them, even into another project,
    with undo and redo for every change.
  </li>
  <li>
    Markers that split a song into chapters, baked into a playlist that plays an intro once and
    then repeats a loop.
  </li>
  <li>
    <strong>Bake</strong> turns a project into a sequence, in the browser, with its audio mixed down.
    Projects that need baking say so, and can be baked from the list.
  </li>
  <li>An Audio page, with each file's waveform and the projects and sequences that use it.</li>
</ul>

<h2>Playing a show</h2>

<ul>
  <li>Playlists of sequences, and schedules by date, day of the week and time.</li>
  <li>
    A Dashboard that says what's playing, what's next, and what needs attention, such as a
    controller that can't be reached or a button with a low battery.
  </li>
  <li>
    Audio through the chosen output, including Bluetooth speakers, with its volume set from the
    Settings page.
  </li>
  <li>
    <strong>Sync</strong> compares two LEDPlayrs and copies between them, so a show can be built on
    a laptop and played on a Raspberry Pi.
  </li>
  <li>
    <strong>Buttons</strong> that play a sequence or playlist, over serial or HTTP, using
    <a href="{docs}/internals/ButtonProtocol.md">a written-down protocol</a>.
  </li>
</ul>

<h2>Coming from xLights or FPP</h2>

<p>
  Before 1.0, LEDPlayr appeared to xLights as an FPP player, and played what xLights uploaded.
  It doesn't any more. Instead, a show is brought over once with <code>ledplayr-import</code>,
  which xLights uploads to as if it were FPP, and is carried on with in LEDPlayr. Models
  imported this way can be rebuilt as shapes, and imported sequences can be used as clips. See
  <a href="{docs}/guide/FromXLights.md">Moving from xLights</a>.
</p>

<p>
  Upgrading from 0.5 changes how a show is stored, so it takes a few steps. The
  <a href="https://github.com/LEDPlayr/ledplayr/blob/main/release_notes.md#upgrading-from-05">
    release notes
  </a> list them.
</p>

<h2>What it doesn't do</h2>

<ul>
  <li>
    Controllers are sent to with DDP only. Controllers that only understand E1.31 or Art-Net
    won't work, though most that work with FPP or xLights understand DDP.
  </li>
  <li>It runs on Linux only, on x86_64 or aarch64, such as a Raspberry Pi 3 or later.</li>
  <li>
    It has no FPP-style API, and two LEDPlayrs can only sync when they're the same version.
  </li>
  <li>
    Video files can't be played as media, such as to a screen. Videos can be shown on the
    lights, from the Pictures page.
  </li>
</ul>

<h2>But FPP exists!</h2>

<p>
  It does and it has a LOT more features. LEDPlayr was born out of my frustration downloading a
  near 800MB docker image onto a storage and memory constrained Raspberry Pi 3B and also my
  desire to learn Rust. Those may not be particularly good reasons but we are where we are and I
  learnt a lot along the way 😀 Hopefully someone else finds use in my efforts.
</p>

<h2>Find out more</h2>

<ul>
  <li><a href={resolve("/(centered)/getting_started")}>Getting started</a></li>
  <li><a href="{docs}/README.md">The documentation</a></li>
  <li>
    <a href="https://github.com/LEDPlayr/ledplayr/blob/main/release_notes.md">Release notes</a>
  </li>
  <li><a href="https://github.com/LEDPlayr/ledplayr">The code on GitHub</a></li>
</ul>
