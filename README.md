# WAVES Android - v5.9.14

## 5.9.14
- **Audio engine restored to exactly the 5.9.7 original** (Engine.kt, and every other audio file, is byte-for-byte the same). That removes the 5.9.10 crossfade limiter change and 12 ms fade tick, so Hi-Res float output, Pure Direct bit-transparency and all crossfade styles behave exactly as before.
- Kept from 5.9.10: smoother knobs (one update per frame, merged settings, deferred saves). They only change how the page talks to the engine, not the sound.

## 5.9.13
- **Now Playing background:** the whole page is now a blurred, translucent copy of the album cover (it fades in when the song changes), with a soft dark veil so the text stays readable. The cover stays sharp and borderless on top.

## 5.9.12
- **Now Playing cover:** borderless. No rounded corners, outline or shadow around the cover; it sits straight on the glow.

## 5.9.11
- **Now Playing cover:** smaller and always shown whole (no cropping). The rest of the stage is filled with a soft, blurred glow made from the cover itself, fading into the controls.
- **Sharper cover:** the big cover is loaded at up to 1200 px (never scaled up past what the file holds); lists still use the light 600 px version, so scrolling stays smooth. If the sharp version cannot be made, the normal one is shown.
- Everything else from 5.9.10 and before is kept as it was.

## 5.9.10
- **Knobs without lag:** a knob sends at most one update per screen frame (a fast drag used to send dozens), the engine hears the merged settings once per 40 ms, the EQ curve reuses one audio context and redraws once per frame, and the song list is redrawn after you let go of an effect knob instead of on every tick.
- **Fewer disk writes:** settings are saved about 250 ms after the last change (and at once when the app is hidden) instead of on every tick.
- **Crossfade:** the limiter ceiling now follows the two fades (0 dB at the ends, never lower than -3 dB in the middle) instead of a fixed -5 dB for the whole blend. Loud songs are no longer squashed during a fade and the level no longer jumps when it ends. The fade steps every 12 ms instead of 20 ms. Echo out is unchanged.
- **Hi-Fi:** the lossless path (float 32-bit, Pure Direct bit-transparent when nothing is switched on) is unchanged.

## 5.9.9
- **Font:** the whole app now uses Gruppo in bold (bundled in assets/fonts, so every phone shows it).

## 5.9.8
- **Pedalboard:** the Equalizer and the song Effects now look like guitar pedals. Tone, Boost (booster + preamp) and the 10-band EQ are pedals with an LED, jacks, screws and a footswitch; Reverb, Delay, Echo and Drive each get their own colourway.
- **Knobs:** every slider in them is a knob. Drag up/down (or sideways) to turn, shift for fine control, double-tap to reset, arrow keys work too. The lit ring shows the setting; EQ knobs light from the centre.
- **Footswitches:** on the EQ pedals the switch turns the equalizer on/off. On effect pedals it bypasses that effect and brings your settings back when tapped again.
- The audio engine, saved settings and presets are unchanged.

## 5.9.7
- **Now Playing:** the cover is taller (about two thirds of the screen, edge to edge) and dissolves into the title and controls.
- **No sideways drift:** long titles no longer slide back and forth on their own (that endless slide was the wobble); they end in an ellipsis. The player also clips any horizontal overflow.
- **Ultra Hi-Fi:** one button in Effects & options > Hi-Fi & Immersive. It sets 32-bit float output, Pure Direct, and turns off level matching, silence skipping, booster, preamp and the sound stage. Tap again to go back. The Hi-Res output switch now shows its real state (it is on by default).
- **Radio:** the "this station can't take effects" message is gone; such stations just play plain.
- **Crossfade:** the next song now starts its blend a little earlier (0.35 s slack) so a late timer tick can never clip it.
- **Effects sheet:** option buttons sit in an even two-column grid (an odd last button spans the row). Every selector (Transition, Sound stage, Auto-genre...) opens the app's own themed popup instead of the Android dropdown.
- **Mini player:** no blue tap flash.
- **Look:** Inter is bundled with the app (assets/fonts) so every phone shows the same type; headings use it instead of a generic serif; mini-player titles end in an ellipsis.

# WAVES Android - v5.9.1 (patch)

## Patch - steppers and crossfade
- **Slider -/+ buttons:** the volume booster / preamp readout was being written into the + button (the slider script used `nextElementSibling`, which is the button once a slider is wrapped), so text overlapped the icon and the real readout never moved. Fixed for the booster, preamp and immersive sliders; the - and + are now drawn shapes, not font glyphs.
- **EQ and tone faders:** the number above each vertical fader never moved (and the change was not applied live) because the readout was looked up through the slider's parent, which is now the stepper wrapper. Fixed.
- **DJ blend / Crossfade:** the crossfade length defaulted to 0 s again, and DJ blend is a crossfade, so nothing blended. Default is 6 s; builds that saved 0 are moved to 6 s once (a gapless choice made afterwards is kept); picking DJ blend with Crossfade off turns it on; the slider reads "Off" at 0.
- Not compiled or run on a device here: please check a crossfade on your phone (let a song end with Crossfade at 6, once with DJ blend and once with Echo out).

# WAVES Android - v5.9.1

