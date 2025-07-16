# Page: Data and State Management

# Data and State Management

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [app/(modals)/menu.tsx](app/(modals)/menu.tsx)
- [components/MusicPlayerContext.tsx](components/MusicPlayerContext.tsx)
- [storage.ts](storage.ts)
- [store/library.tsx](store/library.tsx)

</details>



This document covers the data and state management architecture in AudioScape, including Redux store configuration, music player context, local storage mechanisms, and data persistence patterns. For audio playback functionality, see [Music Playback System](#4). For external API integration details, see [External API Integration](#5.2).

## Purpose and Scope

AudioScape employs a multi-layered state management approach combining Redux for library state, React Context for music playback state, and local storage systems for persistence. The architecture supports both online streaming and offline playback with seamless state synchronization across the application.

## State Management Architecture Overview

The application uses three primary state management systems that work in coordination:

```mermaid
graph TB
    subgraph "Application Layer"
        UI["UI Components"]
        MODALS["Modal Components"]
        SCREENS["Screen Components"]
    end
    
    subgraph "State Management Layer"
        MUSIC_CONTEXT["MusicPlayerContext"]
        REDUX_STORE["Redux Store (library.tsx)"]
        LOCAL_CONTEXT["Other Contexts"]
    end
    
    subgraph "Persistence Layer"
        MMKV_STORAGE["MMKV Storage"]
        FILE_SYSTEM["expo-file-system"]
        TRACK_PLAYER["react-native-track-player"]
    end
    
    subgraph "Data Sources"
        YOUTUBE_API["YouTube API"]
        LOCAL_FILES["Local Audio Files"]
        LYRICS_API["LrcLib API"]
    end
    
    UI --> MUSIC_CONTEXT
    UI --> REDUX_STORE
    MODALS --> MUSIC_CONTEXT
    MODALS --> REDUX_STORE
    SCREENS --> REDUX_STORE
    
    MUSIC_CONTEXT --> TRACK_PLAYER
    MUSIC_CONTEXT --> YOUTUBE_API
    MUSIC_CONTEXT --> LOCAL_FILES
    
    REDUX_STORE --> FILE_SYSTEM
    REDUX_STORE --> MMKV_STORAGE
    
    TRACK_PLAYER --> LOCAL_FILES
    
    style MUSIC_CONTEXT fill:#f9f9f9
    style REDUX_STORE fill:#f9f9f9
    style MMKV_STORAGE fill:#f9f9f9
```

**State Management Components and Responsibilities**

| Component | File | Primary Responsibility |
|-----------|------|----------------------|
| `MusicPlayerContext` | `components/MusicPlayerContext.tsx` | Playback state, queue management, track player coordination |
| `librarySlice` | `store/library.tsx` | Favorites, playlists, downloads, library persistence |
| `MMKV` storage | `storage.ts` | High-performance key-value storage |

Sources: [components/MusicPlayerContext.tsx:1-840](), [store/library.tsx:1-407](), [storage.ts:1-16]()

## Redux Store Implementation

The Redux store manages persistent library state including favorites, playlists, and downloaded tracks:

```mermaid
graph TD
    subgraph "LibraryState Structure"
        LIBRARY_STATE["LibraryState"]
        FAVORITES["favoriteTracks: Song[]"]
        PLAYLISTS["playlists: Record<string, Song[]>""]
        DOWNLOADS["downloadedTracks: DownloadedSongMetadata[]"]
        ACTIVE_DOWNLOADS["activeDownloads: Record<string, {song, progress}>"]
    end
    
    subgraph "Redux Actions"
        TOGGLE_FAV["toggleFavorite"]
        ADD_PLAYLIST["addToPlaylist"]
        REMOVE_PLAYLIST["removeFromPlaylist"]
        CREATE_PLAYLIST["createPlaylist"]
        DELETE_PLAYLIST["deletePlaylist"]
        ADD_DOWNLOAD["addDownloadedTrack"]
        REMOVE_DOWNLOAD["removeDownloadedTrack"]
    end
    
    subgraph "Custom Hooks"
        USE_FAVORITES["useFavorites()"]
        USE_PLAYLISTS["usePlaylists()"]
        USE_DOWNLOADS["useDownloadedTracks()"]
        USE_SONG_DOWNLOADED["useIsSongDownloaded()"]
    end
    
    subgraph "Persistence"
        SAVE_TO_FILE["saveToFile()"]
        FILE_SYSTEM_JSON["expo-file-system JSON"]
    end
    
    LIBRARY_STATE --> FAVORITES
    LIBRARY_STATE --> PLAYLISTS
    LIBRARY_STATE --> DOWNLOADS
    LIBRARY_STATE --> ACTIVE_DOWNLOADS
    
    TOGGLE_FAV --> SAVE_TO_FILE
    ADD_PLAYLIST --> SAVE_TO_FILE
    CREATE_PLAYLIST --> SAVE_TO_FILE
    ADD_DOWNLOAD --> SAVE_TO_FILE
    
    USE_FAVORITES --> TOGGLE_FAV
    USE_PLAYLISTS --> ADD_PLAYLIST
    USE_PLAYLISTS --> CREATE_PLAYLIST
    
    SAVE_TO_FILE --> FILE_SYSTEM_JSON
    
    style LIBRARY_STATE fill:#f9f9f9
    style SAVE_TO_FILE fill:#f9f9f9
```

**Redux Store Configuration and Actions**

The library slice provides comprehensive state management for user data:

- **State Structure**: Defined by `LibraryState` interface containing favorites, playlists, downloads, and active download progress
- **Persistence**: Automatic saving to JSON file via `saveToFile()` function after each state mutation
- **Custom Hooks**: Type-safe hooks like `useFavorites()`, `usePlaylists()`, and `useDownloadedTracks()` provide component-level access

**Key Redux Actions**:
- `toggleFavorite`: Adds/removes tracks from favorites list
- `addToPlaylist`/`removeFromPlaylist`: Manages playlist membership
- `createPlaylist`/`deletePlaylist`: Handles playlist lifecycle
- `addDownloadedTrack`/`removeDownloadedTrack`: Manages downloaded song metadata

Sources: [store/library.tsx:16-45](), [store/library.tsx:79-243](), [store/library.tsx:283-327]()

## Music Player Context

The `MusicPlayerContext` serves as the central coordination layer for all music playback operations:

```mermaid
graph LR
    subgraph "MusicPlayerContext API"
        CONTEXT_TYPE["MusicPlayerContextType"]
        IS_PLAYING["isPlaying: boolean"]
        IS_LOADING["isLoading: boolean"]
        PLAY_AUDIO["playAudio()"]
        PLAY_PLAYLIST["playPlaylist()"]
        PLAY_NEXT["playNext()"]
        PLAY_DOWNLOADED["playDownloadedSong()"]
        TOGGLE_PLAY["togglePlayPause()"]
    end
    
    subgraph "Internal State Management"
        CURRENT_SONG_REF["currentSongIdRef"]
        ABORT_CONTROLLER["backgroundQueueOperationsAbortControllerRef"]
        NET_INFO["useNetInfo()"]
        ACTIVE_TRACK["useActiveTrack()"]
    end
    
    subgraph "Background Operations"
        ADD_PLAYLIST_BG["addPlaylistTracksInBackground()"]
        ADD_DOWNLOADED_BG["addDownloadedPlaylistTracksInBackground()"]
        ADD_UP_NEXT["addUpNextSongs()"]
    end
    
    subgraph "External Dependencies"
        TRACK_PLAYER["TrackPlayer"]
        YOUTUBE_SERVICE["getInfo() / innertube"]
        NET_STATUS["Network connectivity"]
    end
    
    PLAY_AUDIO --> ADD_PLAYLIST_BG
    PLAY_AUDIO --> ADD_UP_NEXT
    PLAY_DOWNLOADED --> ADD_DOWNLOADED_BG
    
    ADD_PLAYLIST_BG --> YOUTUBE_SERVICE
    ADD_UP_NEXT --> YOUTUBE_SERVICE
    
    CURRENT_SONG_REF --> ADD_PLAYLIST_BG
    ABORT_CONTROLLER --> ADD_PLAYLIST_BG
    ABORT_CONTROLLER --> ADD_UP_NEXT
    
    PLAY_AUDIO --> TRACK_PLAYER
    TOGGLE_PLAY --> TRACK_PLAYER
    
    NET_INFO --> NET_STATUS
    
    style CONTEXT_TYPE fill:#f9f9f9
    style CURRENT_SONG_REF fill:#f9f9f9
    style TRACK_PLAYER fill:#f9f9f9
```

**Context State and Operations**

The `MusicPlayerProvider` manages complex playback scenarios including:

- **Queue Management**: Background addition of playlist tracks with proper insertion ordering
- **Abort Handling**: Uses `AbortController` to cancel background operations when playback context changes
- **Network Awareness**: Prevents online playback when offline using `useNetInfo`
- **Dual Playback Support**: Handles both online streams and downloaded local files

**Key Functions**:
- `playAudio()`: Plays online songs with optional playlist context and "Up Next" suggestions
- `playDownloadedSong()`: Plays local files with playlist queue management
- `playNext()`: Inserts songs after current track, handling duplicates and queue state
- Background queue operations: `addPlaylistTracksInBackground()`, `addUpNextSongs()`

Sources: [components/MusicPlayerContext.tsx:33-45](), [components/MusicPlayerContext.tsx:97-840](), [components/MusicPlayerContext.tsx:507-600]()

## Local Storage Systems

AudioScape implements multiple storage mechanisms for different data persistence needs:

### MMKV Storage

High-performance key-value storage for application preferences and cache data:

```mermaid
graph LR
    subgraph "MMKV Configuration"
        MMKV_INSTANCE["MMKV Instance"]
        STORAGE_EXPORT["storage = new MMKV()"]
    end
    
    subgraph "Usage Patterns"
        SYNC_OPERATIONS["Synchronous Operations"]
        KEY_VALUE["Key-Value Pairs"]
        ENCRYPTED["Encrypted Storage"]
        FAST_ACCESS["Fast Access"]
    end
    
    STORAGE_EXPORT --> SYNC_OPERATIONS
    STORAGE_EXPORT --> KEY_VALUE
    STORAGE_EXPORT --> ENCRYPTED
    STORAGE_EXPORT --> FAST_ACCESS
    
    style MMKV_INSTANCE fill:#f9f9f9
    style STORAGE_EXPORT fill:#f9f9f9
```

Sources: [storage.ts:9-15]()

### File System Persistence

JSON-based persistence for complex library data structures:

**Library Data Persistence**:
- **File Location**: `${FileSystem.documentDirectory}libraryData.json`
- **Data Structure**: Complete `LibraryState` serialized as JSON
- **Operations**: `saveToFile()`, `loadStoredData()`, `ensureFileExists()`
- **Initialization**: `initializeLibrary()` ensures file exists and loads data into Redux store

**Downloaded Song Management**:
- **Audio Files**: Stored via `expo-file-system` and `expo-media-library`
- **Metadata**: `DownloadedSongMetadata` with local URIs and MediaLibrary asset IDs
- **Artwork**: Local thumbnail storage with `localArtworkUri` references

Sources: [store/library.tsx:48-77](), [store/library.tsx:380-404](), [store/library.tsx:26-35]()

## Data Flow Patterns

### Menu Modal Integration

The `MenuModal` component demonstrates typical data flow patterns across the state management layers:

```mermaid
graph TD
    subgraph "MenuModal Component"
        MENU_MODAL["MenuModal"]
        SONG_DATA["selectedSong from params"]
        MENU_ITEMS["menuItems array"]
        ACTIONS["Menu Action Handlers"]
    end
    
    subgraph "State Dependencies"
        USE_MUSIC_PLAYER["useMusicPlayer()"]
        USE_PLAYLISTS["usePlaylists()"]
        USE_TRACK_FAVORITE["useTrackPlayerFavorite()"]
    end
    
    subgraph "Operations"
        PLAY_AUDIO_CALL["playAudio(selectedSong)"]
        PLAY_NEXT_CALL["playNext([selectedSong])"]
        TOGGLE_FAVORITE["toggleFavoriteFunc(song)"]
        REMOVE_FROM_PLAYLIST["removeTrackFromPlaylist()"]
        DOWNLOAD_SONG["downloadAndSaveSong()"]
    end
    
    MENU_MODAL --> SONG_DATA
    MENU_MODAL --> USE_MUSIC_PLAYER
    MENU_MODAL --> USE_PLAYLISTS
    MENU_MODAL --> USE_TRACK_FAVORITE
    
    ACTIONS --> PLAY_AUDIO_CALL
    ACTIONS --> PLAY_NEXT_CALL
    ACTIONS --> TOGGLE_FAVORITE
    ACTIONS --> REMOVE_FROM_PLAYLIST
    ACTIONS --> DOWNLOAD_SONG
    
    USE_MUSIC_PLAYER --> PLAY_AUDIO_CALL
    USE_MUSIC_PLAYER --> PLAY_NEXT_CALL
    USE_PLAYLISTS --> REMOVE_FROM_PLAYLIST
    USE_TRACK_FAVORITE --> TOGGLE_FAVORITE
    
    style MENU_MODAL fill:#f9f9f9
    style USE_MUSIC_PLAYER fill:#f9f9f9
    style USE_PLAYLISTS fill:#f9f9f9
```

**Menu Actions and State Updates**:
- **Playback Actions**: Direct calls to `MusicPlayerContext` methods
- **Library Actions**: Redux store updates via custom hooks
- **Download Actions**: File system operations with Redux metadata updates
- **Navigation**: Router-based modal navigation with serialized parameters

Sources: [app/(modals)/menu.tsx:57-58](), [app/(modals)/menu.tsx:146-396](), [app/(modals)/menu.tsx:153-156]()

### State Synchronization

The architecture ensures consistent state across components through:

1. **Redux State**: Persistent library data automatically saved to file system
2. **Context State**: Real-time playback state shared across UI components  
3. **Storage Coordination**: MMKV for preferences, file system for complex data structures
4. **Background Operations**: Abort controllers prevent stale state from background queue operations

Sources: [components/MusicPlayerContext.tsx:106-108](), [store/library.tsx:55-62](), [components/MusicPlayerContext.tsx:525-533]()