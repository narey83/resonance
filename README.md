<div align="center">
  <img src="frontend/public/favicon.svg" width="96" height="96" alt="Resonance logo">
  <h1>Resonance</h1>
  <p><strong>A self-hosted music library, streaming player and DJ workspace.</strong></p>
  <p>Organise your music, edit beatgrids and cues, and rehearse a set before you play it.</p>
  <p>
    <a href="#development-updates">Updates</a> ·
    <a href="#what-resonance-does">Features</a> ·
    <a href="#screenshots">Screenshots</a> ·
    <a href="#architecture">Architecture</a> ·
    <a href="#license">License</a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/status-in%20development-orange" alt="Status: in development">
    <img src="https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&amp;logoColor=white" alt=".NET 10">
    <img src="https://img.shields.io/badge/React-web-149ECA?logo=react&amp;logoColor=white" alt="React web app">
    <img src="https://img.shields.io/badge/Expo-mobile-000020?logo=expo&amp;logoColor=white" alt="Expo mobile app">
    <img src="https://img.shields.io/badge/storage-PostgreSQL-4169E1?logo=postgresql&amp;logoColor=white" alt="PostgreSQL storage">
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-blue.svg" alt="License: AGPL v3"></a>
  </p>
</div>

> **Pre-beta · 23 December 2026**
>
> This repository shares the project overview and screenshots. The source remains private and there is no public download yet.

<div align="center">
  <a href="docs/screenshots/waveform-editor.png"><img src="docs/screenshots/waveform-editor.png" alt="The Grid editor with kick attacks, bass, mids and highs aligned to beat markers" width="1100"></a>
  <p><em>Checking the beatgrid against kick attacks in the 32-beat view. <a href="#screenshots">Explore the gallery</a></em></p>
</div>

## Development updates

### 30 December 2026
- **Browsing with an expanded waveform.** The development web app now adapts to the space above the player. On wide screens, Library shows Recently Added, Browse shortcuts and readiness together, and Export shows your choices beside the USB destination. History and Share visitors keep filters in view while you scroll through results.
- **Mobile waveform editor.** In the development app, **Playhead** moves playback by 10 ms and **Shift grid** moves beats and linked cues without seeking. Choose resolution, grid spacing and waveform height directly. Cue pads show their times, and the **Hot Cues** tab identifies shared Network Link edits that save immediately.
- **YT-DLP download history.** In the development web app, every folder now has the same header and one continuous track list, newest downloads first. Use **⋯** on a row to rerun or remove a job. Collection actions are labelled, and removing a whole collection from history requires confirmation. Downloads and Subscriptions show saved durations for individual uploads. For a skipped duplicate with no recorded time, Resonance uses a completed copy with the same video ID.
- **Last.fm access.** In the development version, Resonance pauses requests for up to 24 hours when Last.fm reports that the key owner needs Pro access. Other providers continue working, and a replacement key can be used immediately. Metadata Retrieval settings explain error 33.
- **Mobile enrichment.** In the development version, administrators can open **More → Enrichment** to follow live metadata lookups, start or stop a pass, or retry tracks that previously had no match. **Track activity** lets you search by filename or folder and see which tags changed and which providers supplied them. When Bandcamp is enabled, you can preview an album before filling blank tags.
- **Uploads and background work.** The development version now waits longer between retries when saving upload progress times out. Completed uploads still get priority. When storage is slow or memory is under pressure, Resonance groups log writes and gives background library work more time between batches. These changes passed stress tests, including a database lock during an upload.
- **Track analysis.** In the development version, administrators can follow scans under **Overview → Analysis** on the web or **More → Analysis** in the mobile app. Mobile now shows library coverage and lets you search the shared library, select tracks, start Basic or Enhanced analysis, and pause, resume or end a scan without opening a browser. The server processes the audio. Enhanced scans show the latest track started and the number running. On Android, the floating chat button and unread badges now stay clear of **Analyse selected** and **Next**.
- **Unread messages.** In the development version, Rooms and private chats show exact counts above 99 on web and mobile. **Mark all read** clears the unread count for every joined room, even when a search hides some rooms. Reading a room or marking all rooms read now updates the badges right away on other connected devices signed in to the same account. The private inbox has its own button, so you can clear one list without affecting the other.
- **Enrichment progress.** In the development version, Track Analysis now shows how many tracks have been processed, how many were updated or left unchanged, and how many failed or are waiting for a retry. Open **Background queue and metadata enrichment** to see the progress bar and estimated time remaining. The web header shows the processed count and total alongside the percentage. The Enrichment tab in the administrator’s Overview shows the current track, recent results and a direct link to Tag Manager’s Online lookup tab. Opening or refreshing a tab during enrichment no longer adds a start notification. The notification centre hides earlier start notices and keeps completion summaries and warnings.
- **Library sync.** The development version updates individual tracks after metadata edits. Background tag reads now run on dedicated workers and slow down during uploads, playback, exports and storage pressure. This gives foreground requests more room to run, though a busy library can take longer to finish indexing.
- **YT-DLP job totals.** The development version checks completed jobs against their track history at startup and periodically afterwards. It corrects inaccurate counts in the Downloads view without moving files or starting downloads. The counter check leaves pending tracks and missing history alone.
- **Missing YT-DLP history.** The development version flags jobs with no track history in Downloads and shows counts by channel and subscription. The **Missing track history** filter includes **Run all again** to review and queue eligible jobs with their saved settings. The server saves the confirmed batch in one step and skips duplicate URLs and active jobs. Downloads counts only saved jobs, marks pending reruns and warns you if it can’t confirm the batch. Once a matching download finishes and Resonance verifies the file and video ID, the original job leaves the filter automatically. It stays in history as skipped so the download counts once. When a rerun falls outside the original duration limits, the original job also leaves the filter and shows **Skipped** with the reason. With automatic retries enabled, Resonance also flags empty single-video jobs from enabled subscriptions in Events and rechecks the local library at startup and about every 15 minutes.
- **YT-DLP download folders.** The development version now finds completed downloads when a temporary folder path contains an underscore or percent sign. If a file cannot move to its destination, Resonance keeps the staged copy for a retry.
- **Record labels and catalogue numbers.** In the development version, YT-DLP now moves recognised labels and catalogue codes in square brackets into separate tags while keeping album names and remix credits. Search by label or catalogue number, or click either in the track inspector. The web Library adds sortable Record label and Folder columns. Network Link and Export show both alongside Album, and Export lets you select tracks by label.
- **Release lookup during enrichment.** The development version prioritises tracks added in the last seven days, starting with the newest. New downloads can join a scan already in progress. When a batch of corrected tracks is queued for another lookup, Resonance checks it after recent downloads and before the older backlog. Pending retries survive a restart without resetting other tracks’ lookup history. Resonance checks Discogs and linked Bandcamp albums first. With Bandcamp enabled, it can also find album links in public YouTube descriptions using the source URL saved in a track’s comment. If a link points to a Bandcamp storefront, Resonance looks for the catalogue number in its album list. MusicBrainz remains the fallback. When MusicBrainz is busy, automatic lookups now retry with increasing delays and respect the service’s requested wait time. Unfinished lookups stay eligible for retry. Activity distinguishes requests skipped during a cooldown from those that received a server error. To fill a blank album or record label automatically, the catalogue number, artist and track title must agree. Enrichment and Tag Editor lookups now use current file tags so an old album entry cannot turn a label into a release-title filter. For tracks with a label and no album, Resonance checks Discogs track credits, including on compilations, and leaves conflicting edition details blank. Resonance recognises catalogue numbers in brackets on Bandcamp and accepts an album named after its catalogue number when the release confirms both. Numeric suffixes that Discogs uses to distinguish labels with the same name stay out of the record label tag. Conflicting matches leave the tags unchanged. In Metadata Retrieval, you can enable Bandcamp and choose separately whether to fill blank albums and record labels. Administrators can paste a Bandcamp album link into Tag Manager’s Online lookup tab to preview changes before saving. Resonance reuses release details across tracks and slows down when a provider is busy. Tag Manager lists pending retries separately from failures. Resonance now follows renamed album links within the same Bandcamp storefront. It can find releases by artist when a storefront link omits the catalogue code, recognise a code attached to a single album edition and read individual artist credits on compilations.
- **Soulseek upload and search recovery.** The development backend gives a partially sent file one chance to resume before moving on to another upload for the same person. Searches can share a peer address lookup and retry it once if it times out. A configured share rename can also keep old requests working when the rest of the path still matches a public local file.
- **More reliable Soulseek queue replies.** The development backend fixes a timing issue that could disconnect a peer when Resonance received a request while sending a queue position. Active connections stay open during these overlapping messages, and idle connections still time out.
- **Uploads can resume while a recipient is Away.** The development backend now gives connected Soulseek users marked Away the same limited retries as Online users. If a recipient declines an automatic retry, Resonance keeps the file queued. Offline recipients still wait for reconnection.
- **Jump by beats in the player.** In the web and mobile development versions, the waveform’s Seek menu lets you jump back or forward by 4, 8, 16, 32 or 64 beats. Jumps follow the track’s beat grid, including saved edits. Click or tap the waveform to snap to the nearest multiple of your selected interval. Dragging stays free, and choosing five-second jumps turns snapping off. The web player remembers your choice across tracks and page reloads. Tracks without a usable grid temporarily use five-second jumps.

