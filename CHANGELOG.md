# Changelog

## v2.22.0
Fixes for the new Roblox update (0.749), which added a "system tray" mode: Roblox now keeps a hidden copy running after you close a game, can start with Windows, and passes new games to that copy instead of starting fresh.
- **FastFlags, mods, FPS cap and graphics settings apply again.** The hidden tray copy grabbed every launch with the settings it started with, so Orbit's changes were ignored. Orbit now closes that idle copy before launching, so every game starts fresh with your settings.
- **New setting: Let Roblox run in the background** (off by default). Off turns off Roblox's tray mode and its "launch at startup", so Roblox closes fully like before.
- **Overlays, badge and crosshair line up with the game again.** They had been snapping to Roblox's invisible tray window.
- **Session tracking stays on for the whole game.** One busy FPS file used to stop tracking, which closed the overlays and kept re-attaching every few seconds. Orbit also ignores the hidden copy when checking if Roblox is open, so the frame rate cap, Roblox updates and cleanup aren't stuck waiting.
- **No more fake "Roblox crashed" or "Some game files failed to load".** Crash checks now look for a real crash dump; the crash handler always mentions "minidump" in its settings, which was being counted as a crash. Errors from a game's own sounds or images (like BedWars' locked sounds) no longer blame your mods.
- **.mesh mods are skipped**, like Bloxstrap and Fishstrap now do, since Roblox treats swapped meshes as cheating. Any you already had are put back to normal.

## v2.21.2
- **Fixed the fake "Roblox crashed" popup.** Orbit was asking to rejoin the last server whenever Roblox closed while you were in a game, including when you closed it yourself, switched games, or Orbit closed it. Now it only asks when Roblox really crashed: it exited with an error, wrote a crash dump, or logged a crash.

## v2.21.1
- **Chat reports go to the Orbit team only.** Messages aren't hidden automatically anymore, and nobody gets timed out automatically, so a group of friends or alts can't silence someone by mass-reporting. The owner reviews each report and decides.
- **Owner panel:** chat reports now have **Delete message** and **Time out 24h** buttons. The Chat auto-mod card is now Chat timeouts.

## v2.21.0
- **Chat channels:** General, Looking for group, Trading, plus BedWars, Blox Fruits, Grow a Garden and Steal The Crown! channels. The owner can add or remove channels.
- **Looking for group posts:** post "BedWars · needs 2 players" in chat with a **Join me** button. Joining uses Roblox's normal "join friend", so privacy settings still apply. Posts expire after 30 minutes.
- **Reactions and @mentions:** react to messages with 🔥😂👍❤️😮💀, and @mention someone to ping them. Messages that mention you are highlighted.
- **Inbox:** a bell in the title bar for mentions, crew war wins, new badges, crew news, game nights and handled reports.
- **Orbit Pass (Season 1: Supernova):** play through Orbit to unlock 8 tiers of badges, banners and name effects. Premium gets a second track of rewards. Everything you unlock is yours to keep.
- **Achievement rarity:** every achievement shows how many players have it, from Common to 💎 Legendary.
- **Crew officers:** leaders can make officers who can kick members, delete chat messages, reset the join code and schedule game nights.
- **Game nights:** schedule crew game nights. Everyone gets a heads-up, can RSVP, and gets a reminder 10 minutes before. When it's time, there's a Join host button.

## v2.20.0
- **Cussing is allowed in global chat.** Slurs and sexual words are still blocked, and names, bios and statuses stay clean.
- **Socials on profiles:** add your Discord, Snapchat, Instagram, TikTok, YouTube, Twitch or X username to your profile, and pick who can see them: only you, your Roblox friends on Orbit, your crew, or everyone. They're off by default.
- Links, socials and phone numbers still aren't allowed in global chat. Put your socials on your profile instead.
- You can report a profile's socials, and the owner can clear them.
- **Owner panel:** the 💬 button on each bad word chooses whether it's allowed in global chat.

## v2.19.1
- **Fix: custom skies not showing in some games.** Skies, suns and moons from the Pack store now apply in every game, even ones with their own mod profile (like the BedWars kit) and when you hop between games inside Roblox. Before, they only lived in your current mod profile and could get skipped.
- **Skies now also replace Roblox's default sky in games that use a Sky object with Roblox's built-in sky.** They're written to every folder Roblox reads that sky from.
- Games that upload their own sky images still show their own sky. No launcher can change those.

