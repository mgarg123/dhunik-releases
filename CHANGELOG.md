# Changelog

All notable changes to Dhunik will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [unreleased]

## [3.1.0] - 2026-12-27
### Added & Improved
- Added **Share Story Clip** (zero extra dependencies) accessible from the song context menu and lyrics view to create and share **Full HD `1080×1920` @ 30fps** MP4 clips (`8 Mbps` H.264 / `192 kbps` AAC) and high-res PNG lyric cards for Instagram Stories/Reels and WhatsApp Status
- Built native hardware-accelerated exporters on **Android** (`MediaExtractor`/`MediaCodec`/`MediaMuxer` + C++20 `StoryClipDsp` 512-point radix-2 FFT spectrum, Best Hook detection, and cosine fade-in/out + soft limiter) and **iOS** (`AVAssetReader`/`AVAssetWriter` + `CoreGraphics`)
- Added **5 customizable templates** (Aurora Glass, Midnight Vinyl, Editorial, Neon Pulse, Polaroid) with album-palette theming, template-matched Dhunik logo branding in IG/WhatsApp safe zones, and a subtle `1.1s` closing brand card on MP4 exports
- Added **5 audio-reactive visualizer styles** (Bars, Halo, Mirror, Ribbon, Edge Glow, plus Off) and **5 progress bar styles** (Border, Bottom, Story Top, Scrubber, plus Off)
- Added **15s / 20s / 30s / 45s / 60s** duration presets, a precision **96-bar relative-drag waveform trimmer** with grip handles, live playhead, time ruler, `-5s/-1s/+1s/+5s` nudge buttons, synced lyric readout, and **Best Hook** auto-jump
- Added an **Include lyrics** toggle (pick up to 4 lines or Auto synced), instant **fullscreen Live Preview** with IG/WhatsApp safe-zone overlay and live style switchers, a **rendered final Preview screen** before sharing (`video_player`), and authentic vector Instagram & WhatsApp share actions with `share_plus` fallback
- Optimized clip audio fetching (cache-first lookup, `PlayerService` live URL reuse, `96kbps` compact Saavn fetches, 4-chunk parallel `Range` downloads for throttled streams, in-flight deduplication) and smoothed sheet transitions, scrolling, and audio-locked play/pause/loop synchronization
- Fixed party room bugs
- Introducing cloud based realtime handoff between devices.