### 29 December 2026
- **Queued uploads stay available.** The development backend now keeps queued uploads by default, even when a recipient stays offline. After repeated cancellations, Resonance retries one file at a time when the recipient is online. If three retries fail, the queue waits for a new request. When a peer disconnects, Resonance can send the queue position over an existing replacement connection without queuing the file twice.
- **More reliable Soulseek searches and connections.** The development backend paces bursts of incoming searches and handles slow peer lookups separately. When an older connection attempt fails or a disconnect arrives late, Resonance keeps the newer connection to that peer available.
- **Clearer upload status and safer retries.** The web and mobile development builds distinguish uploads that are sending, connecting, stalled or waiting for an unreachable peer. A stalled transfer releases its slot after three minutes without progress and keeps its original request for retry. Upload wait times now start at the original request, and invalid resume offsets no longer produce negative speeds in reports.
- **More accurate share lists.** The development backend refreshes the list peers browse after removals, folder renames and tag edits. It also keeps the file count reported to Soulseek in sync.
- **Search the whole Library from a track.** In the web development build, click a title, artist or album in the player, queue, track list or Track Inspector to find matches across folders and releases. Use Back to return to your previous view. Searching from **Now Playing** or **Up Next** keeps playback and queue order unchanged. Use the Play button beside a queued track to jump to it. In track lists, the **Info** button next to Play opens Track Inspector. Clicking elsewhere on the row no longer opens the panel.
- **See who browsed your shares.** In the web development build, administrators can open **Soulseek → Share visitors** to see who requested their full share list. Filter by username, sort by most recent or most visits, and select a visit count to see the dates and times. The page includes saved browse history and excludes network searches and individual folder requests.
- **Monitor server transfers on mobile.** The separate mobile development build now lets you check and cancel existing transfers under **More → Transfers**. Peer searches, share browsing, previews and new peer downloads stay outside this edition. You can still search and stream your library and save playlists for offline listening. Android also drops broad photo and video access, media location and microphone permissions. This build has not been released in either app store.
- **Skip live footage and DJ sets in Extended mix.** The development build checks titles and available live broadcast information before downloading tracks in the 5–10 minute range. This also applies to saved subscriptions and queued tracks when you resume. Unmarked clips can still get through. In the web app’s **YT-DLP → Downloads** list, each channel shows its job count and track totals in the same compact row. Expand a single whole-channel job to see its controls and tracks in one click. Paused jobs show how many tracks remain.
- **Choose how to download from YouTube.** In the web development build, choose **Download all** for a one-time download or **Download all & subscribe** to also get future matching uploads. Nothing starts until you choose a channel or playlist result. Single videos have a **Download** button. For saved channels and playlists, **Download all** in Search and **Downloads → Subscriptions** uses your saved settings. Search and Downloads show subscription status, length limits, pauses and failed checks.
- **Check your library before downloading from YouTube.** With **Skip Already Downloaded** enabled, the development build checks indexed music from any source before fetching audio. It looks for a matching YouTube link or compares filenames and tags with the upload title and duration. It checks that the file is still present and unchanged. Different lengths and uncertain matches can still download.
- **Private staging for multi-step builds.** The Linux development tools can now keep source copies on disk between build steps. Android Link native builds and stall monitor tests use private temporary folders automatically when the launcher is available. The storage check also warns about possible build folders in shared temporary space.

