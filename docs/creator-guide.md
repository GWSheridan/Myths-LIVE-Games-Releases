# Myths LIVE Games creator guide

**We Are Born To Rise.**

## Install and set up

Download the x64 setup file and its checksum from the approved Myths LIVE Games release page once one is available. Run the installer in your Windows account. The portable edition can run directly from its own `.exe`. Both editions save studio data in the Windows user profile. An unsigned test build may display an unknown-publisher warning in Windows. Keep your Windows security protections enabled and use builds from the established release source.

The first-time wizard opens on the first launch. Choose a theme, connect TikFinity if you are going LIVE, copy the overlay link and rehearse the wheel. You can skip the wizard and use manual games offline. Reopen it from **Settings → Reopen setup wizard**.

## Connect TikFinity and your stream

1. Open TikFinity Desktop on the same computer. Connect it to your own TikTok LIVE in TikFinity and enable the local Event API.
2. In Myths, open **Settings → TikFinity Desktop**. Use `ws://localhost:21213/` unless you changed the local port. Save, then select **Connect TikFinity**.
3. Send a genuine comment and check the most recent event time. A socket connection means that TikFinity is reachable. LIVE activity appears when the app receives a supported event.
4. Select **Current game** in Overlay Studio and copy the link for your streaming app. This source follows the current game. Select a game or widget to copy a link for a dedicated scene.