## [3.0.0] - 2026-12-18
### Added & Improved
- Added **On Repeat** ("Most played") homepage section for quick access to frequently listened songs, backed by `OnRepeatService` play-count tracking and mood filtering
- Fixed blurry and broken artist images in onboarding and Home fallback avatars
- Fixed artist profile loading for YouTube and name-based artist links
- Added persistent playback queue and resume position across app restarts
- Added playback speed control (0.5x–2.0x) in Now Playing
- Optimized Account page
- Connected native C++ 64-bit DSP audio engine to Android playback for real-time 5/10/15-band EQ
- Added Preamp, Smart Auto-Headroom, Lookahead Limiter, and full EQ/AutoEq persistence
- Upgraded AutoEq with true parametric curves, live preview, and fixed duplicate selection
- Added Spatial Audio & 8D Orbit mode (Wide Stage, Concert Hall, 8D Orbit)
- Added Lo-Fi Tape & Vinyl mode (Chill Vinyl, Cassette Tape, Bedroom Radio)
- Fixed Headphone Comfort crossfeed balance, Tube Warmth clarity, and adaptive Loudness Normalization
- Enabled equalizer for iOS and macOS
- Added Cross-Device Handoff (Phone ↔ Desktop) over local Wi-Fi with mDNS discovery, Send/Pull transfer, local audio streaming, optional EQ/DSP sync, live Remote Control, Home idle Pull banner, QR Quick Pair, cross-device Play on Device / Play Next / Add to Queue, and Undo toast
- Added AirDrop-style Handoff security protections: interactive approval prompts, cryptographic QR pairing tokens, same-account auto-trust, Ask Everyone / Trusted Only / Off visibility modes, and device Trust/Block management
- Unified Cast and Handoff into a 2-tab device switcher sheet in Now Playing
- Fixed protocol-relative YouTube artwork URLs and fallback loading for missing hq720/maxresdefault thumbnails
- Added battery-optimal audio-reactive Now Playing Edge Visualizer powered by a lock-free C++ 4-band DSP analyzer (Android, iOS, and macOS), with album-palette color matching, 4 selectable edge styles (Wave Peaks, Aurora Silk, Spiky Pulse, Full Perimeter), and Settings toggle
- Hardened Offline Mode end-to-end: fixed infinite skip loops on unplayable queue tracks, enabled imported local device music in Offline Mode, enforced local-first stream resolution, gated recommendations/prefetch/downloads when offline, and prevented UI desync on unavailable tracks
- Upgraded `ConnectivityService` with Ethernet/VPN support, startup transport pre-check, captive-portal-safe reachability probing, `OfflineBanner` retry action, and central `ApiService` offline fast-fail
- Protected auth sessions and library state against captive-portal/5xx refresh failures, added an offline library mutation outbox, cached playlist details and downloaded lyrics on disk, and switched download storage to portable relative paths with `songId`-scoped filenames
- Fixed floating mini-player occlusion behind `OfflineHome`, paused Reels automatically when offline, added offline escape hatches on blocking maintenance/unauthenticated screens, and updated Now Playing's downloaded indicator to a crisp white checkmark circle with live progress ring
- Improved persistent playback & mini-player UX: added interactive swipe-down-to-dismiss on `BottomPlayer` with spring snap-back, a Clear action in Up Next, two-tier session staleness TTL (12h position reset / 7d expiry), near-end progress clamping, `RestorePlaybackSessionSetting`, lifecycle state flush on pause/inactive, and offline/shuffle/last-track removal fixes
- Revamped artist, album and playlist pages
- Revamped Homepage (`HomePage`, `HomeController`, `HomeService`, `OfflineHome`): added pinned mood & language filter bar, differentiated section layouts (Speed Dial, Quick Picks, ranked Trending Charts, editorial Featured card, circular Artists, square Albums), loading skeletons & inline retry states, Stale-While-Revalidate (SWR) disk caching with TTL, bounded-parallel InnerTube fetching, mood request-token cancellation, `RepaintBoundary` ambient glow, route-gated startup modal coordinator, and a unified Offline Home hub
- Opitimized voice search on the search page
- Revamped Vaayu voice assistant
- Replaced Reels with **Dhunik Pulse**: taste-seeded discovery (`OnRepeat`, `Liked`, `Recently Played`, top artists & primary language), chorus hook-window looping, live C++ DSP beat-reactive visualizer & 8D/Lo-Fi preview, kinetic synced lyrics, Blind Spin mode, seamless timestamp handoff, and iOS `AVFoundation` loopback stream relay fixes
- Revamped **Song Party** (Lobby, Room, Queue, Chat, and Add Songs) with album-art dynamic theming, Liked/Recent track suggestions, deterministic queue ordering, active room recovery & rejoin, live reactions, and party playback safeguards

## [2.5.6] - 2026-11-27
### Added & Improved
- Fixed app update issue on macOS app
- Fixed login issue on macOS app
- Enhanced user onboarding page
- Enhanced Library page
- Added automatic grouping by artist across Library, Liked Songs, and Local Music
- Enhanced listening stats page and enabled syncing to cloud


## [2.5.5] - 2026-11-22
### Added & Improved
- Fixed imported playlist sync issue
- Fixed song persistance issue post deletion from the playlist
- Improved search result ranking
- Updated default album art
- Optimized scanning and playing local songs

## [2.5.4] - 2026-11-20
### Added & Improved
- Cross-platform YouTube engine for macOS with native audio streaming and search
- Fixed audio stream playback truncation on macOS (MP4/AAC priority and range header fix)
- Automated Up Next recommendations and queue population for desktop
- Fluid responsive layouts and real-time window resizing for macOS and desktop
- Optimized Now Playing artwork and layout to prevent overflow on wide screens
- Fixed inaccurate song duration on macOS by validating against track metadata
- Enabled mouse and trackpad drag scrolling for carousels and mood pills
- Hidden mobile-only Reels section on macOS and desktop platforms
- Other UI fixes and otpimizations
- Crossfade optimizations
- Added interactive Sleep Timer modal with preset durations, live countdown, and cancellation support
- Added Sleep Timer quick access to Now Playing context menu and active countdown pill in top bar
- Connected Settings Sleep Timer to live playback with real-time active status display
- Fixed Sleep Timer End of Track completion and disarmed crossfade when ending playback