## New in v5.9.1 - polish: true full screen, even song lists, queue + radio motion
- The page now runs under the top notch / camera hole (the notch inset is ignored; a visible status bar still pushes content down).
- Song lists are identical at rest; the bulge scroll lens only shows while scrolling and eases back when you stop.
- Queue: "Clear queue" sits on the far right, lined up with the drag handles; rows slide in, the playing row glows, new songs flash in.
- Minimalistic style now follows the album cover colors (flat accent, tinted blacks) or the color wheel, which is shown in this style too.
- Stereo/Mono: switches instantly, glides between the two without a click.
- Swipe a song right-to-left to add it to the queue: a "+ Queue" hint fades in, the row fills with the accent color and buzzes at the threshold.
- Every slider (volume, speed, crossfade, EQ, tone, effects, immersive, settings, cutter) has a − and + for precise steps, with hold-to-repeat; the song position bar has −5 s / +5 s.
- Radio: staggered entrance, live station pulse + equalizer bars, breathing full-screen artwork.


## New in v5.9.0 - radio shuffle + effects, compact widget, cleaner Echo out, finer 16-bit output
- **Radio page: Shuffle and Effects.** Two buttons sit under the search bar. Shuffle starts a random station from the list (when nothing is playing) and makes Next / Previous pick random stations; it stays in step with the Shuffle button on the full-screen player. Effects opens the same panel as the song effects (Clean, Concert hall, Small room, Dub echo, Ping-pong, AM radio, Underwater, Dream wash, plus Reverb / Delay / Echo / Drive / Low-pass / High-pass sliders). A radio stream is also run through your Equalizer, tone, pre-amp, mono, volume booster and sound-stage width. The full-screen radio player has an Effects button too.
- **Radio stays untouched until you use an effect.** Normal radio still plays through a plain audio element. Only when an effect, EQ, mono, booster or stage width is on is the stream routed through Web Audio (turning one on while a station plays reconnects it for a moment). Web Audio needs a station that sends CORS headers; stations that do not just play plain and say "This station can't take effects".
- **Bulge scroll** (`assets/scrollfx.js`): songs, albums, artists, playlists and Home shelves behave like a lens while you scroll. Items swell and brighten toward the middle of the screen and ease back (smaller, softer, curving slightly away) toward the edges, live. Vertical lists bulge around the middle of the page, horizontal shelves around their own middle. The Queue (drag to reorder) is skipped and nothing runs with reduced motion.
- **Hi-Fi & Immersive only on Options.** The block sat outside the Options pane in Now Playing's Effects & options sheet, so it also appeared under Effects, Up next and Lyrics. It is now inside the Options pane only.
- **Echo out no longer pops up explanatory text** when you pick it in Settings (DJ blend keeps its short toast).
- **Compact liquid-glass widget.** Default 4x1 (resizable): 50 dp cover, title / artist / small "NEXT" line, round prev / play-pause / next buttons (new vector icons, the play button is a solid disc) and a thin progress line along the bottom. Same behaviour and taps as before.
- **Audio:** the 16-bit output path (used when Hi-Res output is off) now applies triangular dither when it requantises processed audio, only when the EQ / effects / stage etc. changed the sound, so Pure Direct and untouched audio stay bit-exact. The limiter's hard clip became a soft ceiling above -0.4 dBFS. Hi-Res float32, Pure Direct and bit-perfect USB are unchanged.
- Not compiled on a device here (no Android SDK in the build sandbox). The radio page was exercised in headless Chromium (shuffle, effects panel, effects path, non-CORS fallback); please check the widget and a radio stream with an effect on your phone.

# WAVES Android - v5.8.0

## New in v5.8.0 - no more red / green: the whole Default style follows the cover or the colour wheel
- **One colour source.** Several old skins were forcing their own colours with `!important` on top of the cover palette: a red-black "gothic" skin (deleted), a lime "after hours" skin, a mauve "matte" skin, a flat grey "performance" layer, and the liquid-glass layer, which painted a fixed red backdrop and made every heading shiny red. They now take everything from the playing cover (Settings > Follow album cover colors) or, with that switched off, from the colour wheel. Background, panels, buttons, progress bar, mini bar, tab bar, Now Playing accent, Like heart, focus rings, seek / volume sliders, scrollbars and the lyrics glow all follow it. Covers that are black, white or grey stay neutral.
- **The colour wheel works in the app again.** The app used to switch "Follow album cover colors" back on at every launch, so the wheel never stuck. It is now switched on only the first time; your choice is kept.
- **Headings no longer repaint all the time.** The red heading gradient moved its background endlessly (a repaint every frame, plus a glow filter). It is now a static gradient in the cover colour. On touch screens the bar / tab bar / dialogs use a solid tinted fill instead of a live blur, and the cover-colour backdrop is visible again (a performance layer had hidden it).
- **Crossfade is on by default (6 s)** so DJ blend works out of the box. Saved choices are kept; set it to 0 for gapless. Pure Direct stays on: outside the few seconds of a transition, with the EQ, effects and sound stage flat, the samples still reach the DAC untouched.
- **Crash fixed:** the system media session lists the previous, current and next song with their song key as the item id. When the previous and the next song were the same one (a queue like A B A, or Repeat all on two songs) Media3 threw "duplicate uid" on the main thread. Ids are now unique per position.
- **Default style swatch** in Settings is a colour wheel instead of red. Android's own accent colour (text handles, etc.) is neutral instead of red.
- Not compiled or run on a device here (no Android SDK or browser in the build sandbox): please check Now Playing, a crossfade (let a song end with Crossfade at 6), and a cover change on your phone.

# WAVES Android - v5.7.0

