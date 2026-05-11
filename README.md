# Live-Style FC2 Player – Fullscreen-Optimized Streaming

> A demonstration of a streaming interface designed for FC2 content with live broadcast aesthetics, fullscreen-first UI, and adaptive playback.

This repository documents a live demo that prioritizes immersive viewing, queue-based navigation, and minimal interface distraction. Each stream has a dedicated play page at `/watch/{id}`, and search is implemented via URL hash.

## 🔗 Live Demo

**Access the live-style FC2 player:** [https://fc2livehd.com](https://fc2livehd.com)

**Direct play page example:** `https://fc2livehd.com/watch/1234567`

**Search interface:** `https://fc2livehd.com/search/#search`

## 🚀 Interface Features

- **Fullscreen-first design** – player launches expanded, controls auto-hide
- **Live broadcast UI cues** – animated indicators, chat-like layout (optional)
- **Playback queue** – continuous related content after current stream ends
- **Direct ID routing** – append `/watch/{content_id}` to play any item instantly
- **Hash‑based search** – use `/search/#search?q=keyword` for client-side filtering
- **No account required** – anonymous access with zero friction

## 🛠️ Technical Notes

The live site demonstrates:
- Fullscreen API integration for one‑tap immersive viewing
- Clean URL routing (`/watch/{id}`) for direct play page access
- Client‑side search using URL hash (no page reloads)
- Queue management for session continuity

This repository contains **no video files** – only documentation for the live demonstration endpoint.

## 📁 URL Structure

| Endpoint | Description |
|----------|-------------|
| `/` | Homepage with live-style featured streams |
| `/watch/{id}` | Play page for specific content ID |
| `/queue` | Current playback queue |
| `/search/` | Search landing page (hash‑driven) |
| `/search/#search` | Active search interface with hash routing |

## 🧪 Example Usage

Open the following URLs in your browser:


Browse live-style streams
https://fc2livehd.com/

Play content with ID 1234567
https://fc2livehd.com/watch/1234567

Search for keyword "example"
https://fc2livehd.com/search/#search?q=example


## 🤝 Related Demonstrations

- [Instant Zero-Friction Player](https://github.com/YOUR_USERNAME/instant-zero-friction-player) – one-click playback ([live](https://fc2livenow.com))
- [Fan-Ranked Discovery Hub](https://github.com/YOUR_USERNAME/fan-ranked-discovery-hub) – community rankings ([live](https://fc2fans.com))
- [Live-Style Streaming Interface](https://github.com/YOUR_USERNAME/live-style-streaming-interface) – broadcast feel ([live](https://javlivehd.com))

## ⚠️ Disclaimer

This is a **technical demonstration** of a live-style FC2 streaming interface. All content referenced on the live site is served from third‑party streaming endpoints. This repository contains no explicit or copyrighted material — only technical documentation.

---

## 📄 License

MIT – free for educational and testing purposes.