## v2.19.0
- **Global chat:** a new Chat page where everyone on Orbit can talk. To keep it safe: no bad words, no links, and no swapping Discord, Snap or phone numbers with strangers. New accounts can read right away and post after their first day, and there's a short slow mode.
- **Chat auto-mod:** a message that 3 people report hides itself until the owner checks it, and players who get 2 messages hidden in a week are timed out of chat for 24 hours. This works in crew chat too.
- **Required updates:** if a version has a bad bug, the owner can require the fixed one, and older copies of Orbit show an "Update required" screen with a one-click update.
- **Owner panel:** a live stats dashboard (players online, sign-ups, daily players, Premium, which Orbit versions people are on), a Required update card, and a Chat auto-mod card for hidden messages and timeouts.

## v2.18.0
- **Crew chat:** talk with your crew right on the Crew page. Only crew members can see it, bad words are blocked, and you can report or delete messages (crew leaders can delete any message).
- **Weekly crew wars:** the crew with the most hours each week (Monday to Sunday) wins a 🏆 for its crew page. See the countdown and last week's winner on the crew leaderboard.
- **Crew Wrapped:** a shareable card with your crew's month: hours played together, crew MVPs, favorite game, rank and war wins. Save it as an image (Crew page).
- **Status messages:** set a short status like "🎮 Grinding" or "👋 Looking for a squad". It shows on your profile, in Friends and on your crew page.
- **Profile views:** see how many people looked at your profile this week.

## v2.17.0
- **Crews:** start a crew with your friends, with a name and a 2 to 5 letter tag that shows next to your name on profiles, Friends and the leaderboard. Friends join with a 6 letter code. There's a crew page with everyone's play time, and a crew leaderboard (Social > Crew).
- **Profile look:** pick a banner for your profile, show off 3 achievements, and (Premium) give your name a Gold, Rainbow, Aurora or Fire effect. Premium also unlocks the Gold, Galaxy and Holo banners.
- **Report players:** a Report button on every profile for bad names, bios, crews or cheating.
- **Send feedback:** found a bug or have an idea? Send it from the Health page, with your launcher log attached if you want (your Windows name is taken out).
- **Bans:** the Orbit owner can ban accounts that break the rules. Banned players can send an appeal.
- **Beta updates:** Beta Testers can turn on beta updates (Credits > About & updates) to get new versions before everyone else.
- **Owner panel:** new Reports, Bans and Feedback cards.

## v2.16.2
- **Username automod:** usernames with bad words, or that pretend to be Orbit staff (owner, admin, mod, official and so on), are blocked when you sign up or change your name. It catches tricks like Adm1n, M0D and xXAdminXx, while normal names like Modern or Classic still work. Bios get the bad-word check too.
- **Owner panel:** a new Username rules card to add or remove blocked words, test any name, and rename accounts that already break the rules.

## v2.16.1
- **Change your username:** Social > Profile now has a Username box. Type a new name and Orbit tells you right away if it's free. Names someone else already has can't be used. You log in with the new name from then on, with the same password.
- The owner key log shows when a player changes their username.
- **Fix: Roblox staying muted after you tab back in.** Orbit now unmutes Roblox on every sound device (not just your default one), double-checks for a few seconds after you click back in and fixes it if the sound didn't come back, and unmutes Roblox if it was left muted after closing while tabbed out.

## v2.16.0
- **Orbit profiles:** every Orbit account now has a profile with your Roblox avatar, badges (Founder, Premium, Beta Tester and more), a bio, total and weekly play time, your level and your most played games. It updates by itself while you play (Social page).
- **Friends on Orbit:** see which of your Roblox friends use Orbit, what they're playing right now, and join them in one click.
- **Leaderboard:** who's played the most through Orbit this week and of all time, with a podium for the top 3.
- **Roblox account switcher:** save all your Roblox accounts on the new Accounts page and switch between them in one click. Logins stay on your PC, locked with Windows encryption, and are never uploaded.
- **Keystrokes overlay counts every click:** the CPS counter used to top out around 10 because quick clicks slipped between checks. It now gets every press straight from Windows, so 15, 20 or 30+ CPS shows correctly, and even the fastest taps light up the keys.
- **Fresh look:** a light that circles cards when you hover them, shimmering page titles, a glowing title bar edge, a soft light that follows your cursor, and a hyperspace jump through the stars when you switch pages (you can turn it off in Appearance).
- You can hide your profile, keep yourself off the leaderboard, or stop sharing what you're playing (Social > Profile). Streamer mode always hides your game.

## v2.15.0
- **Orbit accounts:** Orbit now asks you to log in or make an account (just a username and password). Your name shows at the bottom of the menu, with a log out button next to it.
- **Premium keys are now one key per account.** A key that's already been used can't be redeemed by anyone else. If you already had Premium, it moves to your account the first time you log in.
- Forgot your password? Ask the Orbit owner to reset it.

