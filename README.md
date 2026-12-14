# Tarinoi for Unity — Quickstart

A minimal Unity 6 project that plays dialogue authored in
[Tarinoi](https://tarinoi.com), using the
[Tarinoi Unity package](https://github.com/tarinoi/tarinoi-unity-plugin).

Clone it, point it at your Tarinoi project, and press Play. If you would rather add
Tarinoi to a project you already have, install the package directly and follow its
[Unity plugin guide](https://tarinoi.app/docs/plugins/unity.html).

Requires **Unity 6.7 (6000.7)** or newer. The package itself supports Unity 6000.0 and newer;
this project is kept on the latest LTS.

> **Status: early development.** Version 0.3.0, matching the package. The API is not yet
> stable and will change before 1.0.

## Running it

1. Clone the package **next to** this repository, so the two folders are siblings, and open
   this project in Unity 6.7 or newer:

   ```
   git clone https://github.com/tarinoi/tarinoi-unity-plugin.git
   git clone https://github.com/tarinoi/tarinoi-unity-quickstart-test.git
   ```

   The project finds the package there (`file:../../tarinoi-unity-plugin` in
   `Packages/manifest.json`). Check out the same tag in both, e.g. `v0.3.0`.
2. **Project Settings → Tarinoi** — paste your project's documents endpoint into
   **API path**, then click **Set…** next to API token and paste a read token from your
   Tarinoi project's Integrations page.
3. **Tools → Tarinoi → Sync**.
4. **Tools → Tarinoi → Regenerate Bindings**.
5. Open `Assets/Tarinoi Quickstart.unity` and press Play.

You should get a list of every entry point in your content. Pick one and it plays.

If the list is empty, the Console will say why — the sync log and the
[troubleshooting table](https://tarinoi.app/docs/plugins/unity.html#troubleshooting) cover the
usual causes.

## What is in here

Almost nothing, deliberately. The scene holds a single GameObject with a
`TarinoiQuickstart` component; the interface is built at runtime by the package. That
keeps this repository about *using* Tarinoi rather than about a particular UI.

To register your own game's functions and variables, import the **Quickstart** sample
from the Package Manager and swap the component for the `MyQuickstart` it provides —
it has a `SetupBindings()` override showing where they go.

## Local development against the package

`Packages/manifest.json` refers to a sibling checkout:

```json
"com.tarinoi.unity": "file:../../tarinoi-unity-plugin"
```

Replace that with a version number to consume the published package instead — see the
package README for the registry entry.

## Not in version control

Three things are local to your checkout, and gitignored:

- `Assets/Resources/TarinoiSettings.asset` — points at a specific Tarinoi project.
- `Assets/Tarinoi/Generated/` — bindings generated from that project's content.
- `Assets/StreamingAssets/tarinoi/` — the exported content snapshot.

Your API token is never in the project at all: it lives outside it, so it cannot be
committed or shipped.

## Documentation

- **[Unity plugin guide](https://tarinoi.app/docs/plugins/unity.html)** — the full guide
- [What the plugins do and don't do](https://tarinoi.app/docs/plugins/)
- [Writing your own integration](https://tarinoi.app/docs/plugins/writing_your_own.html)

## License

MIT — see [`LICENSE.md`](LICENSE.md).
