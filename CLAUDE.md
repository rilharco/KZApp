# CLAUDE.md - KZApp

## Project Overview

KZApp (display name "KZ") is a React Native mobile application targeting both iOS and Android. It is built from the official React Native TypeScript template and currently contains boilerplate starter code.

- **Framework**: React Native 0.65.1
- **Language**: TypeScript (strict mode)
- **React**: 17.0.2
- **Platforms**: iOS 11.0+ / Android 5.0+ (SDK 21)

## Commands

### Development

```bash
npm start              # Start Metro bundler
npm run ios            # Build and run on iOS simulator
npm run android        # Build and run on Android emulator/device
```

### Testing & Quality

```bash
npm test               # Run Jest test suite
npm run lint           # Run ESLint (checks .js, .jsx, .ts, .tsx)
```

## Project Structure

```
KZApp/
├── index.js           # App entry point (registers root component)
├── App.tsx            # Main application component
├── __tests__/         # Jest test files (naming: {Component}-test.tsx)
├── android/           # Android native project (Java, Gradle)
├── ios/               # iOS native project (Obj-C, CocoaPods)
├── app.json           # App name/display config
├── metro.config.js    # Metro bundler configuration
├── babel.config.js    # Babel transpiler configuration
├── tsconfig.json      # TypeScript compiler options
├── .eslintrc.js       # ESLint configuration
└── .prettierrc.js     # Prettier formatting rules
```

## Code Style & Conventions

### Prettier Rules (enforced via `.prettierrc.js`)

- Single quotes: `'hello'`
- No bracket spacing: `{key: value}` not `{ key: value }`
- JSX closing bracket on same line as last prop
- Trailing commas everywhere (ES5+): `{a: 1, b: 2,}`
- Arrow parens avoided for single params: `x => x` not `(x) => x`

### ESLint

Extends `@react-native-community` preset. Run with `npm run lint`.

### TypeScript

- Strict mode is enabled (`"strict": true` in tsconfig.json)
- Target: `esnext`, Module: `commonjs`, JSX: `react-native`
- `noEmit: true` (Metro handles bundling, not tsc)
- `isolatedModules: true` (each file transpiled independently)

### File Naming

- React components: PascalCase (`App.tsx`)
- Test files: `{ComponentName}-test.tsx` in `__tests__/`
- Config files: camelCase or kebab-case (`.prettierrc.js`, `babel.config.js`)
- Android Java: PascalCase matching class name (`MainActivity.java`)

### Component Patterns

- Functional components with React Hooks (no class components)
- `StyleSheet.create()` for styles, defined at module scope
- Dark/light mode support via `useColorScheme()` hook

## Testing

- **Runner**: Jest 26 with `react-native` preset
- **Renderer**: `react-test-renderer` for component tests
- **File extensions**: ts, tsx, js, jsx, json, node
- **Location**: `__tests__/` directory at project root
- **Convention**: Test file named `{Component}-test.tsx`

## Build & Platform Details

### Android

- Build system: Gradle
- Min SDK: 21 / Target SDK: 30 / Compile SDK: 30
- Architectures: armeabi-v7a, x86, arm64-v8a, x86_64
- Debug: uses `debug.keystore`, Flipper enabled
- Native code: `android/app/src/main/java/com/kz/`

### iOS

- Build system: Xcode + CocoaPods
- Deployment target: iOS 11.0
- JS engine: JavaScriptCore (Hermes disabled)
- Debug: Flipper enabled
- Native code: `ios/KZ/`
- Pods managed via `ios/Podfile`

### Metro Bundler

- Inline requires enabled for performance
- Entry module: `index.js` -> registers `App` component
