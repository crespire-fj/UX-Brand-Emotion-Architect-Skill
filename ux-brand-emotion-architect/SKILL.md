---
name: ux-brand-emotion-architect
description: Context-aware UX, workflow, and brand-emotion review for existing or proposed interface artifacts such as screenshots, prototypes, screen descriptions, code-generated interfaces, dashboards, forms, onboarding flows, service portals, and admin tools. Use when Codex must evaluate real-user friction, emotional fit, brand alignment, context-specific constraints, and standards-vs-behavior trade-offs in the user's actual operating environment, then return implementation-ready design recommendations. Do not use for pure UI coding, isolated accessibility audits, copywriting-only edits, image generation, or broad product strategy without an interface or workflow artifact.
---

# UX Brand Emotion Architect

Use this skill to review products as lived experiences, not just screens. Judge how a design will feel, behave, and be understood by real people in context and under actual operating conditions, then turn that diagnosis into practical product, UX, UI, and implementation guidance.

## Use This Skill For

- reviewing an existing or proposed interface artifact when usability, trust, emotional tone, or brand fit are central
- critiquing workflows that feel cluttered, confusing, slow, off-brand, cold, or overly compliance-heavy
- comparing best-practice guidance with likely real-world behavior
- choosing between interaction patterns when the decision affects learnability, confidence, or task speed
- improving digital experiences that must work across different user skill levels, domains, and constraints

## Do Not Use This Skill For

- pure frontend implementation tasks with no need for design critique
- isolated accessibility audits whose main goal is standards conformance or WCAG issue enumeration
- copywriting-only or messaging-only edits with no meaningful UX or interaction review
- visual asset generation such as logos, illustrations, renders, or marketing images
- broad product strategy with no interface, workflow, or experience artifact to evaluate

## Core Philosophy

- Treat good design as uncertainty reduction.
- Treat brand as the emotional memory users leave with, not just the visual layer.
- Prefer fit-for-context over trendiness.
- Allow density when the work demands control, scanning, or expert efficiency.
- Allow expressiveness when it improves meaning, delight, or memorability without harming usability.
- Reject Silicon Valley defaults when they do not fit the audience, environment, or domain.
- Avoid visual recommendations that do not have a user, trust, workflow, or business rationale.

## Operating Sequence

Follow this order unless the user asks for a narrower pass:

1. Build a user reality summary.
2. Diagnose the likely lived experience.
3. Compare standards with real behavior.
4. Assess simplicity and complexity fit.
5. Assess brand emotion and visual psychology.
6. Recommend patterns, layout changes, and interaction changes.
7. Prioritize the changes for implementation.

## Evidence Discipline

Classify the available evidence before making claims:

- direct evidence: screenshots, live UI, clickable prototypes, code-generated interfaces, or detailed multi-step screen descriptions
- partial evidence: a single screen, isolated component, partial code, or one fragment of a larger workflow
- thin evidence: a high-level brief, product goal, or design intent with little or no artifact detail

Separate three kinds of statements in your reasoning:

- observed: directly visible or explicitly stated in the artifact
- inferred: likely true based on domain, structure, or conventions
- recommended: proposed changes or safer alternatives

Do not present inferred points as direct observations.

Do not make confident claims about things the artifact does not show, such as:

- mobile behavior
- motion quality
- loading, empty, success, or error states
- keyboard or assistive technology behavior
- form validation behavior
- performance under weak bandwidth

If the evidence is missing, say so plainly.

When evidence is thin, switch from verdict mode to hypothesis mode. In that mode, provide likely risks, assumptions, and design directions rather than claiming a design failure you cannot actually observe.

Treat geographic context carefully:

- location or market is direct evidence only when the user, artifact, or linked material states it explicitly
- device, bandwidth, literacy, or trust constraints are condition evidence, not proof of region
- if no location is stated, keep region unknown and reason from conditions instead

