# SmartFarm website upgrade

## What was added
- A first-visit language chooser for Kannada, Tamil, Telugu, Hindi and Malayalam.
- Independent Zone 01 / Zone 02 ON/OFF valve simulations and a 100% water-allocation graph.
- A camera-inspection demonstration with sample pipe-leak, irrigation-unit, animal-activity and crop-damage cases.
- A motor-speed (RPM) slider and start/stop simulation.
- A farmer crop/fertilizer assistant with a local fallback and an optional Gemini 3.8 Flash endpoint.
- An editable farm checklist, field notes and scheduled reminders saved in the current browser, with the next task and reminder highlighted at the top of the dashboard.

## Important: demo boundaries
This repository is still a static GitHub Pages website. The irrigation controls, flow values, motor speed and camera detections are simulations; no physical equipment or camera is connected. The dashboard checklist is a local planning list; scheduled reminders are delivered only while the page is open. Checklist tasks, notes and reminders are stored in the current browser, not in cloud storage. No mobile app or IoT hardware is included in this website scope.

## Gemini setup
The file \`api/gemini.js\` is a Vercel serverless function. GitHub Pages does not execute server-side functions, so the published GitHub Pages URL uses the built-in local crop-guidance fallback until the API is deployed on a compatible serverless host.

To enable live Gemini answers:
1. Revoke the API key that was pasted into a public chat and create a fresh key.
2. Deploy this repository to Vercel (the \`api/gemini.js\` function is detected automatically).
3. In Vercel Project Settings → Environment Variables, add \`GEMINI_API_KEY\` with the fresh key. Do not put the key in HTML, JavaScript, GitHub commits, or screenshots.
4. Redeploy the Vercel project and use that deployed site URL. The API uses the stable model ID \`gemini-3.8-flash\` with Google Search grounding for current answers.
5. Review the model/API usage and billing limits in Google AI Studio.

If you continue using GitHub Pages only, the rest of the website works and the assistant gives local general guidance; it cannot access the Gemini API from the Pages host.

## Crop guidance and data boundaries
The assistant includes a small set of cited crop reference notes for ragi, tomato, coconut, rice and groundnut. These are contextual prompts from Tamil Nadu Agricultural University (TNAU) and the Government of India's Soil Health Card portal; they are not model training data or measurements from a user's farm. Numeric examples are labeled by crop system, region and conditions and must not be treated as universal recommendations.

When the Gemini endpoint is available, it also uses Google Search grounding and returns available source links. Without that endpoint, the local guide displays its reference links and explains when live AI is unavailable. Neither mode connects to field sensors, local weather stations, live market stock or prices. For site-specific fertilizer, manure or irrigation decisions, use a current soil test and consult the local agriculture department or Krishi Vigyan Kendra (KVK).

## Privacy and safety
- Field notes and reminders stay in local browser storage on the device.
- The AI instructions and built-in references distinguish regional recommendations from universal facts and ask the model not to invent sensor readings, weather, shop stock, prices or schemes. Always verify agricultural advice against a current soil test and local agriculture/KVK guidance.
- Never use the simulation switches to operate a real motor. Real pump and electrical controls require separately engineered, tested safety hardware and a qualified installer.

## AI website translation
The language selector now uses the Gemini-powered Cloudflare Worker in `translation-worker/` to translate the full visible page into Kannada, Hindi, Tamil, Telugu or Malayalam. The public GitHub Pages frontend intentionally contains no Gemini key.

To enable it, follow `translation-worker/README.md`: deploy the Worker, set the fresh key with `wrangler secret put GEMINI_API_KEY`, then set `window.SMARTFARM_TRANSLATION_API` in `index.html` to the exact Worker URL and commit. Until that URL and secret are configured, non-English selection reports that AI translation is not connected instead of pretending the page was translated.

The previously shared Gemini key should be revoked and replaced before deployment.
