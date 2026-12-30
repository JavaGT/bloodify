# Bloodify

A Spotify player for the Mac, written in Blood. It needs Spotify Premium for Spotify's songs; songs on the Mac play without.

    app/bloodify/build.sh        builds out/Bloodify.app

Then open `out/Bloodify.app`. **V** turns the window into the visualizer and back, **⌘K** finds and does everything; the other keys are under Settings.

## How it is put together

Five kinds of threads, which talk through channels only:

- the window: `state.blood` is everything it shows, `on.blood` is what happens, `draw/` draws it. It waits for nobody.
- the player (`player.blood`): a song's bytes through the decoder and the equalizer to the speaker, the next song right behind the last frame.
- the library (`spotify.blood`): the only one that talks with Spotify, over `librespot`.
- the visuals (`screen.blood`): draws on textures of its own and hands them to the window; it rests when nobody sees them.
- two workers for covers and files (`workers.blood`).

A change shows at once and is sent after. If Spotify refuses it, it is taken back here too (`model/library.blood`).

`mac/bloodify.m` is what only macOS offers: media keys and Now Playing, the menu bar, choosing a folder, moving the window, textures.

## Another way to play

Spotify closes the way Bloodify gets a song's keys, account by account. Besides Spotify's own client and the songs on this Mac, a track's samples may come from somewhere else: an **adapter** (`adapters.blood`).

An adapter is asked for a Spotify address and answers with a `Source` — a stream from Spotify, or a file of this Mac — or declines. The library's thread asks Spotify's own keys and the enabled adapters in the order set in **Settings › Another way to play**: Spotify first, or the adapters first.

One adapter ships: it runs a program of the person's own with the track's page and a folder to write in, then plays the file the program wrote. No program is named in Bloodify, so any fetcher fits; its path, its arguments, where it runs and where it writes are the person's.

The player no longer tells where a song's samples come from by its `file:` address: the library's thread answers with a `Source`, and the player builds its reel from that.

## Where it keeps things

- `~/Library/Application Support/Bloodify`: `state.json` (where it was), `library.json` (what it showed), `Visuals` (your own `.wgsl` files)
- `~/Library/Caches/Bloodify`: covers, songs that were heard, as Spotify sends them (at most 500 MB; Settings clears them), and `adapters/` (what an adapter's program fetched)
- the Keychain, entry "Bloodify": the sign-in

## Tests

    blood test app/bloodify                              the model, the player to the frame, clicks and keys
    blood run bloodify.shots.main -- OUT                 pictures of every screen, without a window
    blood build bloodify.real.main -o out/real            the app in a real window behind the desktop, with real clicks and keys
    blood run bloodify.fake.main -- HOME SCENE MS [PNG]  the whole app without a window or a sound

The last one has a made-up library, or talks to the pretended Spotify of `librespot/fake` (see `pretend/fake.blood`).