### 28 December 2026
- **Follow the playhead while editing.** The web and Android development builds keep the playhead in view by default across all waveform editing tools. Turn **Follow** off to hold a section in place while the track plays. Turn it back on to jump straight to the current playback position. Each editor remembers your choice.
- **Uploads pause after repeated cancellations.** In the development build, five consecutive cancellations before any data is sent pause uploads to that person. Their queued files keep their usual expiry dates. A new file request or a repeat request for a queued file resumes uploads, starting with the requested file. The web upload queue lists these recipients under **Paused**. Connection timeouts still retry automatically. Administrators can search the upload logs to see which file request lifted a pause and how the first transfer attempt ended.
- **Live transfer speeds.** The web development build shows upload and download speeds beside **Statistics** in the top bar. Both rates show **0 Mbps** when idle. The top bar and Overview cards stay in place as speeds change, and At a Glance keeps totals visible during background refreshes.
- **Two-row web player.** In the development build, the artwork spans both rows. Playback controls sit above a full-track seek bar that stays available when the waveform is zoomed in or hidden. Waveform, Queue and Output sit above volume and Studio. The waveform has a white background and dark playhead in light mode, with the colours reversed in dark themes. The played section dims as you listen. The mute button sits to the right of the volume slider. Choose **Close** during playback to see a warning before clearing the queue. **Keep playing** or Escape dismisses it. Paused tracks close immediately. Controls adapt to narrower windows and the open queue.
- **Library navigation on the web.** In the development build, the browser’s Back and Forward buttons, your mouse’s side buttons and the arrows beside Home share one history. They restore your scroll position even after a tab refresh. When you leave the Library for another section and come back in the same tab, your last view reopens with its filters, sort order and scroll position. Each search uses a single history entry as you type. Choosing a new destination after going back clears the forward history. Select shares the heading on the left, freeing up space for tracks. View stays on the right.
- **Android waveform editor.** The development build supports portrait and landscape editing. Rotate the phone while working on a beat grid or cue and your unsaved edits, zoom and click level stay in place. Tap **Settings** above the waveform to adjust height, resolution and beat-grid spacing. The editor remembers its own height, resolution and zoom across tracks and app restarts. Use **Height** to resize the waveform and **−** or **+** to zoom. Tap **Res** in portrait or **Resolution** in landscape to cycle through Low, Standard and High. Use the **Grid · 4** button to cycle through 4, 16, 32 or 64 beats, ticks only and Off. Edit remembers your grid display and **Grid click** setting separately from the main player. The click stops when you leave Edit and follows your saved choice when you reopen it.
- **Waveform overview and beat grid.** The full-track waveform in development for web and Android has a smoother outline so you can spot quieter sections and transitions. Zoom in to see the original peaks, then zoom back out to return to the smooth overview. Beat guides and ruler ticks use the same thin lines. The playhead and cue markers keep their existing appearance. Grid click on the web now follows Android’s four-beat pattern. A higher click marks beats 1, 5, 9 and so on, even on edited grids and tracks without downbeat markers. The web editor remembers waveform height, resolution, zoom and Grid click across tracks and page refreshes. Choose Low, Standard or High resolution beside the height menu to change how much detail you see at the same zoom. On the web, **Grid click**, its volume slider, **Edit** and the analysis badges sit on the waveform to leave more room for tracks. The settings toolbar stays above it. On web and Android, choose **Standard** or **Expanded** height separately for playback and editing. Edit also remembers whether the beat grid is visible and how far apart its markers are. Hiding the grid leaves cues and Grid click available. Closing Edit stops the click. Turn on **Grid click** to show its volume slider and percentage on web and Android. Turn it off to hide both. Your click level is saved, and the music volume stays the same. Each browser and Android device remembers a separate click volume for Edit, including 0%. On the web, **Hear beat** uses the editor level and the regular player keeps its own click volume.
- **Library selection on the web.** In the development build, choose **Select** to show checkboxes on tracks, cards and lists across the Library, including Home, Recently Added, playlists, History and Set Planner. **Done** clears the selection and hides the checkboxes. Shift-click selects a range. Select all covers loaded items that match your filters. Choose **Track options** to review several albums, artists, genres, years, folders or smart crates together. Each file appears once, even when groups overlap. You can queue tracks, add them to a playlist, edit tags, start analysis or export. Removing entries from playlists, History or sets keeps your files. Deleting files from a track table requires confirmation.
- **Build storage.** The Linux development scripts for packaging and testing the server now check temporary storage before starting. They warn at 75% usage and block new builds at 90%. Each .NET test or publish command runs with a private temporary directory that the scripts remove on exit.
- **Web availability.** The Linux development setup now gives the browser health check its own temporary directory. This prevents HTTP 503 errors when builds use up the account’s temporary storage quota and the web app is otherwise healthy.

