# Review Examples

Use this reference when you need a concrete model for tone, evidence handling, output shape, and context-aware reasoning.

## Example 1: UK Fintech Dashboard

Prompt:

- Use `$ux-brand-emotion-architect` to assess whether this fintech dashboard for UK retail users communicates trust and control.

Example output excerpt:

1. Evidence level, context status, and assumptions
Direct evidence from the dashboard artifact. UK retail context is explicit because the prompt states it. Mobile behavior is unknown. Recommendations below reflect a regulated consumer-finance context, not a generic global fintech assumption.
2. User context summary
Likely consumer users checking balances, transactions, and account state with moderate trust expectations and low tolerance for ambiguity.
3. Brand alignment assessment
The interface should feel orderly, credible, and calm. If promotional elements visually outrank account status, the design weakens trust even if the underlying information is complete.

## Example 2: Public Service Portal For Rural Pacific Users

Prompt:

- Use `$ux-brand-emotion-architect` to improve this public service portal for rural Pacific users on unstable mobile connections and shared devices.

Example output excerpt:

1. Evidence level, context status, and assumptions
Region is explicit. Low bandwidth, mobile dependency, and shared-device use are also explicit, so the recommendation should be driven by those conditions rather than by region label alone.
2. Likely friction and emotional risks
The largest risks are session loss, uncertainty about submission state, and privacy discomfort on shared phones.
3. Split-path guidance
If the service must also support office staff on desktops, keep a denser back-office path separate from the lighter public mobile path rather than forcing one layout to do both jobs.

## Example 3: Education App For Multilingual Southeast Asian Students

Prompt:

- Use `$ux-brand-emotion-architect` to review this education app for multilingual Southeast Asian students and explain how the design should adapt for different bandwidth conditions.

Example output excerpt:

1. Evidence level, context status, and assumptions
Region and multilingual context are explicit. Classroom device reality and bandwidth distribution may vary across schools, so those should be treated as partially known.
2. Split-path guidance
For high-bandwidth classrooms, richer media previews and animated feedback may support engagement. For lower-bandwidth classrooms, prioritize text clarity, downloadable content, and predictable navigation over heavier visuals.
3. Accessibility and clarity notes
Avoid locking meaning into one language or into fast-moving visual cues. Treat language switching and plain-language support as core UX, not optional polish.

## Example 4: Enterprise Operations Tool For North American Desktop-Heavy Staff

Prompt:

- Use `$ux-brand-emotion-architect` to redesign this enterprise operations tool for North American desktop-heavy staff without weakening expert efficiency.

Example output excerpt:

1. Evidence level, context status, and assumptions
Desktop-heavy staff context is explicit. Region is explicit, but the recommendation should still be driven by expert frequency of use, data density, and workflow maturity.
2. Simplicity vs complexity assessment
Dense information can be healthy complexity here. The design should reduce interpretation cost, not hide operational power.
3. Recommended layout or pattern changes
Favor table-centered or list-detail workspaces, saved views, strong filters, and stable keyboard-friendly structure over card-heavy simplification.

## Example 5: Healthcare Intake Form For Low-Trust First-Time Digital Users

Prompt:

- Use `$ux-brand-emotion-architect` to review this healthcare intake form for low-trust first-time digital users.

Example output excerpt:

1. Evidence level, context status, and assumptions
Trust level and user maturity are explicit. Region is unknown and should remain unknown. Recommendations should respond to anxiety, privacy sensitivity, and clarity needs, not to an invented market.
2. Likely emotional experience
Users may worry about legitimacy, privacy, and making mistakes before they worry about speed.
3. Visual and interaction recommendations
Explain why sensitive information is needed, reduce abrupt language, show progress clearly, and make help easy to find without pushing users into long legal text.