## [2.5.3] - 2026-11-07
### Added & Improved
- Fix duration format in up next sheet
- Optimized now playing page load time
- Optimized stuttery now playing page animation while closing it
- Optimized other page load delay issues

## [2.5.2] - 2026-11-06
### Added & Improved
- Cast bug fixes and optimizations
- Fixes half open TCP connection when device abruptly goes offline to handover play/pause to phone automatically
- Enabled cast device volume control from the phone volume keys when connected
- Improved song fetch latency
- Fix queue bottom sheet scroll to focus current playing song issue

## [2.5.1] - 2026-11-01
### Added & Improved
- **Floating OLED Glass Capsule Header in Home & Song Party**: Elevated the home screen and song party lobby with dynamic morphing island headers! When scrolling down, the static full-width bar seamlessly animates into a floating OLED frosted glass capsule with 20px Gaussian blur, a subtle hairline border, ambient color glow reflection (sampled from Speed Dial artwork on Home, and neon party purple in Song Party), and fluid typography/avatar scaling.
- **Dynamic Heart & Vinyl Record Collage Thumbnails**: Upgraded the generic flat icon thumbnails in the Library with interactive dynamic album cover art! Liked Songs now forms a heart-shaped photo collage out of your favorite track covers with a neon gradient heart border and glass sheen, while Recently Played forms a circular vinyl record with real recent album covers, concentric vinyl grooves, center history spindle, and ambient radial sheen.
- **Double-Tap Mini Player to Like / Unlike**: Double tapping anywhere on the mini player / bottom player now instantly likes or unlikes the currently playing song with tactile haptic feedback, a delightful animated pink heart pop burst overlay, and a toast confirmation—without ever having to open the full now-playing screen.
- **Configurable Dynamic View Types (List, 2×2 Grid & 3×3 Dense Grid)**: Browse **Library**, **Liked Songs**, and **Recently Played** your way with a single-tap view switcher in the action bar. Switch seamlessly between the detailed List view, a comfortable 2×2 cover grid with 1:1 artwork cards, and a dense 3×3 grid for rapid visual scanning—complete with full multi-selection, live playing indicators, context menus, and persistent layout preferences across all library views.
- **Revamped OLED Create & Edit Playlist Dialog**: Redesigned playlist creation and editing with a frosted glassmorphic backdrop, gradient emblem branding, selected track count badges, interactive 3-segment visibility cards (Private, Public, Unlisted), smooth collaborative playlist toggles, and glowing gradient action buttons.
- **Two-Way Recently Played Sync with `dhunik-cache`**: Seamlessly synchronizes listening history bidirectionally with the cloud cache (`dhunik-cache`), automatically restoring recently played tracks upon sign-in, persisting plays in the background with zero latency, and merging offline tracks conflict-free.
- **Multi-Select & Batch Actions in Liked Songs**: Select multiple tracks in Liked Songs to bulk-add them to existing playlists, create a new playlist on the fly, play immediately, or remove with a floating glassmorphic action bar.
- **Move to Liked Songs from Playlists**: Quickly move any track from inside a playlist directly into your Liked Songs library with a single tap in the context menu.
- **Instant Playlist Song Removal**: Removing or moving a song from any playlist now updates the tracklist instantly in real time without requiring a pull-to-refresh.
- **Atomic Playlist Creation with Initial Tracks**: Creating a new playlist with songs selected on the fly now immediately populates and synchronizes all tracks locally and to the cloud.
- **Fixed Bottom Sheet Mini-Player Stacking**: Fixed modal bottom sheets (song context menus, search sheets, and dialogs) getting obscured behind the floating mini-player by ensuring root navigator presentation.
- Party page cosmetic and other bug fixes and optimizations.