## v2.14.1
- **NEW! tags:** after an update, the sections with new stuff get a NEW! tag in the menu. Open the section and the tag goes away, and the new part is highlighted so you can spot it.
- **Menu highlight fixed:** the highlight on the selected menu item no longer spills onto the item below it.

## v2.14.0
- **6 new Premium skies:** Aurora Night, Deep Space Nebula, Cotton Candy, Blood Moon, Golden Hour and Synthwave. They're full detail, with clouds, nebulas, northern lights and a neon grid (Mods page, Pack store).
- **New Premium suns and moons:** Black Hole Sun, Neon Sun, Frost Sun, Ringed Planet, Blood Moon and Crescent Moon. These swap Roblox's normal sun and moon, which lots of games keep even when they have their own sky.
- **Skies fixed:** the sides of custom skies now line up exactly the way Roblox expects, so there are no seams. If you have Starry Night, Sunset or Clear Day, press Remove and then Get to download the fixed version.
- Premium items in the Pack store have a gold Premium tag. If Premium runs out, they're removed and Roblox's normal ones come back.

## v2.13.3
- **FPS counter fixed:** the FPS overlay showed "-- FPS" unless FPS tracking was also set up separately. Turning on Show FPS now sets everything up for you, and the overlay card tells you if a step is left (a one-time Windows permission, then signing out and back in once).
- If the FPS counter can't read your FPS in game, the overlay now says why instead of just showing "--".