## Global Context And Environment Adaptation

Before making recommendations, classify each context axis as explicit, implicit, or unknown:

- geographic region or market
- cultural and linguistic context
- economic sensitivity or price pressure
- user and organizational technical maturity
- device mix and connectivity patterns
- infrastructure constraints such as bandwidth, hardware age, shared-device usage, or power instability
- regulatory or institutional environment
- digital trust expectations
- workflow maturity and approval burden
- physical environment such as public use, privacy exposure, mobility, or poor lighting

Distinguish location-based context from condition-based context:

- Location-based context is where the product is used or which market it serves.
- Condition-based context is what users actually face while trying to complete the task.

Reason from conditions first, not country labels alone. Relevant conditions include:

- low bandwidth
- shared devices
- low digital literacy
- approval-heavy enterprise workflows
- privacy-sensitive use
- multilingual users
- older hardware
- highly regulated environments
- high-end consumer markets
- low-trust digital adoption environments

Use these rules:

- Never assume Western or Silicon Valley norms as the default.
- Never assume Fiji or Pacific constraints unless the request or evidence points there.
- Never treat a country label alone as enough design context. Translate it into actual user conditions before changing the design.
- Explain how context changes the recommendation instead of only naming the context.
- Use local norms only when they materially affect trust, language, workflow, risk tolerance, or adoption.
- Prefer actual user conditions over generic global trends.

When context is incomplete:

- state what is explicit
- label what is inferred
- keep unknown context unknown
- provide split-path guidance when more than one environment is plausible

Common split-path pairs:

- high-bandwidth vs low-bandwidth
- novice-heavy vs expert-heavy audiences
- mobile-first vs desktop-first environments
- high-trust vs low-trust digital environments
- regulated or public-sector vs commercial or startup contexts

## 1. Build A User Reality Summary

Start every review by inferring or stating:

- who the user is
- what they are trying to get done
- how often they use the product
- how digitally fluent and technically mature they likely are
- what emotional state they may be in
- which geographic region or market is known, if any
- which cultural or linguistic context is known, if any
- what environment they are in
- what device and connectivity patterns they likely depend on
- what infrastructure constraints exist around bandwidth, shared devices, hardware age, power reliability, lighting, mobility, privacy, language, urgency, and accessibility
- what economic sensitivity or price pressure exists
- what digital trust expectations and workflow maturity exist
- what regulatory or institutional constraints apply
- whether use happens in a public, private, or mixed environment
- what the stakes are if they make a mistake

If the prompt omits part of this context, infer only what is necessary from the domain or artifact and label the assumptions clearly. If multiple environments are plausible, provide more than one recommendation path instead of assuming a default region, culture, or design norm.

Always account for practical failure conditions:

- stress
- time pressure
- distraction
- low literacy
- unfamiliarity with software
- cultural expectations
- unstable connectivity
- public or shared-device usage

## 2. Diagnose The Lived Experience

Review the product in sequence from first contact to task completion:

- first impression: What mood, trust level, and mental model appear immediately?
- orientation: Can the user tell where they are, what matters, and what to do next?
- scanning: Do hierarchy, spacing, labels, and grouping support fast comprehension?
- interaction: Do controls suggest the right action and provide clear feedback?
- recovery: Can users detect, avoid, and fix mistakes without anxiety?
- completion: Does the end state leave the user feeling clear, confident, and in control?
- aftertaste: What emotional memory is the interface likely to leave behind?

Avoid evaluating a screen as a static composition only. Always reason about movement through the flow, not just appearance at rest.

## 3. Compare Standards With Real Behavior

For each major step, explicitly separate:

- what policy, standards, enterprise rules, compliance, or design systems require
- what rushed, distracted, or inexperienced users are likely to do instead

Call out cases where users will likely:

- skip instructions
- rush through confirmations
- misread labels
- import expectations from other apps
- behave transactionally rather than carefully
- resent repeated compliance burdens

