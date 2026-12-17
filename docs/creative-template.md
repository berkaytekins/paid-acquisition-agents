# Creative template

[Back to the README](../README.md)

The pipeline produces short product videos from one template. This page describes the template. No frames from real ads are shown.

## Anatomy of a 14 second video

```mermaid
gantt
  title Scene timeline
  dateFormat s
  axisFormat %Ss
  section Scenes
  Hook: pain and real context      :a1, 0, 3s
  Product step 1                   :a2, 3, 3s
  Product step 2                   :a3, 6, 3s
  Outcome on a device              :a4, 9, 2s
  End card                         :a5, 11, 3s
  section Audio
  Voiceover, one line per scene    :v1, 0, 11s
  Brand sound and CTA              :v2, 11, 3s
```

| Scene | Time | What it shows |
|---|---|---|
| **Hook** | 0 to 3 s | The audience's pain in a real-world context visual. The first line has to work with the sound off |
| **Product steps** | 3 to 9 s | Two steps of the actual workflow, shown as product UI cards that match the real interface |
| **Outcome** | 9 to 11 s | The result on a device mockup, with a confirmation moment |
| **End card** | 11 to 14 s | Brand, value proposition, a localization message for the market, the call to action and the trial terms |

## Composition tree

Each video is a Remotion composition. Scenes are React components that take props from the storyboard, so the same composition renders every language and ratio.

```mermaid
flowchart TB
  C[Composition: ratio, language, storyboard] --> S1[HookScene<br/>background image, headline, motion]
  C --> S2[StepScene x 2<br/>device frame, UI card, highlight]
  C --> S3[OutcomeScene<br/>device mockup, confirmation]
  C --> S4[EndCard<br/>logo, value line, CTA, trial terms]
  C --> AU[Audio track<br/>voiceover per scene, timed]
  C --> SZ[Safe zone layer<br/>per platform and ratio]
```

## Variants from one storyboard

| Axis | Values | How |
|---|---|---|
| Ratio | 9:16, 1:1, 16:9 | Layout rules per scene, not separate designs |
| Language | TR, EN, DE, IT, FR, ES | On-screen text and voiceover swap through props. Scene length follows the voiceover length |
| Market | Per country | End card trust message and terms swap per market |

## Inputs

- **Brand kit:** colors, type, logo lockups, motion rules.
- **Reference images:** the look the generated scenes should match.
- **Website:** positioning and the wording customers already see.
- **Product interface:** the real components behind every UI card.
- **Capability map:** what the product can and cannot do, per market.
