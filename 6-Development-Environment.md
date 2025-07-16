# Page: Development Environment

# Development Environment

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.eslintrc.js](.eslintrc.js)
- [metro.config.js](metro.config.js)
- [package.json](package.json)
- [tsconfig.json](tsconfig.json)

</details>



This document covers the development environment setup for AudioScape, including project configuration, build tooling, and development workflow. It focuses on the technical infrastructure that enables development, building, and deployment of the React Native mobile application.

For information about the overall system architecture, see [Architecture Overview](#2). For details about specific build profiles and deployment configuration, see [Project Configuration](#6.1).

## Development Environment Overview

AudioScape uses a modern React Native development stack built on the Expo framework. The environment is configured to support cross-platform mobile development with TypeScript, automated builds, and comprehensive linting.

```mermaid
graph TB
    subgraph "Development Framework"
        EXPO["expo@52.0.47"]
        RN["react-native@0.76.9"]
        EXPO_ROUTER["expo-router@4.0.21"]
    end
    
    subgraph "Build System"
        METRO["metro-config"]
        EAS["EAS Build System"]
        EXPO_DEV["expo-dev-client@5.0.20"]
    end
    
    subgraph "Development Tooling"
        TS["typescript@5.7.3"]
        ESLINT["eslint@8.57.1"]
        PRETTIER["prettier"]
        TYPEDOC["typedoc@0.28.7"]
    end
    
    subgraph "Package Management"
        NPM["npm scripts"]
        DEPS["Dependencies"]
        DEV_DEPS["devDependencies"]
    end
    
    subgraph "Configuration Files"
        PKG_JSON["package.json"]
        METRO_CONFIG["metro.config.js"]
        TS_CONFIG["tsconfig.json"]
        ESLINT_CONFIG[".eslintrc.js"]
    end
    
    EXPO --> RN
    EXPO --> EXPO_ROUTER
    EXPO --> EAS
    METRO --> EXPO
    TS --> METRO
    NPM --> PKG_JSON
    PKG_JSON --> DEPS
    PKG_JSON --> DEV_DEPS
    
    METRO_CONFIG --> METRO
    TS_CONFIG --> TS
    ESLINT_CONFIG --> ESLINT
```

**Sources:** [package.json:1-102](), [metro.config.js:1-12](), [tsconfig.json:1-11](), [.eslintrc.js:1-4]()

## Core Framework and Dependencies

AudioScape is built on React Native 0.76.9 with Expo SDK 52. The application uses `expo-router` as the primary navigation framework, enabling file-based routing throughout the app.

### Primary Framework Stack

| Component | Version | Purpose |
|-----------|---------|---------|
| `expo` | ~52.0.47 | Core development platform |
| `react-native` | 0.76.9 | Mobile app framework |
| `expo-router` | ~4.0.21 | File-based navigation |
| `expo-dev-client` | ~5.0.20 | Development builds |

### Key Dependencies

The project includes specialized dependencies for audio functionality:

- `react-native-track-player@4.1.1` - Core audio playback engine
- `youtubei.js` - Custom fork from `github:ankrypht/YouTube.js` for YouTube Music integration
- `react-native-mmkv@2.12.2` - Fast key-value storage
- `lrclib-api@2.0.0` - Lyrics integration service

**Sources:** [package.json:17-63](), [package.json:94]()

## Build System Configuration

### Metro Bundler Setup

The Metro configuration enables modern JavaScript features and package resolution:

```mermaid
graph LR
    subgraph "Metro Configuration"
        DEFAULT["getDefaultConfig(__dirname)"]
        PKG_EXPORTS["unstable_enablePackageExports: true"]
        SOURCE_EXTS["sourceExts: [..., 'd.ts']"]
        BLOCK_LIST["blockList: exclusionList([/\/docs\/.*/])"]
    end
    
    DEFAULT --> PKG_EXPORTS
    DEFAULT --> SOURCE_EXTS  
    DEFAULT --> BLOCK_LIST
```

Key Metro resolver settings from [metro.config.js:6-9]():

- Enables package exports for better module resolution
- Adds TypeScript definition files (`.d.ts`) to source extensions
- Blocks the `/docs/` directory from bundling

### Build Scripts and Profiles

The build system supports multiple development and production profiles:

| Script | Command | Purpose |
|--------|---------|---------|
| `start` | `expo start` | Development server |
| `android` | `expo run:android` | Local Android development |
| `build` | `eas build --platform android --profile preview --local` | Local preview build |
| `build-dev` | `eas build --platform android --profile development --local` | Local development build |
| `build-eas` | `eas build --platform android --profile preview` | Remote preview build |
| `build-dev-eas` | `eas build --platform android --profile development` | Remote development build |

**Sources:** [package.json:5-13](), [metro.config.js:4-10]()

## Development Tooling

### TypeScript Configuration

TypeScript is configured with strict mode enabled and path mapping for clean imports:

```mermaid
graph TB
    subgraph "TypeScript Setup"
        BASE["expo/tsconfig.base"]
        STRICT["strict: true"]
        PATHS["paths: '@/*': ['./*']"]
        LIBS["lib: ['dom']"]
    end
    
    BASE --> STRICT
    BASE --> PATHS
    BASE --> LIBS
    
    subgraph "Include Patterns"
        TS_FILES["**/*.ts"]
        TSX_FILES["**/*.tsx"]
        EXPO_TYPES[".expo/types/**/*.ts"]
        ENV_TYPES["expo-env.d.ts"]
    end
    
    STRICT --> TS_FILES
    STRICT --> TSX_FILES
    STRICT --> EXPO_TYPES
    STRICT --> ENV_TYPES
```

The `@/*` path mapping allows importing from the project root using the `@/` prefix, improving import readability throughout the codebase.

### Code Quality Tools

| Tool | Configuration | Purpose |
|------|---------------|---------|
| ESLint | `expo` config | Code linting and style enforcement |
| Prettier | Latest version | Code formatting |
| TypeDoc | GitHub theme | API documentation generation |

Both ESLint and Metro are configured to ignore the `docs/` directory to prevent interference with generated documentation.

### Development Scripts

Additional development utilities:

- `lint` - Runs Expo's linting configuration
- `doctor` - Executes `expo-doctor` for environment diagnostics  
- `format` - Applies Prettier formatting across the codebase
- `doc` - Generates TypeDoc documentation

**Sources:** [tsconfig.json:3-10](), [.eslintrc.js:2-3](), [package.json:8-15]()

## Module Resolution and Path Mapping

### Import Path Configuration

The development environment supports clean import syntax through TypeScript path mapping:

```typescript
// Instead of: import { Component } from '../../../components/Component'
// Use: import { Component } from '@/components/Component'
```

### Package Export Handling

Metro's `unstable_enablePackageExports` setting enables proper resolution of modern npm packages that use the `exports` field in their `package.json`, ensuring compatibility with the latest package standards.

### Excluded Dependencies

The Expo doctor configuration excludes several packages from React Native directory compatibility checks, including specialized audio and API libraries that require native functionality.

**Sources:** [tsconfig.json:6-8](), [metro.config.js:6](), [package.json:82-99]()