### 27 December 2026
- **Track analysis icons.** In the web and Android development builds, look for a mint waveform for Basic analysis or gold sparkles for Enhanced. Icons appear on track artwork and beside titles in the web Library’s Tracks table. Tracks with incomplete analysis stay unmarked, so you can tell which copy of a song is ready before opening it.
- **Network music drives.** An optional Linux helper in development keeps an SMB music drive awake while Resonance runs. This can shorten the wait for playback after a break, including when casting. It uses small, read-only requests and can increase power use.
- **Google Cast on Android.** In the development build, you can cast to your last speaker with one tap on its name in the player. Hold the button to choose another device. The picker also opens if Android can’t find the saved speaker. **Choose audio output** works again, and **More → Google Cast** lets you connect before choosing a track or stop casting. Resonance prepares the selected track while connecting, reuses the player’s cover artwork and shows when it’s connecting, loading or buffering.
- **Background writes and translation limits.** In the development build, log files flush one at a time on a dedicated thread. Under disk pressure, the database groups identical search and upload messages. Upload progress checkpoints yield to waiting completion saves. If the translation provider reports an exhausted quota, Resonance waits a minute before trying again and can still serve cached translations.
- **Resource history.** In the development build, admins can choose the same time ranges on Resources, Uploads and Downloads, from one hour to one year. Compare PostgreSQL reads and writes in bytes or operations per second, or plot up to four metrics on one chart. The chart spans the first to last reading for the selected metrics and leaves gaps where samples are missing. Each metric shows its own average and peak alongside the live readings. Resonance remembers your selection. Recording continues with the browser closed. History starts when the updated server begins collecting samples.
- **System resources and database activity.** In the Linux development build, Overview → Resources shows CPU and memory use for the backend, bundled PostgreSQL and web frontend. Read and write charts show how much data the PostgreSQL server handles each second. You can also check row changes, commits, rollbacks, cache hits and open connections for the Resonance database.
- **Large downloads.** In the development build, files waiting for their turn appear in the queue immediately, so you can cancel them before they start. If a peer repeatedly refuses requests, Resonance waits longer between retries and asks for fewer files at a time.
- **Transfer reports.** When a transfer resumes, the development build counts only the bytes sent or received since it restarted. Searching or sorting the user list reuses the same totals, so you can compare users without recalculating each page.
- **Fairer upload recovery.** When several people reconnect, the development build takes turns resuming their queued uploads. That gives a single request a turn even when another person has thousands of files queued. If you remove a pending upload during cleanup, Resonance skips it when resuming the queue.
- **Transfer statistics.** In the web development build, open Statistics to see active and waiting counts alongside the live speed for uploads and downloads. The Uploads row also shows how many queued transfers are waiting for offline peers. Select either row to open its queue.
- **Android navigation and chat.** The Android development build puts Transfers under More, below Browse shares. The bottom bar now has three wider buttons for Discover, Library and More. Both counters on the chat button stay visible at zero. Tap the left one for private chats or the right one for chatrooms.
- **Disk activity during uploads.** The development build saves the latest upload progress less often when the system is busy and reserves capacity for completed transfers. It also buffers file logs and skips unchanged preferences. Live progress updates continue between saves.
- **Studio playback.** The web development build now plays audio directly until Studio produces sound. If Studio goes silent during playback, the player retries once. If that fails, it shows “Direct” and keeps playing without effects. Your saved preset stays in place.
- **Recently Added.** In the web development build, tracks without an album tag now appear individually, even when they share a folder. Select a track to play it, or open a tagged album to browse its songs. Icons on the artwork distinguish tracks, albums, artists, folders and playlists.
- **Private chat replies.** In the web development build, pressing Enter shows your reply straight away with a “Sending…” label. Pressing Enter again while it’s sending won’t send another copy. You can keep typing, and if the send can’t be confirmed, you can check the conversation and restore the original draft.
- **Player artwork.** The web development build now restores the current track’s cover after a server restart. If the image fails to load, the player retries when the server reconnects. The cover can update without restarting playback or changing the queue.
- **Peer profiles.** The web and Android development builds can show a cached avatar while checking for updates. If a peer does not respond, lists can show initials and upload slots can show as unavailable. Background checks run two at a time and back off after failures. Opening a profile still gets priority, and a cached picture never supplies an old queue length.
- **Linux restarts.** In the tested development setup, PostgreSQL stays online during routine app restarts. Updates reuse unchanged files and wait for disk pressure to ease before stopping the app. Startup checks run together, and the web interface can return sooner once two browser checks pass. We verified that the pending upload queue survived the change.
- **OPUS-QUAD waveforms and seeking on Mac and Android.** The macOS development build of Resonance Remote 0.3.59 now uses Direct Link’s waveform colours and seek tables, as Android does over USB-C and Wi-Fi. Replay tests matched Direct Link byte for byte. On the OPUS-QUAD, we confirmed the timer, scrolling waveform and seeking from a Mac over Wi-Fi. On Android, we confirmed the timer and scrolling waveform over USB-C, and matching colours and working seeks over Wi-Fi.
- **Network Link browsing.** Development builds add genre, BPM, key, history and matching views to Music Library. Search prepared tracks, pair songs that work well together and save filters, tags, playlist shortcuts and hot cues. Direct Link and Remote Link can serve these selections to players. We checked the browse menus with simulated deck requests. In the Android development build, both the Wi-Fi and USB-C tabs show the same prepared catalogue. You can browse, search and filter it before starting a sharing session.
- **Shared Hot Cues.** In development builds, open **Waveform → Edit → Hot Cues** in the Android or web player to see pads A–H for a prepared track. Tap a saved pad to jump to it. Administrators can set a cue at the playhead, snap it to the nearest beat when timing is verified, move it or clear it. Changes save immediately and are shared across Direct Link, Remote and Mobile. Reload the track on the deck to recall them. We verified saves and recall on the OPUS-QUAD over Wi-Fi and tested Android USB-C with a simulated deck.
- **Background work under load.** In development builds, automatic library scans, track preparation and periodic log maintenance can wait when the host is busy. The scheduler applies these waits before new background work begins. Active uploads, playback and exports keep their existing scheduling.
- **DJ Link source icons and device numbers.** In the development builds, each source announces one fixed number. Direct Link stays on 17, Resonance Remote 0.3.58 uses 18 and Android uses 41. We verified all three together over Wi-Fi on the OPUS-QUAD. The SOURCE screen now shows computer icons for Direct Link and the MacBook, and a phone icon for the Pixel. Update Remote and Android together so the devices use different numbers. With the phone connected over USB-C and the deck on Wi-Fi, only Direct and Remote appeared. Short labels such as `Resonance - Direct [Server]`, `Resonance - Mobile [Pixel 9]` and `Resonance - Remote [MacBook]` keep device names readable with up to seven characters inside the brackets.
- **Soulseek upload views.** In the development web app, **Waiting** counts people queued for an upload slot. **Offline** puts the earliest expiry first, shows who has a live watch and counts down to the next minute’s queue check. **Retrying** puts the soonest retry first, counts down to the next attempt and warns if a request could expire before then. Both views show a count. Each person’s card shows the first request expiry in your local time and a live countdown to that deadline. Going back from a person’s uploads keeps your selected view.
- **Soulseek upload limits.** The development build removes the default 500-file queue limit per recipient. Leave **Queued files per user** blank for unlimited requests. Limits you set for individual users or groups still apply. Upload slots, retries and expiry rules are unchanged.
- **Automatic USB-C sharing on Android.** The development app can open Network Link and start sharing when you connect an OPUS-QUAD. Choose Resonance for USB LAN and select Always open to remember it. We verified automatic startup on a Pixel and saw **Resonance Mobile Link** on the deck with the deck’s Wi-Fi off. Keep the phone online for the server. Playback over USB-C still needs testing.
- **Distinct DJ player sources.** The development server and Resonance Remote 0.3.53 now identify their libraries as **Resonance Direct Link** and **Resonance Remote Link**. Players using the short device name may show **Resonance Direct** or **Resonance Remote**.
- **Faster Network Link startup.** The development server can restore previously checked tracks while the upload queue loads. It checks library membership and analysis, verifies audio before playback and continues the full library check in the background.
- **Soulseek upload queue.** The development build now resumes older requests when a new upload to the same peer succeeds, even if the peer still appears offline. If Resonance misses an online notification, it checks again every minute and respects existing retry timers. Expired requests stay expired.
- **Automatic USB-C sharing in Resonance Remote.** The 0.3.52 desktop development build can start sharing with a compatible LINK EXPORT player without opening the web app. Leave Remote paired and running with automatic sharing enabled. It waits for a recognised Pioneer DJ or AlphaTheta USB network adapter with an IPv4 address and defers switching during playback. To wait for USB only, launch Remote with `--usb-link-only`. Manual setup remains available under **Network Link → Remote Link → Set up USB-C** with sharing stopped. Physical player testing is still pending.
- **Transfer lists.** The development build now restores saved peer IP addresses in Uploads and Downloads after a restart. You no longer have to wait for a new transfer with that peer.
- **Soulseek sharing.** In the development build, requesting a single folder now returns only the files directly inside it. Full browsing still shows the entire tree. Folder counts include each shared root, and locked files no longer use up spaces in public search results. A partial refresh leaves any pending full scan in place.
- **yt-dlp retries.** The development build now retries temporary failures that happen before a job finds any tracks. It reuses the original job, waits longer between attempts and remembers the schedule across restarts. Downloads shows the next retry time. **Retry All Failed** now includes these jobs alongside failed tracks, so you can retry them early. The web app shows upcoming premieres as **Scheduled** with their local premiere time and excludes them from error counts and the failed jobs filter. **Show scheduled jobs** lists premieres across all channels, earliest first. **Run again** reuses a failed job and keeps its settings. If the same video has already downloaded successfully and its file is still present, Resonance marks the old failure as skipped and cancels its retry. You can adjust the first delay or turn off automatic retries in the yt-dlp settings.
- **Background work under memory pressure.** The development build can briefly defer automatic library scans, catalogue refreshes and artwork cache writes when the host is under pressure. Active uploads, playback and export transfers stay outside these new delays. Allocation stack tracing now runs only when requested, for a limited time.
- **Duplicate checks across YouTube channels.** With **Skip Already Downloaded** enabled, the development build checks new yt-dlp tracks from 30 seconds to 20 minutes against earlier downloads by artist, title and duration. A different video still downloads for comparison. Resonance skips adding a second copy only when the audio fingerprint and waveform match. It keeps differently labelled versions and uncertain matches, and leaves existing files alone.
- **Playback protection.** While music is playing or buffering in the development web player, supported browsers ask before you reload, leave the site or close the tab. Cancel to keep listening. Browsing within Resonance, pausing playback and casting to another device won’t trigger this warning.
- **Web player waveform.** In the development build, the Waveform button slides the panel up and down above the playback controls. A moving border shows when a saved waveform is loading. With reduced motion enabled, the panel opens instantly and the border stays still.
- **Bridge library refreshes.** The development build reuses the list of eligible tracks when library paths and candidates are unchanged. It still checks current track details and export readiness. Background refreshes can pause briefly when the host is busy, and simultaneous monitoring requests share a short-lived snapshot.
- **Uploads and playback under load.** The development build saves unrelated uploads independently and reserves database capacity for finishing transfers. Simultaneous requests for the same cover or seekable MP3 now share preparation work. Cover thumbnails can be served before the cache finishes saving them.
- **Remote sign-in.** The desktop development build now asks for the server URL and your Resonance username and password. Copy the URL from Remote Link. No pairing file is needed, and Remote saves a device credential without storing your password. Existing connections and Android sign-in still work. On macOS, choose **Remote sign-in** from the menu bar to sign out or switch servers. In the updated Android and desktop development builds, signing in again on the same device replaces its previous Remote connection, even after an offline sign-out. On Android, Wi-Fi and USB share one registration. Other devices stay connected.
- **Remote equipment.** In the development build, Remote Link now shows each detected deck under the phone or computer that found it. You can see the deck’s address and Link ID without opening device details.
- **Album grouping.** In the development build, the web library and Network Link now group tracks with the same album title in the same folder, even when album artist tags differ or are missing. Same-named albums in separate folders stay separate. When a track has no album tag, its folder name appears as the album in both the web library and deck menus. Original tags are unchanged.
- **Upload lists and USB exports.** The development build shares simultaneous requests for the same upload list and lets monitoring check active transfers without loading the queue. USB exports can reuse recently verified fingerprints when the file identity and timestamps still match. Background verification slows down when playback is waiting or the host is under pressure.

