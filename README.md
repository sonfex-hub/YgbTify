<p align="center">
  <img src="assets/ygbtify_logo.png" width="104" alt="Ygbtify logo">
</p>

<h1 align="center">Ygbtify</h1>

<p align="center">
  <strong>A Windows music player built with Rust, featuring a custom playback engine, music catalog, and Liquid Glass-inspired interface.</strong>
</p>

<p align="center">
  <a href="https://ki9f.vercel.app/"><strong>Website</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/sonfex-hub"><strong>GitHub</strong></a>
  &nbsp;·&nbsp;
  <a href="https://t.me/BigXDrainer"><strong>Telegram</strong></a>
  &nbsp;·&nbsp;
  <a href="https://discord.gg/ygb"><strong>Join Discord</strong></a>
</p>

<p align="center">
  <img src="docs/screenshots/home.png" alt="Ygbtify home screen" width="100%">
</p>

Ygbtify is an independent Windows music player project. It is not affiliated with Spotify AB. Any Spotify-related names or services referenced by the project remain the property of their respective owners.

## Screenshots

<table>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/don-toliver.png" alt="Artist page">
      <br>
      <sub><b>Artist pages</b> — top tracks, albums, singles, bio and verified badges</sub>
    </td>
    <td width="50%">
      <img src="docs/screenshots/equalizer.png" alt="Equalizer">
      <br>
      <sub><b>Equalizer &amp; effects</b> — 6/12 bands, presets, auto preamp, limiter, spectrum and effects</sub>
    </td>
  </tr>
</table>

## Download

**Windows 10/11 · x64**

- [Download Ygbtify Setup](https://github.com/sonfex-hub)
- [Windows portable version](https://github.com/sonfex-hub)

Visit the [Ygbtify website](https://ki9f.vercel.app/) for project updates and download information.

## Features

- OAuth device-flow login;
- Home with filters, search, library, playlists, albums, artists, and podcasts;
- Queue, shuffle, repeat, autoplay, and smooth track transitions;
- Playback support for Ogg Vorbis, FLAC, and local files;
- Basic/Pro equalizer, presets, auto preamp, limiter, spectrum, and audio effects;
- Lyrics, Canvas, and Discord Rich Presence;
- Windows system media keys and headphone controls;
- Spotify Connect (beta), where supported;
- In-app update notifications;
- Single-instance behavior: launching Ygbtify again brings the open window forward.

## Discord Rich Presence

Open the Discord desktop app and enable **Settings → Discord Rich Presence → Share listening activity** in Ygbtify. The activity can show the current title, artist, and playback progress. Discord privacy settings control who can see your activity.

## Windows installation

Run the portable `.exe` directly, or use the Setup installer to install Ygbtify for your Windows account.

After installation, launch Ygbtify from the Start menu. To remove it, open **Windows Settings → Apps → Installed apps** and uninstall Ygbtify.

## Building from source

You need:

- Rust (edition 2021);
- the MSVC toolchain;
- Windows SDK.

Build the project with:

```powershell
cargo build --locked --release --workspace
cargo test --offline --workspace
```

## Community

- Website: https://ki9f.vercel.app/
- GitHub: https://github.com/sonfex-hub
- Telegram: https://t.me/BigXDrainer
- Discord: https://discord.gg/ygb

## Data and privacy

Review the application's settings and privacy information before signing in or enabling connected playback features. Keep account tokens, keys, and session files private; never commit them to the repository.

## Limitations

Some media formats and account features may not be supported. Experimental connected-playback features may change between releases.

## License and third-party notices

Keep the original project's applicable license text, copyright notices, and third-party attribution files in the repository. This README rebrands the project presentation; it does not transfer ownership of code or third-party assets. Check the actual source repository's `LICENSE` and third-party notices before publishing or distributing a modified build.