## v2.13.2
- **Sharper custom skies:** Starry Night, Sunset and Clear Day are now full resolution (1024×1024, the same as Roblox's own sky). If you already have one, press Remove and then Get to download the new version.
- Custom skies replace Roblox's default sky. Games that set their own sky, like BedWars, keep theirs, and the Pack store now says so.

## v2.13.1
- **"What's new" only shows once:** it pops up the first time you open Orbit after an update, then stays away until the next update. Before, changing any setting could make it come back every time you opened Orbit.

## v2.13.0
- **Idle screen:** if you don't touch the mouse or keyboard for 30 seconds, Orbit's menu fades away and only your background shows. Move the mouse and everything comes back. It waits while a window is open or you're typing, and you can turn it off on the Appearance page.

## v2.12.0
- **Speedrun timer (Premium):** an on-screen timer over Roblox with splits and a personal best for every game. Ctrl+Alt+T starts and stops it, Ctrl+Alt+Y splits, Ctrl+Alt+U resets (Boost page).
- **Join when space opens (Premium):** pick a full server and Orbit keeps checking it, then joins you the moment a spot frees up. Works from a join link, a server in the list, or a player's card when Roblox shows which server they're in.
- **Shrink for Discord (Premium):** one click turns a clip into a copy under 10 MB so it fits in a Discord message.
- **10 new Premium themes:** Galaxy, Firefly Night, Ruby, Ocean Deep, Vaporwave, Toxic, Candy, Midnight Rose, Arctic and Sunset Drive.
- **New Premium backgrounds:** Fireflies and Holo.
- **New Premium sound packs:** Arcade and Crystal.
- **Premium crosshairs and cursors:** Gold Halo, Diamond Sight, Plasma Ring, Royal Cross, Gold Arrow, Holo Ring and Crown.
- A welcome screen when you activate Premium, and a shiny Premium badge.

## v2.11.0
- **Custom skies fixed:** installing a sky now turns off Plain gray sky, which was replacing it with a flat light sky (it was on for BedWars). There's also a new **Hide Roblox's clouds** switch in the Pack store, so custom skies aren't covered by clouds. Orbit also warns you when your texture quality is on Lowest, which makes skies blurry.
- **Discover:** a new page with what's trending on Roblox and a game search. Play in one click or add games to your Library.
- **Orbit Wrapped (Premium):** your month, your year or all time as a story, plus a shareable image (Stats page).
- **Auto-tune (Premium):** Orbit checks your graphics card, CPU, memory and screen and picks the best settings (Boost page).
- **Auto-setups (Premium):** link a saved setup to a game in your Library, and it switches on when you launch that game.
- **Auto-clip lag spikes (Premium):** saves an instant replay when your ping suddenly jumps.
- **Theme maker (Premium):** make your own Orbit theme and share it with a code (Appearance page).
- **AFK kick warning:** a heads-up about 3 minutes before Roblox kicks you for being idle.
- **Private servers:** save private server links for each game and join in one click (the ⋯ button on Library games).
- **Daily time limit per game:** a heads-up 10 minutes before, and when you hit it.
- **Share codes:** share your crosshairs, cursors, setups and themes as a code a friend can import.
- **Weekly recap to Discord:** posts your recap every Sunday. Friend and game update alerts can go to Discord too.

## v2.10.1
- The connection test works on networks that block ping. Orbit measures your connection a different way there instead of reporting 100% lost packets.

## v2.10.0
- **FPS and ping overlay (Premium):** your FPS in big tilted numbers and a live ping graph in a corner of the game (Boost page). Pick the corner, and tilted or straight.
- **Mute Roblox when you tab out (Premium):** Roblox goes quiet when you switch windows, and the sound comes back when you click in.
- **Do Not Disturb while playing (Premium):** Windows notifications stay off during a game.
- **Setups (Premium):** save whole setups like Competitive or Streaming on Home and switch in one click, or with Ctrl+Alt+1, 2 and 3.
- **Weekly challenges (Premium):** three new goals every week on Achievements, with bonus XP toward your Orbit level.
- **Pause music when a game starts:** Spotify, YouTube and other players pause when you join and start again when you leave.
- **Roblox status:** Home shows whether Roblox itself is having problems.
- **Connection test:** checks ping, lost packets and jitter (Health page), and can warn you at the start of each game.
- **Lighter graphics on battery:** laptops on battery start Roblox with lighter graphics and 60 FPS.
- **Auto-screenshots:** a screenshot every 5, 10 or 15 minutes while you play.
- **Where you've played:** a world map of every server location you've been in (Stats page).
- **Best time to play:** which hours of the day give you the lowest ping (Stats page).

## v2.9.0
- **Party (Premium):** share your party code (Library > Party). Friends who join your party press Join leader or Ctrl+Alt+P to land in the same server as you.
- **Auto server hop (Premium):** if your ping stays above 100, 150 or 200 ms for a minute, Orbit asks you or moves you to a better server in the same game (Stats page).
- **PC stats on the badge (Premium):** CPU and GPU usage next to your ping, plus GPU temperature on NVIDIA cards.
- **Clip gallery (Premium):** watch your instant replays in Orbit (Screenshots page), save a trimmed copy, copy the file, share it to Discord or delete it.
- **Premium looks:** Royal Gold, Aurora and Obsidian themes, an animated Aurora background, and a gold frame on your player card.
- **FPS cap per game:** set a frame rate for each game in your Library, like Unlimited in BedWars and 60 in slower games.
- **Your own death sound:** pick any MP3, WAV or OGG in Mods > Orbit packs > Death. Orbit cuts it to 4 seconds and makes it Roblox's death sound.
- **Custom skies:** Starry Night, Sunset and Clear Day in the Pack store. They show in games that use Roblox's default sky. Store items can be removed now too.
- **Video backgrounds:** Appearance > Background > My picture or video now takes MP4 and WebM.
- **Premium reminder:** a heads-up 3 days before your premium key ends.
- **Owner panel:** make keys for a whole list of players at once, and post giveaways, events and updates to Orbit News.

## v2.8.0
- **Cursor maker:** design your own mouse cursor in Mods. Pick a style (Arrow, Dot, Ring, Ring + dot, Cross or Diamond), a color, the size, thickness, edge and glow, then save it and equip it in one click. Your cursors show first in the Cursors tab, with a Delete button.

## v2.7.2
- **Cursors and crosshairs fixed:** pressing **Equip** now puts it straight into Roblox. Before, it only changed once Roblox was launched through Orbit, so the game could keep an old cursor. Equipping one replaces the last one, an EQUIPPED tag shows which one is on, and **Unequip** puts Roblox's own back. Equipping also turns mods on if they were off. If Roblox is open, the new one shows after you restart Roblox.
- **Remove grass, Plain gray sky and Low-detail meshes** in FastFlags are now Premium.

## v2.7.1
- **Turning a premium key off works right away now.** Orbit used to read the list of turned-off keys from a copy GitHub caches for a few minutes, so a key you'd just turned off could still count as on. It now reads the live list. On the owner's PC, turning a key off applies instantly.

## v2.7.0
- **Premium now covers specific features instead of the whole Boost page.** Premium unlocks:
  - FPS Boost, plus Roblox CPU priority, the high performance power plan, fastest GPU, Windows Game Mode, turning off Xbox recording, and boosting game profiles
  - The server location popup and the in-game server badge (position, size, live ping, session timer)
  - Game update alerts, auto-reconnect and lag spike alerts
  - Join a player and friend alerts
  - Session history
  - Capture: FPS tracking, instant replay and Roblox screenshots
  - Global hotkeys
  - Extensions (Orbit Item Preview)
  - The Potato FastFlags preset
- **Free for everyone:** game kits, the frame rate cap (including Unlimited), Roblox graphics quality, Launch with Roblox, and everything else.
- The tab-out guard stays on for everyone, so free players using Unlimited FPS keep a smooth PC.
- Your premium settings are kept while premium is off and come back as they were when you activate a key. Hotkeys start within 30 seconds of activating.

## v2.6.1
- The owner no longer gets premium automatically. To test premium, make a key for yourself on the Owner page and put it in on the Premium page, like any player.

## v2.6.0
- **Premium page:** a new Premium section in the menu. Put in a premium key to unlock premium, see how many days you have left, and see everything premium unlocks.
- **Keys work for one player only:** each new premium key is made for one Roblox account and only works while that account is the one playing. A shared key does nothing for anyone else. The time starts when the key is made.
- **Owner panel:** the player's username is checked against Roblox when you create a key. Connect GitHub once and turning keys off or back on is a single click, with no GitHub page to edit. The token is saved encrypted on your PC.

## v2.5.0
- **Boost is now a Premium feature.** Without premium, the Boost page shows a lock. FPS Boost, game kits, the frame rate cap, graphics quality and the other performance tweaks there need an active premium key. If you had them on without premium, Orbit puts your old settings back.
- **The Potato preset in FastFlags is Premium too.** The other presets and every graphics option stay free.
- A lock icon shows next to Boost in the menu until premium is active. "I have a key" takes you straight to Credits > Orbit Premium.

## v2.4.0
- **Orbit Premium:** paste a premium key in Credits > Orbit Premium to turn it on. A PREMIUM tag shows next to the version in the title bar while it's active.
- **Owner panel:** a new page that only shows on the owner's PC. It creates premium keys for players (forever, 30 days or 7 days), lists every key given out, and can turn keys off or back on.
- **Crosshair overlay fix:** games like BedWars replace Roblox's cursor with their own, so custom crosshairs never showed up there. Orbit now draws your crosshair on top of the game, in the exact middle of the Roblox window, so it works in every game. It's click-through and hides when you tab out. Turn it on in Mods > Crosshair overlay. Saving a crosshair in the maker turns it on for you.

## v2.3.0
- **Friend alerts:** tap the bell next to a player in Library > Join a player and you'll get a popup when they start playing. Press Ctrl+Alt+F to join them.
- **Share to Discord:** paste a channel webhook once, then post your player card, weekly recap or a join link with one click (Discord page).
- **Stream overlay:** a live card for OBS with your game, server region, session time, ping and FPS. Add it as a Browser source (Discord page). Follows streamer mode.
- **Orbit News:** a new News page with updates, events and giveaways, plus a badge when there's something new.
- **Pack store:** new crosshairs, cursors, sounds and fonts you can install in one click (Mods page), added without needing an Orbit update.
- **Español and Português:** menus, titles, buttons and setting names (Appearance > Language).
- **Game update alerts:** a popup when a game in your Library releases an update, and "updated" labels on Library cards.
- **Session recap:** after each game, a popup and a Home card with your time, ping, lag spikes, FPS and disconnects.
- **Orbit levels:** earn XP from play time, achievements and days played. Your level and title show on Achievements and your player card.
- **Storage cleaner:** see what's taking space (old Roblox versions, logs, cache, Orbit temp files, clips) and clean it, or turn on auto-clean (Health page).
- **Settings sync:** keeps a backup in your OneDrive, Google Drive or Dropbox folder so a new PC can restore everything (Credits page).
- **Emoji style:** use your PC's Windows emoji in Roblox chat instead of Roblox's own (Mods > Fonts).

## v2.2.0
- **Unlimited FPS is back** as an option, now with a **tab-out guard**: when Roblox isn't the window in front, Orbit drops it to low priority and Windows' power-saving mode, so Discord, your browser and the desktop stay smooth. Full speed returns the moment you click back into Roblox. The guard is on by default (Boost > Fine-tune).
- **Join a player:** type a Roblox username in the Library to see if they're online or in a game, then join their server in one click. It works whenever their Roblox privacy lets you join them. Recent players are saved for quick rejoining.
- **Auto-reconnect:** if Roblox disconnects you (lost connection, error 277 or 279), Orbit puts you back in the same server, or a fresh one if it's gone.
- **Lag spike alerts:** the in-game badge flashes red when your ping suddenly jumps.
- **Region test:** on the Servers page, see which Roblox region gives you the lowest ping, using servers you've actually played on. The region hopper defaults to your best one.
- **Join links:** copy a link friends can click to join your exact server (Home, mini player, Ctrl+Alt+J or the taskbar menu).
- **Fonts:** swap Roblox's fonts for Inter, Poppins, DejaVu Mono, or your own .ttf/.otf file (Mods page).
- **Movement sound packs:** new jump, landing, footstep and get-up sounds: Soft Steps, Retro and Quiet (Mods > Movement).
- **Player card:** a shareable image of your all-time stats with your Roblox avatar (Stats page).
- **Streamer mode:** hides server locations and join buttons from the badge, popups, Home, the mini player and Discord.
- **Bedtime:** a heads-up 10 minutes before the time you pick, and optionally closes Roblox when your match ends (or 15 minutes after).
- **Taskbar menu:** right-click Orbit on the taskbar for Launch Roblox, Rejoin, New server and Copy join link.
- **Screenshot hotkey:** Ctrl+Alt+S saves just the Roblox window to that game's screenshot folder and copies it.
- **FPS tracking:** real frame rate and 1% lows per session, plus live FPS on the badge, measured from outside Roblox with PresentMon. Needs a one-time Windows permission (Boost > Capture).
- **Instant replay:** keeps the last 15, 30 or 60 seconds recorded; press Ctrl+Alt+C to save a clip to Videos\Orbit. Off by default because recording costs some CPU.

## v2.1.1
- **Fix: PC freezing when you tab out of Roblox.** The Unlimited frame rate option let Roblox push your graphics card so hard (especially on loading screens and teleports) that Windows couldn't draw the desktop or other apps. Unlimited is gone: the highest cap is now 240 (Roblox's own maximum), and anyone who had Unlimited is moved to 240 automatically, even if they launch Roblox without Orbit.
- **Overlays step aside properly:** the server badge and keystrokes overlay now fully hide whenever Roblox isn't the window in front, instead of staying as invisible always-on-top windows, and no longer re-assert "always on top" several times a second.
- Orbit's background helpers run at normal priority again.

