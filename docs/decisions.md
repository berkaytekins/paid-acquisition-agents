# Design decisions

## ADR-1: A capability map decides what ads may claim
- **Context:** A model writing ad copy will happily promise features that do not exist, or that exist only in some markets.
- **Decision:** A dedicated agent reads the website and the product interface and keeps a capability map: what the product does, per market, and what is coming soon. Storyboards are written against it and creative QA checks every line against it.
- **Trade-off:** One more agent and a refresh before every batch. In return, no ad promises something the product cannot do.

## ADR-2: Videos are code, not edits
- **Context:** Editing each language and aspect ratio by hand made every new idea expensive, so few ideas got tested.
- **Decision:** Every video is a Remotion composition driven by a storyboard. Images, UI cards and voiceover are props. One approved storyboard renders every language and ratio.
- **Trade-off:** Less freedom per video than a hand edit. Much more testing per week.

## ADR-3: Claude orchestrates, Codex generates images
- **Context:** Image generation works best with a tight brief and a reference, and the brief needs to know the storyboard, the brand kit and the scene's purpose.
- **Decision:** Claude writes the image brief per scene, including the brand kit and reference images, and a Codex worker generates the images. Claude checks the result against the brief before it goes to the renderer.
- **Trade-off:** Two systems to maintain. Each does the part it is best at.

## ADR-4: UI cards use the real component language
- **Context:** Generated screenshots of a product look almost right, which is worse than looking wrong.
- **Decision:** Product steps are shown as UI cards built in the app's real component style, with neutral sample data, not generated images.
- **Trade-off:** The cards need maintenance when the interface changes. They are always truthful.

## ADR-5: Budget decisions use forecast value, not cost per signup
- **Context:** The cheapest signups are often the least valuable customers. Optimizing on cost per signup moves money toward them.
- **Decision:** The budget manager compares marginal acquisition cost with a maximum allowed CAC derived from a power-curve LTV forecast per channel and market.
- **Trade-off:** The forecast is uncertain, especially for young cohorts. It is shown with a band, limited to about four times the observed period, and decisions use the lower edge.

## ADR-6: Two human gates, nothing else
- **Context:** Too many approvals slow the loop down until people approve without reading.
- **Decision:** Exactly two gates: the rendered creative batch before publishing, and each budget change before it is applied. Everything before the gates runs on its own.
- **Trade-off:** Mistakes before a gate cost compute, not money or reputation.
