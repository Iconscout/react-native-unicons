# React Native Unicons

<a href="https://www.npmjs.com/package/@iconscout/react-native-unicons"><img src="https://img.shields.io/npm/v/@iconscout/react-native-unicons?style=flat-square&color=1a66f0" alt="npm version"></a>
<a href="https://www.npmjs.com/package/@iconscout/react-native-unicons"><img src="https://img.shields.io/npm/dm/@iconscout/react-native-unicons?style=flat-square" alt="npm downloads per month"></a>

1,200+ [Unicons](https://iconscout.com/unicons/free-line-icons?utm_source=github&utm_medium=readme&utm_campaign=react-native-unicons) Line icons as React Native components, designed by [IconScout](https://iconscout.com/unicons?utm_source=github&utm_medium=readme&utm_campaign=react-native-unicons). Each icon is a separate file, so you can import only the ones you use.

Browse and search the icons on [iconscout.com/unicons](https://iconscout.com/unicons/free-line-icons?utm_source=github&utm_medium=readme&utm_campaign=react-native-unicons). For setup guides and examples, read the [Unicons for React Native docs](https://docs.iconscout.com/docs/unicons/react-native).

## Install

The icons render with [`react-native-svg`](https://github.com/software-mansion/react-native-svg), so install it too:

```bash
npm install @iconscout/react-native-unicons react-native-svg
```

On iOS, run `npx pod-install` afterwards. React Native 0.60 and later link `react-native-svg` automatically; with Expo, use `npx expo install react-native-svg`.

## Usage

Import one icon by its file name, which keeps your bundle small:

```jsx
import UilReact from '@iconscout/react-native-unicons/icons/uil-react'

export const App = () => <UilReact size="32" color="#1a66f0" />
```

Or import by name from the package:

```jsx
import { UilReact } from '@iconscout/react-native-unicons'
```

File names are the icon names with a `uil-` prefix (`uil-react.js`), and component names are the same in PascalCase (`UilReact`).

### Props

| Prop | Default | |
|---|---|---|
| `size` | `24` | Width and height, in pixels |
| `color` | `'currentColor'` | Fill colour |

Other props are passed to the `react-native-svg` `<Svg>` element.

## Other Unicons packages

| Package | For |
|---|---|
| [`@iconscout/unicons`](https://github.com/Iconscout/unicons) | Every style: web font, SVG modules, `UniIcon` for React, Vue 3, Svelte and SolidJS, a `<uni-icon>` web component, TypeScript types |
| [`@iconscout/react-unicons`](https://github.com/Iconscout/react-unicons) | React, Line, TypeScript types |
| [`@iconscout/react-unicons-solid`](https://github.com/Iconscout/react-unicons-solid) | React, Solid |
| [`@iconscout/react-unicons-thinline`](https://github.com/Iconscout/react-unicons-thinline) | React, Thin Line |
| [`@iconscout/react-unicons-monochrome`](https://github.com/Iconscout/react-unicons-monochrome) | React, Monochrome |
| [`@iconscout/vue-unicons`](https://github.com/Iconscout/vue-unicons) | Vue 2, Line |
| [`@iconscout/vue-unicons-solid`](https://github.com/Iconscout/vue-unicons-solid) | Vue 2, Solid |
| [`@iconscout/vue-unicons-thinline`](https://github.com/Iconscout/vue-unicons-thinline) | Vue 2, Thin Line |

There is also the [Unicons Figma plugin](https://www.figma.com/community/plugin/1334018023334266887), and the [IconScout MCP server](https://iconscout.com/mcp?utm_source=github&utm_medium=readme&utm_campaign=react-native-unicons) for AI assistants.

## Request an icon

Missing an icon? [Open an issue in the Unicons repo](https://github.com/Iconscout/unicons/issues/new?title=Icon%20request%3A%20) with its name and what it should show.

## License

Unicons are free for personal and commercial use under the [IconScout Simple License](LICENSE). Attribution is appreciated but not required.