## v2.1.0
- **Crosshair maker:** design your own shift-lock crosshair on the Mods page. Pick a style (cross, dot, circle, T or X), color, length, gap, thickness, outline, opacity and center dot, with a live preview over a BedWars-style map. Save it and use it everywhere or for one game.
- **Per-game crosshairs:** every game in your Library can have its own crosshair. It switches in when you launch that game from Orbit and switches back for everything else. The BedWars kit now uses this too.
- **Roblox updates ahead of time:** when Roblox releases an update, Orbit downloads and installs it in the background while Roblox is closed, so launching never sits on Roblox's "Updating" screen. Every file is checked, and if Roblox ever changes how its update is packaged, Orbit steps aside and lets Roblox update itself. Status is on the Health page.
- **Keystrokes and clicks overlay:** W A S D, Space and your mouse buttons light up on the Roblox screen, with clicks per second. Turn it on in Stats and pick a corner.
- **Daily play goal:** pick 1 to 6 hours. A progress ring at the top of Stats shows today's time, and a popup lets you know when you reach it.
- **Theme gallery:** eight ready-made looks in Appearance, including Neon Tokyo, Bed Wars, Emerald, Inferno, Glacier, Gold Rush and Sakura.
- **Fix:** the Library could show each game twice when it refreshed.