## New in v5.7.0 - one minimal look, full-bleed Now Playing, working Echo out, lossless by default
- **Two styles: Default and Minimalistic** (Settings > App style). Y2K, Frutiger Aero and Cyberpunk are removed. Default keeps its original look; the playing cover tints the colours as before.
- **Now Playing cover is bigger and borderless.** It runs edge to edge (up under the status bar on phones), with no frame, radius or shadow, and fades out into the song title, progress bar and buttons. On tablets and desktop the sides fade as well.
- **Echo out works.** The echo is now a stereo ping-pong (0.375 s, 60% feedback, darkened at 3 kHz), the throw into it is louder, the tail rings for about 5 s, and it plays on every manual skip when Echo out is chosen (even with "Fade on skip" off). Echo out no longer forces a crossfade length: with Crossfade at 0 it uses its own 4 s (3 s on a skip); a longer Crossfade makes the tail longer.
- **Lossless by default.** Hi-Res (32-bit float) output stays on, Pure Direct is now on by default and Crossfade starts at 0 (gapless), so with the EQ, effects and sound stage flat the samples reach the DAC untouched. "Save a copy with effects" now writes a 24-bit WAV instead of a 192 kbps MP3 (the MP3 encoder is removed); it no longer normalises the level unless the signal would clip. Existing saved settings are kept.
- Not compiled or run on a device here (no Android SDK or browser in the build sandbox): please test the Now Playing layout on your phone and the Echo out transition by skipping a song with Transition set to Echo out.

# WAVES Android - v5.6.0

## New in v5.6.0 - Aura colour scheme, Songs-first Library, audiophile source line
- **Whole app follows the cover that is playing.** The cover is sampled into a palette (main colour, a second colour, accent brightness; black/white/grey covers stay neutral). Background, panels, buttons, progress, mini bar and tab bar all use it, and the background cross-fades on song change using one opacity fade instead of animating colour variables across the page.
- **Library opens on Songs.** The Library tab (and the side menu) now lands on Songs; Albums, Artists, Genres, Folders and Playlists follow.
- **Source chip in Now Playing:** FLAC / 24-bit / 96 kHz, Hi-Res, Bit-perfect, Fidelity score and the underrun count.
- **Smoother scrolling:** off-screen rows and cards skip layout and paint, the always-running background drift / blend-mode / animated blur are off, the page-wide colour transition is gone.
- **Audio thread (Dsp.kt, HiFiSink.kt):** scratch buffers are preallocated and input is read in place, so no per-buffer buffer objects are created; no locks are used in the render path. Underruns are counted (Engine.onAudioUnderrun plus the USB track) and shown in the Hi-Fi panel. Not compiled or run on a device here.

# WAVES Android - v5.5.0