## [2.5.0] - 2026-11-01
### Added & Improved
- **Smartwatch & Wear OS Queue Sync**: View your full music queue, see track position, and jump to any song directly from your smartwatch.
- **Language-Driven Artist Discovery**: Picking your preferred languages now automatically tailors the artists you see to your regional taste.
- **High-Definition Artist Photos**: Fixed missing artist pictures across the app so every artist now has a crisp, clear image.
- **Personalized Home Recommendations**: Quick Picks and Speed Dial now feature the artists and languages you chose during setup.
- **Your Artists on Home Screen**: Added a dedicated section on the home page featuring your favorite artists.
- **Multi-Language Trending Hits**: Trending songs, albums, and featured playlists now reflect all of your selected languages together.
- **Lyrics Script & Transliteration Setup**: Added a setup step to pick how you want your lyrics displayed (Romanized English, Native Script, or Original) for effortless sing-alongs.
- **Compact Lyrics Script Switcher**: Replaced the hidden long-press button with an intuitive split pill that lets you toggle transliteration with a single tap or switch scripts instantly via the dropdown chevron.
- **Player Aesthetic Setup**: Personalize your bottom player look right from the start with interactive previews for Floating Stadium Pill, Full Width Docked Bar, and Floating Vinyl Disc.
- **Revamped Flagship About Showcase**: Redesigned the About page with an animated ambient breathing aura, modern flagship feature highlights (15-band EQ, AutoEq, Wear OS sync, phonetic AI lyrics), tech engineering chips, and polished glassmorphic community links.
- **Revamped OLED Account & Profile Hub**: Modernized the account screen with an elegant horizontal profile card, ambient dynamic glow, 2x2 quick-access shortcuts for Equalizer, Settings, Downloads, and Stats, plus streamlined grouped preferences.
- **Revamped Premium Sign-In Prompt**: Redesigned the authentication modal with dynamic feature-tailored headers, glowing hero emblem, OLED glass feature badges, and status-bar safe layout.
- **Smart Lyrics Transliteration Account Gating**: Lyrics transliteration is now seamlessly connected with account sign-in, with instant access upon authentication.
- **Revamped Pre-Search & Discovery Hub**: Redesigned the search pre-state to match Spotify and YouTube Music standards with clean recent search tiles (complete with insert arrow and single-tap remove), a visual "Trending Now" carousel featuring cover artwork, rankings, and play badges, plus Top Charts.
- **Revamped Active Search Results Experience**: Brought Spotify & Apple Music standards to active queries with a prominent "Top Result" Best Match hero card (with 1-tap playback), brand-gradient floating pill filter tabs, 2-column cover artwork grids for Albums and Playlists, and a 3-column circular avatar grid for Artists.
- **Unified Browse All Experience**: Consolidated the redundant Explore page into Search's pre-state with 2-column vibrant gradient cards and angled 3D artwork (`GenreMoodGridSection`), elevating discovery and streamlining app navigation.
- **True Floating Mini-Player Fix**: Fixed an issue where the Floating Stadium Pill and Dynamic Island were placed inside the bottom navigation slot, causing an opaque black bar on the left and right. They now genuinely float over the content and animated background with zero background occlusion.
- **Intuitive Floating Vinyl Disc Controls**: Updated the vinyl disc mini-player so tapping anywhere on the spinning disc opens the Now Playing page, while tapping the center glass icon toggles Play/Pause.

## [2.4.1] - 2026-10-31
### Added & Improved
- **Studio-Grade Sound Engine**: A new custom audio engine delivers noticeably cleaner, richer sound with zero lag.
- **5, 10 & 15-Band Equalizer Modes**: Switch easily between simple 5-band, studio 10-band, and pro 15-band sliders for fine-tuned audio control.
- **Larger & Taller Sliders**: Greatly increased slider height and touch size, making it much easier to tune your music with precision.
- **Click-Free Sound Adjustments**: Changing presets or dragging sliders now transitions smoothly with zero pops, clicks, or audio glitches.
- **Real-Time Sound Wave Visualizer**: The frequency curve at the top now displays the exact shape of your audio tuning in real time.
- **Smart Anti-Distortion Shield**: Automatically prevents harsh clipping and distortion, even when you heavily boost the bass or treble.
- **Enhanced Headphone Profiles (AutoEq)**: Perfectly calibrates your sound to popular headphones like AirPods, Sony, and Sennheiser with studio accuracy.
- **Seamless Track Crossfade**: Smoothly blends the end of one song into the next without any drop in volume or musical energy.
- **Customizable Crossfade Length**: Easily adjust how long songs overlap (from instant gapless up to 12 seconds) right in Settings.
- **Smart DJ Silence Trimmer**: Automatically trims dead silence at the end of tracks so your music crossfades right into the beat.