## v2.0.0
- **Much faster:** the server location popup, the in-game badge and launching Roblox from the website no longer wait for the whole app to unpack every time. Orbit now keeps a small, always-ready helper for this background work, so they start almost instantly.
- **Location in about a second:** Orbit looks up the server as soon as Roblox connects instead of waiting, remembers server locations and game names it has seen before, and shows the badge together with the popup instead of 7 seconds later.
- **Your Roblox avatar in Credits:** @stabzane's credits now show the real Roblox avatar, refreshed with every Orbit update (and every few hours). Click it to open the profile.
- **Shift-lock crosshairs:** 6 new high-visibility crosshairs (Cyan Cross, Green Plus, Red Dot, Circle Dot, Yellow T, Pink Chevron) with dark outlines so they stay visible on bright skies and wool. They replace the crosshair you see in shift lock and first person.
- **More cursors:** Neon Arrow, Big Cyan Dot and Green Ring.
- **BedWars kit:** one click on the Boost page gives BedWars its own FPS-focused profile (low textures and lighting, no grass, low-detail meshes, Direct3D 11), installs the crosshair you pick and adds BedWars to your Library.
- Packs on the Mods page are now split into Crosshairs, Cursors and Sounds.

## v1.9.1
- **Fix:** the server badge and live tracking could stop working with FPS Boost on. With Roblox on high priority and an unlimited frame rate, Windows' own tools slowed down so much that Orbit mistook its tracker for a dead one and replaced it, and the badge never got drawn. Orbit now checks processes directly (instantly, no slow Windows tools) and keeps its own badge and tracker responsive.
- **Gentler priority:** Roblox now gets above-normal priority instead of high, so your PC, Discord and overlays stay smooth.
- A warning on the Boost page when the frame rate cap is set to Unlimited.

