<script lang="ts">
  const internals = "https://github.com/LEDPlayr/ledplayr/blob/main/docs/internals";
</script>

<svelte:head>
  <title>LEDPlayr: Developers</title>
</svelte:head>

<h1>Developers</h1>

<h2>How it fits together</h2>

<p>
  LEDPlayr is one Rust program with a SvelteKit web app built into it. The server keeps the
  data, schedules shows and sends frames to controllers. The web app does everything visual:
  editing the layout, drawing effects, and baking sequences.
</p>

<p>
  That split is the main design decision. Effects, shapes and pictures exist only in the
  browser, so there's one implementation of each, and the preview and the bake can't disagree.
  The server never has to understand an effect: it receives finished frames and plays them.
</p>

<table>
  <thead>
    <tr><th>Where</th><th>What</th></tr>
  </thead>
  <tbody>
    <tr><td><code>src/</code></td><td>The server</td></tr>
    <tr>
      <td><code>crates/ledplayr-layout</code></td>
      <td>The layout's types and checks, and how a controller's data is built from a frame</td>
    </tr>
    <tr><td><code>crates/ledplayr-fseq</code></td><td>Reads and writes FSEQ files</td></tr>
    <tr>
      <td><code>crates/ledplayr-client</code></td>
      <td>LEDPlayr's API, for the importer and sync</td>
    </tr>
    <tr>
      <td><code>crates/ledplayr-import</code></td>
      <td><code>ledplayr-import</code>, which brings a show over from xLights</td>
    </tr>
    <tr>
      <td><code>web/</code></td>
      <td>The web app: SvelteKit, built as static files, with Three.js for 3D</td>
    </tr>
  </tbody>
</table>

<p>
  <a href="{internals}/Architecture.md">Architecture</a> goes further, and the
  <a href="https://github.com/LEDPlayr/ledplayr/tree/main/docs/internals">internals docs</a> cover
  the layout model, the sequence editor, pictures, lip sync, sync, the player, the button protocol
  and the web app's style guide.
</p>

<h2>How to build</h2>

<p>
  You need up-to-date Rust and Node.js toolchains, pnpm, and the development libraries for
  SQLite, ALSA and D-Bus. The repo's <code>devenv.nix</code> provides all of these.
</p>

<pre>
cd web
pnpm install
pnpm run build
cd ..
cargo build</pre>

<p>
  The Rust build bundles the built web app into a single binary, so build the web app first.
</p>

<h2>Development</h2>

<p>When developing, use the Vite proxy and two terminals:</p>

<pre>
# Terminal 1
CONFIG=config.toml cargo run --bin ledplayr</pre>

<pre>
# Terminal 2
cd web
PROXY=http://127.0.0.1:3000 pnpm run dev</pre>

<h2>Tests</h2>

<pre>
cargo test --workspace
cd web
pnpm run test
pnpm run check
pnpm run lint</pre>

<p>
  In the web app, anything that can be a pure function is one, in a <code>.ts</code> file with its
  tests beside it, and the Svelte components stay thin around them.
</p>

<h2>OpenAPI</h2>

<p>
  Every endpoint is described with <code>utoipa</code>, and the OpenAPI document is generated
  from the code. The web app's typed client is generated from that, so after changing an
  endpoint, regenerate both:
</p>

<pre>
cargo run --bin gen_openapi
cd web
pnpm run openapi</pre>

<p>
  The web app only talks to the server through that client, so a change to the API that the app
  doesn't follow fails to type-check. The paths follow one scheme, described in
  <a href="{internals}/Architecture.md">Architecture</a>. A running LEDPlayr serves its API docs
  at
  <code>/rapidoc</code>.
</p>