## [2.4.0] - 2026-10-30
### Added & Improved
- **Customizable Mini-Player Styles**: Personalize your bottom player aesthetic in Settings with selectable designs: Floating Stadium Pill, Full Width Docked Bar, or Floating Vinyl Disc
- **Mini-Player Quick Style Switcher**: Long-press anywhere on the bottom mini-player to instantly summon the style picker sheet with tactile haptic feedback
- **Interactive Track-Skip Swipe with Peek Glimpse**: Swiping left or right on the mini-player smoothly glides the album art and track details while revealing the incoming next or previous track's artwork, title, and tag in real time with spring physics, boundary resistance, and haptics, while keeping the docked player frame stationary
- **Dynamic Speed Dial Ambient Glow**: Home screen dual-tone ambient background dynamically extracts dominant palette colors from your Speed Dial song artwork with smooth cross-fade transitions and graceful fallbacks
- **Universal Playlist Import**: Transfer any public playlist from Spotify or YouTube Music with a single link
- **In-Playlist Song Recommendations**: Discover and add similar songs directly inside your playlists
- **Smart Link Detection Popup**: Automatically prompts to play or import copied Spotify & YouTube links on app open
- **Search Link Resolver**: Paste any Spotify or YouTube song link in search to play it instantly
- **Dynamic Queue Reordering**: Drag-and-drop to reorder songs in Up Next with tactile haptic feedback
- **Ghost Cache & Zero-Latency Gapless Audio**: Seamlessly pre-buffers upcoming queue tracks directly to a lightweight, bounded disk cache in the background, eliminating network buffering delays and dead air between songs with strict memory safety and LRU eviction
- **Apple Music-Style Animated Mesh Gradient**: Dynamic, fluid ambient glow on the Now Playing screen with smooth song-to-song color morphing, frosted diffusion, and zero-rebuild performance optimization
- **AutoEq Live Cloud Integration (8,800+ Headphone Models)**: Search and apply official laboratory-measured acoustic calibration data directly from Jaakko Pasanen's AutoEq database (oratory1990, Crinacle, Rtings, B&K 5128) with local disk caching and real-time hardware EQ sync
- **Interactive AutoEq Frequency Curve Preview**: Tap any headphone profile in the search list to inspect and preview its laboratory frequency response curve dynamically on the top visualizer in glowing amber before applying, complete with one-tap dismiss and zero audio interruption
- **Hardware-Level Loudness Normalization (Auto-Gain)**: Eliminates jarring volume jumps between quiet master tracks and loud YouTube rips automatically using Android's hardware `LoudnessEnhancer` (EBU R128 standard) with quick toggles in Settings and the Equalizer Effects lab
- **Auto-Detect Links Setting**: Toggle copied link prompts anytime in Settings
- **New Playlist Menu**: Tap "+" to create a blank playlist or import an existing one
- **Playlists Discovery Banner**: Quick-access banner in Playlists makes imports effortless
- **Instant Playlist Playback**: Newly imported playlists now load and stream immediately
- **Bottom Nav Search**: Moved search to the bottom navigation bar for quick access
- **Clean Library Page**: Revamped the library interface to reduce visual clutter
- **Speak to Search**: Search songs hands-free using your voice on the search page

## [2.3.1] - 2026-10-28
### Added & Improved
- **Headphone Comfort**: Reduces ear strain and headaches on headphones by blending stereo sound naturally, making music feel like it is playing in an open room
- **Warm Tube Sound**: Adds vintage warmth, rich depth, and crystal-clear vocals to any song
- **Working Equalizer**: Presets (Bass Boost, Pop, Rock, etc.) and custom sliders now genuinely tune your music in real time
- **Cleaner Stats**: Fixed artist names on the Listening Stats page to display clean text without unwanted characters or symbols

## [2.3.0] - 2026-10-28
### Added & Performance Optimizations
- **Massive APK Size Reduction**: Reduced primary download size from ~88.5 MB down to ~30 MB (over 65% reduction)
- **Multi-Architecture Release Packaging**: Automated builds for modern 64-bit devices (`arm64-v8a`), 32-bit devices (`armv7`), and universal fallback
- **R8 / ProGuard Code & Resource Shrinking**: Minified bytecode and eliminated over 16 MB of unused dependency code with zero regressions
- **Asset Optimization**: Converted core assets to high-efficiency WebP and pruned redundant legacy assets
- Guaranteed 100% stability across background playback, lock-screen notifications, YouTube stream extraction, and offline downloads