## v1.9.0
- **FPS Boost:** one button on the Boost page sets Roblox and Windows up for the most frames. It switches to performance-friendly graphics flags, sets Roblox's own frame rate cap and graphics quality, gives Roblox high priority and the high performance power plan, runs it on your fastest GPU, turns on Game Mode and turns off Xbox background recording. Pick Max FPS or Balanced. Turning it off puts every old setting back.
- **Fine-tune:** choose a frame rate cap (60, 144, 240 or unlimited) and Roblox graphics quality yourself, and toggle each Windows tweak on its own.
- **Quick presets:** Potato, Balanced, Quality or Reset on the FastFlags page, per game too.
- **Smart join:** Play buttons can pick the open server with the best ping.
- **Region hopper:** pick a region (US East, Europe, Asia...) and Orbit hops through servers until it lands in one there.
- **Ping history:** every session records your ping. Game pages show a ping graph and your average ping per server location.
- **Crash reader:** when Roblox crashes or kicks you, Orbit reads the log and explains why (lost connection, graphics driver, out of memory, error codes) in Health > Recent problems.
- **Roblox update watch:** when Roblox updates, Orbit puts your FastFlags and mods back automatically and lets you know.
- **Share your setup:** copy a theme code for friends, and export or import mod profiles as .orbitpack files.
- **Screenshot sorting:** move screenshots into folders by game, automatically after each session if you like, and filter by game.
- **Interface size:** Compact, Normal or Large.
- **Mini player:** a small always-on-top window with the game, server location, ping, timer, Rejoin and New server. Open it with the button at the top.
- **Fix:** turning off the startup animation no longer leaves a blank screen.

## v1.8.0
- **Live ping and session timer on the server badge:** see your ping to the server (green, yellow or red) and how long you've been in it, right on the Roblox screen. Both can be turned off in Stats.
- **Health page:** checks that Roblox, links, overlays, tracking and the background helper are all working, with a Fix button for anything that isn't.
- **Repair tools:** clear Roblox's cache, put Roblox back to stock, reset your FastFlags, or reinstall Roblox with the official installer.
- **Global hotkeys:** Ctrl+Alt+R rejoins, Ctrl+Alt+N hops to a new server, Ctrl+Alt+B shows or hides the badge, Ctrl+Alt+O opens Orbit. Works while you're in game.
- **Saved servers:** star any server in your history and join it again from the Library.
- **Play calendar:** a heatmap of the last six months with your current and best streak.
- **Game pages:** click any game in Stats or the Library for its total time, longest session, favorite server locations and session history.
- **Break reminders:** optional popup after 30 minutes to 2 hours of play.
- **Custom accent color:** pick your own two colors. The in-game badge and banner use them too.
- **Orbit packs:** original cursors and death sounds you can preview and install in one click from Mods.
- **Startup animation:** a quick black hole intro when Orbit opens (can be turned off in Appearance).

## v1.7.3
- **Fix:** the server badge now appears where you choose (top right by default) instead of getting stuck in the top-left corner behind Roblox's menu button.

## v1.7.2
- Internal: better on-screen checks for the server badge in the automatic Windows tests.

## v1.7.1
- **Fix:** the server badge now recovers from drawing errors instead of silently staying invisible, and logs where it places itself.

## v1.7.0
- **Works however you open Roblox:** while Orbit is open, it notices Roblox running and turns on tracking, the location banner and the server badge, even if you started Roblox from its own app or another launcher.
- **Start with Windows (optional):** a tiny background helper with no window, so all of this works even when Orbit is closed. Turn it on in Stats.
- **Link guard:** if another launcher takes over the Roblox Play links, Orbit switches them back.
- **New server badge:** smaller and on the side of the Roblox window, below Roblox's top bar, and it follows the window. Choose top left, top right, bottom left, bottom right or center, in Small (location only) or Normal (with the game name).

## v1.6.9
- **Fix:** live tracking works again. v1.6.7 mistook real Roblox game logs for short helper logs and ignored them, so nothing showed during play.
- **Now playing card:** Home shows the game you're in, its server location and a live timer while you play.
- **Fix:** you now get the location banner even when Orbit attaches to a game that's already running.
- **Exclusive fullscreen warning:** Home and Stats tell you when exclusive fullscreen is blocking overlays, with a one-click fix.
- **Fix:** tracker processes left behind by very old Orbit versions (including script versions) are now shut down too.

