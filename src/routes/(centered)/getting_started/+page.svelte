<script lang="ts">
  const docs = "https://github.com/LEDPlayr/ledplayr/blob/main/docs";
</script>

<svelte:head>
  <title>LEDPlayr: Getting Started</title>
</svelte:head>

<h1>Getting started</h1>

<p>
  LEDPlayr is one program, with its web interface built in. It runs on Linux, on x86_64 or
  aarch64, which covers most PCs and a Raspberry Pi 3 or later running a 64-bit OS. This page
  gets it running. <a href="{docs}/guide/Installing.md">Installing</a> has every config option, and
  how to run it as a service.
</p>

<h2>1. Download it</h2>

<p>
  Download the build for your machine from the
  <a href="https://github.com/LEDPlayr/ledplayr/releases">releases</a>, and install it as
  <code>/usr/local/bin/ledplayr</code>:
</p>

<pre>sudo install -m 755 ledplayr.aarch64 /usr/local/bin/ledplayr</pre>

<h2>2. Configure it</h2>

<p>
  LEDPlayr needs only two settings: where to keep its database, and where to keep files. Both
  are created if they aren't there, so run LEDPlayr as a user who can write to them. Save this
  as <code>/usr/local/etc/ledplayr.toml</code>:
</p>

<pre>
database_url = "/usr/local/share/ledplayr/db.sqlite"
storage = "/usr/local/share/ledplayr/storage"</pre>

<p>
  Everything else, such as the web port, logging and button receivers, has a default. The audio
  output is chosen on the Settings page. See <a href="{docs}/guide/Installing.md#configuration">
    Configuration
  </a>.
</p>

<h2>3. Run it</h2>

<pre>CONFIG=/usr/local/etc/ledplayr.toml ledplayr</pre>

<p>
  Then open <code>http://&lt;the machine's address&gt;:3000</code> in a browser. To have it
  start with the machine, see
  <a href="{docs}/guide/Installing.md#running-it-as-a-service">Running it as a service</a>.
</p>

<p>
  LEDPlayr answers to its IP address, its hostname, <code>localhost</code> and
  <code>.local</code> names. To reach it by any other name, such as a DNS name or through a
  reverse proxy, add that name to <code>hosts</code> in the config's <code>[web]</code> section.
</p>

<h2>4. Build a show</h2>

<ul>
  <li>
    <strong>Starting from xLights?</strong> Bring your show over once with
    <code>ledplayr-import</code>. See
    <a href="{docs}/guide/FromXLights.md">Moving from xLights</a>.
  </li>
  <li>
    <strong>Starting from scratch?</strong> Make your models and wire your controllers in
    <a href="{docs}/guide/Layout.md">the layout</a>, then make sequences, playlists and
    schedules with <a href="{docs}/guide/Sequences.md">the sequence editor</a>.
  </li>
  <li>
    <strong>Upgrading from 0.5?</strong> 1.0 changes how a show is stored. Follow
    <a href="https://github.com/LEDPlayr/ledplayr/blob/main/release_notes.md#upgrading-from-05">
      the upgrade steps
    </a> in the release notes.
  </li>
  <li>
    <strong>Lights not doing what you expect?</strong> See
    <a href="{docs}/guide/Troubleshooting.md">Troubleshooting</a>.
  </li>
</ul>

<p>All the guides are in <a href="{docs}/README.md">the documentation</a>.</p>