### 26 December 2026
- **Network Link in the web app.** In the development build, **Direct Link** shows decks on the server’s network. **Remote Link** shows paired phones and computers and their decks. In **Music Library**, select a folder, album, artist, track or playlist count to browse the same menus Resonance serves to the decks. Open a track to see its details without starting playback.
- **Search and browsing under load.** The development build batches incoming distributed search messages and skips unused progress notifications. On Linux, it can slow background scans, searches and folder listings when memory or disk waits rise. Active file transfers use a separate path.
- **Memory use during searches and analysis.** The development build reuses file details across searches and folder listings, caches rhythm data for waveform and export requests, and processes audio in smaller buffers. Background scans can briefly pause before starting more work when memory is tight.
- **Android Network Link.** In the development app, open **More → Network Link** and tap **Start sharing** to register the phone as a Remote on your server. Sharing continues while you browse the app, switch apps or lock your phone. Tap **Stop sharing** in Network Link or its Android notification when you finish to save battery. Wi-Fi and USB-C use the same pairing. We verified server registration and tested Wi-Fi streaming to a simulated deck with the phone locked. USB-C requires Android to recognise a wired IPv4 network and still needs testing with an OPUS-QUAD.

- **Android Search.** In the development app, open **More → Soulseek Search** to find music shared by other users. The search buttons in Discover and Library search your own collection. Soulseek Search follows Discover’s theme. Portrait shows sorting and filters in a sheet with a live result count. Landscape puts filters beside the results. Tracks, Peers and Albums use the same filters, including when you expand a peer. Selected files stay selected when you sort, and filtering them out removes them from the selection.
- **Android Library.** The development app now uses Discover’s styling across Library, artists, albums and playlists. In portrait, artwork and playback controls scroll with the tracks. In landscape, artwork and controls sit beside the track list, with a swipeable album shelf on artist pages. Playlist reordering and removal are under Edit. Cover grids now fit around screen cutouts, and long menus scroll on short screens.
- **Android player.** Now Playing in the development app follows Discover’s layout and your chosen theme. Tempo, key and loudness sit beside the artwork. In landscape, the waveform and playback controls sit alongside the cover or queue. Play, skip, shuffle and repeat stay in reach while you adjust the waveform. The mini player, queue and grid editor use the same theme. Sound Design Studio now uses Discover’s tabs and typography. In portrait, switch between Presets, Tone, Mastering and Creative. On wider screens, presets stay beside the controls as you adjust the sound. Waveform height and beat spacing choices open in the toolbar, keeping the player visible without the dark flash.
- **Incoming search performance.** The development build reads each share search once and shares database work between identical requests that arrive together. It reduces concurrent searches when the server is busy and still checks access for each requester.
- **Android waveform editor.** In the development app, tap Edit next to Grid to open in landscape. Closing the editor restores your rotation preference. The waveform, grid and cues scroll together during playback, with the next section prepared ahead of time. Place beat one, shift the grid in 1 or 10 ms steps, and set up to eight cue points. You can undo changes before saving to Resonance. Turn on Grid click beside Play to hear the grid as you adjust it. The click is now about 8 dB louder, with a higher pitch on beat one of each bar. Closing the editor turns the click off.
- **Android beat grid.** The development player shows beat ticks and optional 16, 32 or 64-beat markers on analysed waveforms. The grid follows the waveform as you zoom and scroll. The app remembers your selection.
- **Android waveforms.** The development player now uses the WebUI’s 3Band colours for analysed tracks. Teal shows bass, orchid shows mids and mint shows highs. Tracks with only overall peaks still show a single-colour waveform. Tap the resize control above the waveform to choose Standard, Large or Studio, or drag it vertically for a custom height. The player remembers your choice. Now Playing and the editor move the waveform and beat grid together, prepare upcoming sections and gently catch up after a missed frame. Zoom from 16× to 256× to follow the playhead. Both views use timestamped playback readings. For original-quality library MP3s, Android requests a precise seek index so jumping through a track keeps the audio aligned with the waveform and grid. The server preserves the original audio without re-encoding it. New offline crate downloads also use the index when available. Drag a zoomed waveform left to move forward or right to rewind. In the full-track view or on the editor’s progress bar, drag directly to a position. Playback jumps there when you lift your finger. Tap the zoom value to return to the full track.
- **Library home.** The development build puts recently added albums above playlists, browsing shortcuts and analysis status. Wide windows show up to 16 covers in one or two rows, depending on the space above the player. “See all” opens Recently Added directly.
- **Upload recovery after reconnecting.** The development build checks that the server is responding before resuming queued uploads. If the connection fails, new attempts wait and restart gradually when it recovers. Uploads already in progress can continue.
- **yt-dlp download history.** The development build records the source subscription separately from the uploader. Downloads groups recovered tracks under their original subscribed channel, even when the replacement came from another uploader. You can sort channels, see completed and skipped track counts, and show only failed jobs.
- **Room reconnects and Bridge refreshes.** The development build spaces out automatic room joins and skips duplicate roster updates. Bridge now loads track details only for export candidates and saves verification results for reuse after restarts. It still checks the audio before reusing saved results.
- **Responsiveness during background work.** The development build now shares repeated metadata status checks, pauses background scans briefly when the server is busy and cancels queued work in smaller batches during shutdown. When a browser check fails, diagnostics now report whether the app responded to a separate connection check.
- **Android Bluetooth playback.** The development build sends known track lengths and separate artist and album fields for each queued song. It also supplies cover images for Now Playing and thumbnails for the current track and up to five upcoming songs. We verified the metadata and images on Android. What appears in the car depends on its Bluetooth support.
- **OPUS-QUAD browsing and settings.** The Folders view now takes you straight to each track’s source folder, with parent paths to distinguish duplicate names. My Settings groups live captures by deck and highlights the selected profile.
- **Wireless deck profiles.** Remote Link can build a profile without a USB drive using the settings a connected OPUS-QUAD reports. The editor labels observed values separately from saved preferences and defaults. Availability depends on deck state and packet format. This development feature captures a partial snapshot.