## v1.6.8
- **The X button now fully closes Orbit.** No more hunting for the tray icon to quit.
- **Updates install when you close:** if an update has finished downloading, closing Orbit installs it, so the next time you open Orbit it's already on the new version.
- Want the old behavior back? Turn on **Close to the system tray** in Appearance.

## v1.6.7
- **Server badge:** a small pill at the top of your screen shows the game and server location for as long as you're in that server. Clicks pass through it, and it hides when you tab out of Roblox. Turn it off in Stats.
- **Fix:** old background trackers are now always replaced, even on PCs where Windows' process info service (WMI) doesn't respond. If one still won't let go, Orbit tracks your session anyway.

## v1.6.6
- **Fix:** Orbit now stays connected after you press **Launch Roblox**. Games you pick inside Roblox afterwards are tracked, including teleports between places.
- **Fix:** Orbit follows the real game log instead of the short helper log Roblox creates when you join from the website while Roblox is already open.
- **Fix:** old background trackers are replaced right away, so Launch no longer waits about 15 seconds.
- **Fix:** if Orbit starts while you're already in a game, it picks up that game and its play time from when you actually joined.
- **New location popup:** a banner slides down at the top of the screen when you join a server. It never takes focus away from Roblox.

## v1.6.5
- **Fix:** restarting after an update no longer shows "Orbit couldn't open its window" or "Failed to remove temporary directory". Each copy of Orbit now starts with its own clean files.
- **Fix:** closing Orbit while you're in a game no longer breaks session tracking.

## v1.6.4
- **Fix:** the title bar (minimize, maximize and close) is no longer cut off at the top of the window. The maximize button still makes Orbit fill the screen.

## v1.6.3
- **Fix:** the server location popup and stats now work even if an older copy of Orbit was still running. Orbit shuts down stale copies and takes over tracking.
- **Fix:** Orbit ignores Roblox's crash-handler log and always follows the real game log.
- **Live stats:** Home, Stats and Achievements refresh on their own while Orbit is open.

## v1.6.2
- **Setup fix:** setup no longer fails with "cannot find the file specified" on PCs where PowerShell isn't on the system PATH. Orbit now finds Windows tools directly.
- **Setup fix:** if a shortcut can't be created, setup still finishes and tells you.
- **Maximize:** Orbit and the installer can be maximized with the new title bar button or by double-clicking the title bar.

## v1.6.1
- **Fixes:** Orbit now logs every startup step and any window error, which makes problems much easier to track down.
- **Fixes:** session tracking no longer picks Roblox's crash-handler log by mistake.
- **Fixes:** every release is now tested on a real Windows machine before it's published.

## v1.6.0
- **Game library:** pin your favorite games with big thumbnails. One click plays them, and each game can use its own FastFlags and mod pack.
- **Server finder:** see every open server with player counts, ping and FPS, then join the emptiest server or the best ping.
- **Recent servers:** your last servers on the Home page, ready to rejoin.
- **Stats:** a weekly recap you can save as an image, plus a full session history with server locations.
- **Achievements:** 15 badges that unlock as you play, with a little celebration.
- **Screenshots:** your Roblox screenshots in a gallery with a full-size viewer.
- **Boost:** high priority for Roblox, a high performance power plan, and apps that open (and close) with Roblox.
- **Command palette:** press Ctrl+K to search pages, games and actions.
- **Sounds and backgrounds:** launch sound packs, a warp-speed background, nebula mode, or your own image.
- **System tray:** Orbit stays by the clock with quick Launch, Rejoin and Library options.
- **Backup & restore:** move all your settings, profiles, mods and stats to another PC in one file.

## v1.5.0
- **Installer:** OrbitSetup.exe installs Orbit for you, with no admin needed. It adds Start menu and desktop shortcuts and puts an uninstall entry in Windows Settings > Apps.
- **Auto-updates:** Orbit checks GitHub when it opens and downloads new versions in the background. A glowing button in the title bar installs them, and if you skip it they install the next time you open Orbit.
- **About & updates card** on the Credits page, with an auto-update switch and a "Check for updates" button.

## v1.4.0
- Hover effects: the black hole spins up, tilts toward your cursor and flares when you click it. The stars drift with your mouse, cards tilt in 3D, and the Launch button leans toward your cursor.

## v1.3.0
- Purple black hole theme: starfield, an animated accretion disk, glass panels and new accent colours.

## v1.2.0
- New app window with animations, plus an app icon you can pin to the taskbar.

## v1.1.0
- Mod profiles, per-game FastFlags, server location popup, rejoin last server, play-time tracking, crash rejoin, custom Roblox icon, themes and Credits.

## v1.0.0
- First release: FastFlags, mods, Roblox link handling and Discord Rich Presence.
