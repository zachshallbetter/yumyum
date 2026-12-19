# YumYum Animation Library

**Add eating animations, progress loaders, and deletion transitions to a web interface.** The library works with React and vanilla JavaScript and leaves styling to the project.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

For complete usage instructions and API details, see the [documentation](docs/index.md).

## Features

- **Framework Agnostic**: Native support for React hooks/components and Vanilla JS classes.
- **Style Agnostic**: Out-of-the-box support for any CSS setup—no external styling framework required.
- **Eating Animations**: Animate shapes being consumed with realistic bite patterns.
- **Progress Indicators**: Standard and circular animated progress displays.
- **Image Eating**: Apply eating transitions directly to images using SVG masks.
- **Delete Animations**: Deletion transitions featuring custom particle effects.
- **Configurable Settings**: Fine-tune physics parameters, visual styles, and behaviors.

## Installation

The package `@snackstudio/yumyum` is not yet published to npm. Build it from source:

```bash
git clone https://github.com/zachshallbetter/yumyum.git
cd yumyum
pnpm install
pnpm build:lib   # writes the library to dist/
```

The examples below import from `@snackstudio/yumyum`, the package name in `package.json`; until it is published, point your bundler at the built `dist/` folder.

## Quick Start

### React

```tsx
import { YumItem } from '@snackstudio/yumyum';

function App() {
  return (
    <YumItem
      svgPath="M100,100 L200,100 L200,200 L100,200 Z"
      viewBox="0 0 300 300"
      colors={{
        base: '#FF4785',
        shadow: '#D6336C',
        highlight: '#FFFFFF',
        crumbs: ['#FF4785', '#D6336C']
      }}
      config={{
        cx: 150,
        cy: 150,
        maxR: 100,
        autoEat: true,
        interval: 200
      }}
    />
  );
}
```

### Vanilla JavaScript

```html
<div id="cookie-container" style="width: 300px; height: 300px;"></div>

<script type="module">
  import { YumEater } from '@snackstudio/yumyum';

  const container = document.getElementById('cookie-container');
  const eater = new YumEater(container, {
    svgPath: "M100,100 L200,100 L200,200 L100,200 Z",
    viewBox: "0 0 300 300",
    colors: {
      base: '#FF4785',
      shadow: '#D6336C',
      highlight: '#FFFFFF',
      crumbs: ['#FF4785']
    },
    config: {
      cx: 150,
      cy: 150,
      maxR: 100,
      autoEat: true
    }
  });

  // Clean up when done
  // eater.destroy();
</script>
```

### Key Config Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cx`, `cy` | `number` | — | Center coordinates of the shape |
| `maxR` | `number` | — | Visual boundary radius |
| `autoEat` | `boolean` | `true` | Toggle automatic eating |
| `interval` | `number` | `200` | Auto-eat interval in ms |
| `biteSizeScale` | `number` | `1` | Multiplier for bite size |
| `biteRoundness` | `number` | `0.8` | 0 (jagged) to 1 (smooth) |
| `gravity` | `number` | `0.2` | Crumb downward force |
| `drag` | `number` | `0.96` | Crumb air resistance |
| `drillInBias` | `number` | `0.2` | 0 (peel) to 1 (drill) |
| `resetDuration` | `number` | `800` | Reset animation duration in ms |

For more examples, refer to the [examples guide](docs/examples.md) or the [API reference](docs/api-reference.md).

## Repository map

| Path | Contents |
|---|---|
| `lib/` | Library entry point (`lib/index.ts`), the shared `EatingEngine` (`lib/core/`) and the vanilla `YumEater` class (`lib/vanilla/`) |
| `components/` | React components (`YumItem`, `Crumbs`) and the higher-level animations in `components/animations/` (loaders, progress, image eating, delete) |
| `hooks/` | React hooks (`useYumYum`, `useShapeEater`) |
| `utils/`, `types.ts` | Geometry, image and audio helpers; shared types |
| `App.tsx`, `index.tsx`, `index.html`, `data/` | The demo application |
| `docs/` | Documentation: [index](docs/index.md), [architecture](docs/architecture.md), [development](docs/development.md) |

## Verification

The repository has no automated test suite. These commands check that it type-checks and builds (CI runs `pnpm build`):

```bash
pnpm install
pnpm build:lib   # tsc, then the library build into dist/
pnpm build       # the demo app into dist-demo/
pnpm dev         # run the demo app and check behavior by eye
```

## Status and limitations

- Version `1.0.0` in `package.json`.
- Behavior is checked by hand in the demo app; there are no unit or visual regression tests.
- React is an optional peer dependency (`^18.0.0 || ^19.0.0`); the vanilla `YumEater` class does not need it.

## License

MIT. See [LICENSE](LICENSE).