### 25 December 2026

- **NetworkLink playback.** Direct LINK can keep serving verified tracks already in the deck catalogue when the export worker is unavailable. Changed or removed tracks still fail validation. Verified in development with concurrent track loads.
- **NetworkLink browsing.** Artists, albums and folders are available alongside tracks and playlists. Players with limited browse tabs can also reach these views through Playlists. Album tracks follow disc and track order. Verified in development using simulated deck requests.
- **My Settings in Remote Link.** Administrators can combine device settings received from an OPUS-QUAD with player settings imported from rekordbox USB files. Remote Link checks file integrity, previews editable settings and saves a named profile. It checks deck readiness before sending player settings. Development tests covered file import and simulated LINK exchanges. On-demand player backup and applying settings on hardware remain unverified.

### 23 December 2026

- **NetworkLink compatibility and diagnostics.** Direct LINK now answers an additional OPUS-QUAD connection request and recognises the player’s filter switch without clearing the current browse list. The logs now distinguish unsupported browse requests, missing or incomplete replies, and normal empty lists. They include request numbers and timing to help investigate deck issues without recording search text or audio. Administrators can also request a live catalogue refresh for troubleshooting and check when it finishes. Verified in development.
- **Deck browsing and cover art.** Direct LINK now returns the selected track’s position in the current playlist or sorted list when a player requests it. Quad and streamed library covers now use square thumbnails so widescreen artwork with side bars fills the display. Browsing and covers were verified on an OPUS-QUAD in development. In development tests, Direct LINK served seek tables, waveform previews and cover art from memory and skipped cue and marker attachments when choosing a cover. Audio read-ahead reduced delays when loading two tracks from a network share.
- **Standalone Direct LINK.** Resonance now prepares the track catalogue and caches stereo waveforms in the background while decks are off. Once preparation finishes, connecting a player no longer triggers a wait for the initial export. Verified in development.
- **Web waveforms.** The player now uses a single 3Band view, with zoom, height and beat grid controls still available. The Library’s small previews match the player’s teal bass, orchid mids and mint highs. The colours adjust to light and dark themes. Verified in development.
- **First beat placement.** Basic analysis checks for repeated kick attacks even under sustained bass. During a gradual fade-in, it looks back up to four beats so a louder later kick won’t displace the start of a steady rhythm. When a track opens without drums, the Library and USB Export can count back from the first steady kick to keep 16, 32 and 64-beat phrase markers aligned. Resonance can now recognise a long, quiet outro that fades to silence after a steady beat. It keeps timing warnings when it detects a returning kick, a competing pulse or an abrupt cut in that outro. The grid editor keeps the original tracker notes separate from the verified timing. The player can also count forwards and backwards from a clear return after a breakdown to correct phrase markers that are one beat early or late. Manual grids stay in place. Verified in development.
- **Audio checks before import.** A download can play for six minutes and still contain nothing but silence. Resonance now decodes new Soulseek music and yt-dlp audio before adding it to the library. It checks for decoding errors and near-silence throughout the track, and compares the playing time with the source duration when available.
- **Mobile chatrooms.** The room list shows the latest available message. Opening a room updates its unread count, and both Back controls return to the same chatroom list.
- **Library storage.** Resonance now uses PostgreSQL for all server records. The managed Linux version bundles PostgreSQL 18 and runs it with the app. Mobile favourites and play history for device tracks stay in private files on the phone.