## New in v5.5.0 - ReChord audiophile features
Ported from ReChord / BitChord (GPL-3.0; Mixer transport LGPL-3.0, from Mornye; Fidelity scoring from Auris). **Because this code is GPL-3.0, WAVES must now be distributed under GPL-3.0 too** (licence text: `LICENSE-GPL-3.0.txt`; keep the credits above).
- **USB bit-perfect (Options > Hi-Fi & Immersive > "USB bit-perfect").** On Android 14+ with a USB DAC, WAVES asks Android's bit-perfect mixer to open the DAC at the song's exact sample rate and the narrowest integer depth that keeps every bit (16 / 24 / 32), and plays one AudioTrack pinned to it: no Android mixing, resampling or volume. Files: `UsbMixer.kt` (from ReChord's MixerTransport) and the bit-perfect path in `HiFiSink.kt`. Samples are converted float -> integer with no dither or noise shaping; 16-bit sources are detected so they go out as 16-bit. If the DAC has no matching profile (or the DAC is busy), that song uses the normal Hi-Res path and the page says why. While it is active EQ, effects and sound stage are bypassed and songs never overlap (no crossfade). Volume below 100% scales the samples in software.
- **Audio Fidelity score** (`AudioFidelity.kt`, ported from ReChord): 0-100 with grade (Bit-Perfect, Original Quality, Reference, High fidelity, Mixed path ...), the output label and a list of what lowered it (Bluetooth re-encoding, resampling, EQ, sound stage, effects, speed...). Shown live in the Hi-Fi panel.
- Not ported (too tied to ReChord's own engine, native code and Compose UI): Direct USB through libusb (a native USB Audio Class driver), AAudio exclusive mode, DSD, the Vinyl / Poster Now Playing skins, .cue splitting, tag editing, and its startup baseline profile (it lists ReChord's own classes). I could not test any of this on a phone or a USB DAC here.

# WAVES Android - v5.4.0

## New in v5.4.0 - Hi-Fi sound, immersive stage, Echo out fixed, strict same-genre queues
- **Hi-Res output (Options > Hi-Fi & Immersive, on by default).** Songs are decoded to 32-bit float and stay float through the whole sound chain (EQ, effects, limiter) into a float AudioTrack at the file's own sample rate. Before, every song was squeezed to 16-bit *before* the EQ, which threw away the extra bits of 24-bit FLAC / WAV / ALAC. New file: `HiFiSink.kt`. The panel shows the live path, e.g. "FLAC - 24-bit - 96 kHz -> 32-bit float". If a phone refuses float output the app switches to the old 16-bit path by itself and says so. Playback speed needs the 16-bit time stretcher, so speed is fixed at 1x while Hi-Res is on (turn it off to change speed).
- **Pure Direct.** With Pure Direct on and the EQ, effects and sound stage flat, the samples pass through untouched (checked bit-exact on 24-bit input). The limiter now rests at 0 dB in Hi-Res (it was -2 dB, so loud masters were being squashed even with everything off).
- **Immersive sound stage** (`Spatial.kt`): Studio Wide, Cinema Surround, Headphone 3D, Concert Hall, Club Bass, or Custom with Width / 3D / Room / Bass / Air sliders. Width widens only the side signal above 250 Hz (bass and vocals stay centred); 3D is a crossfeed with inter-aural delay and head shadow; Room is early reflections plus a 4-line feedback delay network; Bass adds harmonics so earbuds and phone speakers "hear" the low end; Air adds presence. It is the app's own Atmos-style surround, not Dolby Atmos itself (that needs a licensed decoder and Atmos-encoded content).
- **Echo out works.** The echo was mixed into the *new* song's player, whose fade-in volume was near zero exactly while the echoes rang, so it was about 15 dB too quiet to notice. The new song now comes in quickly and the echo return is compensated for the deck volume. Echo out also works with Crossfade at 0 (it uses 4 s; choosing Echo out with 0 sets Crossfade to 4), and when you skip a song by hand.
- **Same genre means same genre.** Each song now gets a hidden genre family (hip-hop, R&B, pop, rock, punk, metal, alt/indie, dance, OPM, jazz, ...) from the hidden vibe tags, its own tags, or its artist. A queue, "Same vibe", Home "Recommended" and auto top-ups use only the seed's family; closely related families (e.g. R&B for hip-hop) are added only when the library has too few songs, and an unrelated genre only as a last resort. Checked on the 1,986 tagged songs: 25-song queues for Wu-Tang Clan, Taylor Swift, blink-182, Slowdive, Depeche Mode and Rivermaya were each 100% their own family.
- Not included: USB "bit-perfect" mode. Android 14's bit-perfect mixer needs integer PCM matching the DAC, and this player outputs float32 (the system hands it to the DAC at native depth).

# WAVES Android - v5.3.3

## New in v5.3.3 - hidden vibe tags
- **Hidden genre layer for same-vibe.** `assets/vibes.js` holds a genre for each of 1,986 songs (from Queue_All_songs_genres.csv). Songs are matched by file name (then artist + title). The tags are never written to a song's genre field, so they show nowhere in the app (not in Genres, song rows, Song info, Edit info or Statistics).
- **Same-vibe queue uses them.** Same vibe, auto-queue top-ups, Home mixes seeded from a song and Statistics "play this song" all score songs with the same hidden vibe highest, related vibes next. Songs with no vibe borrow their artist's most common one.
- **New song menu item: "Playlist with this vibe".** Saves a 25-song playlist ("Like <song>") built from the same engine.
- To change a song's vibe, edit `assets/vibes.js` (each row is [artist, song, genre index, "folder/file name"]).

# WAVES Android - v5.3.2

## Fixes in v5.3.2
- **Widget loads again.** v5.3.1 put a plain `View` spacer in the widget layout, which home-screen widgets cannot inflate, so the whole widget failed to load. It is a LinearLayout again. The cover is a little smaller and the padding tighter so nothing is cut off at the smallest size.
- **Widget progress bar is accurate.** It added the time since the song started on top of a position that was already refreshed every second, so it ran ahead of the song. Each state now carries its own timestamp.
- **Widget buttons work after the app was closed.** Play / pause / previous / next now open WAVES and still carry out the button you pressed.
- **No delete buttons.** "Delete..." is gone from the song menu and "Delete imported copies" from the Library dialog.
- **Queue batch select.** Long-press a song in the Queue to start selecting, tap more songs, then drag the grip (the six dots) of any selected song to move all selected songs together, up or down. The queue keeps playing the same song. The same song queued twice is handled separately.
- **Settings is a real page.** The Settings tab now opens a full page (own title, scrolls, Back returns Home) instead of a pop-up.
- **Even icons.** Shuffle (was drawn edge to edge), Queue and Settings icons redrawn to the same size; tab bar icons sit in identical pills; the shuffle / add / search buttons are identical circles with 20px icons; the Settings page has icons on its library buttons in an even 2-column grid, a properly aligned Broadcast checkbox and a centred last style card.
- **Queue dragging is visible again.** A global "transform:none" rule made rows stand still while dragged (the move only showed after you let go); rows now move, and slide into place.

# WAVES Android - v5.3.0

## New in v5.3.1 - online radio, 5-button bar, scrolling titles
- **Radio is online streaming only.** The FM dial and the hand-off to the phone's FM app are gone; the Radio tab searches and plays internet stations inside WAVES.
- **The mini player shows the station while the radio is on** (name, frequency, Live) instead of the mp3; its button stops the radio and tapping it opens the FM page. The song comes back when the radio stops.
- **Liquid-glass widget.** Translucent glass pane with the album cover on the left; the title on top, the artist under it, a progress bar (ticks every few seconds while playing and the screen is on), the prev / play / next buttons, and "Up next" at the bottom right. Tap it to open Now Playing. Default size 4x2, resizable.
- **Fixes:** opening a mix from Home no longer lights up Settings in the bottom bar (it stays on Home); the playlist **Delete** button is removed; tapping around the Radio page can no longer pop up the song options.
- **Bottom bar fits all 5 buttons** (Home, Library, Queue, FM, Settings): a late style rule was forcing 4 columns.
- **Long titles scroll by themselves** on Now Playing (song title, artist, album) and in the mini player.
- **Now Playing shows the album title under the artist name**, and tapping it opens the album (the artist line still opens the artist).

## New in v5.3.0 - FM page
- **New FM tab** (bottom bar and side menu) with two modes.
- **Radio (online streaming).** Search live radio stations from radio-browser.info (pick a country or Worldwide) and tap one to play it inside WAVES. While it plays, the mini player shows the station and its button stops the radio; the song returns when you stop. There is no FM dial and WAVES never opens another app for radio.
- **Online.** Searchable list of internet radio stations (radio-browser.info directory, HTTPS streams only), by country (Philippines by default). Tap to play; starting a station pauses the music and starting music stops the station.

# WAVES Android - v5.2.2

## Fixes in v5.2.2
- **Notification is back.** The media session was never registered with the playback service (nothing in the app binds a Media3 controller), so Android had nothing to show. `PlaybackService` now calls `addSession`, and the notification and lock screen show the title, artist, cover, previous / play-pause / next and Close.
- **Song effects work again.** Reverb, Delay, Echo, Drive, Low-pass and High-pass (Options > Song effects, and the presets) ran in the old Web Audio graph, which the native engine replaced, so the sliders did nothing (and moving one threw a script error). They now run natively in the audio engine (`SongFx.kt`): reverb (decay = Room size), ping-pong delay, darkening echo, soft-clip drive and the two filters, all smoothed so sliders never click. The page sends each song's effects with the settings and they follow the song through crossfades. "Save a copy with effects" is unchanged.
- **Shuffle icon on playlist pages.** The Shuffle button on mix pages and in the mix menu was an emoji; it is now the same vector icon as everywhere else.

# WAVES Android - v5.2

## New in v5.2
- **Now Playing is see-through glass** (the cover's colours glow through, the page behind is softly blurred), the lyrics icon is a vector microphone instead of an emoji, the whole progress bar is a wave (played part bright, upcoming part faint, and it keeps a gentle wave while paused), and the delete button is gone from batch select.
- **Batch select has "＋ Queue".** Long-press songs, then tap ＋ Queue to add all selected songs to the end of the queue (in list order); selection mode closes afterwards.
- **Smoother playback.** The lag came from work done at the wrong moments, all of it fixed:
  - The page used to resend the *whole queue* to the engine at every song change (exactly when a crossfade runs). Now the list is sent only when it really changes; a new current song is a tiny message.
  - Dragging the seek bar sent a seek for every pixel. Seeks are now limited to one per 90 ms in the page and again in the engine (the last position always goes through).
  - The system media session (notification / lock screen) was rebuilt, artwork included, on every small change, e.g. every equalizer slider move. Updates are merged into one every 100 ms, the song data is cached, and settings that the session does not show no longer trigger it.
  - Each ExoPlayer now uses a small local-file buffer (10-25 s instead of 50 s): faster start and seek, less memory and garbage collection.
  - The play/pause icon is only redrawn when the state actually changes.
- **Crossfade styles: DJ blend and Echo out only.** The Transition list now has just those two (DJ blend is the default). Old "Auto" and "Smooth fade" choices are converted to DJ blend. The short fade when you skip a song by hand is unchanged.
- **Animations everywhere, compositor-only.** Lists and album grids glide in row by row, the play/pause icon morphs, tab icons and the like heart bounce, the cover shrinks slightly when paused and springs back on play, the progress line glides instead of stepping, the toast springs up, and the playing row has a small equalizer. All of it moves only opacity / transform / scale and is switched off by Android's "remove animations".

# WAVES Android — v5.1

## New in v5.1
- **Now Playing redesigned to match the Spotify phone layout.** Header = chevron, "playing from" name (Liked Songs, an album, a playlist, Songs…) and a ⋯ button. Then the square cover, title + artist on the left with a ⊕ / green ✓ (Liked songs) on the right, a thin flat seek bar with elapsed time on the left and **−remaining** time on the right, shuffle · previous · big white play/pause · next · repeat, then your output device in green (e.g. "HK Onyx Studio 7") with Share and Up-next buttons, and a Lyrics card (live lyric lines when the song has lyrics; tap = open lyrics, ⤢ = full screen).
- **⋯ opens the effects sheet.** Everything that used to sit beside the player (Options, Effects, Up next, Lyrics tabs, song effects, equalizer, speed, same vibe, mono, add to playlist, cut, song info, crossfade, transition, volume, and the old song ⋯ menu as "More actions") now lives in a bottom sheet opened by the 3-dot button. Back / Esc closes the sheet first, then the player.
- **Share** uses Android's share sheet (new `NativeApp.shareText` in MainActivity.kt).
- **Settings → App style:** Default, Y2K, Frutiger Aero, Cyberpunk, Minimalistic. Restyles the whole app and Now Playing; the choice is remembered. "Default" keeps the existing WAVES look with the cover-colour Now Playing.

# WAVES Android — v4.1

## New in v4.1 (offline features reverse-engineered from Music0)
Music0 is an online streaming app (YouTube Music / JioSaavn). Only the features that work fully offline were ported; everything that needs the internet (streaming, online catalogue, downloads, LRCLIB lyrics, Spotify / Apple Music links) was left out.
- **Lyrics Studio.** New *Lyrics* tab in the player (and a 🎤 button under Options). Synced `.lrc` lyrics highlight line by line with a word-by-word karaoke fill; tap a line to jump there; ±0.5 s timing offset saved per song; *Cinema* (scrolling) and *Stage* (one line at a time) modes; five backdrops (Glow, Fluid, Aurora, Rain, Dark); full-screen view; `primary | romanization | translation` lines with show/hide. Lyrics come from the song's own tags (MP3 ID3 USLT, FLAC LYRICS), an imported `.lrc`/`.txt`, pasted text, or a batch import that matches many `.lrc` files to songs by name. Supports `[offset:]`, multiple timestamps per line and word timestamps `<mm:ss.xx>`.
- **Lyric cards.** Pick up to 4 lines and make a shareable image (cover, title, artist). On Android it is saved to Pictures/WAVES.
- **Liked songs.** ♡ in the player and in every song's menu; they go into an automatic "Liked songs" playlist.
- **Playlist import from files.** Playlists page → *Import file*: M3U / M3U8, CSV (Exportify, TuneMyMusic, Soundiiz), JSON and plain text are matched to your own songs with Music0's title / artist / duration scoring, with a "Matching X of M…" progress and a list of songs not found.
- **Playlists.** Rename, and 2×2 cover mosaics.
- **Equalizer.** Four new presets from Music0: Electronic, Warm, Acoustic, Late Night (its 5-band curves mapped onto WAVES's 10 bands).

## Crossfade (kept, and hardened)
- **Your crossfade length is kept.** On phones it used to be reset to 0 at every launch; it no longer is.
- **Works with the screen off or the app minimized.** Crossfade used to be skipped whenever the page was hidden.
- **Exact start.** A timer aimed at the moment the fade must begin, so it no longer depends on how often the player reports its position; the fade is never longer than the audio left.
- **No clicks or jumps.** Gain changes always ramp from the current value; a 30 ms fade-out before a hard skip; a skip in the middle of a fade settles both songs over 40 ms; the fade end is also checked on the audio clock.
- **Gapless at 0 s.** With crossfade set to 0, songs that are already prepared overlap by 80 ms instead of leaving a gap.
- Shuffle, repeat, queue reordering, next and previous all keep working (the next song is re-prepared whenever the queue changes).

## New in v4.0
- **Liquid glass UI.** Bright specular edges and frosted blur on the mini player, tab bar, dialogs and menus (a light blur on phones to stay smooth), lighter no-blur glass on song rows, cards and buttons, and soft red / theme-coloured light behind everything. Headings and top text (page title, section titles, player header, song title) are shiny red.
- **Delete songs.** "🗑 Delete…" in every song's ⋯ menu, and a 🗑 button in the multi-select bar (long-press a song) for batches. It always asks first; Android 11+ then shows its own "allow WAVES to delete?" sheet. The song disappears from the library, queue and playlists; if it was playing, the next song starts.
- **Page transitions.** Every page glides in, sliding left or right to match the tab order.
- **Background idle.** When the app is hidden, all animations and transitions are paused so only audio runs.

## Also in this release
- **VHS tape widget.** The home-screen widget is now a VHS tape: a paper label (red and orange stripes, "HI-FI STEREO") with the album cover and the song title, the artist under it, and a dark tape window below with two reels and the previous / play-pause / next buttons. Tap the label to open Now Playing. Album name and "Up Next" were removed to keep the label clean.
- **Bouncy queue reordering.** While you drag a song by its grip, it lifts slightly (bigger, deeper shadow) and the songs it passes spring out of the way with a small overshoot. When you let go it bounces into its slot. Moving a song with the ⋯ menu (Move up / down / Play next / Move to end) and changing the Songs sort order use the same longer, springier slide. Respects Android's "remove animations" setting.
- **Round controls.** Every round button (shuffle, previous, play/pause, next, repeat, close, menu, mini player) now has equal width and height, no padding skew and a centred icon, so each one is a perfect circle.
- **Wavy progress bar.** The song position in the player is drawn as tiny waves that travel while the song plays and settle flat when paused; the thumb is a circle. The real slider stays on top (invisible), so dragging, keyboard and screen readers work as before. The animation only runs while the player is on screen and playing: paused, hidden or in the background it draws nothing and uses no timers.

# WAVES Android — v3.7 Kotlin app code

## New in v3.7
- **Widget loads again.** The v3.6 layout used a plain spacer `View`, which Android does not allow inside a home-screen widget, so the whole widget failed to inflate. Replaced with an empty LinearLayout.
- **Slide animations.** Changing the sort order in Songs slides the rows to their new places. Changing songs slides the cover and title in from the right (next) or left (previous), in the player and the mini player. Queue reordering keeps its existing animation.
- **Made for you opens the mix first.** Tapping a mix card shows its song list (with Play, Shuffle and Save as playlist) and nothing plays until you choose. Long-press on the card still gives the quick menu.

## v3.6

## New in v3.6
- **New app icon.** The flame "W" in a ring was redrawn as clean, smooth shapes with a flat red-to-pink gradient (no brushed texture or glow) on the same near-black background. All launcher sizes, the adaptive-icon foreground and the web icons were regenerated.
- **Sort the library.** Songs tab has a sort button: Default (artist, album, title), Title A to Z / Z to A, Date added oldest first / newest first. The choice is remembered. Album and artist pages ignore it and list songs in tracklist order from the tags (disc, then track number; songs without a track number go last, by title; artist pages group by album).
- **Widget.** Album cover on the left (transport buttons under it); big title at the top right with the artist and album below; "Up Next" (the next song in the queue) at the bottom right. Widget default size is now 280 x 170 dp.
- Background playback is untouched (same service, wake lock, loopback server).
- Native scan now also reads date added and track/disc numbers (MediaStore `date_added` / `track`, and the tag reader for imported files). Imported files scanned by an older version are re-read once to get their track numbers.

## v3.5 — Kotlin app code, Made for you mix cards

## New in v3.5
- **Native code is now Kotlin.** MainActivity, PlaybackService (media session + notification), LocalServer (loopback audio feed), Library, AudioOutput, the widget, the scan worker and the broadcaster were ported one-to-one from Java to Kotlin (`app/src/main/kotlin/...`). Behaviour is unchanged. Kotlin on its own does not make an app faster (Java and Kotlin compile to the same Android bytecode), so the port also removes work from the background-playback path: the audio feed now recycles its 128 KB read-ahead buffers instead of allocating a new one for every block, so a long song causes no garbage-collection churn while the screen is off. The build needs the Kotlin Gradle plugin (2.0.21, already configured; the first sync downloads it).
- **Made for you is a row of mix cards.** Five cards that scroll sideways exactly like Recommended for you. Each card shows only the mix title (for example "Pop Mix", "Discover Mix", or an artist's name + "Mix") and the album cover of the mix's first song. Tap a card to play the mix. Press and hold a card for Play / Shuffle / Add to queue / Save as playlist. "Refresh" rolls five new mixes. Mixes come from your top genres, your whole library and artists with at least three songs.

## Build in Android Studio
Open the `WAVESAndroid` folder (the one that contains `settings.gradle`), wait for Gradle sync, then Build > Generate App Bundles or APKs > Generate APKs, or run `./gradlew assembleDebug`. Needs JDK 17 and Android SDK Platform 35.

## New in v3.4
- **Long-press to select songs.** Press and hold any song in Songs, Albums, Artists, Folders, Genres or a playlist to enter selection mode. Tap more songs to tick or untick them. The top bar has **Select all** (every song in the current list, including rows not scrolled into view; it becomes **Select none**), **＋ Playlist** (add all selected songs to an existing playlist or a new one) and ✕ to cancel. Android's Back button also leaves selection mode. Songs already in a playlist are not added twice.
- **Volume is the phone's volume.** The player's volume slider now reads and sets Android's media volume, and moves when you press the hardware volume keys. The old in-app gain stage (which silently lowered the sound to 80 % on top of the phone volume) is gone; the booster in Effects still works.
- **No playback while the device audio is off.** If the media volume is 0 / muted, play, next, previous, the notification and widget buttons and automatic song changes do nothing except show "Device volume is off". A song that is playing when you turn the volume to 0 is paused (it does not restart by itself).
- **Roomier phone layout.** More padding and spacing in headers, song rows (bigger covers and tap targets), cards, Home sections, the mini player, tab bar, dialogs and the Now Playing screen.
- **Artist photos removed.** The Artist photos option, the Photos button on artist pages, the photo slideshow on Now Playing and the on-device photo storage are gone (old saved photos are deleted on first start). Album covers named cover / folder / front still work.

## v3.3 — Full screen, steadier background audio, cover-art widget

- **Full screen.** The status bar and navigation bar are hidden so the player uses the whole display (swipe from the edge to peek at them). The page still keeps clear of camera cut-outs. Switch it off in Settings > "Full screen".
- **Steadier audio in the background.**
  - The built-in loopback server that feeds songs to the player now reads bigger blocks, keeps about 1.5 MB read ahead of the player, uses a larger socket buffer and runs its threads at audio priority, so a slow read from phone storage (common with the screen off) no longer starves playback.
  - A library rescan (triggered when other apps change your media) is postponed while the screen is off and runs when you return, instead of parsing thousands of songs during playback.
  - Settings > "Background playback (battery settings)" opens Android's battery-optimisation list: set WAVES to "Unrestricted / Don't optimise" on phones that throttle background apps.
- **Widget with cover art.** Album cover, song title and artist, plus previous / play-pause / next. Tapping the cover or text opens Now Playing. The last song and cover are remembered, so the widget is not blank after a restart. Play/pause only refreshes the button, not the picture.
- **Now Playing links.** Tap the artist name to open that artist, tap the album title to open that album.
- **Queue animation.** Moving a song (drag handle, Move up / down / to end, Play next), removing one or clearing the queue now slides every row to its new place, the moved song is highlighted, and a dropped song glides into its slot. Works in the Queue tab and in the player's "Up next" list; respects Android's "remove animations" setting.


## v3.2
- **Queue reordering.** In the Queue tab and in the player's "Up next" list every song has a grip (⠿) on the right: press it and drag to move the song, the list auto-scrolls at the edges. The "⋯" menu on a queue row also has Move up / Move down / Play next / Move to end. The song that is playing keeps playing and keeps its place no matter what you move.
- **Truly full-screen on every phone.** The page now draws edge-to-edge behind the status and navigation bars and display cutouts, and pads itself with the real inset sizes (also with the keyboard open). Phone layout now applies up to 1023 px wide, so landscape phones, foldables and small tablets no longer get the cramped desktop sidebar. Landscape uses a left tab rail and a two-column player. The library card is one compact row and only shows on Home/Songs. The player is opaque and no longer wider than the screen; the tab bar fits 360 px phones.
- **Smoother, also in the background.**
  - Album art and app files are cached by the WebView (they were re-fetched from the local server every time a list was drawn).
  - All backdrop blur and the theme-colour transition on the root element are off on phones; long lists skip off-screen rows.
  - Removed the duplicate native layer that scanned the library twice at start and again on every app resume, and that pushed playback state to Android about once a second. Notification/lock-screen position is now a cheap update every few seconds (or at once after a seek); the full notification is rebuilt only when the song or play state changes.
  - While the screen is off the page no longer redraws the queue, player, progress bar or theme; it catches up in one pass when you return.
  - Library sort uses a fast collator and only runs when something was added.

## v3.1 — Per-device EQ / Output device

WAVES is the user's existing native Android/WebView music-player project. This revision focuses on responsive library browsing, lower UI rendering cost, predictable music scanning, and the requested logo-free matte gothic presentation.

## New in v3.1
- **Per-output-device equalizer.** Phone speaker, wired headphones, USB audio, HDMI and every Bluetooth device (AirPods, buds, car, speaker...) each get their own EQ profile: 10-band graphic EQ, tone controls, preamp, volume booster and the EQ on/off switch. A new device starts flat. When the output changes, WAVES switches profile automatically (gain changes are ramped, so there is no click). The Equalizer page shows which device you are editing, lists the other saved profiles, and lets you copy one onto the current device or forget it. The EQ you had before this version moves onto the first device WAVES sees.
- **"Playing on" chip** on the Now Playing screen shows the real output device (name, type icon). Tapping it opens that device's EQ.
- Output detection is native (`AudioOutput.java`): Android 13+ asks the system which device music will use; older versions use Android's own priority order. Bluetooth names need the "Nearby devices" permission on Android 12+, which WAVES requests with the music permission.
- **Build fixes:** the tag reader and MP3 encoder are now bundled in `assets/vendor/` (the old build downloaded them from the internet, which failed offline or behind a firewall). Added Bluetooth permission, Gradle caching, a release build type signed with the personal key, and `noCompress` for web assets.
- **Smoothness:** seek/time text only updates when the second changes, full-screen backdrop blur is off on Android (blurred cover art stays), per-row entry animations removed, short opacity/transform-only motion restored for page changes, menus and dialogs, and button-press feedback fixed.

## Build in Android Studio
1. Install Android Studio (Koala or newer) with JDK 17 and Android SDK Platform 35.
2. File > Open > select this `WAVESAndroid` folder; let Gradle sync (needs internet once for Gradle and AndroidX).
3. Build > Build APK(s), or run `./gradlew assembleDebug` (macOS/Linux: `chmod +x gradlew` first).
4. The APK is in `app/build/outputs/apk/debug/app-debug.apk`.

## Improvements in v2.5
- MediaStore returns songs in artist / album / title order, so WAVES no longer sorts the entire native library in JavaScript after each scan.
- Imported-file metadata is cached by filename, byte size, and modification time. A refresh reuses cached tags instead of running MediaMetadataRetriever over every imported song again.
- Extracted device and imported album artwork is cached locally after first retrieval.
- Song lists start with 48 rows and append small batches on scroll instead of placing 150 rows into the WebView at once.
- Album, artist, and folder cards are paged in groups of 48; the next group is added only when requested.
- Search text is normalized and cached per track, and typing is lightly debounced.
- Repeated song-count/total-duration work is cached and HUD refreshes are throttled.
- Removed remote Google Fonts fetches from the startup path.
- Reduced heavy animation, blur, animated artwork, canvas visualization, hover transforms, and forced layout/reflow. The matte WAVES palette and album-derived accent remain.
- Added the Gradle wrapper to make terminal/Android Studio builds reproducible.

## Library and playback
- Android MediaStore scan with runtime Music & audio permission
- File picker import to app-private storage
- Optional copy of the indexed device library to WAVES private storage
- Local seekable media serving, background playback service, media notification/session, lock-screen controls, and home-screen widget

## Build
Requires JDK 17 and Android SDK platform 35.
- Windows: `gradlew.bat assembleDebug`
- macOS/Linux: `./gradlew assembleDebug`

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`. Open this project in Android Studio and allow Gradle to download its configured Gradle distribution and Android dependencies.

## PixelPlayer source and licensing
The uploaded PixelPlayer repository was inspected as a reference, including its own performance-analysis document. Its included `LICENSE` is proprietary: it permits personal, non-commercial study/use but expressly prohibits redistribution of the software or derivative source/binaries without prior written permission. Therefore **no PixelPlayer application source, assets, or derivative code are embedded in this WAVES ZIP**. The performance improvements above are independently implemented in the WAVES codebase. To legally distribute a direct PixelPlayer-derived merge, obtain written permission from the copyright holder or use a repository version whose license permits that derivative distribution.


## v5.0 - native playback engine (Media3)

Playback no longer runs in the web page. The sound, queue advance, crossfade and equalizer live in `Engine.kt`:

- Two ExoPlayers ("decks") crossfade with the same lengths (0-12 s) and styles as before: Smooth, DJ blend, Echo out, and
  gapless (same album) in Auto mode. "Fade on skip", "Skip silence" and "Level volume" are kept (analysed natively).
- `Dsp.kt` is an ExoPlayer audio processor: preamp, 10-band EQ, 5-band tone, mono, booster and limiter, using the same
  biquad formulas as Web Audio. EQ profiles per output device still work (the page sends the active curve down).
- `WavesPlayer.kt` / `PlaybackService.kt` publish the engine as a Media3 session: notification, lock screen, Bluetooth and
  headset buttons. Playback, fades and next-song changes keep going with the screen off and the page closed.
- The page (`native-bridge.js`) only sends the queue and settings and mirrors state. The queue still belongs to the page
  (auto queue, "same vibe", reorder), and the engine follows it.
- Per-song live effects (reverb, delay, echo, drive, filters) are not applied during native playback; "Save a copy with
  effects" still renders them offline.