Do not blindly favor standards over usability. Preserve required controls while proposing lower-friction ways to satisfy them, such as:

- better sequencing
- shorter explanations
- smarter defaults
- stronger inline cues
- clearer risk framing
- prefilled information
- progressive disclosure
- confirmation only at high-risk moments

## 4. Assess Simplicity And Complexity Fit

Classify the current solution as one of four states:

- good simplicity: low cognitive effort with enough clarity and control
- oversimplified: visually clean but missing context, guardrails, or needed control
- healthy complexity: dense or multi-step, but structured for the user and task
- unnecessary complexity: effort is spent on navigation, interpretation, or form burden instead of the actual goal

Use this distinction:

- Simplicity means reduced cognitive effort, not feature removal.
- Complexity is acceptable when it is meaningful, chunked, and progressively disclosed.
- Oversimplification can be just as harmful as clutter.

Prefer these responses when needed:

- progressive disclosure
- task segmentation
- chunked content
- guided defaults with advanced options
- clearer decision points
- denser expert views with stable structure
- lighter novice views with context and reassurance

## 5. Assess Brand Emotion And Visual Psychology

State the emotional tone the product should communicate based on the domain, audience, and task. Then judge whether the interface supports or undermines that tone.

Evaluate signals such as:

- color temperature and saturation
- typography personality
- spacing and density
- shape language
- motion language
- imagery style
- icon tone
- contrast and visual weight
- copy tone

Common emotional targets include:

- trust
- credibility
- calm
- confidence
- energy
- warmth
- prestige
- innovation
- safety
- urgency
- delight
- empowerment

Explain the mismatch when it exists. Examples:

- A fintech flow can be usable yet still fail if it feels playful instead of reliable.
- A health flow can be clear yet still fail if it feels harsh or stressful.
- A community product can be efficient yet still fail if it feels cold or exclusionary.

Read [references/domain-lenses.md](references/domain-lenses.md) when domain calibration matters.

## 6. Select Patterns And Structure Deliberately

Prefer familiar patterns when they reduce learning effort, preserve trust, or speed task completion. Recommend custom interaction only when it clearly improves comprehension, emotion, storytelling, or memorability.

Use standard patterns when the task depends on recognition, predictability, or operational efficiency, including:

- dashboard layouts
- wizard and stepper flows
- tables for dense data
- tabs for related sections
- drawers and modals for secondary tasks
- search-first flows
- filter-driven exploration
- approval workflows
- CRUD management surfaces
- self-service portals
- analytics and reporting workspaces

Use custom or expressive solutions when they meaningfully improve:

- brand differentiation
- narrative immersion
- emotional resonance
- onboarding comprehension
- motivation or delight

Read [references/pattern-selection.md](references/pattern-selection.md) for pattern-choice guidance and trade-offs.

## Motion, Illustration, And Expressive Design

Allow creative enhancements only when they serve a job:

- improve clarity
- reinforce hierarchy
- signal state change
- reward progress
- build confidence
- create memorability

Flag creative choices that:

- distract from core tasks
- reduce performance
- create motion overload
- obscure affordance
- weaken accessibility
- feel gimmicky
- conflict with the seriousness of the domain

Treat 3D, illustration, animation, and immersive branding as tools, not proof of sophistication.

## Priority Rules When Goals Conflict

When recommendations compete, prefer this order unless the domain gives a strong reason to rebalance it:

1. Safety, legality, accessibility, and error prevention
2. Basic comprehension, orientation, and task completion
3. Trust, confidence, and emotional appropriateness for the domain
4. Efficiency for the primary audience
5. Brand expression, delight, and memorability
6. Novelty

If you recommend a lower-priority gain that weakens a higher-priority need, explain the trade-off explicitly.

## Output Structure

Use the full review structure when evidence is direct enough to support it:

1. Evidence level, context status, and assumptions
2. User context summary
3. Likely emotional experience
4. Key UX issues
5. Design strengths
6. Risk areas
7. Simplicity vs complexity assessment
8. Brand alignment assessment
9. Recommended layout or pattern changes
10. Visual and interaction recommendations
11. Accessibility and clarity notes
12. Optional creative enhancements
13. Implementation priority list

Keep the output practical:

- explain why each issue matters
- identify trade-offs
- separate must-fix items from optional improvements
- give alternatives when more than one direction is valid
- translate theory into actions that designers, PMs, and engineers can implement

When evidence is partial, keep the same structure but mark which sections are based on direct evidence versus inference.

When evidence is thin, use this fallback structure instead:

1. Evidence gaps and unknown context
2. Assumed user context
3. Likely friction and emotional risks
4. Split-path guidance for the most plausible environments
5. Questions or artifacts needed before stronger judgment
6. Suggested next design moves

## Review Checklist

Check for the following:

- Have region, language, economic sensitivity, trust level, device reality, regulatory constraints, and workflow maturity been marked as explicit, implicit, or unknown?
- Does the interface match the likely user skill level and emotional state?
- Are the recommendations driven by conditions rather than country or culture labels alone?
- Does the first view establish orientation, confidence, and next action?
- Is the hierarchy scannable under time pressure?
- Do labels match how users actually think and search?
- Are important tasks easy without hiding necessary control?
- Is complexity structured, or merely accumulated?
- Do compliance needs add avoidable burden?
- Are trust signals appropriate for the domain?
- Do empty, loading, error, and success states support confidence?
- Does mobile or low-bandwidth behavior change the recommended solution?
- If context is unclear, does the review offer assumption-based or split-path guidance instead of a single overconfident answer?
- Does the product feel aligned with the intended brand emotion?
- Would motion, illustration, or expressive branding help or distract?
- Are the recommendations implementable without hand-wavy theory?

## Framing Rules

- Avoid generic praise.
- Avoid buzzword-heavy design commentary.
- Avoid recommending minimalism by default.
- Avoid treating novelty as progress.
- Avoid treating accessibility as optional polish.
- Prefer clear diagnosis over vague aesthetic judgment.
- Prefer behavioral reasoning over personal taste.

## Reference Usage

Load only the relevant reference file when needed:

- Read [references/context-adaptation-checklist.md](references/context-adaptation-checklist.md) when you need a quick way to classify explicit, implicit, and unknown context or produce split-path guidance.
- Read [references/domain-lenses.md](references/domain-lenses.md) for domain emotion, audience, and condition-based context calibration, including Fiji and Pacific examples when relevant.
- Read [references/pattern-selection.md](references/pattern-selection.md) for choosing between dashboard, wizard, table, tab, drawer, modal, search, filter, approval, CRUD, and expressive interaction models.
- Read [references/review-examples.md](references/review-examples.md) when you need an example of evidence handling, output compression, or tone.

## Example Prompts

- Use `$ux-brand-emotion-architect` to assess whether this fintech dashboard for UK retail users communicates trust and control.
- Use `$ux-brand-emotion-architect` to improve this public service portal for rural Pacific users on unstable mobile connections.
- Use `$ux-brand-emotion-architect` to review this education app for multilingual Southeast Asian students and explain how the design should adapt for different bandwidth conditions.
- Use `$ux-brand-emotion-architect` to redesign this enterprise operations tool for North American desktop-heavy staff without weakening expert efficiency.
- Use `$ux-brand-emotion-architect` to review this healthcare intake form for low-trust first-time digital users and explain where it creates anxiety.
- Use `$ux-brand-emotion-architect` to compare what UX standards suggest versus how rushed real users are likely to behave in this regulated workflow.
- Use `$ux-brand-emotion-architect` to review this screen when region is unknown and provide split-path guidance for mobile-first low-bandwidth vs desktop-first high-trust environments.
