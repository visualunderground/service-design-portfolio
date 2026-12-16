# Writing portfolio case studies

Write as though you’re talking another practitioner through a project. Give them enough detail to understand what was at stake, what you decided and how you knew whether it worked.

When editing an existing article, start with the published version. Keep its central argument and the author’s voice. If a passage already does its job, leave it alone.

Before rewriting, read the existing article and inspect its supporting artefacts. Identify where the author’s reasoning, decisions or contribution are missing. Ask focused questions to establish the story and evidence before drafting. Explore recollections with the author rather than filling gaps on their behalf.

Don’t tell the reader you’re a good designer. Give them enough insight into your thinking to reach that conclusion themselves.

## Four reference articles

| Read this for | What to look for |
| --- | --- |
| [Hargreaves Lansdown — writing and storytelling](content/projects/longitudinal-studies-on-lean-timeframes.mdx) | The gap between an expected wait of a few days and an average of 50 days gives the research a purpose. The reader can follow the reasoning behind working backwards from completed transfers. |
| [DVSA — design judgement](content/projects/improving-service-security-through-2fa.mdx) | A colleague’s question exposes a barrier the team missed. The account explains the compromise, who accepted the risk and what remained unresolved. |
| [NHS Digital — organisational influence and capability](content/projects/helping-teams-adopt-service-design.mdx) | The Apps Library and GP booking examples make it clear why teams needed support. Mapping services, writing the playbook and developing the Health Check each served that wider aim. |
| [DVSA — diagnosis and critical reflection](content/projects/improving-dvsas-sign-in-experience.mdx) | Failed self-service prompts an investigation into how security questions are set and answered. The designer develops hypotheses, proposes preventative changes and reflects on what a reduction in calls actually tells us. |

## Shape the story

Use these landmarks so readers can find their way through the portfolio. Let the work determine the length and the headings in the middle.

| Section | What the reader needs |
| --- | --- |
| Project details | The organisation, the people involved and a few specific contributions. Start each contribution with a verb. |
| `## Overview` | Who experienced the problem, why it mattered and where you came in. Separate the initial concern from what you later established. |
| `### Design problem` | One concise question or challenge inside the `Challenge` component. Leave room for more than one possible approach. |
| Project-specific sections | Use sentence case. Give each major decision, discovery or turning point an H2. Use H3s for parts of the same story. Check that each heading fits everything beneath it. |
| `## Outcomes` | What changed, for whom, and what evidence you have. |
| `## Reflection` | A moment that changed your thinking and what you’d repeat or do differently. One specific reflection can be enough. |

## Make the thinking visible

Use conversational British English. Prefer familiar verbs and natural contractions. Read a paragraph aloud. If it sounds like a report, try explaining the decision to a colleague.

> I looked at 12 design resources, including those from IDEO, IBM, 18F and Atlassian, to understand how they organised their guidance and helped teams put it into practice.

That sentence tells us who did the work, how broad the comparison was and why it mattered. Keep details that help the reader understand a choice. Cut repeated explanations and lists of activities that obscure it.

Replace claims about the quality or effectiveness of the work with examples that allow the reader to make that judgement themselves. Explain what was prioritised and why, rather than describing the process as ‘focused and efficient’.

Use **I** for your own observations, proposals and decisions. Use **we** for shared work. Name the team or decision-maker when someone else had authority or carried the work forward. At DVSA, the choice of physical cards predated the designer’s involvement. That constraint helps the reader understand the decisions that followed.

## Give figures a purpose

Introduce the question a figure helps answer. Use a short sentence-case caption to draw attention to what matters, such as *Where teams struggled at each stage of the Double Diamond*. Omit the full stop on a label. Give informative images meaningful alt text and make sure the main point is clear without opening the image.

Use the default `prose` placement for figures that sit comfortably with the surrounding text. Choose `placement="inset"` for a small object or detail, and `placement="wide"` when a map, diagram or photograph benefits from extra room. Use `placement="bleed"` sparingly for a standalone image that can carry a section at full viewport width. Add `lightbox` when readers benefit from inspecting detail at any placement.

Use `Columns` with a `Figure` inside each of two `Column` blocks when seeing the images together helps the reader compare them. Give each image its own caption and keep the reading order meaningful when the pair stacks on a small screen.

## Match the claim to the evidence

Distinguish what was observed from what the designer thought might explain it. A plausible explanation identified through heuristic evaluation is not the same as an observed user behaviour. Proposed designs and revised wireflows do not establish what was eventually delivered.

- **Delivered work.** Publishing a playbook establishes that teams could access it. Evidence of adoption would need to show how they used it.
- **Observed change.** A Health Check discussion helped one team recognise a gap in its understanding of GP practices. Keep the claim specific to that team.
- **Measured results.** Give the measure, population and timeframe where known. Attribute the Transfers figures to the wider programme. Avoid crediting one design change with the entire result.
- **Expected benefits.** Say what the team hoped would happen when follow-up evidence is unavailable.

Consider whether a measure demonstrates an improvement for users or the organisation. These may be aligned, but don’t assume they are. Fewer support calls do not necessarily mean fewer people need support.

Use headline metrics to communicate impact. Service population and transaction volumes usually establish the scale of the work rather than its success. Where appropriate, contextualise results against the original target.

Keep reflections personal. Check first-person claims with the author, especially statements of regret, lessons learnt or intentions for future work.

## Write the title and subtitle last

The title should tell a reader scanning the project grid what the work was about. The subtitle can introduce a tension, an image or a little wordplay. Give the reader a reason to continue without revealing the whole approach.

**Building service design capability**<br>
*A user-centred approach to designing design*

**Improving service security through 2FA**<br>
*Changing the engine while the plane is in flight*

## Before publishing

- [ ] Scan the title, headings and outcomes. Can you explain the project in 30 seconds?
- [ ] Does the article answer the design problem it opens with?
- [ ] Can you tell what the author contributed, what the team did and what remained unresolved?
- [ ] Are names, figures, captions and claims supported by the project record?
- [ ] Does each takeaway refer to something that happened in this project?
- [ ] Have you checked the page in the shared preview?

For revisions, keep each review focused on one editorial issue or short passage. Keep unrelated changes separate. See the [technical authoring guide](README.md) for components, local checks and publishing.