### 15 December 2026

- **USB Export** and **[Remote Link](docs/screenshots/network-link.png)** (formerly Network Link) now accept verified Basic analysis.
- **[New tracks only](docs/screenshots/preparation.png)** lets you prepare new arrivals while keeping older tracks in the queue for later.
- **[Library](docs/screenshots/library.png)** adds a Home shortcut and lets you pause or resume playback from the active track.
- **Live Map** opens with the available peers in view and respects your zoom and position as updates arrive.

## What Resonance does

Resonance indexes the music folders on your server and streams the same collection to your browser or phone. You can find new music through Soulseek, organise it alongside your existing files and take a playlist from the first listen through to a rehearsed DJ set.

### Build a music library

Browse by artist, album, folder, genre or year. **Back** retraces your steps through the library, and reopening it restores your view in each browser tab. Use **Home** to jump to the library overview. Folder, genre and year lists keep your scroll position as analysis results arrive.

Pause or resume the active track from its row without rebuilding the queue, or download the original audio from the track menu. Playing a track uses saved measurements and leaves analysis jobs to you or the background queue. If the waveform is missing, choose **Analyse** in the empty preview. The row border shows activity while existing measurements stay visible. In the dock, **Waveform** sits beside the artwork and playback status appears next to the timer.

Use a **smart crate** for a collection that changes with your library, such as newly added tracks between 135 and 140 BPM. Use a **playlist** when the exact tracks and their order matter. Share a playlist by token link, export it as `.m3u` or download a `.zip`.

### Prepare and edit tracks

1. **Analyse the audio.** Basic analysis measures BPM, key, loudness and waveform peaks. With additional workers, Enhanced analysis adds beat and downbeat timing, genre, energy, vocals and phrase estimates. Custom enhanced lets you choose measurements.
2. **Check the rhythm.** Zoom up to 256× and compare kick attacks with bass, mids and highs. Nudge the grid, tap a tempo, add tempo anchors and audition loops. Undo or redo edits before saving.
3. **Mark the mix.** Label up to eight cue points on beats or at the playhead. You can also save automatic suggestions as listening bookmarks and include them as USB hot cues.

**Track Analysis** shows coverage, waiting jobs and failures. Under **Overview → Background auto-analysis**, turn scheduling off, select **New tracks only**, then turn scheduling back on. Only tracks first indexed after you selected the option will run. To include the backlog again, clear the option while scheduling is off.

### Plan and rehearse a set

Arrange tracks in **Set Planner** and choose a master tempo, or start with the first track’s BPM. Preview the outgoing and incoming sections side by side, then step through the handovers in full-set rehearsal. The player flags missing analysis, genre conflicts and transitions where tempo sync is unavailable.

### Listen on the web and on mobile

- **Resonance Studio** remembers separate headphone and speaker settings. Tune the eight-band EQ, adjust dynamics and stereo width, and compare the processed sound with the original at matched levels.
- **Android and iOS** offer server browsing, background playback, playlists, offline crates, preparation notes and listening bookmarks. Android can also copy local audio to a folder or USB drive.
- **Casting** uses DLNA on the web and Google Cast in the mobile apps. Resonance can also serve a library over DLNA/UPnP.

### Take a set to DJ equipment

USB Export and Remote Link prefer complete Enhanced results when available. Basic analysis also qualifies when Resonance verifies the full audio decode, a usable beatgrid and all waveform bands. A Basic export can proceed without a detected key, vocal regions or phrase labels. If results are missing or stale, choose **Analyse tracks needed for export**. Check the first beat of any estimated grid before using sync.

| Workflow | How it works |
| --- | --- |
| USB Export | Prepare a playlist, smart crate or folder for classic or OneLibrary players. Select a drive on a paired computer. Resonance Remote writes and verifies the files after you confirm. |
| USB Library Manager | Read an attached drive’s classic database, filter by playlist and check for missing audio or analysis files. On supported Macs, add sets to an existing dual-library drive. |
| Remote Link | Serve prepared tracks directly from the backend on the players’ LAN, or pair a computer running Resonance Remote at another venue. See local and remote equipment in one view. |

Open **About Resonance Remote** from the menu bar or system tray to check the installed version. Automatic updates can install while Remote Link is idle. They wait at least five minutes after the last audio read or deck playback report. USB transfers, prepared exports awaiting a write and library sync also delay installation.

**DJ hardware support is experimental.** USB and LINK EXPORT support vary by model. Physical browsing, loading, playback and cue behaviour still need validation. Android’s file copy does not create a DJ database.

### Find music and manage the server

- Search Soulseek, browse shares, manage transfers and chat in rooms or private conversations. Uploads are grouped by recipient and folder. Interrupted requests can wait for a recipient to reconnect.
- Use **Live Map** to locate peers. The map shows one world at any panel size, and its controls and peer reports follow the workspace theme.
- Edit tags, look up metadata, check for duplicates, convert audio and manage `yt-dlp` subscriptions.
- Manage accounts, roles, sessions and API keys. Monitor transfer queues, analytics and logs. Resonance requires PostgreSQL. The managed Linux release starts and stops its bundled PostgreSQL 18 server automatically, so you don’t need a separate database container.
- Connect remote transfer agents, set speed limits and quotas, or integrate webhooks, scripts, Prometheus and Grafana Loki.

## Screenshots

