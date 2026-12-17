# Creative agents

Nine agents that turn a brief into approved, rendered creatives in every language and ratio.

[Back to the README](../../README.md#the-agents)

## creative-strategist

**Role:** Writes creative briefs.
**Engine:** Claude Opus · **Triggered by:** the weekly report, or a request for a new market or angle.

- Works from the market x angle x persona matrix. Each brief fills one or more cells: market, angle, persona, hook idea and the proof the ad will show.
- Reads last week's results by angle and persona, and the fatigue flags, to decide what to extend, what to retire and what to test next.
- A winning angle in one market becomes a test brief for the next market.

## capability-mapper

**Role:** Keeps the capability map: what the product can do, per market, and what is only planned.
**Engine:** Claude Sonnet · **Triggered by:** before every creative batch.

- Reads the website's product and solution pages and the product's own interface.
- Each entry has the capability, the markets where it is available, its status (live, beta, coming soon) and where it was seen.
- The map is the reference for storyboards and for creative QA. An ad cannot claim what is not in it.

## storyboard-writer

**Role:** Turns a brief into a scene by scene script.
**Engine:** Claude Opus.

- Four scenes in the standard template: hook, two product steps, outcome, end card.
- For each scene: the visual, the on-screen text, the voiceover line, the timing, and the brief for the image or UI card it needs.
- Writes the layout notes for 9:16, 1:1 and 16:9, so one storyboard renders every ratio.
- Writes in English first. The localizer and the voiceover agent take it from there.

## image-generator

**Role:** Generates the scene backgrounds, device mockups and real-world context visuals.
**Engine:** a Codex worker, orchestrated by Claude.

- Claude writes one image brief per scene: the storyboard's intent, the brand kit rules, and the reference images to match.
- The worker generates candidates. Claude checks them against the brief (composition, colors, no text baked into the image, no real people or logos) and sends back what does not fit.
- Approved images are saved as scene assets for the renderer.

## ui-card-builder

**Role:** Shows the product steps as UI cards.
**Engine:** Claude Sonnet.

- Builds each card in the product's real component language: the same layout, type and color rules as the app.
- Uses neutral sample data. No real customer, project or number appears.
- Cards are components, so they localize and resize with the rest of the scene.

## voiceover

**Role:** Produces the voiceover in six languages: Turkish, English, German, Italian, French and Spanish.
**Engine:** ElevenLabs API, driven by an agent.

- One voice per language, chosen once and kept for consistency.
- Sends one line per scene and measures the returned audio length. If a line runs longer than its scene, it asks the localizer for a shorter line instead of speeding up the voice.
- Saves the audio per scene and language with its timing, for the renderer.

## localizer

**Role:** Localizes everything on screen.
**Engine:** Claude Sonnet.

- On-screen text, end card copy, the call to action and trial terms for each market.
- Adds market-specific trust messages, such as local language support or local regulation coverage, only when the capability map confirms them.
- Shortens lines to fit the scene timing and the voiceover length.

## renderer

**Role:** Composes and exports every variant.
**Engine:** Remotion.

- Each scene is a React component. The storyboard, images, UI cards, voiceover and localized text are its props.
- Adds motion, syncs it to the voiceover, and keeps text inside the platform safe zones for each ratio.
- Exports every ratio x language combination programmatically and names each file by the convention.

## creative-qa

**Role:** Checks every variant before a human sees it.
**Engine:** Claude Opus.

| Check | What fails |
|---|---|
| Brand kit | Wrong colors, type, logo use or motion |
| Claims | Any line or visual that the capability map does not support, or supports only in another market |
| Platform specs | Duration, file size, text inside safe zones, captions present for sound-off viewing |
| Localization | Untranslated text, text cut off, voiceover and on-screen text saying different things |

Failures go back to the agent that owns the asset, for that variant only.