## [2.2.1] - 2026-10-26
### Fixed
- Fixed an issue where songs in the Speed Dial section would not play when tapped
- Fixed playback for YouTube tracks across Liked Songs, Recently Played, and Library
- Improved music playback reliability and smoother switching between offline and online streams
- Search improvements

## [2.2.0] - 2026-10-25
### Added
- Notification media controls like button: favorite or unfavorite tracks directly from your notification drawer
- Working shuffle mode in Now Playing with instant queue reordering and tactile feedback
- Modern floating pill toast notifications with subtle haptic feedback
- Playful heart bounce animation when liking or unliking songs in Now Playing
- Instant offline access to Home feeds and Quick Picks on app launch
- Speed dial section in the home screen

### Changed & Fixed
- Instant song liking: tapping the heart icon now reacts immediately with zero delay
- Fixed Liked Songs order: your newly liked tracks and playlists now appear right at the top
- Fixed duplicate border styling on floating toast notifications
- Dramatically faster app startup with a seamless, zero-flash launch transition
- Polished notification design and consistent aesthetics across the entire app

## [2.1.0] - 2026-10-08
### Added
- Complete UI/UX revamp of login page, auth sheets, and unauthenticated prompts
- Premium Google Sign-In button with built-in loading states and haptics
- Subtle studio ambient gradient glow at the top of Home screen
- High-resolution, zero-margin header logo asset
- Interactive scrubbable progress bar on Reels with live preview timestamp pill and haptic feedback
- Frosted glass animated Play/Pause center overlay indicator when Reels are paused
- Ambient Spotify-style spinning vinyl visualizer fallback for audio-only Reels tracks

### Changed & Fixed
- Fixed App Header logo alignment and spacing to match the 16dp content grid
- Standardized header height (56dp) with balanced search and avatar midline centering
- Fixed silent audio bug in Reels video playback caused by Android ExoPlayer audio focus preemption
- Optimized YouTube video stream fetching using dedicated video filtering and accelerated native stream URL resolution
- Parallelized Reels discovery prefetching with proactive background stream caching
- Restricted active video controller pool to prevent Android hardware MediaCodec decoder exhaustion

## [2.0.0] - 2026-10-03
### Added
- Major UI changes and optimizations
- Introducing new music source (YouTube)
- Introducing reels
- Brand new OLED dark design with ambient album art glow
- Floating MiniPlayer with swipe-to-skip gestures
- Redesigned Now Playing screen with modern controls
- Interactive synced lyrics with karaoke highlighting and tap-to-seek
- Revamped Song Details page with artist chips and recommendations
- Modern glassmorphic context menus for songs, albums, and playlists
- Home screen Quick Picks and Mood filters
- Account page with listening stats
- Revamp homepage, library, account, setting and all other pages

### Changed
- Sleek floating bottom navigation with Cupertino-style icons
- Improved lock screen controls and notifications
- Faster app navigation and deep linking
- Updated song recommendation engine

### Improvements
- Smoother 60fps animations across all screens
- More reliable high-quality (320 kbps) streaming

## [1.2.9] - 2026-08-07
### Fixed
- Cast bug fixes
### Added
- Account page revamp - stats section
- ui updates
- notification updates

## [1.2.8] - 2026-08-07
### Fixed
- Complete Cast Protocol Rewrite
- Seamless Playback Handoff
- Pause/Resume Reliability
- Background Operation fixes
- Enhanced Cast UX & Syncing

## [1.2.7] - 2026-07-26
### Added
- Welcome screen revamp
- Library page revamp
- Ability to load and play local musics
### Optimizations
- Progressbar updates

## [1.2.6] - 2026-04-25
### Added
- Extended lyrics display mode to now playing page

## [1.2.5] - 2026-03-15
### Added
- Support for Android Auto (Beta)
### Optimizations
- Enhanced lyrics caching mechanism enables faster lyrics loading
- Fixed song recommendations issues
### Removed
- Disabled support for spotify login due to some restrictions

## [1.2.4] - 2025-12-22
### Fixed
- Voice assistant not working
- Voice assistant orb UI
- Audio ducking when assistant speaks

## [1.2.3] - 2025-12-21
### Added
- PUSH notification support
- Restricted Vaayu assistant to authenticated users
### Fixed
- Other bug fixes and optimizations

