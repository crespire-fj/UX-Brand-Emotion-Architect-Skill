# Context Adaptation Checklist

Use this reference when user context is incomplete, mixed, or likely to change the design recommendation.

## 1. Mark Context Status

For each axis, mark it as explicit, implicit, or unknown:

- geographic region or market
- cultural and linguistic context
- economic sensitivity
- technical maturity of users
- device mix
- connectivity reality
- infrastructure constraints
- regulatory environment
- digital trust expectations
- workflow maturity
- public vs private usage environment
- physical environment

## 2. Separate Location From Conditions

- If the prompt names a country or market, that is direct evidence of location.
- If the prompt describes low bandwidth, shared devices, multilingual users, or high regulation, that is condition evidence.
- Do not infer location from conditions alone.

## 3. Translate Context Into Design Decisions

Ask:

- What changes because of trust level?
- What changes because of economic sensitivity?
- What changes because of bandwidth or hardware?
- What changes because of user skill?
- What changes because of regulation or approval burden?
- What changes because of public vs private use?

## 4. Use Split-Path Guidance When Needed

If two environments are both plausible, provide parallel recommendations such as:

- mobile-first path vs desktop-first path
- low-bandwidth path vs high-bandwidth path
- novice path vs expert path
- high-trust path vs low-trust path
- public-sector path vs commercial path

## 5. Assumption Handling Language

Use language like:

- "Region is unknown, so the recommendation below is based on the stated mobile and trust constraints."
- "The prompt explicitly states UK retail users, so regulatory trust expectations are relevant here."
- "Rural Pacific context is explicit, but the recommendation is driven by unstable connectivity and shared-device use, not by region label alone."
