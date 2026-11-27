# ♟️ Endgame Trainer (Mate-in-One Bypass)

**Platform:** TryHackMe | **Difficulty:** Easy | **Category:** Web Security / Client-Side Logic Bypass

## 📖 Scenario
A web-based chess trainer presents a mate-in-one position. The front-end claims the winning move is somehow blocked ("I'll shut down your PC if you play that."), while the position is objectively winning. The goal is to prove the restriction is fake and recover the flag.

## 🧰 Tools
`curl`

## 🔎 Methodology
1. Fetched the page and found it was a simple Express-served single-page app (`X-Powered-By: Express`), with the game logic in `js/app.js`.
2. Reviewing `app.js` revealed a client-side-only check before any move is sent to the server:
   ```js
   function preMoveCheck(from, to, promotion) {
     const probe = new Chess(game.fen());
     const result = probe.move({ from, to, promotion });
     if (result && probe.isCheckmate()) {
       showSystemNotice("I'll shut down your PC if you play that.");
       return false; // blocks sending the move — but only in the browser
     }
     return true;
   }
   ```
   This check simulates the move locally and silently cancels sending it to the server if it would be checkmate. It never touches the backend — it's purely cosmetic/UI-level enforcement.
3. The actual move submission happens via a POST request to `/api/move`, with no server-side restriction on playing a checkmating move. Bypassed the browser entirely and called the API directly:
   ```bash
   curl -s -X POST http://MACHINE_IP/api/move \
     -H "Content-Type: application/json" \
     -d '{"from":"a1","to":"a8"}'
   ```
4. The server validated the move, confirmed checkmate, and returned the flag directly in the JSON response.

## 🎯 Vulnerability
**Client-Side Security Control Bypass:** The application attempted to enforce a business rule (preventing the winning move) entirely in client-side JavaScript. Since all client-side code is visible and fully controllable by the user, any check performed there can be bypassed by interacting with the backend API directly, skipping the browser UI altogether.

## 🚩 Flag
`THM{cl13nt_s1d3_ch3ckm4t3}`

## 💡 Lessons Learned
- Never trust client-side JavaScript to enforce security or business logic — it runs entirely under the attacker's control and can be read, modified, or bypassed at will.
- Always inspect a web app's JS bundle; legitimate-looking "restrictions" in the UI often have no backing on the server.
- Interacting with an API directly via `curl` (instead of through the browser) is a simple and effective way to test whether a restriction is enforced server-side or purely cosmetic.