The web gallery was captured on **14–15 December 2026** in Midnight and Daylight. It uses selected tracks and their saved waveforms, with example sets, queue data, computers, drives and players. Select any image to see it at full resolution.

| Albums | Tracks |
| :---: | :---: |
| <a href="docs/screenshots/albums.png"><img src="docs/screenshots/albums.png" alt="Daylight album browser with artwork, sorting and an alphabetical index" width="460"></a> | <a href="docs/screenshots/library.png"><img src="docs/screenshots/library.png" alt="Tracks with waveform previews, keys, tempos and the docked player" width="460"></a> |
| Browse by cover or jump to a letter. | Seek through a song while browsing. |

<details>
<summary><strong>Waveforms, cue points and Studio</strong></summary>

| Cue points | Resonance Studio |
| :---: | :---: |
| <a href="docs/screenshots/cues.png"><img src="docs/screenshots/cues.png" alt="The Cues panel with a labelled cue snapped to a beat" width="460"></a> | <a href="docs/screenshots/studio.png"><img src="docs/screenshots/studio.png" alt="Resonance Studio with headphones selected, presets and EQ sliders" width="460"></a> |
| Mark the bass swap on the selected beat. | Compare tone settings for headphones and speakers. |

</details>

<details>
<summary><strong>Smart crates, conversion and analysis</strong></summary>

| Smart crates | Converter |
| :---: | :---: |
| <a href="docs/screenshots/smart-crates.png"><img src="docs/screenshots/smart-crates.png" alt="Automatic collections grouped by tempo range and genre" width="460"></a> | <a href="docs/screenshots/converter.png"><img src="docs/screenshots/converter.png" alt="Daylight audio converter with one folder selected and output format choices" width="460"></a> |
| Browse tracks that match a rule. | Review the format and quality before replacing files. |

| Track Analysis | Preparation |
| :---: | :---: |
| <a href="docs/screenshots/track-analysis.png"><img src="docs/screenshots/track-analysis.png" alt="Library coverage for BPM, key, waveform, loudness and enhanced measurements" width="460"></a> | <a href="docs/screenshots/preparation.png"><img src="docs/screenshots/preparation.png" alt="Background analysis settings and the queue of prepared tracks" width="460"></a> |
| See which measurements are available. | Limit background analysis to new tracks and inspect the queue. |

</details>

<details>
<summary><strong>Set planning, rehearsal and export</strong></summary>

| Set Planner | Mix compatibility |
| :---: | :---: |
| <a href="docs/screenshots/set-planner.png"><img src="docs/screenshots/set-planner.png" alt="Six-track set with a fixed 140 BPM master and five handovers" width="460"></a> | <a href="docs/screenshots/mix-preview.png"><img src="docs/screenshots/mix-preview.png" alt="Outgoing and incoming waveform sections with a genre warning" width="460"></a> |
| Build the running order and review each handover. | Check the outro against the next intro. |

| Full-set rehearsal | USB Export |
| :---: | :---: |
| <a href="docs/screenshots/set-rehearsal.png"><img src="docs/screenshots/set-rehearsal.png" alt="Full-set rehearsal with five selectable handovers and highlighted transition windows" width="460"></a> | <a href="docs/screenshots/export.png"><img src="docs/screenshots/export.png" alt="USB Export with an example saved playlist, paired laptop and drive selected" width="460"></a> |
| Review each transition and check sync availability. | Choose a playlist and its destination. |

</details>

<details>
<summary><strong>USB library inspection and Remote Link</strong></summary>

These examples use simulated equipment and a sample USB inventory.

| USB Library Manager | Remote Link |
| :---: | :---: |
| <a href="docs/screenshots/usb-library.png"><img src="docs/screenshots/usb-library.png" alt="USB Library Manager showing two example playlists and the audio and analysis file checks" width="460"></a> | <a href="docs/screenshots/network-link.png"><img src="docs/screenshots/network-link.png" alt="Remote Link showing simulated local and remote DJ equipment" width="460"></a> |
| Inspect the files referenced by a drive. | See which computer discovered each player. |

</details>

### Android and iOS

The native app screenshots are from **21 October 2026**, using a Pixel 9 emulator and an iPhone 17 simulator. They show an earlier development build.

| Android | iOS |
| :---: | :---: |
| <a href="docs/screenshots/mobile/android/albums.png"><img src="docs/screenshots/mobile/android/albums.png" alt="Android Resonance app with album artwork tiles and native navigation" width="240"></a> | <a href="docs/screenshots/mobile/ios/albums.png"><img src="docs/screenshots/mobile/ios/albums.png" alt="iOS Resonance app with album artwork tiles and native navigation" width="240"></a> |
| **Android library** | **iOS library** |
| <a href="docs/screenshots/mobile/android/player.png"><img src="docs/screenshots/mobile/android/player.png" alt="Android full-screen music player with artwork, waveform, BPM, key and LUFS" width="240"></a> | <a href="docs/screenshots/mobile/ios/player.png"><img src="docs/screenshots/mobile/ios/player.png" alt="iOS full-screen music player with artwork, waveform, BPM, key and LUFS" width="240"></a> |
| **Android player** | **iOS player** |

More native screens are available in the [Android](docs/screenshots/mobile/android) and [iOS](docs/screenshots/mobile/ios) galleries.

## Architecture

| Component | Role |
| --- | --- |
| ASP.NET Core and SignalR | Serve music, manage the catalogue and transfers, and send live updates to connected clients. |
| React and React Native | Provide the web workspace and the Android and iOS companion apps. |
| PostgreSQL | Store library records, account data, queue state and history. Audio stays on your storage. |
| Optional analysis and export workers | Calculate enhanced measurements and prepare player databases. |
| Resonance Remote | Connect the web app to USB drives and DJ equipment on another computer’s network. |

## Security and privacy

Resonance is self-hosted: your database, credentials, catalogue, and media remain on infrastructure you operate. Soulseek is a peer-to-peer network.

## Project lineage

Resonance is a modified version of [slskd](https://github.com/slskd/slskd). It is independent of the original project and retains its AGPL obligations, attribution, and additional terms. The fork has its own name, visual identity, feature direction, and Soulseek client identifier. The complete terms are in the public [LICENSE](LICENSE).

Source-level change history and third-party attribution are kept with the private project files.

## License

Licensed under the **GNU Affero General Public License v3.0 with Additional Terms**. See [LICENSE](LICENSE) for the complete terms.
