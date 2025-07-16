# Page: Music Playback System

# Music Playback System

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [app/(modals)/menu.tsx](app/(modals)/menu.tsx)
- [components/MusicPlayerContext.tsx](components/MusicPlayerContext.tsx)
- [constants/playbackService.ts](constants/playbackService.ts)
- [hooks/useLogTrackPlayerState.tsx](hooks/useLogTrackPlayerState.tsx)
- [hooks/useSetupTrackPlayer.tsx](hooks/useSetupTrackPlayer.tsx)
- [store/library.tsx](store/library.tsx)

</details>



## Purpose and Scope

The Music Playback System forms the core audio functionality of AudioScape, managing all aspects of music playback including track player integration, queue management, background services, and playback state coordination. This system handles both online streaming from YouTube Music and local playback of downloaded songs.

For user interface components that interact with this system, see [Player Interface](#3.1). For data persistence and library management, see [State Management](#5.1).

## Core Architecture

The Music Playback System is built around `react-native-track-player` as the underlying audio engine, with `MusicPlayerContext` serving as the central coordinator between the UI layer and audio functionality.

### System Component Overview

```mermaid
graph TB
    subgraph "UI Layer"
        PlayerScreen["PlayerScreen"]
        FloatingPlayer["FloatingPlayer"]
        MenuModal["MenuModal"]
        PlayerControls["Player Controls"]
    end
    
    subgraph "Coordination Layer"
        MusicPlayerContext["MusicPlayerContext"]
        useMusicPlayer["useMusicPlayer()"]
    end
    
    subgraph "Audio Engine"
        TrackPlayer["react-native-track-player"]
        playbackService["playbackService"]
        BackgroundService["Background Playback Service"]
    end
    
    subgraph "Setup & Monitoring"
        useSetupTrackPlayer["useSetupTrackPlayer()"]
        useLogTrackPlayerState["useLogTrackPlayerState()"]
    end
    
    subgraph "Data Sources"
        YouTubeAPI["YouTube Music API"]
        LocalStorage["Downloaded Songs"]
        ReduxStore["Redux Library Store"]
    end
    
    PlayerScreen --> useMusicPlayer
    FloatingPlayer --> useMusicPlayer
    MenuModal --> useMusicPlayer
    PlayerControls --> useMusicPlayer
    
    useMusicPlayer --> MusicPlayerContext
    MusicPlayerContext --> TrackPlayer
    MusicPlayerContext --> YouTubeAPI
    MusicPlayerContext --> LocalStorage
    MusicPlayerContext --> ReduxStore
    
    useSetupTrackPlayer --> TrackPlayer
    useLogTrackPlayerState --> TrackPlayer
    
    TrackPlayer --> playbackService
    playbackService --> BackgroundService
```

Sources: [components/MusicPlayerContext.tsx:1-840](), [hooks/useSetupTrackPlayer.tsx:1-82](), [constants/playbackService.ts:1-56](), [hooks/useLogTrackPlayerState.tsx:1-41]()

## Music Player Context

The `MusicPlayerContext` serves as the central orchestrator for all music playback operations, providing a unified interface between UI components and the underlying audio engine.

### Context Interface and State Management

```mermaid
graph LR
    subgraph "MusicPlayerContextType Interface"
        isPlaying["isPlaying: boolean"]
        isLoading["isLoading: boolean"]
        playAudio["playAudio()"]
        playPlaylist["playPlaylist()"]
        playNext["playNext()"]
        playDownloadedSong["playDownloadedSong()"]
        playAllDownloadedSongs["playAllDownloadedSongs()"]
        togglePlayPause["togglePlayPause()"]
    end
    
    subgraph "Internal State"
        currentSongIdRef["currentSongIdRef"]
        backgroundQueueOperationsAbortControllerRef["backgroundQueueOperationsAbortControllerRef"]
        activeTrack["activeTrack"]
        netInfo["netInfo"]
    end
    
    subgraph "Background Operations"
        addPlaylistTracksInBackground["addPlaylistTracksInBackground()"]
        addDownloadedPlaylistTracksInBackground["addDownloadedPlaylistTracksInBackground()"]
        addUpNextSongs["addUpNextSongs()"]
    end
    
    playAudio --> addPlaylistTracksInBackground
    playAudio --> addUpNextSongs
    playDownloadedSong --> addDownloadedPlaylistTracksInBackground
    playPlaylist --> playAudio
    playAllDownloadedSongs --> playDownloadedSong
```

Sources: [components/MusicPlayerContext.tsx:33-45](), [components/MusicPlayerContext.tsx:97-108]()

### Playback Operation Flow

The context coordinates complex playback operations that involve track fetching, queue management, and background operations:

```mermaid
sequenceDiagram
    participant UI as "UI Component"
    participant Context as "MusicPlayerContext"
    participant TrackPlayer as "react-native-track-player"
    participant YouTube as "YouTube API"
    participant Queue as "Background Queue Operations"
    
    UI->>Context: playAudio(song, playlist?)
    Context->>Context: setIsLoading(true)
    Context->>Context: resetPlayerState()
    Context->>TrackPlayer: TrackPlayer.reset()
    Context->>YouTube: getInfo(songId)
    YouTube-->>Context: trackInfo
    Context->>TrackPlayer: TrackPlayer.add(trackInfo)
    Context->>TrackPlayer: TrackPlayer.play()
    Context->>Context: setIsPlaying(true)
    Context->>Context: currentSongIdRef.current = songId
    Context->>Queue: addPlaylistTracksInBackground()
    Queue-->>TrackPlayer: TrackPlayer.add() (background)
    Context->>Context: setIsLoading(false)
    Context-->>UI: playback started
```

Sources: [components/MusicPlayerContext.tsx:507-600](), [components/MusicPlayerContext.tsx:122-126]()

## Track Player Integration

The system integrates with `react-native-track-player` through a setup hook and service configuration that defines playback capabilities and behavior.

### Player Setup and Configuration

| Configuration Category | Details | Implementation |
|------------------------|---------|----------------|
| **Cache Management** | 10 MB max cache size | [hooks/useSetupTrackPlayer.tsx:23-25]() |
| **App Lifecycle** | Stop playback when app killed | [hooks/useSetupTrackPlayer.tsx:31-33]() |
| **Seek Intervals** | 10 seconds forward/backward | [hooks/useSetupTrackPlayer.tsx:37-38]() |
| **Rating Type** | Heart-based rating | [hooks/useSetupTrackPlayer.tsx:40]() |
| **Capabilities** | Play, Pause, Skip, Stop, Seek, Jump | [hooks/useSetupTrackPlayer.tsx:42-51]() |

```mermaid
graph TD
    useSetupTrackPlayer["useSetupTrackPlayer()"]
    setupPlayer["setupPlayer()"]
    TrackPlayerSetup["TrackPlayer.setupPlayer()"]
    TrackPlayerOptions["TrackPlayer.updateOptions()"]
    
    useSetupTrackPlayer --> setupPlayer
    setupPlayer --> TrackPlayerSetup
    setupPlayer --> TrackPlayerOptions
    
    subgraph "Configuration Options"
        maxCacheSize["maxCacheSize: 1024 * 10"]
        appKilledBehavior["AppKilledPlaybackBehavior.StopPlaybackAndRemoveNotification"]
        capabilities["Capabilities[]"]
        intervals["Jump Intervals: 10s"]
    end
    
    TrackPlayerSetup --> maxCacheSize
    TrackPlayerOptions --> appKilledBehavior
    TrackPlayerOptions --> capabilities
    TrackPlayerOptions --> intervals
```

Sources: [hooks/useSetupTrackPlayer.tsx:21-57](), [hooks/useSetupTrackPlayer.tsx:64-81]()

## Background Services

The playback service handles remote control events from system UI, lock screen controls, and external devices like headphones and car systems.

### Remote Control Event Mapping

```mermaid
graph LR
    subgraph "Remote Control Events"
        RemotePlay["Event.RemotePlay"]
        RemotePause["Event.RemotePause"]
        RemoteStop["Event.RemoteStop"]
        RemoteNext["Event.RemoteNext"]
        RemotePrevious["Event.RemotePrevious"]
        RemoteSeek["Event.RemoteSeek"]
        RemoteJumpForward["Event.RemoteJumpForward"]
        RemoteJumpBackward["Event.RemoteJumpBackward"]
    end
    
    subgraph "TrackPlayer Actions"
        Play["TrackPlayer.play()"]
        Pause["TrackPlayer.pause()"]
        Stop["TrackPlayer.stop()"]
        SkipNext["TrackPlayer.skipToNext()"]
        SkipPrevious["TrackPlayer.skipToPrevious()"]
        SeekTo["TrackPlayer.seekTo()"]
        SeekForward["TrackPlayer.seekBy(+interval)"]
        SeekBackward["TrackPlayer.seekBy(-interval)"]
    end
    
    RemotePlay --> Play
    RemotePause --> Pause
    RemoteStop --> Stop
    RemoteNext --> SkipNext
    RemotePrevious --> SkipPrevious
    RemoteSeek --> SeekTo
    RemoteJumpForward --> SeekForward
    RemoteJumpBackward --> SeekBackward
```

Sources: [constants/playbackService.ts:15-55]()

## Queue Management

The system implements sophisticated queue management with background operations that populate playlists and "up next" suggestions without blocking the UI.

### Background Queue Operations

The queue management system uses `AbortController` instances to manage background operations and prevent race conditions:

```mermaid
graph TD
    subgraph "Queue Operation Types"
        PlaylistQueue["addPlaylistTracksInBackground()"]
        DownloadedPlaylistQueue["addDownloadedPlaylistTracksInBackground()"]
        UpNextQueue["addUpNextSongs()"]
    end
    
    subgraph "Abort Control"
        AbortController["backgroundQueueOperationsAbortControllerRef"]
        AbortSignal["AbortSignal"]
    end
    
    subgraph "Queue Strategy"
        SongsAfter["Songs After Current"]
        SongsBefore["Songs Before Current"]
        ParallelAddition["Promise.all([addAfterTracks(), addBeforeTracks()])"]
    end
    
    PlaylistQueue --> AbortController
    DownloadedPlaylistQueue --> AbortController
    UpNextQueue --> AbortController
    
    AbortController --> AbortSignal
    
    PlaylistQueue --> SongsAfter
    PlaylistQueue --> SongsBefore
    SongsAfter --> ParallelAddition
    SongsBefore --> ParallelAddition
```

Sources: [components/MusicPlayerContext.tsx:135-273](), [components/MusicPlayerContext.tsx:282-416](), [components/MusicPlayerContext.tsx:424-499]()

### Play Next Implementation

The `playNext` function implements intelligent queue insertion that removes duplicates and positions songs after the currently playing track:

| Operation | Implementation Details |
|-----------|----------------------|
| **Duplicate Handling** | Removes existing track before re-adding at new position |
| **Index Calculation** | Inserts after current active track index |
| **Sequential Addition** | Maintains order when adding multiple tracks |
| **Index Adjustment** | Updates insertion index when removing duplicates |

Sources: [components/MusicPlayerContext.tsx:721-793]()

## State Management Integration

The Music Playback System integrates with Redux state management for handling favorites, playlists, and downloaded song metadata.

### Integration Points

```mermaid
graph LR
    subgraph "MusicPlayerContext Operations"
        playDownloadedSong["playDownloadedSong()"]
        playPlaylist["playPlaylist()"]
        playNext["playNext()"]
    end
    
    subgraph "Redux Store Interactions"
        usePlaylists["usePlaylists()"]
        useDownloadedTracks["useDownloadedTracks()"]
        useFavorites["useFavorites()"]
    end
    
    subgraph "Menu Modal Actions"
        MenuModal["MenuModal"]
        toggleFavoriteFunc["toggleFavoriteFunc()"]
        removeTrackFromPlaylist["removeTrackFromPlaylist()"]
    end
    
    playDownloadedSong --> useDownloadedTracks
    playPlaylist --> usePlaylists
    MenuModal --> usePlaylists
    MenuModal --> useFavorites
    MenuModal --> toggleFavoriteFunc
    MenuModal --> removeTrackFromPlaylist
```

Sources: [app/(modals)/menu.tsx:57-58](), [components/MusicPlayerContext.tsx:608-688](), [store/library.tsx:300-327]()

## Event Monitoring and Debugging

The system includes monitoring hooks for tracking playback state changes and debugging audio engine behavior.

### Event Logging System

The `useLogTrackPlayerState` hook monitors key track player events:

| Event Type | Purpose | Log Output |
|------------|---------|------------|
| `Event.PlaybackError` | Error tracking | Warning with error details |
| `Event.PlaybackState` | State changes | Current playback state |
| `Event.PlaybackActiveTrackChanged` | Track changes | New track index |

Sources: [hooks/useLogTrackPlayerState.tsx:12-16](), [hooks/useLogTrackPlayerState.tsx:22-40]()

## Playback Control Flow

The complete playback flow demonstrates how different components coordinate to provide seamless music playback:

```mermaid
sequenceDiagram
    participant Setup as "useSetupTrackPlayer"
    participant UI as "UI Component"
    participant Hook as "useMusicPlayer"
    participant Context as "MusicPlayerContext"
    participant TrackPlayer as "TrackPlayer"
    participant Service as "playbackService"
    participant Monitor as "useLogTrackPlayerState"
    
    Setup->>TrackPlayer: Initialize player & capabilities
    Setup->>Service: Register background service
    Monitor->>TrackPlayer: Listen to events
    
    UI->>Hook: Request playback
    Hook->>Context: Call playback function
    Context->>TrackPlayer: Add & play track
    TrackPlayer->>Monitor: Emit state events
    Monitor->>Monitor: Log state changes
    
    Note over Service: Background service handles remote controls
    Service->>TrackPlayer: Remote control actions
    TrackPlayer->>Monitor: Emit events
```

Sources: [hooks/useSetupTrackPlayer.tsx:64-81](), [components/MusicPlayerContext.tsx:77-83](), [constants/playbackService.ts:15-55](), [hooks/useLogTrackPlayerState.tsx:22-40]()

# Music Playback System

## Purpose and Scope

The Music Playback System forms the core audio functionality of AudioScape, managing all aspects of music playback including track player integration, queue management, background services, and playback state coordination. This system handles both online streaming from YouTube Music and local playback of downloaded songs.

For user interface components that interact with this system, see [Player Interface](#3.1). For data persistence and library management, see [State Management](#5.1).

## Core Architecture

The Music Playback System is built around `react-native-track-player` as the underlying audio engine, with `MusicPlayerContext` serving as the central coordinator between the UI layer and audio functionality.

### System Component Overview

```mermaid
graph TB
    subgraph "UI Layer"
        PlayerScreen["PlayerScreen"]
        FloatingPlayer["FloatingPlayer"]
        MenuModal["MenuModal"]
        PlayerControls["Player Controls"]
    end
    
    subgraph "Coordination Layer"
        MusicPlayerContext["MusicPlayerContext"]
        useMusicPlayer["useMusicPlayer()"]
    end
    
    subgraph "Audio Engine"
        TrackPlayer["react-native-track-player"]
        playbackService["playbackService"]
        BackgroundService["Background Playback Service"]
    end
    
    subgraph "Setup & Monitoring"
        useSetupTrackPlayer["useSetupTrackPlayer()"]
        useLogTrackPlayerState["useLogTrackPlayerState()"]
    end
    
    subgraph "Data Sources"
        YouTubeAPI["YouTube Music API"]
        LocalStorage["Downloaded Songs"]
        ReduxStore["Redux Library Store"]
    end
    
    PlayerScreen --> useMusicPlayer
    FloatingPlayer --> useMusicPlayer
    MenuModal --> useMusicPlayer
    PlayerControls --> useMusicPlayer
    
    useMusicPlayer --> MusicPlayerContext
    MusicPlayerContext --> TrackPlayer
    MusicPlayerContext --> YouTubeAPI
    MusicPlayerContext --> LocalStorage
    MusicPlayerContext --> ReduxStore
    
    useSetupTrackPlayer --> TrackPlayer
    useLogTrackPlayerState --> TrackPlayer
    
    TrackPlayer --> playbackService
    playbackService --> BackgroundService
```

Sources: [components/MusicPlayerContext.tsx:1-840](), [hooks/useSetupTrackPlayer.tsx:1-82](), [constants/playbackService.ts:1-56](), [hooks/useLogTrackPlayerState.tsx:1-41]()

## Music Player Context

The `MusicPlayerContext` serves as the central orchestrator for all music playback operations, providing a unified interface between UI components and the underlying audio engine.

### Context Interface and State Management

```mermaid
graph LR
    subgraph "MusicPlayerContextType Interface"
        isPlaying["isPlaying: boolean"]
        isLoading["isLoading: boolean"]
        playAudio["playAudio()"]
        playPlaylist["playPlaylist()"]
        playNext["playNext()"]
        playDownloadedSong["playDownloadedSong()"]
        playAllDownloadedSongs["playAllDownloadedSongs()"]
        togglePlayPause["togglePlayPause()"]
    end
    
    subgraph "Internal State"
        currentSongIdRef["currentSongIdRef"]
        backgroundQueueOperationsAbortControllerRef["backgroundQueueOperationsAbortControllerRef"]
        activeTrack["activeTrack"]
        netInfo["netInfo"]
    end
    
    subgraph "Background Operations"
        addPlaylistTracksInBackground["addPlaylistTracksInBackground()"]
        addDownloadedPlaylistTracksInBackground["addDownloadedPlaylistTracksInBackground()"]
        addUpNextSongs["addUpNextSongs()"]
    end
    
    playAudio --> addPlaylistTracksInBackground
    playAudio --> addUpNextSongs
    playDownloadedSong --> addDownloadedPlaylistTracksInBackground
    playPlaylist --> playAudio
    playAllDownloadedSongs --> playDownloadedSong
```

Sources: [components/MusicPlayerContext.tsx:33-45](), [components/MusicPlayerContext.tsx:97-108]()

### Playback Operation Flow

The context coordinates complex playback operations that involve track fetching, queue management, and background operations:

```mermaid
sequenceDiagram
    participant UI as "UI Component"
    participant Context as "MusicPlayerContext"
    participant TrackPlayer as "react-native-track-player"
    participant YouTube as "YouTube API"
    participant Queue as "Background Queue Operations"
    
    UI->>Context: playAudio(song, playlist?)
    Context->>Context: setIsLoading(true)
    Context->>Context: resetPlayerState()
    Context->>TrackPlayer: TrackPlayer.reset()
    Context->>YouTube: getInfo(songId)
    YouTube-->>Context: trackInfo
    Context->>TrackPlayer: TrackPlayer.add(trackInfo)
    Context->>TrackPlayer: TrackPlayer.play()
    Context->>Context: setIsPlaying(true)
    Context->>Context: currentSongIdRef.current = songId
    Context->>Queue: addPlaylistTracksInBackground()
    Queue-->>TrackPlayer: TrackPlayer.add() (background)
    Context->>Context: setIsLoading(false)
    Context-->>UI: playback started
```

Sources: [components/MusicPlayerContext.tsx:507-600](), [components/MusicPlayerContext.tsx:122-126]()

## Track Player Integration

The system integrates with `react-native-track-player` through a setup hook and service configuration that defines playback capabilities and behavior.

### Player Setup and Configuration

| Configuration Category | Details | Implementation |
|------------------------|---------|----------------|
| **Cache Management** | 10 MB max cache size | [hooks/useSetupTrackPlayer.tsx:23-25]() |
| **App Lifecycle** | Stop playback when app killed | [hooks/useSetupTrackPlayer.tsx:31-33]() |
| **Seek Intervals** | 10 seconds forward/backward | [hooks/useSetupTrackPlayer.tsx:37-38]() |
| **Rating Type** | Heart-based rating | [hooks/useSetupTrackPlayer.tsx:40]() |
| **Capabilities** | Play, Pause, Skip, Stop, Seek, Jump | [hooks/useSetupTrackPlayer.tsx:42-51]() |

```mermaid
graph TD
    useSetupTrackPlayer["useSetupTrackPlayer()"]
    setupPlayer["setupPlayer()"]
    TrackPlayerSetup["TrackPlayer.setupPlayer()"]
    TrackPlayerOptions["TrackPlayer.updateOptions()"]
    
    useSetupTrackPlayer --> setupPlayer
    setupPlayer --> TrackPlayerSetup
    setupPlayer --> TrackPlayerOptions
    
    subgraph "Configuration Options"
        maxCacheSize["maxCacheSize: 1024 * 10"]
        appKilledBehavior["AppKilledPlaybackBehavior.StopPlaybackAndRemoveNotification"]
        capabilities["Capabilities[]"]
        intervals["Jump Intervals: 10s"]
    end
    
    TrackPlayerSetup --> maxCacheSize
    TrackPlayerOptions --> appKilledBehavior
    TrackPlayerOptions --> capabilities
    TrackPlayerOptions --> intervals
```

Sources: [hooks/useSetupTrackPlayer.tsx:21-57](), [hooks/useSetupTrackPlayer.tsx:64-81]()

## Background Services

The playback service handles remote control events from system UI, lock screen controls, and external devices like headphones and car systems.

### Remote Control Event Mapping

```mermaid
graph LR
    subgraph "Remote Control Events"
        RemotePlay["Event.RemotePlay"]
        RemotePause["Event.RemotePause"]
        RemoteStop["Event.RemoteStop"]
        RemoteNext["Event.RemoteNext"]
        RemotePrevious["Event.RemotePrevious"]
        RemoteSeek["Event.RemoteSeek"]
        RemoteJumpForward["Event.RemoteJumpForward"]
        RemoteJumpBackward["Event.RemoteJumpBackward"]
    end
    
    subgraph "TrackPlayer Actions"
        Play["TrackPlayer.play()"]
        Pause["TrackPlayer.pause()"]
        Stop["TrackPlayer.stop()"]
        SkipNext["TrackPlayer.skipToNext()"]
        SkipPrevious["TrackPlayer.skipToPrevious()"]
        SeekTo["TrackPlayer.seekTo()"]
        SeekForward["TrackPlayer.seekBy(+interval)"]
        SeekBackward["TrackPlayer.seekBy(-interval)"]
    end
    
    RemotePlay --> Play
    RemotePause --> Pause
    RemoteStop --> Stop
    RemoteNext --> SkipNext
    RemotePrevious --> SkipPrevious
    RemoteSeek --> SeekTo
    RemoteJumpForward --> SeekForward
    RemoteJumpBackward --> SeekBackward
```

Sources: [constants/playbackService.ts:15-55]()

## Queue Management

The system implements sophisticated queue management with background operations that populate playlists and "up next" suggestions without blocking the UI.

### Background Queue Operations

The queue management system uses `AbortController` instances to manage background operations and prevent race conditions:

```mermaid
graph TD
    subgraph "Queue Operation Types"
        PlaylistQueue["addPlaylistTracksInBackground()"]
        DownloadedPlaylistQueue["addDownloadedPlaylistTracksInBackground()"]
        UpNextQueue["addUpNextSongs()"]
    end
    
    subgraph "Abort Control"
        AbortController["backgroundQueueOperationsAbortControllerRef"]
        AbortSignal["AbortSignal"]
    end
    
    subgraph "Queue Strategy"
        SongsAfter["Songs After Current"]
        SongsBefore["Songs Before Current"]
        ParallelAddition["Promise.all([addAfterTracks(), addBeforeTracks()])"]
    end
    
    PlaylistQueue --> AbortController
    DownloadedPlaylistQueue --> AbortController
    UpNextQueue --> AbortController
    
    AbortController --> AbortSignal
    
    PlaylistQueue --> SongsAfter
    PlaylistQueue --> SongsBefore
    SongsAfter --> ParallelAddition
    SongsBefore --> ParallelAddition
```

Sources: [components/MusicPlayerContext.tsx:135-273](), [components/MusicPlayerContext.tsx:282-416](), [components/MusicPlayerContext.tsx:424-499]()

### Play Next Implementation

The `playNext` function implements intelligent queue insertion that removes duplicates and positions songs after the currently playing track:

| Operation | Implementation Details |
|-----------|----------------------|
| **Duplicate Handling** | Removes existing track before re-adding at new position |
| **Index Calculation** | Inserts after current active track index |
| **Sequential Addition** | Maintains order when adding multiple tracks |
| **Index Adjustment** | Updates insertion index when removing duplicates |

Sources: [components/MusicPlayerContext.tsx:721-793]()

## State Management Integration

The Music Playback System integrates with Redux state management for handling favorites, playlists, and downloaded song metadata.

### Integration Points

```mermaid
graph LR
    subgraph "MusicPlayerContext Operations"
        playDownloadedSong["playDownloadedSong()"]
        playPlaylist["playPlaylist()"]
        playNext["playNext()"]
    end
    
    subgraph "Redux Store Interactions"
        usePlaylists["usePlaylists()"]
        useDownloadedTracks["useDownloadedTracks()"]
        useFavorites["useFavorites()"]
    end
    
    subgraph "Menu Modal Actions"
        MenuModal["MenuModal"]
        toggleFavoriteFunc["toggleFavoriteFunc()"]
        removeTrackFromPlaylist["removeTrackFromPlaylist()"]
    end
    
    playDownloadedSong --> useDownloadedTracks
    playPlaylist --> usePlaylists
    MenuModal --> usePlaylists
    MenuModal --> useFavorites
    MenuModal --> toggleFavoriteFunc
    MenuModal --> removeTrackFromPlaylist
```

Sources: [app/(modals)/menu.tsx:57-58](), [components/MusicPlayerContext.tsx:608-688](), [store/library.tsx:300-327]()

## Event Monitoring and Debugging

The system includes monitoring hooks for tracking playback state changes and debugging audio engine behavior.

### Event Logging System

The `useLogTrackPlayerState` hook monitors key track player events:

| Event Type | Purpose | Log Output |
|------------|---------|------------|
| `Event.PlaybackError` | Error tracking | Warning with error details |
| `Event.PlaybackState` | State changes | Current playback state |
| `Event.PlaybackActiveTrackChanged` | Track changes | New track index |

Sources: [hooks/useLogTrackPlayerState.tsx:12-16](), [hooks/useLogTrackPlayerState.tsx:22-40]()

## Playback Control Flow

The complete playback flow demonstrates how different components coordinate to provide seamless music playback:

```mermaid
sequenceDiagram
    participant Setup as "useSetupTrackPlayer"
    participant UI as "UI Component"
    participant Hook as "useMusicPlayer"
    participant Context as "MusicPlayerContext"
    participant TrackPlayer as "TrackPlayer"
    participant Service as "playbackService"
    participant Monitor as "useLogTrackPlayerState"
    
    Setup->>TrackPlayer: Initialize player & capabilities
    Setup->>Service: Register background service
    Monitor->>TrackPlayer: Listen to events
    
    UI->>Hook: Request playback
    Hook->>Context: Call playback function
    Context->>TrackPlayer: Add & play track
    TrackPlayer->>Monitor: Emit state events
    Monitor->>Monitor: Log state changes
    
    Note over Service: Background service handles remote controls
    Service->>TrackPlayer: Remote control actions
    TrackPlayer->>Monitor: Emit events
```

Sources: [hooks/useSetupTrackPlayer.tsx:64-81](), [components/MusicPlayerContext.tsx:77-83](), [constants/playbackService.ts:15-55](), [hooks/useLogTrackPlayerState.tsx:22-40]()