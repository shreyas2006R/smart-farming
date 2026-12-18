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

## Live AI setup
The file \`api/gemini.js\` is a Vercel serverless function. GitHub Pages does not execute server-side functions, so use the Vercel deployment URL for live advice; the GitHub Pages copy shows built-in crop guidance.

The endpoint tries Gemini first and falls back to Groq if Gemini is unavailable. It also works with either provider configured alone. If neither provider succeeds, the page displays the built-in references with a plain-language message instead of exposing provider error codes.

In Vercel Project Settings → Environment Variables, add one or both of these exact names and redeploy:
- \`GEMINI_API_KEY\` — uses Gemini 3.8 Flash with Google Search grounding.
- \`GROQ_API_KEY\` — uses Groq's \`openai/gpt-oss-20b\` model by default. Groq fallback uses the supplied agricultural references, not live web search. Set optional \`GROQ_MODEL\` only if selecting another model enabled for your Groq account.

The Groq and Gemini keys belong only in server environment variables (and ignored local \`.env\` files for development). Never put keys in HTML, JavaScript, Git commits or screenshots. If a key has been shared publicly or in chat, revoke it and create a replacement. Review provider quotas and usage limits in Google AI Studio and Groq Console.

## Crop guidance and data boundaries
The assistant includes a small set of cited crop reference notes for ragi, tomato, coconut, rice and groundnut. These are contextual prompts from Tamil Nadu Agricultural University (TNAU) and the Government of India's Soil Health Card portal; they are not model training data or measurements from a user's farm. Numeric examples are labeled by crop system, region and conditions and must not be treated as universal recommendations.

Gemini uses Google Search grounding and returns available source links. Groq answers from the supplied references and has no live search in this integration. The local guide displays its own reference links if both live providers are unavailable. Neither mode connects to field sensors, local weather stations, live market stock or prices. For site-specific fertilizer, manure or irrigation decisions, use a current soil test and consult the local agriculture department or Krishi Vigyan Kendra (KVK).

## Privacy and safety
- Field notes and reminders stay in local browser storage on the device.
- The AI instructions and built-in references distinguish regional recommendations from universal facts and ask the model not to invent sensor readings, weather, shop stock, prices or schemes. Always verify agricultural advice against a current soil test and local agriculture/KVK guidance.
- Never use the simulation switches to operate a real motor. Real pump and electrical controls require separately engineered, tested safety hardware and a qualified installer.

## AI website translation
The language selector now uses the Gemini-powered Cloudflare Worker in `translation-worker/` to translate the full visible page into Kannada, Hindi, Tamil, Telugu or Malayalam. The public GitHub Pages frontend intentionally contains no Gemini key.

To enable it, follow `translation-worker/README.md`: deploy the Worker, set the fresh key with `wrangler secret put GEMINI_API_KEY`, then set `window.SMARTFARM_TRANSLATION_API` in `index.html` to the exact Worker URL and commit. Until that URL and secret are configured, non-English selection reports that AI translation is not connected instead of pretending the page was translated.

The previously shared Gemini key should be revoked and replaced before deployment.
