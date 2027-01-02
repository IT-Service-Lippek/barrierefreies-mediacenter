# MediaCenter · User manual · Windows 2.76.5

[Deutsch](de.md) · **English** · [Français](fr.md) · [Español](es.md) · [Italiano](it.md) · [Nederlands](nl.md) · [Polski](pl.md)

Press F1, select the online manual and press Enter to open it in your browser. Help topics are also available offline. Some examples show the German interface.

[Latest version](https://github.com/IT-Service-Lippek/barrierefreies-mediacenter/releases/latest) · [Prices and licences](https://it-service-lippek.de/produkt/barrierefreies-mediacenter/)

## MediaCenter for everyone

[Contents](#contents)

Play your favourite songs for friends tonight. Catch up on a series tomorrow. On Monday, pick up your audiobook where you left off. Choose one task to get started. You can always press **F1** to return to Help.

- [Play music or watch a series](#music-and-series)
- [Keep the picture beside the channel list](#watch-tv-while-browsing)
- [Find captions and sign language](#captions-and-sign-language)
- [Navigate by sound](#screen-readers-and-audio-description)
- [Change text size and contrast](#text-size-and-contrast)
- [Read a DAISY book](#daisy-audiobooks)

### Music and series

**Be the DJ tonight.** Press **F4**, choose your media sources and enable Spotify. Open **Online media → Spotify**. Sign in through **Manage** if prompted. Open a playlist and press **Enter** on the first song. Press **Esc** to return to the list. Availability depends on your account and the service.

**Missed an episode?** Open a broadcaster’s library, search for the series and choose an episode by title or date. Under **Settings → General → Playback** you can turn on automatic playback of the next episode. When the player reports the end, you have ten seconds to press **Esc** to stop the next episode from starting.

### Watch TV while browsing

In **Live TV**, open **Customize Live TV view** and select the list with a preview. Drag the divider to give the picture or channel names more space. Show the current and next programme in the channel list. You can keep spoken announcements shorter than the text you see.

### Captions and sign language

If you are deaf, hard of hearing or watching with the sound off, try filtering the broadcaster’s library by subtitles or sign language. Choose the matching edition. For a local video, open the context menu during playback and choose a subtitle track. If the track is missing, try loading a matching SRT file where supported.

**Alt+U** switches spoken subtitles on or off. For on-screen text, select the subtitle track.

### Screen readers and audio description

Press **F1**, open the setup assistant and select **Accessibility**. **Tab** goes to the next control, **Shift+Tab** goes back and **F6** moves to another area. Start with short announcements. Turn on list positions if you want to hear where you are in a long list.

![Accessibility is selected on the left. On the right you can choose announcement length, hints, list positions and programme information.](bilder/ansagen-en.png)

Audio description tells you what happens on screen between lines of dialogue. Select the corresponding audio track or search for a described edition. Availability varies by programme.

### Text size and contrast

Try the large text layout in **Live TV → Customize Live TV view**. Search Settings for font size and appearance. Compare light and dark themes on the same list. Check that you can see which channel is selected from your usual seat.

### DAISY audiobooks

A DAISY audiobook lets you jump to a chapter or, if the book has page markers, a page.

1. Go to **My media library → DAISY** and choose the option to open a book.
2. Select the complete ZIP file. For an extracted book, select **ncc.html** or the **.opf** file inside its folder. Keep the audio files in place.
3. Pick a chapter and select **Play**. Try the page list if available.
4. Save a bookmark for a passage you want to hear again. Next time you open the same book, choose **Resume**.

**No chapters?** You may have opened a single MP3. Open the complete book with its navigation file. DAISY is included in Free.

## Contents

- [Getting started](#getting-started)
- [Installation and updates](#installation-and-updates)
- [TV and recordings](#tv-and-recordings)
- [Online services](#online-services)
- [Your media and music](#your-media-and-music)
- [Network and backups](#network-and-backups)
  - [User management](#user-management)
  - [Web server and network](#web-server-and-network)
  - [External HTTPS access](#external-https-access)
  - [Domain validation method](#domain-validation-method)
- [Downloads and video formats](#downloads-and-video-formats)
- [Licences and support](#licences-and-support)

## Getting started

![The online manual is selected in the F1 menu. Open and Close are below the list.](bilder/f1-en.png)

### Setup wizard

F1 · Setup wizard

Every step is optional. Press Tab to reach the fields. Choose Save and continue to apply changes or Skip step to keep the previous values. Esc saves your place.

Press Esc or select Resume later via F1 to start using MediaCenter now. Reopen the wizard with F1. Resume at next startup opens it once the next time you start MediaCenter. If you show the wizard at every startup, you can still open it via F1 at any time.

When you reopen the wizard, resume at your last step or start from the beginning. Your saved settings stay in place. Finish clears only the saved position. If the source is no longer available, the wizard returns to source selection.

Select sources with Space and save your choices to see the relevant steps. For Vu+, select the M3U and Enigma2 option. Clearing a source keeps your account and saved content.

Free works without a purchase. Request a trial or activate Pro here. After activation, open Choose sources to enable more sources. Provider subscriptions are separate.

Ctrl+K · Home and commands. Shift+F1 · Context help.

![Select a step on the left and check the sources on the right. Save or skip the step below.](bilder/setup-en.png)

### Controls

Use arrow keys to select areas, Right to expand and Left to collapse. Tab moves directly into the content list; Shift+Tab returns. Enter plays immediately; the context-menu key opens more actions. F6 changes control groups. Enable list positions under Accessibility. Enter activates buttons and expands or collapses tree branches. After categories and contents, Tab also reaches the remaining controls. Ctrl+F searches all settings tabs. Choose a result with the arrow keys and press Enter to focus the setting. Under General → Playback, you can have stations play as you navigate.

![F1 opens help, F2 opens diagnostics and F6 moves to the next control group.](../bilder/tastenkuerzel.png)

### Voice input

Press Ctrl+Shift+M or select Start voice input. Speak when prompted. Edit the text and press Enter to run a command or copy the text to search. Press Enter again to search online. Choose a search-only mode for words like Pause. Escape cancels. Available commands lists commands and sections.

Enable continuous listening under Accessibility to say “Media Center louder”, “Media Center pause” or “Media Center search”. Commands take effect immediately. “Media Center microphone off” pauses listening until restart. Ctrl+Shift+F8 pauses or resumes it. Disable it permanently in settings. Dialogs suspend continuous listening. Background playback controls require separate permission. Other voices and speakers may trigger commands. Uses local Windows speech recognition for the interface language. No audio is saved.

### Arrange the navigation tree

Drag an item before or after another item in the same group. Or press Shift+F10 and choose to move up, down, to the top or to the bottom. You can also move top-level groups. The order is saved. Reset order in this group affects only that group.

### Dividers, sources and components

F6 moves between groups. In the dividers group, Tab moves between visible dividers. Left and Right adjust width. Up and Down adjust height in stacked views. NVDA announces the new position. First start selects all sources available with your licence. For browser sources, opening an item launches your browser. Select TSDuck under Components to scan local TV tuners. Each download and installation phase is announced once, followed by percentages when available. Choose Read progress for full details.

Read progress works even when only important messages are enabled. Local photo AI reports one overall download percentage.

### Choose navigation tree announcements

Under Settings → Accessibility, choose position, level, both or none for the navigation tree. Top-level groups are at level 1. Press Right to expand a group, then Down to reach its first item at level 2. Positions count only visible siblings. The setting for positions in other lists is independent.

![The active screen reader and short announcements are selected. Checkboxes below enable programme and film descriptions.](bilder/options-en.png)

![Short announcements and the audio description track are selected.](../bilder/barrierefreiheit.png)

### Messages below the information panel

The description stays visible. This does not affect the status bar or speech.

- Only errors and critical warnings
- Include important messages
- All messages
- No pop-ups

#### Read programme details while browsing the guide and live TV

Read film, series and episode descriptions aloud

Pause on an item to hear its description if available.

[Back to contents](#contents)

## Installation and updates

### Manual Windows update

When you open a newer installer, it shows the installed and new versions. Use the arrow keys to choose an update or a new portable copy in a separate folder. Press Tab and Enter to continue.

An update keeps the existing folder. Choose No to update only MediaCenter. Choose Yes to also update the tools managed by setup for all users. Other apps can use these tools and they remain installed after removal of MediaCenter. Both choices preserve your database and settings.

### Installation folder

The x64 setup installs under %ProgramFiles%; user data is under %AppData%\BarrierefreiesMediaCenter. Portable mode keeps it beside the program. Optional DPAPI protects sensitive fields for the Windows account; use password-protected export to migrate. Replace databases only with the app closed.

### Licence / Application updates

The licence button on the home screen shows your edition and opens licence management. In Settings → Updates you can turn startup update checks on or off. Available updates appear on the home screen. Free opens the public downloads page. In Pro, “Update now” installs the verified update in the current folder and restarts MediaCenter, including the portable edition. While the update downloads, press Escape, choose Cancel or close the window to stop it. Your current version stays installed. You can start the download again.

### Choose an update channel and version line

In Settings → General → Program updates, choose stable releases or include betas and release candidates. By default you receive stable releases for the installed major version. Stay on the current minor line to receive patches for that line. Both startup and manual checks use your choice. After leaving beta, the next eligible stable release is offered. A new major version requires a separate installation.

### Microsoft Edge WebView2

Setup and MediaCenter check the runtime used by embedded players such as Joyn, Spotify and Audible. If WebView2 is missing, choose “Install WebView2” or postpone with “Later” or Esc. Downloading from Microsoft requires internet access. Even in portable mode, the runtime is installed in Windows on this PC.

Press F2 and select “Microsoft Edge WebView2” in the results for the status and version. If missing, press Enter or use the install button. The check runs again afterwards. If the WebView2 loader is missing or damaged, repair MediaCenter.

### Tool updates

In Settings → Updates → Additional tools, choose an interval of 1 to 365 days. The default is 7 days. You can also check at each launch and after a MediaCenter update. Choose whether to ask before installing, install automatically, notify only or install automatically only after MediaCenter updates. Choose Later or press Esc to postpone. Open the versions, updates and progress dialog to install later. Missing tools, manually managed files and VLC setup are excluded from automatic installation. Read progress announces the detected versions when finished.

### Filter checks · Photos by AI description

Press F2, then Shift+Tab to filter diagnostics by issues or changes since the last complete check. Open the component update report for versions and disk space. After a local update you can restore a saved previous version if its files are unchanged.

#### Pro · AI description length

In Photos press Ctrl+Shift+P to set length and optional text recognition. Local AI uses the app language and can make mistakes. Press Shift+F10 for a crop or use Photo tasks to regenerate suggestions for the current view or collection. Remaining time is estimated after the first photo. Compare texts and choose for each photo. Esc defers your decision.

#### Photos by AI description

Search saved descriptions of photos loaded on the PC. All search words must match.

Use #photos on the home network to search by description. Results show file names, saved descriptions and any appended text. An administrator must grant photo search separately to other members or their groups.

### Missing auxiliary programs

Select missing tools at startup and confirm. No download without confirmation. F2 shows diagnostics and versions. Focus goes directly to the results. Press Esc once to return to the main window. You can turn off additional screen reader hints under Settings → Accessibility. F4 has access-check buttons for TMDB and SubDL; edited keys return to Not checked. Network failures are distinguished from invalid keys. The tool check shows installed and missing components.

[Back to contents](#contents)

## TV and recordings

### TV and providers

Xtream normally downloads XMLTV every twelve hours. The guide and archive work locally. Public broadcaster context menus can look for the current programme in the media library, optionally with audio description. Check that available versions match the programme. Active providers appear individually; the combined view is optional in Settings.

### Enigma2 (Vu+ / OpenWebif)

Enable OpenWebif on your receiver and connect it to your home network. Enter its address and check channels before saving. TV and radio come from the receiver’s bouquets. Recordings are saved on your PC. Receiver timers stay unchanged.

Enter an address such as http://vuplus.local or an IP address. Include any custom web port in the address. The streaming port is usually 8001. Without XMLTV, MediaCenter uses the OpenWebif guide. Use only on a trusted home network. HTTP sends credentials unencrypted, including for authenticated streams.

### Save a Live TV view and customize screen reader speech

In Live TV choose Customize Live TV view. Choose More channels, List with preview, Large print or My view. Enter percentages for navigation and video. The channel list gets the remaining width. Zero hides the video column. Save your changes. Moving a divider with a mouse or the arrow keys also saves My view. Under Visible channel row choose Now and Next. In the screen reader group choose Now and Time remaining for a shorter announcement. The channel name is always included.

![Navigation is on the left, channel groups in the middle and twelve sample channels on the right. Welt der Berge is selected.](../bilder/live-tv.png)

### Use the programme timeline with the keyboard

Open Programme timeline in Live TV. To compare the evening schedules, select Favorites only and 20:15. Up and Down change channels at the same time. Left and Right change programmes. The screen reader gives the channel, times and title. Enter opens actions to watch the channel live or record a current or future programme. Escape closes the menu and then the timeline. No programme data marks a gap in the guide.

### Multiview and personal prime time (Pro)

Check two to four Live TV channels with Space and open Multiview (Pro). Press 1 to 4 or use a channel’s audio button to hear it. Each picture reports its connection status. Escape closes all Multiview streams. Choose Set prime time (Pro) in the timeline and save your preferred time. The time button jumps to it on the selected date. The default is 20:15.

### Playback options · waipu.tv · RTL+ · Joyn · Media libraries

Choose Home under waipu.tv and press Enter. Use the arrow keys to select a live recommendation and press Enter to play the channel. “Search waipu.tv” searches for the title. The website preview setting stays unchanged.

The Playback options button opens a menu. From the list, you can also press Shift+F10 and choose Playback options. Depending on your plan, programme and player, you can restart, switch audio tracks or toggle subtitles. Alt+A opens the audio tracks in the embedded TV player. Right Arrow opens a submenu. A tick marks the current track. Press Enter to confirm or Esc to go back one level.

The Playback options button controls the current video even if you move to another list item. RTL+ and Joyn decide which controls are available. For live streams in the standard player, the programme start must be known and still buffered. If a video from a media library lacks the language you want, try “Play with different quality or audio”.

Under “Defaults for this source”, choose your preferred audio track and whether to show subtitles automatically. “Use general setting” follows your accessibility settings. Alt+B plays from the beginning when available. Ctrl+Shift+U shows or hides subtitles. Alt+U still controls the subtitle reader. “Video quality” lists available options. Press Shift+F10 in a list and choose “Title details”. Read line by line with the arrow keys. Use the channel context menu to search within that channel. For public YouTube channels the search covers loaded entries.

### Guide and recordings

Open Guide and recordings in the guide or PVR. Shift+F10 opens programme actions. Searches include the local guide and programmes already loaded from Zattoo, waipu.tv and Joyn. Reruns have the same title and a later start. Audio description requires a recognised label.

Press Space to adjust the selection before confirming. In the calendar, mark future individual recordings for cancellation. Check external changes with your provider. The log shows up to 500 actions. Retrying checks the status first. Joyn is read-only.

Keep MediaCenter open and load channels for reminders. Choose 5, 10, 15 or 30 minutes. Optional switching happens at reminder time. Guide view and announcements controls the side list, initial view and spoken details.

### Guide beside the channel list and multiple recordings

On Zattoo and waipu.tv, Now includes the next programme when available. Prime time uses your chosen time. Select “Show guide alongside channels” to open the selected channel’s guide. Tab moves to the guide and Esc returns to the channels. The Joyn guide is read-only.

When programmes are checked, Enter opens the selection for review. Press Space to check individual programmes on Zattoo and waipu.tv. Use Shift+F10 or Tab to reach “Schedule marked programmes”. Check the channel, date and time, then confirm. Results appear next to each programme. Check unconfirmed requests with the provider before retrying. In the side guide, press Shift+Tab to reach the channels and Tab for the selected channel’s guide. Your selection stays checked across channels. Press Shift+F10 for “Clear all guide selections”. Esc closes the guide and clears the selection. Multiple selection is also available in the local guide, grid and guide search.

### Recordings

In PVR recordings, press Space to check a recording. Ctrl+A checks all visible rows and Ctrl+Shift+A clears the checks. Use the context menu to cancel, remove or convert eligible recordings. Choose explicitly whether to delete local files too. Available programme details from the guide are kept with the entry.

### Series, archives and online lists

Enter opens episodes or archived broadcasts. Escape or Backspace returns to the parent. Use Space to check series or episodes and Alt+D to queue them. Continue down at the end to load more. Set the page size in source settings. New subscription videos load in channel batches. Status checks use the existing login. History and recommendations open in the browser or as lists with your cookie file. Open a programme group for its episode count.

[Back to contents](#contents)

## Online services

### Online media

Media libraries and YouTube open with an overview. Search or enter an address. More actions contains sign-in and web tools. An explicit cookie file enables supported account content; confirmed access is displayed. Browser sign-ins are not read automatically.

### Category / broadcaster

Categories are on the left, contents on the right. Enter or a click opens a category. Tab moves to contents; Shift+Tab returns. Sign-in status can be checked. A cookie file is required; browser sign-in is not imported automatically.

### waipu.tv

Enable waipu.tv in the F4 source selection. Under Online media → waipu.tv, choose channels, favorite channels, recordings or watchlist. Enter loads the list. If prompted, sign in in the separate window. Tab moves between fields, Alt+F4 cancels. After signing in you return to the list. Select a channel with the arrow keys and press Enter. The channel plays in the MediaCenter video area. Focus stays on the list. Press Enter again or use the playback controls to pause and resume if your plan allows it. Volume, Stop and full screen (F11) work as usual. “Manage on waipu.tv” opens the website on request. Press F6 there to reach Back to MediaCenter. Esc returns from the list to the sections. Use the context menu to refresh a list or open that section on waipu.tv. On shared PCs, sign out in the player before closing. Press F5 in the tree or lists to check sign-in. Ctrl+F5 reloads the current list. Shift+F10 opens the context menu with available actions. The status refers to sign-in within MediaCenter. Available channels depend on your plan.

### Zattoo

Enable Zattoo in the F4 source selection. Under Online media → Zattoo, choose channels, favorite channels or recordings. Press Enter to load the list. If prompted, sign in directly with Zattoo. Tab moves between fields and Alt+F4 cancels sign-in. Select an item with the arrow keys and press Enter. Esc returns to the sections. This integration is experimental. Lists depend on the web player and your plan. Use “Manage on Zattoo” to check the selection and sign out on shared PCs. F6 takes you to the button to return to MediaCenter. Press F5 in the tree or lists to check sign-in. Ctrl+F5 reloads the current list. Shift+F10 opens the context menu with available actions. The status refers to sign-in within MediaCenter. Available channels depend on your plan.

### Zattoo · waipu.tv · Channel guide (EPG)

Select a channel or favourite on Zattoo or waipu.tv. Press Shift+F10 and choose Channel guide (EPG). Use Up and Down to choose a programme. Tab takes you to Now, your prime time and the day controls. The guide day starts at 4 am. Coverage depends on the provider. Press Enter or Schedule recording to review the options. A recording is requested only after you confirm. Press Esc to close.

### Zattoo · waipu.tv · Manage recordings

In Channels or Favourites, choose Now or Prime time. Zattoo and waipu.tv show the programme and its start and end times. The TV guide defaults to 20:15. Pro users can change that time there. Joyn jumps to the programme if the guide lists it. In Zattoo and waipu.tv, Shift+F10 also offers Set prime time.

Press Shift+F10 to schedule or manage recordings. Select a programme and, if offered, one episode or the series. Confirm your choice. The provider stores recordings. Your plan and channel rights determine which actions are available. If an action is missing, open the player. F6 takes you back. Refresh Recordings with Ctrl+F5 to check the result.

In Recordings, press Enter to play an available recording. Press Space to mark playable entries for the queue. If waipu.tv lists several episodes, choose one or press Esc to cancel. Enter opens management for scheduled recordings. Use Shift+F10 to manage completed recordings too. Both providers stream recordings online and do not offer file downloads.

### Spotify, Audible, Amazon Music, Joyn

Use F4 → Select media sources to enable each service. Choose the service under Online media. If needed, use Manage to sign in, then press F6 and choose Back to MediaCenter. The list reloads after sign-in. No data export is needed. Select a section on the left, such as My library, Liked songs or Live TV on Joyn. Enter loads the list on the right. Search filters loaded items. The navigation tree shows your sign-in status. Press F5 to check it or Ctrl+F5 to refresh the list. Home – Recommendations shows the suggestions currently displayed by the service, which may be public. If a notice blocks the list, press Enter to open it, then F6 and Back to MediaCenter to return. Load more items appends another page where available. Enter opens a series or plays, pauses and resumes a playable title. Shift+F10 opens the menu. Esc clears the filter or goes back. Online lists are temporary. Save current page stores a link on this PC. Delete removes local links only. Sign-in, available titles and playback depend on the service and your plan.

Press Enter on an artist, album or playlist to browse its contents. Select a track and press Enter to play. Escape goes back one level. Use “Sign in to Joyn” for your account. Under Live TV, select a channel and press Shift+F10. “Show TV guide (EPG)” lists the available programmes and times. Ctrl+Up and Ctrl+Down adjust the volume. In Spotify and Amazon Music, press Enter on an artist to open the list. Shift+F10 and Play directly start the first available track. For Joyn series, select a season if offered, then an episode. In Settings → General → Playback, you can turn off automatic playback for music and audio CDs and enable it separately for series. When the player reports the end, the next matching entry in the loaded list follows. For episodes, press Escape within ten seconds to cancel. Protected players may not report the end.

After starting playback with Enter, use Up and Down to move through the list. Tab and Shift+Tab move to other controls. If the player allows seeking, press Alt+Right to skip forward or Alt+Left to go back. You can also use the timeline or the list’s context menu. Set the interval under Settings → Accessibility → Audio and audio description. The screen reader announces the new time once the provider confirms the position.

Filter mixed lists by category. On Joyn, browse channels under Media libraries. RTL+ also offers accessible content, documentaries, podcasts and audiobooks. Playback depends on your account. You decide how to respond to notices and cookie prompts. Google sign-in stays in your default browser.

![Spotify sections on the left and four saved tracks on the right. Am Fluss has focus.](../bilder/spotify-listen.png)

### YouTube – public videos

You can enable YouTube in the media source selection in Free. Search for and play public videos without signing in. Google sign-in, your playlists, channel subscriptions and YouTube account history require Pro. Missing tools are offered once at startup. To check again, select More actions → Check additional tools.

### Sign in to YouTube and open your playlists

In YouTube, sign in with Google in your browser to see subscriptions, playlists and new uploads. Enter opens the selection. Shift+Tab returns to the category. Use the context menu in YouTube subscriptions to unsubscribe. YouTube lists are cached briefly; history and membership can be managed on the official pages.

Under “YouTube account and permissions” or “More actions”, disconnect YouTube and YouTube Music. If you also granted history access, choose which connection to remove. The imported list stays on this PC until you explicitly delete it, now or later. This does not change your Google history or Google Drive files.

### Service availability

Press F2 and find Service availability for the last successful shop check and individual entries for YouTube, Google Photos, Google Drive, Spotify, Audible, Amazon Music, Joyn, waipu.tv and Zattoo. Availability is independent of your sign-in and plan. Checks send no account or licence data to the shop. During use the app checks about every five minutes and keeps the last confirmed settings when offline.

A pause affects new requests. Playback and saved sign-ins are preserved. Public YouTube search and local files remain available. F5 reports the reason if provided. An expected end is an estimate. Scheduled maintenance ends automatically. Times are local to your PC.

Recordings and explicitly approved backups deferred for maintenance stay on the PC. After reactivation and a successful check, the running app sends them automatically to the same Google Drive account. Review the job if the file, account or destination changes. For other recording upload errors use Retry upload.

[Back to contents](#contents)

## Your media and music

### My library

Choose sources under F4. Hiding a source retains its data. Completed, verified downloads appear in My library and leave the download queue. Change categories in the context menu. Failed downloads remain available for retry.

### Local media, Chromecast and navigation

Local media groups episodes by series. Enter opens the episodes. Escape returns to the series, then to the tree. Change category in the context menu corrects the classification without moving files.

For Chromecast (Pro), select one file or episode, press Shift+F10 and choose Stream to external device (Chromecast). Select a receiver on the same private IPv4 network. The transfer is unencrypted. Keep MediaCenter open and use Stop to end the transfer. MKV files are converted by FFmpeg during playback, with no seeking.

Ctrl+Alt+Up or Down moves an item within its group. The context menu names the destination. You can change the keys in Keyboard shortcuts. In Photos, press Enter on a picture to read any available camera and lens details.

Press Delete to remove the selected item. The first option keeps the original. For local files you can choose the Windows Recycle Bin instead. This can affect other devices for synced folders. Escape cancels.

### HörMal, podcasts and DAISY

Free includes DAISY and HörMal, including SICHTBAR. The Podcasts section requires Pro.

Online media includes HörMal events, live streams and SICHTBAR. Enter opens a section or plays an episode. Esc goes back. In Podcasts, Enter searches Apple Podcasts. Enter private links only in Add RSS feed. Space marks public episodes for download. Shift+F10 opens the context menu.

Podcast account reads subscriptions from Nextcloud with GPodder Sync or gPodder. Changes stay local. Playback progress is not synced. Private feeds cannot be downloaded or cast. Saved private sign-ins are bound to your Windows account.

In My library → DAISY, open an audiobook ZIP or select ncc.html or the OPF file in the book folder. Keep the audio files alongside it. Choose contents, pages or bookmarks on the left and an entry on the right. Enter plays from there. Reopen the same book to resume.

Leave Private RSS feed selected for personal links. A username and password always make a feed private. Account feeds show the host and a number until opened. Then the podcast title appears. Set a bookmark while listening to a DAISY book. Remove it from the bookmarks context menu. Use official dzb lesen services for loans.

Open DBSV-Inform in your browser, sign in and download a DAISY issue if available. Use Open DAISY book to choose the file in Downloads.

In HörMal, More events appends dates and selects the first new event. Press Up to return to the previous event.

When no book is open, Tab takes you from the tree directly to Open DAISY book. Chapters and bookmarks show page numbers if the book includes page markers. The button after the list and the context menu offer Pause or Resume for the current item. Select a different item to play it.

![The DAISY book lists chapters and pages. Die alte Wassermühle on page 11 is selected.](../bilder/daisy.png)

![The HörMal calendar lists events by date. The last item loads more events.](../bilder/hoermal.png)

![Podcast subscriptions are on the left. Two episodes on the right are checked for download.](../bilder/podcasts.png)

### Play or save audio CD

Open Downloads and select Play or save audio CD. Choose the drive and then Open audio CD. You can enter the title, artist, album, year and genre offline. MusicBrainz lookup is optional.

If the disc and drive support CD-Text, MediaCenter reads the album, titles and artists directly from the disc. Genre text is included when available. Automatic MusicBrainz lookup fills in missing details. Use “Search MusicBrainz now” to replace details read from the disc. Your own edits are kept.

Free saves MP3 at 320 kbit/s with ID3 tags. Other formats and quality settings are available in Pro.

Pro – Choose the bit rate under Quality. MP3 with ID3v2.3 defaults to 320 kbit/s, Opus with variable bit rate to 510 kbit/s and AAC in M4A to 512 kbit/s. FLAC is lossless at all levels. Higher compression may take longer. The default is level 12. The dialog remembers your choice per format until you close it.

Search MusicBrainz now looks up one CD. Search MusicBrainz automatically starts a search now and for each new audio CD until unchecked. It is off by default. MusicBrainz receives the disc ID calculated from track positions. Audio and your edits stay on this PC.

One match fills in the album, artist, year and titles when available. For multiple matches select an edition and choose Use this edition. Your edits are kept. You can also enter the details offline, including genre and individual track artists. All tracks are initially checked. Space toggles a track. Tab moves to its title and then its artist. Shift+Tab goes back. Choose Save checked tracks and a folder. Track numbers are added automatically.

For track searches, the MetaBrainz Foundation logs the disc ID, your IP address and the app version. Audio and your edits stay on your PC. You can turn off automatic searches here at any time. https://metabrainz.org/privacy Use “Search local CD database …” to select a separately created MusicBrainz-CD.sqlite file. This search only reads that file. Keep automatic online search off to stay offline. Enter plays or pauses. Space selects tracks to save. Tab lets you edit the title.

For a CD in the drive or a BIN/CUE image, press Shift+F10 or the Menu key in the track list, or right-click a track. The menu lets you control playback, check tracks, edit the track title and artist and save one track or all checked tracks. Press Esc to return to the list.

Review the format and quality in the same window before saving. In Pro you can change both. Free shows MP3 at 320 kbit/s. Select “Choose folder and save …” and confirm the folder. Cancelling folder selection takes you back to the format settings. Esc returns to the track list with your check marks intact. Press Esc in the list to return to MediaCenter.

In My library, Audio CD opens a drive or BIN/CUE image, even in Free. Hide the entry in the source selection with F4. When local media are enabled, DVD and Blu-ray opens unprotected discs and ISO/IMG images. Under Local media, Music filters audio files. Press Enter to move from the tree to the list. Use the arrow keys to select an action or a listed image and press Enter. Press Escape in the list to return to the tree.

![Tracks 2 and 4 are checked. You can edit the name below the track list.](../bilder/audio-cd-titelliste.png)

![The review shows two tracks in Opus format with a variable bit rate of 384 kbit/s.](../bilder/audio-cd-speichern.png)

### DVD and Blu-ray keyboard navigation

In Local media, press Enter on an unprotected ISO or IMG image. The lists require mpv. Without it, normal playback starts. Shift+F10 offers the default player.

The longest title is suggested as the main feature. Use arrow keys and press Enter to play, pause or resume a title. Tab through chapters, audio tracks and subtitles and press Enter to select. Esc returns from a track or chapter list to titles. Resume uses the saved position. Press Space to check titles, choose Convert selected titles and select a folder.

Use arrow keys and Enter in the original menu. Local text recognition may miss some words and cannot tell which button is highlighted.

In Local media, choose Open disc drive. Insert an unprotected DVD or Blu-ray, select the drive and open the disc. Use Space to check titles. Save titles directly as MKV copies the selection without re-encoding. For an image of the whole disc, choose Save DVD or Blu-ray as ISO in the drive dialog.

### Select audio and subtitles

Quality and audio language are chosen automatically; select other tracks in the context menu. Download settings offers audio description and multiple available audio languages. Subtitle speech starts off; Alt+U enables it. Image subtitles require text subtitles or OCR.

### Photos and albums (Pro)

Open My library → Photos. If the entry is missing, enable Photos under Select media sources. Select an album with the arrow keys. Tab or Enter moves to the photos. Enter opens image information. Escape goes back one level at a time.

From the photo list, press Tab until you reach the divider you want. Left and Right change the column widths. Your screen reader announces the percentages for albums, photos and preview. Escape returns to the photo list. The widths are saved.

On a photo, press the context menu key or Shift+F10 and choose Describe photo with AI. Install the local AI first if required. Press Alt+I to review the result. The menu also includes favourites, albums and slideshow controls.

Expand Photos with Right. Ctrl+E edits details, tags and ratings. Ctrl+Shift+F combines filters. Name a search to create a smart album. Ctrl+Shift+P changes spoken details, music and slides. Shift+F10 opens photo tasks for one photo, visible photos or the collection. Pause, stop or resume unfinished work. Face groups require consent. Matching names merge groups. Switching recognition off erases facial features and group names for this source. Locations are approximate. Export a fresh PNG without metadata. The collection bin keeps the original file.

Analysis stays on your computer. Add GPU support once to an existing caption model. The CPU takes over when needed. Import from separate PC or NAS folders, WebDAV, Immich, Google Photos or OneDrive. Local folders can be checked every five minutes. Copies include metadata.

When you request captions for several photos in one job, the model stays loaded until the job ends. The image context is cleared after each photo. The MediaCenter may reload the model after an error. GPU speed depends on your computer. Double-check numbers and text in photos.

Photo folders also include videos. Use Up and Down to select a photo or video. Enter plays a video. On a photo, F11 opens full screen. Only there do Left and Right change photos. Escape returns to the list. Slideshows and image analysis skip videos.

Press Delete to remove the selected item. The first option keeps the original. For local files you can choose the Windows Recycle Bin instead. This can affect other devices for synced folders. Escape cancels.

### DJ mixer

Ctrl+1 or Ctrl+2 loads deck A or B. Ctrl+Enter crossfades to the selected track, Ctrl+3 to the other deck. Ctrl+4 reads the status, Ctrl+0 stops both decks.

Import the queue and analyse tempo. Optionally select genre and tempo-based mood for Auto-DJ. Each file plays once.

Find outputs before starting. Select separate main and headphone outputs for preview. Changing devices stops both decks.

On a steady beat the mixer estimates timing and tempo. A normal fade works even with an unclear beat or speed changes over 16 percent.

#### Waveform and cue points

Load a track with Ctrl+1 or Ctrl+2. Analyse local tracks first. The waveform shows position and markers. Silence skipping applies on the next load. A manual start point has priority. Server tracks show a position bar.

Choose Cue or one of four hotcues. Set saves the current point for this track. Jump seeks to it. A hotcue also resumes paused playback. Read position and cue reports elapsed and remaining time. Loop repeats 4, 8, 16 or 32 bars in 4/4 from this point if tempo is known. Press again to exit.

Choose the output, then turn on the microphone on the PC before playback. Network speakers receive voice too. Use headphones to prevent feedback. Enable voice recording separately. If disconnected, MediaCenter retries its own stream up to three times. Export local files as M3U8 and save all titles and the mix timeline as separate text files.

#### Web server and network → DJ mixer → DJ sets, track suggestion and volume levelling

Analyse tempo and beat → Match volume of analysed local tracks

Suggest a matching track → Load onto deck A / Load onto deck B

DJ set name → Save DJ set

Saved DJ sets → Load DJ set. Replaces the DJ list and mix settings on the PC. Playback stays stopped.

[Back to contents](#contents)

## Network and backups

### Servers & network

In Settings → Servers & network, select a connection type and add a server or network folder. Enter connects a saved item. Shift+F10 opens its actions and Escape returns to the previous control. Local media and Photos share the same connections. Automatic connections retry after network failures. Disconnect temporarily pauses retries until you reconnect or restart the app. In server lists, Tab moves from libraries to content. Shift+Tab goes back. Enter opens a folder. Escape or Backspace returns one level and restores your selection. “Stay signed in” protects the sign-in token for your Windows account. Otherwise sign-in ends when you quit.

Choose “Test connection” to check access. Press Escape during the test or choose “Cancel operation”. An existing connection stays open. In the server dialog, press Tab after cancellation to return to the test button or after success to reach the connect button. For Jellyfin, you can also choose Quick Connect and confirm the code in a signed-in session.

Leave the optional display name blank to use the server or service name. Network folders use the last folder name. Automatic names are numbered if necessary. You can rename connections under Edit.

On Plex, Jellyfin and Emby (Pro), select a movie, song or episode and choose Download original. Press Space to mark several items, seasons or entire series. Shift+F10 opens the actions. Only visible marks in the current list count. Check the file count before confirming.

The server must allow downloads. Files are saved without conversion. If Plex offers multiple versions, the first is used. Split movies keep their separate parts. In the download folder, look under Filme for movies, Serien for episodes grouped by series and Musik for audio. Existing files are kept. To resume, reconnect to the same server account.

In Jellyfin, Emby or Plex, select a video and choose “Check video quality” on the page or with Shift+F10. MediaCenter measures the connection to this server once using up to 512 KiB. For Plex it reads the start of the video. If Plex returns HTTP 500, MediaCenter tries to read the same sample via the original file download. It does not save a file. If several originals are available, it recommends one that leaves room for speed fluctuations. If speed is unknown, it offers the first suitable version. “Play original” starts the selected original. For conversion, choose “Automatic at playback start” or a fixed quality. Speed is measured once. If measurement fails, choose a quality manually. Each setting is an upper limit. None of the three services guarantees hardware encoding in advance. The server CPU may be heavily loaded. Only “Convert anyway” allows conversion for this playback. Escape cancels. Enter in the video list still plays directly.

Switching between the original and a converted stream keeps your position in the same video. During playback, “Read status aloud” reports the actual resolution in pixels and whether the server is converting the video. x264 is a software encoder. Hardware encoding is reported only when confirmed. Otherwise the encoder may be unknown. Shift+F10 opens the context menu. Chromecast sends the selected title if a suitable file is available. Audio and subtitle tracks control current playback. The confirmed quality change is announced once.

#### User management

Manage users in Settings. Each profile uses the same password on the PC and in the browser. With several accounts, choose a profile at startup. The optional PIN works only in your Windows account. You can save connection settings while the server is running. Restarting signs out browsers and stops browser streams. You can also defer the restart.

**Settings → User management → Set up sign-in for this PC**

Use your MediaCenter account. The PC PIN works only here. Your browser and database still use their respective passwords.

- **Password without saved sign-in**
- **Set a PIN for this PC** — Enter your password and the same new PIN of 6 to 12 digits twice.
- **Remember sign-in for this Windows account** — This profile opens automatically. Anyone using this Windows account can access it. Save on a private PC only.

**Settings → User management → Forget saved sign-in or PIN**

**Settings → User management → Require sign-in even with a single account**

### Media servers, photos and switching devices

Pro supports network folders, DLNA, Jellyfin, Emby and Plex. Optional AI descriptions run locally. Release this device directly from Settings.

### Media server file information

In Plex, Jellyfin or Emby, press Tab to reach the information pane below the list. Use the arrow keys to read resolution, format, frame rate, total bit rate and audio. Only data supplied for the first original version is shown. Playback quality may differ after conversion.

### Web server and network

Under Settings, open user management and create an administrator account with a password of at least 12 characters. The PC and browser share the same account. Start the web server under Servers & network. Open the displayed address in your browser and sign in with your username and password or a one-time code. Keep MediaCenter open.

#### Restart web server

Manage accounts under User management. You can edit settings while the server is running. Then choose Save.

Restart just the web server now? This signs browsers out and ends their streams. No saves for the next server start. Cancel leaves everything unchanged.

#### Install home network certificate for my Windows account

At 127.0.0.1 the connection stays on this PC. Your browser may label HTTP as “Not secure”. For a phone or tablet, select the HTTPS home network address on the PC and verify the certificate.

Your device must trust the certificate on your home network. Check the SHA-256 fingerprint. Use only on a trusted network.

This adds the server certificate shown to your Windows account’s trusted roots. Other programs can trust it too. Check the address and fingerprint. Only confirm on your own PC. Other devices remain unchanged. Continue?

#### Use mobile certificate

Start the server. Transfer only MediaCenter-CA.cer using a trusted channel. Check the SHA-256 fingerprint before installing. A new PC address requires a new certificate.

If the browser warns you, cancel sign-in. Compare the address and SHA-256 fingerprint of the named certificate with the web interface settings on the PC. Do not connect if they differ.

#### External HTTPS access

Choose a dedicated member without remote control. Only its shared media are accessible externally. Use at least 15 password characters. Check shares and router before starting. Authorize again after changing the member.

**Reverse proxy on this PC**

Request the public certificate for the domain in the reverse proxy and set up automatic renewal. The LAN certificate is separate.

**Direct with certificate**

For Let’s Encrypt, use an ACME client such as win-acme to verify the domain and renew the certificate. Select the PEM chain and key. MediaCenter checks both files every five minutes.

#### Direct with Let’s Encrypt

**Public domain without https://** · **Member** → **Let’s Encrypt certificate wizard**

Enter your domain. TLS-ALPN-01 is the default. Test the method before requesting a live certificate. Configure your router and firewall yourself.

#### Domain validation method

TLS-ALPN-01 uses only TCP 443. HTTP-01 also needs TCP 80. DNS-01 needs no inbound ports for validation. Choose do.de, ALL-INKL, Cloudflare, IONOS, Hetzner Cloud or manual TXT entry. Keep the internal web port private.

For external access, forward TCP 443 to the indicated HTTPS port. A successful DNS check alone does not make the PC reachable. Keep the internal web port on the home network.

[Let’s Encrypt · TLS-ALPN-01, HTTP-01, DNS-01](https://letsencrypt.org/docs/challenge-types/)

**DNS-01 · DNS provider**

- **do.de** — Use the dedicated Let’s Encrypt token. do.de deletes by name. Reserve this validation name for MediaCenter and avoid concurrent validations.
- **ALL-INKL** — Use a KAS account with DNS permissions. Its password may grant broader access. You can also choose manual TXT entry.
- **Cloudflare, IONOS, Hetzner Cloud** — Use an API token with DNS write access limited to this zone. MediaCenter creates a TXT record and removes it after validation.

**DNS-01 · Set TXT record manually**

Add a TXT record at your DNS provider. Copy the name and value using Ctrl+A and Ctrl+C. Some providers append the domain automatically. Leave existing records unchanged.

**Check TXT record**

Wait until the wizard says the check is complete. Remove only the new TXT record.

Add the TXT record yourself for each new validation. Renewal is manual. Expiry warnings stay enabled.

#### Let’s Encrypt certificate wizard

The test checks the domain and discards the test certificate. A production request puts the domain name in public certificate logs.

1. Read subscriber agreement in browser (PDF)
2. I control this domain and agree to the Let’s Encrypt Subscriber Agreement.
3. Start Let’s Encrypt staging test
4. Request public certificate
5. Use certificate
6. Save

**Renew automatically while the web server is running**

For automatic renewal, keep the web server running and the selected validation method available. If an expiry warning appears, check the sharing settings and expiry date. For manual DNS validation, run the wizard again before expiry.

#### Library

Free includes PC remote control and the TV guide. Pro adds profiles and browser playback. Some services require the provider’s player and an account or subscription. Use Space to select up to 20 shows. Review your selection and confirm recordings on the PC. Escape goes back.

The library shows shared content. Load additional lists in Online services. Some sources require an open list on the PC.

Shared online services use your PC sign-in. Only share with trusted people.

#### Playback connection (HTTP/HTTPS)

HTTPS only

HTTP links are tried over HTTPS only. If that fails, playback stops.

Prefer HTTPS

Try HTTP links over HTTPS first. Use the HTTP link if HTTPS is unreachable. Stop on certificate errors.

Explicitly allow HTTP

Open HTTP links directly. HTTPS links remain encrypted.

Applies to the next playback on PC and web. HTTP can expose credentials and content. Login and guide still use the configured addresses.

Live TV and the library have different rules. Selecting a mode replaces both.

On a trusted connection choose Install app or, on iPhone, Share and Add to Home Screen. Keep the PC on.

Sign in with the same profile on the other device. Accept there within 90 seconds.

Play a seekable file, then share the code. Everyone needs access to the item. The host controls seeking and pause.

Sign-in required. Create a guest in Users and devices. The link contains no credentials.

Checks local duplicates and compares the first 210 seconds of episodes. May take time. Originals remain unchanged.

#### TV guide → Accessibility

All programmes · Audio description · Subtitles · Sign language · Any accessibility feature → Search

#### Settings → Customize home

Select up to 12 features. They appear in the order you select them. → Save shortcuts → My home

#### Administration → Cloud preview

Compare settings the PC would receive. Counts include possible duplicates. The preview does not save or upload changes. Manage sync on the PC. → Compare with cloud

### Protect your database and restore a backup

#### Manage database password

Open the setup wizard under Help and support. Choose Manage database password and confirm. At the next start, enter the same password twice, using at least 12 characters. Escape cancels password setup.

Enter the database password at every startup unless you save it for this Windows account. You will need it again on a new PC.

During encryption, MediaCenter shows the estimated progress. Press F2 to hear the current step and percentage again. Keep MediaCenter open until the final message appears.

Once encrypted, this database requires MediaCenter 2.74.0 or later. Update older installations first. Choose a password and keep it separate from the backup. You will need it on a new PC even if Windows remembers it here. It will also protect the sign-in details saved in your database.

This protects the main database and new backups. Older backups, web accounts, preferences and logs stay as they are.

If you remember the password, anyone using your Windows account can open the database. Use the same menu to remove the saved password. The password itself stays valid. Make a new backup before moving and check it with F2. Copy your media files separately.

#### If an older version cannot open the database

**Check for updates before opening**

> This database needs a newer version of MediaCenter. Check for an update. Your data will stay unchanged.

#### Restore a database backup

On a new PC, press Space to select Restore database backup at first start. Choose a start mode and then the backup file. Enter the backup password if asked. Check the file name. No is selected by default. Choose Yes and press Enter. Press Escape to cancel.

You can restore a backup here if there is no database at the destination. To replace an existing one, open the setup wizard under Help and support.

Choose a .db, .sqlite or .sqlite3 backup. If it is encrypted, enter the password used when you made it. MediaCenter saves the current database before replacing it.

#### Cloud sync, import and export

Setup wizard → Cloud sync, import and export

All steps are optional. Press Enter for the fields or Tab for details. Save and continue applies your changes. Esc remembers this step.

You can also import or export a file. Inactive accounts are transferred only when selected and remain inactive. Existing accounts are unchanged.

An HTTP login is added as inactive on the receiving device. Check the address before enabling it. Sync keeps playback running.

#### Back up for PC, Android and Android TV

Import selected sources and settings from PC, Android or Android TV with .bmc. Scheduled recordings are kept. A full .mcconfig import replaces PC settings and clears the queue and recording schedule.

Press Ctrl+Shift+B and select .bmc. Use Ctrl+Shift+I to import. On Android choose a password-protected backup. Select direct server accounts individually. Licences and insecure connection exceptions remain on each device.

Select with Enter or Space.

Anyone with the file and password can use the selected accounts. Transfer only to your own devices. Select media servers individually.

**Settings you can transfer**

- Available theme, font size, audio track, language, streaming user agent and recording times
- Xtream favourites, history and custom channel groups for selected sources

#### Automatic cloud sync

Choose Google Drive or OneDrive in Settings, Advanced, Data backup. On Android and Android TV use Back up or restore configuration. Use the same cloud account. Each device has its own ID. Resolve conflicts by choosing a device ID. Turning off sync keeps the cloud files. Back up your database separately.

At startup and every 15 minutes while running. Use the same password on all devices. It is protected by your Windows account. Existing cloud settings apply on first sync. Only checked logins are sent.

Add missing logins from the cloud. Keep existing ones.

Include Xtream favorites, history and groups with logins

Possible duplicates are identified by source number. Select only the entry you want to send. When receiving, you can skip a possible duplicate or add a separate account. Skipping allows other changes to proceed. Existing accounts are kept. Set HTTP permissions separately on this PC.

Multiple local accounts match the same source. Favourites, channel groups and history are on hold. The next sync will check again.

#### Messages you may see during sync

> The saved selection is ambiguous. Sync is paused. Select your sources again and save.

> Selection saved. Automatic sync is waiting for your first sign-in. Start sync again and sign in.

> Selection saved on this PC. Cloud sync failed. Check your sign-in and internet connection.

> Could not save your selection. Sync is paused. Please save again.

[Back to contents](#contents)

## Downloads and video formats

### Components and media libraries

Setup selects missing tools. FFmpeg and FFprobe are a pair. You can change each selection. Enable media libraries and YouTube to find RTL Aktuell and Kabel Eins – Achtung Kontrolle in Media libraries. Open a channel to see its latest public videos. Search there by title or description.

### Set up tools and download videos

Go to Settings → Updates → Set up additional tools. Select a tool. Use an existing installation without downloading, or choose Just for me or, if available, All users. More options lets you choose a file. TSDuck is for local TV tuners. Local AI image descriptions (Pro) require a separate download of about 3.4 GB after confirmation. Photos stay on your PC.

Each startup checkbox has a short description. Press Tab to move between tools and Space to select each one individually, including yt-dlp and Deno. To install for all users, confirm the Windows prompt if it appears.

For YouTube and media libraries, MediaCenter selects the best supported download quality available, taking preferred audio description into account. If announcements are enabled you hear “Download started”. The context menu shows whether a title is queued, downloading or paused.

New episodes go in a folder named after the series under “Serien” in the download folder. S01E02 means season 1, episode 2. This also applies to recognised series from media libraries. Standalone programmes go under “Filme”. Existing files stay where they are.

### Check download status with the keyboard

Select a file in Downloads with Up or Down. Press Tab to enter the status field. NVDA reads the progress, speed and amount received. When the server reports the file size, you hear both amounts in MB and, once the speed is known, the estimated time remaining.

In the status field, press Up or Down to refresh the same download. Enter and Space also read the current values. Text wraps in narrow windows. NVDA reads it as one line. The values stay still while you read. Shift+Tab returns to the list.

Choose Speak download status below the field or in the context menu. Alt+Shift+D reads the selected download in Downloads or the active download elsewhere. Change it in Settings → Keyboard shortcuts. Pause and Resume control the queue.

### Video file sizes

In Settings → Accessibility → Screen reader and announcements → File size, choose the information panel, the panel and list, or hide sizes. In the list your screen reader reads the size with the title. “About” marks estimates. Unknown sizes are omitted. The downloaded file may differ. 1 GB is 1,000 MB.

### Download and convert videos

Video conversion on this PC and on a media server requires Pro. Standard downloads are unchanged.

Check one or more videos with Space. Press Shift+F10 and choose Convert video, Convert checked videos or Download and convert. For a regular download choose Download.

MKV copies require FFmpeg and FFprobe. Choose H.265, AV1 or H.266 with libvvenc. Choose a quality preset or an approximate target size in MB per file. Smaller files can reduce quality. The actual size may vary. Originals are kept. Allow extra space for the copy.

In Downloads, open Conversions. Select a job and press Enter to hear progress. Tab to pause, resume or cancel. Esc hides the window while jobs continue. Quitting MediaCenter cancels active conversions.

Choose AVC for H.264. MKV without video re-encoding copies picture and sound without loss and keeps a similar file size. In Plex, Jellyfin or Emby, focus one film with no items checked and choose Check server versions from the context menu. Compare sizes and formats and press Enter to download an existing version. Audio tracks may differ.

For experimental H.264 downloads, choose Convert on the server. Use Tab to select the audio track and maximum quality. Only the MKV is saved by default. Plex may temporarily switch tracks after confirmation. Choose Original and MKV with all tracks to retain embedded audio, subtitles and chapters. Convert HDR locally. Download permission is required.

For a local video, press Shift+F10 and choose AV2 test. Tab through duration, resolution and quality. The tools avmenc.exe and avmdec.exe in tools/avm create up to eight seconds of silent AV2 video. The new folder contains the IVF file and optionally a playable FFV1 test copy with the clip’s embedded tracks.

![Two MKV copies will use H.265 with a target of 1500 MB per file.](../bilder/video-konvertieren.png)

### H.266 and AV2 test

Press F2 to check the tracks of a local file. Local H.266 videos automatically use compatible mpv. FFmpeg Full and FFprobe are now the default, enabling H.266 export with libvvenc. Your own tool selection is preserved.

For the Pro AV2 test select a trusted folder with avmenc.exe and avmdec.exe (Windows x64) in the codec dialog. Check both hashes. In Local media press Shift+F10. Choose 1, 2, 4 or 8 seconds of silent IVF and optionally a playable FFV1 copy with audio. Open the IVF sample in Local media. MediaCenter uses the AV2 tools and FFmpeg to make a temporary playback copy. The original stays unchanged. For audio, open the separate MKV copy.

[Back to contents](#contents)

## Licences and support

### Interface and license

If you already own Pro, choose “Activate device via customer account”. Sign in using your browser, select the licence and compare the last six characters of the device ID. Confirm to activate this PC automatically. The request expires after 15 minutes. If all slots are occupied, open the device and plan options to review a release or see available upgrades. Then choose “Continue in shop” in MediaCenter.

Open Licence to buy Pro and activate it automatically after payment. Check the last six characters of the device ID in the shop. Tick the box only if they match. Open MediaCenter within one hour. For earlier purchases, choose Enter order key. Switch licence opens your shop account for other licences or upgrades. Switching keeps the previous slot occupied. Use Manage Pro devices with your order key or invitation code to review devices.

Under Settings → Account & licences → Purchased licence, activate your order key or import a signed license file.

The shop lists prices for one device or up to five. A one-off payment for one month or one year covers that term only. Your licence expires automatically and you can continue using Free. Perpetual licences for version 2.x and Lifetime need no renewal.

A subscription requires a customer account. When choosing a plan, you can see the renewal price and the estimated date of the first recurring charge. Selecting a plan alone does not start a subscription. Pay for the initial term first. Confirm renewal on the order confirmation page or later under “My licences”, and also with Stripe or PayPal. There are no further charges without both confirmations.

A confirmed monthly subscription renews every month. After the first year, an annual subscription defaults to monthly billing at the agreed monthly price.

[Prices and licences](https://it-service-lippek.de/produkt/barrierefreies-mediacenter/)

### Try Pro and request an extension

Have an invitation? Select “Redeem trial code” at first launch or in Settings → Account & licences. Enter the recipient email address, paste the code with Ctrl+V, press Space to confirm device binding and choose “Activate Pro trial”. Activate the first PC within 14 days. All devices share the same end date. Each PC occupies one fixed slot. Free remains available after expiry.

Public trial request for one PC

When Free first asks, choose “Request trial” or “Continue with Free”. No request is sent automatically. Accept the trial terms in the browser before verifying your email. Alternatively, select “Jetzt Testlizenz Beantragen” in the shop. Create a device code in the app’s trial dialog, copy it with Ctrl+C and paste it into the shop within 15 minutes. Confirm your email there. An active purchase hides the offer. During a trial, choose “Extend trial”.

The shop creates the device code for this PC. It works once. The separate eight-digit code sent by email verifies your email address.

In Settings → Account & licences, request a Pro trial. Complete the spam check and accept the terms. Follow the email link and select “Testlizenz beantragen” or enter the code here. Both expire in 15 minutes. Only confirmation via the link or the eight-digit code creates the support ticket. If you use the link, you do not need to enter the code. Check approval in the same dialog. One trial per address and device. Once approved, the trial starts when the app first retrieves the licence successfully. Each trial day lasts 24 hours. An open trial dialog can retrieve the licence automatically. Later checks do not restart the trial. You can request an extension there. Check licence status once approved. Without an extension or activated paid licence, the app returns to Free. When you apply, the shop receives a value derived from your hardware ID if available. This helps identify the PC after Windows is reinstalled.

If you closed the dialog, open Settings → Account & licences and choose “Continue request or enter code”. If the code has expired, choose “Request a new email or device code”. After approval, choose “Check approval and activate” or “Activate approved trial”, depending on the status shown.

During a Pro trial, the window title and licence button show “Pro/Trial”.

Press Escape to return to the licence status. The licence ID starting with BMC-T- helps support identify your trial. Leave the order key field empty for a trial.

You will receive an email with the decision. Your trial is tied to this PC and needs no licence key. You can give a reason in the browser. You can request an extension once per trial.

### Use Pro offline and import a licence file

Offline access lasts up to 24 hours for a trial, 7 days for a monthly licence, 30 days for an annual licence, 90 days for a one-time 2.x purchase and 180 days for Lifetime.

The period starts at the last successful licence check. See “Offline access until” under Settings → Account & licences. Before travelling, select “Check licence status now”. A fixed-term licence always ends by its expiry date. If confirmation lapses, the app switches to Free. A successful check automatically restores Pro if the licence is still valid.

After two unsuccessful checks, the main window shows one reminder with the date and time. It appears within the last 24 hours of offline use for purchases or six hours for trials. “Check now” retries the check. “Dismiss reminder” closes the message. There is no reminder if the licence itself ends at or before that time.

On the offline PC, go to Settings → Account & licences → Device and licence file and choose “Copy device ID”. Sign in to the shop on another device. Under My licences, enter the device ID under Offline activation and download the file. Transfer it to the first PC and choose “Import license file” in the same section.

For files, time runs from issue. Importing the same file again cannot extend access. Download a new file if needed. Support can approve a longer offline period for a specific device until a fixed date.

### Hardware comparison for paid licences

When activating or checking a paid licence online, MediaCenter sends an order-specific value. It helps identify the same PC under My licences after reinstalling Windows. The original hardware ID stays on the PC. For existing licences the shop adds the value during the next successful online check with the updated app. You can also choose Check licence status now. A match is advisory. It does not change seats or the waiting period.

### Optional error reports and consent

With your consent, IT-Service Lippek receives the reporting key, consent, app version and edition (Free, Pro purchase or Pro trial) even without an error. Changes are reported. Errors add technical categories and a random report number.

Turn reporting off with F2. The app then sends only the withdrawal, retrying later if offline. The private key stays on your PC. Logs, email address, device ID and licence key are excluded.

### Automatically send technical error reports

The box is initially checked. Choose “Continue without reports” to decline. MediaCenter remembers your choice. Only “Agree and enable” starts reporting. Press Esc to decide later.

With your consent, IT-Service Lippek receives the reporting key, consent, app version and edition (Free, Pro purchase or Pro trial) even without an error. Changes are reported. Errors add technical categories and a random report number.

Turn reporting off with F2. The app then sends only the withdrawal, retrying later if offline. The private key stays on your PC. Logs, email address, device ID and licence key are excluded.

[Back to contents](#contents)