## [1.2.2] - 2025-12-21
### Fixed
- APK installation failure on certain devices (e.g., Pixel 7) by enabling all APK signature schemes (v1, v2, v3)
- macOS build failure by updating deployment target from 10.15 to 11.0 (required for speech_to_text plugin)
- macOS app crash when clicking voice assistant button (disabled voice assistant on desktop platforms)

## [1.2.0] - 2025-12-20
### Added
- Introducing Dhunik voice assistant "Vaayu" - control your music with your voice
- New voices to the voice assistant Vaayu
- Mood pills to the homepage and removed hero carousel
- Lyrics transliteration feature
- Player controls to now playing bottom sheets
### Fixed
- Stability issue

## [1.1.7] - 2025-12-18
### Fixed
- Reduced minimum characters for search to 2
- Search data load issue when swiped between the tabs
### Added
- Reply mode to the party chat
- Recent Searches in search page
- Context menu to songs in search page
- Setting to toggle bottom player progress bar

## [1.1.6] - 2025-12-17
### Fixed
- Fixed routing inconsistencies for home page and library pages
- Recently played listing metadata issues
- Settings bottom sheet UI issues
- Auto scroll of non-synced lyrics
### Added
- Filter/sort options to library pages
- Revamped homepage and explore page
- Recently played song now appears on the homepage
- Album Context Menu for easy actions on the album page
- More options to playlist context menu
- New settings for more better control
- Dedicated Report Issue option in the account page for reporting any concerns

## [1.1.5] - 2025-12-16
### Fixed
- Cast device detection issue - Added missing permissions

## [1.1.4] - 2025-12-15
### Fixed
- Cast device detection issue

## [1.1.3] - 2025-12-13
### Fixed
- Song restart issue on reordering and adding to queue in party room
- Song reordering issues inside party room
- Blank screen when host ends the party
### Added
- Scroll to bottom inside Party chat
- Added cast support - beta

## [1.1.2] - 2025-12-12
### Fixed
- Tap detection issue with bottom player
- Intermittent No Internet Connection issue
- Artist page song deck view peek issue
### Added
- Swipe carousel effect to bottom player
- Remove song from queue inside party room (For Host)
- Swipe left to remove the song from the queue
- Revamped the Top Searches page
- Lyrics tab in Party Room


## [1.1.1] - 2025-12-11
### Fixed
- Input focus loss issue in chat
- Incorrect user name for typing indication
- Message appearing in reverse order

## [1.1.0] - 2025-12-10
### Added
- Added Song Party Feature - Listen and chat with friends together

## [1.0.10] - 2025-12-05
### Fixed
- Bug Fixes
- Fixed web app compatibility issues while playing the liked song

## [1.0.9] - 2025-12-05
### Added
- Carousel mode in Now Playing page allowing visible preview for user to change the prev/next songs

## [1.0.8] - 2025-11-30
### Fixed
- Synced lyrics scroll & positioning issue 
- Eager fetch lyrics after song is played

## [1.0.7] - 2025-11-30
### Added
- Song link sharing
- URL deeplinking with dhunik.in

## [1.0.6] - 2025-11-30
### Fixed
- App name appearing in lowercase in the app drawer

## [1.0.5] - 2025-11-30
### Added
- Offline playback support
### Fixed
- Fixed offline playback issues
- Other bug fixes and optimizations

## [1.0.4] - 2025-11-30
### Fixed
- Fixed app versioning issues
- Stable version
- May have known auth issue

## [1.0.3] - 2025-11-29
### Added
- Added in app updates

## [1.0.2] - 2025-11-29
### Fixed
- Bug fixes and optimizations

## [1.0.1] - 2024-11-28
### Added
- New user authentication system
- Dark mode support
- Push notifications for important updates

### Changed
- Improved app performance by 30%
- Updated UI design for better user experience
- Optimized image loading

### Fixed
- Fixed crash on startup for Android 12+ devices
- Resolved issue with login not persisting
- Fixed notification sound not playing

### Security
- Updated SSL certificate pinning
- Fixed vulnerability in password storage

## [1.0.0] - 2024-11-15
### Added
- Initial release
- Core features implemented
- Basic user interface
- Login and registration functionality

---

## Categories Explanation

- **Added** - New features
- **Changed** - Changes to existing functionality
- **Deprecated** - Features that will be removed in upcoming releases
- **Removed** - Features that have been removed
- **Fixed** - Bug fixes
- **Security** - Security improvements or vulnerability fixes