In **OBS**, select **Copy OBS link**, add a **Browser Source**, paste the URL and match the canvas dimensions. The default address is `http://127.0.0.1:4780/overlay`. Leave the source’s audio enabled if you want game sound in the broadcast. [OBS Browser Source guide](https://obsproject.com/kb/browser-source)

In **TikTok LIVE Studio**, select **Copy LIVE Studio link**, add a **Link** source and paste the full URL ending in `#tiktok.studio`. The default address is `http://127.0.0.1:4780/overlay#tiktok.studio`. Select **Preview** to check the picture, then select **Add source**. Turn on **Custom resolution** if needed and set it to match your Overlay Studio layout.

If Link is unavailable, open **Fullscreen LIVE preview**, press Escape to switch to windowed mode, then add **Myths LIVE Games Overlay** as a **Window capture** source. Leave the overlay window open. The browser link and capture window show the LIVE workspace. Use the in-app preview to rehearse Test Mode privately. [TikTok LIVE Studio source guide](https://www.tiktok.com/live/studio/help/article/Get-started-with-your-first-LIVE/Whats-a-source?lang=en)

## Run a game

Open **Games Library**, choose a game and use **Live Control Centre**. Use **Open entries** to register a viewer who sends the exact entry keyword shown in the control panel. The default keyword is `!join`. You can close entries manually or start the game to lock a snapshot of eligible participants. Use **Restart** between games to make a fresh round with the current pool. Cancel discards the current round. Pause freezes a countdown or running game until you resume.

| Game | Host workflow |
| --- | --- |
| Wheel of Myths | Set timing, winner count and entry thresholds in **Game settings**, then select **Open entries** or add names manually. Search **Wheel entries** on the host screen. The list locks to the eligible names when you select **Spin wheel**. |
| Vertical Spinner | Choose timing and open free entries. The centre position settles on the selected name. Use a portrait scene for a vertical stream. |
| Last Myth Standing | Set the number eliminated each round. Run rounds manually or turn on automatic advancement. Optional redemption picks people uniformly from the previously eliminated pool once. |
| Mystery Boxes | Add one entertainment prompt per line. Open a particular box or choose a random unopened one. If repeat prevention is enabled, clear opened boxes when you want to reuse the library. |
| Tournament Arena | Set single elimination, double elimination or round robin. For manual seeding, move participants into order before starting. Click a match label to start its countdown. Record the winner or choose **Simulate** for entertainment. In round robin, shared highest scores are recorded as joint winners. |
| Duck Racing | Select one of eight tracks, duration, weather, racer style, camera presentation and visible racer count. The entire eligible pool enters the random order. The overlay shows a limited number of racers and history records the full finishing order. |
| Quiz Master | Use the question editor or import a JSON pack. Add accepted variants including option letters where appropriate. Viewers answer through comments. The first valid answer per question counts. Optional tie-breaker questions are reserved for the leaders. Remaining ties rank by cumulative delivery time and stable participant identifier. The delivery grace period extends the question timer. |
| Myths Plinko | Set the peg count and add a prompt for each landing zone. The ball follows a fixed path after the game starts. Use the outcomes for free entertainment and conversation. |

## Participants

**Wheel of Myths** starts in **Host only** mode. Your host preview shows the spin and winner while the browser source stays blank. Use **Show overlay** in Live Control Centre when you choose to share the wheel.

Under **Wheel entry rules**, set the number of taps, matching comments or shares needed to qualify. A viewer who meets any enabled threshold gets one entry. A value of `0` turns a route off. Rules are locked once you open entries. Select **Restart** to change them for the next round.

Set a separate **Diamonds per thank-you** threshold to acknowledge supporters in the host controls. At a threshold of 100, the host sees two acknowledgements for a viewer who reaches the milestone twice. Myths counts the completed gift or streak once, using the Diamond value reported by TikFinity. The draw uses one equal, free entry per eligible viewer.

Paste usernames, import a TXT file or import a CSV with a `username` column and an optional `group` column. Use the pool position control for manual tournament seeding. Search and sort by username or group. A session exclusion affects the current pool. The blocklist also affects future entries. Save a pool for reuse or export it to CSV. If the game removes winners, enable re-entry in Settings only when your rules allow them to enter again.

## Overlay, theme and sound studios

In Overlay Studio, choose landscape, portrait, square or custom dimensions. Select an element, drag its label to move it or drag its corner to resize. You can also enter coordinates, opacity, scale, layer and dimensions with the keyboard. Turn on safe-area guides and grid snapping to line up elements. Lock an element to protect it from dragging. Export a layout copy and import it on another computer. Add a permitted PNG, JPEG or WebP as the wheel logo or background and enable the relevant element.

Theme Studio includes 18 built-in themes. Choose one or edit its colours, display font, wheel frame, particles and winner reveal. Export an applied theme as a versioned JSON file and use **Import theme** to share it. Import your artwork separately in Overlay Studio.

Sound Studio lets you preview and replace built-in sounds with WAV, MP3 or Ogg files. Control each audio group and choose a single output. If you use OBS and LIVE Studio simultaneously with overlay audio enabled in both, mute one capture source. Use Performance quality or reduced motion if your stream machine needs it.

## Event Actions and Test Studio

Choose a trigger, optionally specify an exact comment or observed gift name or ID, then choose an effect. Use cooldown and per-minute limits to protect the broadcast from alert bursts. Use `{user}` to insert the viewer’s label. Only a free chat comment can register an entry. Gifts may trigger effects such as an alert, particles or sound.

Open **Test Studio**, enter Test Mode and add a preset pool or send a simulated event. Use the game controls to test with that pool. The banner identifies simulated data. Switch back to the LIVE workspace when ready to stream. Export any test usernames to a CSV if you explicitly want to use them as a manual pool.

## Game history, backup and updates

Open Game History to see completed rounds and their recorded results. Filter by date or session type, or export the date range to CSV. Statistics use locally stored game records. Set your history retention in Settings. To move or recover studio data, export a backup, keep it somewhere safe and use Restore backup on the new installation. Restoring replaces existing local studio data after confirmation.

Check Application Updates for a configured release feed. The app verifies the signed release manifest before offering its download page. Download the file through the release page, then select **Verify downloaded installer**. Close the studio and run the verified installer when your stream is finished. Settings and game records are stored separately from the installation directory.

## Troubleshooting and privacy

- **No LIVE events**. Ensure TikFinity Desktop is connected to your live room and its Event API is enabled. If it loses its connection, Myths retries. Send a fresh chat comment before starting a public round.
- **Overlay unavailable**. Save a free port in Settings and update any browser source URLs. A loopback link opens only on your streaming computer.
- **LIVE Studio says “Enter correct URL”**. Copy the LIVE Studio link again and include `#tiktok.studio` at the end. Keep Myths LIVE Games open on the same computer.
- **Overlay appears empty**. Check whether it is hidden, whether the source is for a different game and whether the browser source is enabled.
- **No sound**. Check Master mute, the configured output and the streaming app’s audio mixer. Browser autoplay behaviour varies. Use the desktop preview output if that works better with your capture setup.
- **Recovered game**. An interrupted game reopens paused. Select Resume or Cancel. Its committed random result is stored locally before the reveal.
- **Participant identity**. The app displays usernames, names, locally generated anonymous labels, or profile pictures when available. Photo views can fetch images from the provider’s CDN. Backups, CSVs and game history may contain participant information. Store and share them accordingly.
- **Inspiration and compatibility**. Myths LIVE Games uses TikFinity’s local Event API and provides independent host tools. [TikFinity Event API](https://tikfinity.zerody.one/de/tiktok/actionsandevents)

## Fair play

Keep participation genuinely free and publish the rules and eligibility before accepting entries. Give every eligible viewer the same chance in a random draw. Keep gifts, paid subscriptions and purchases separate from entry, scoring and outcomes. Use Mystery Boxes and Plinko for prompts and non-monetary entertainment. Review TikTok’s LIVE and region-specific rules before running each format, particularly where a game resembles a chance-based promotion. [TikTok Community Guidelines](https://www.tiktok.com/community-guidelines/en/regulated-commercial-activities/) · [TikTok Virtual Items Policy](https://www.tiktok.com/legal/page/row/virtual-items/en)

The UK Gambling Commission distinguishes free draws and prize competitions from regulated lotteries when the relevant requirements are met. Check its guidance and the rules that apply where your stream and entrants are based before offering any real-world prize. [Gambling Commission guidance](https://www.gamblingcommission.gov.uk/public-and-players/guide/page/free-draws-and-prize-competitions)

## Changelog

- **0.1.0-dev.3**. Added the host-only wheel, searchable entries, configurable free qualification and repeat gift thank-yous.
- **0.1.0-dev.2**. Added a dedicated **Copy LIVE Studio link** button that includes the local URL suffix.
- **0.1.0-dev.1**. Initial development build with local games, SQLite storage, separation of LIVE and Test workspaces, overlay and customisation studios, and Windows packaging.
