# GrousStream

Ad-free streaming hub for movies, TV, and anime. Grous's own version of Streambert.

## What it does

- Browse and search, with Movies / TV / Anime tabs and genre filters
- Daily rotating picks: the hero and trending order reshuffle at midnight, with a live countdown and an "Update picks now" button. Your watchlist, Continue Watching progress, and download queue are never cleared by a rotation.
- Watch in-app: 227 of 251 titles play right inside the app, streamed from the Internet Archive — public-domain / open-licensed films (silent-era landmarks, 1930s classics, film noir, westerns, Fleischer Superman cartoons, His Girl Friday, Charade, Nosferatu, The General, House on Haunted Hill, Plan 9, A Trip to the Moon, Sintel, Big Buck Bunny, Elephants Dream, Night of the Living Dead, Metropolis, The Cabinet of Dr. Caligari, The Phantom of the Opera, The Gold Rush, Battleship Potemkin, Safety Last!, Sherlock Jr., Carnival of Souls, The Little Shop of Horrors, The Last Man on Earth, A Bucket of Blood, Sita Sings the Blues) plus full public-domain TV episodes and serial chapters (One Step Beyond, The Beverly Hillbillies, Dragnet, Dick Tracy, Zorro). Round 3 (Nov 27) added 80 more playable titles — 19 modern open-licensed films and shorts plus 1950s–60s and earlier public-domain films, serials and TV episodes: Blender open movies and shorts (Tears of Steel, Cosmos Laundromat, Agent 327, Spring, Coffee Run, Caminandes 1–2, Sprite Fright, Charge, Wing It!, Hero), open-licensed films (Star Wreck, TPB AFK, Steal This Film I & II, RiP: A Remix Manifesto, The Internet's Own Boy, Good Copy Bad Copy, Pioneer One), 1950s–60s public-domain films (Manos, Teenagers from Outer Space, Attack of the Giant Leeches, The Wasp Woman, The Screaming Skull, McLintock!, Glen or Glenda, Beat the Devil, Fear and Desire), more 1930s–40s public-domain films (Meet John Doe, The Outlaw, Martha Ivers, Royal Wedding, A Star Is Born, The Hunchback of Notre Dame), more public-domain serial chapters (Flash Gordon Conquers the Universe, Captain America, The Phantom Empire feature cut, Undersea Kingdom, The Phantom Creeps, The Green Archer, The Hurricane Express, The New Adventures of Tarzan) and more public-domain TV episodes (Bonanza, The Dick Van Dyke Show, Stamp Day for Superman). No trips to another site to watch. The other 24 titles are still under copyright with no legal free stream, so they link out to Where to Watch — the app says so plainly.
- Built-in player: play/pause, seek, quality switcher, fullscreen, subtitles control. Watching feeds Continue Watching and resumes where you left off.
- Purple theme, plus a Creators feed: ad-supported uploads play in-app through each platform's official embedded player (YouTube, Dailymotion, Vimeo) — the platform's own ads run, the creator gets paid, and if an ad is skippable there, the player's own Skip button works here too. Titles are badged "Plays with ads" before you tap. Tubi and Pluto TV don't offer embeddable players, so those stay as disclosed "Watch free with ads" link-outs.
- Sign in with YouTube: the Your creators panel signs in with Google (read-only YouTube scope) and pulls your real subscriptions and their latest uploads, newest first, with creator filter chips. A "Recently uploaded" section at the top of the panel shows the newest uploads across all your subscriptions. Uploads play in-app via YouTube's official embed. Sign-in persists across reloads: the token, its expiry, and a cached copy of the feed are stored on your device (localStorage, `grousstream.v1` keys) and the session restores silently; Sign out clears them and revokes the token. Sign-in works from the GitHub Pages site (the authorized origin); other origins show an in-page error until added to the OAuth client.
- Watchlist, download queue, and privacy / playback settings (ad & tracker blocking, subtitles by default, quality).

## Note on subtitles

The player has the subtitles control built, but these Archive titles don't ship subtitle tracks yet, so it reads "No subtitles available" for now. The track system activates automatically for any title given a real track.

## Use it

Open `index.html` in a browser, or enable GitHub Pages (Settings → Pages → Deploy from branch, main) and watch at https://jblaze2grous.github.io/grous-stream/

Your watchlist and progress are stored on your device.
