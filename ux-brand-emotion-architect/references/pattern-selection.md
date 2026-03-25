# Pattern Selection

Use this reference to choose structures and interaction models that fit user goals, cognitive load, and domain expectations. Default to the simplest pattern that preserves clarity, trust, and task efficiency.

## Contents

- Choose Standard Before Custom
- Context Modifiers
- Pattern Guide
- Progressive Disclosure Moves
- Simplicity Tests
- Creativity Gate

## Choose Standard Before Custom

Prefer a standard pattern when users benefit from recognition, predictable behavior, or lower learning cost. Prefer a custom pattern only when it materially improves storytelling, motivation, emotional resonance, or comprehension.

Ask:

- Is the task routine or novel?
- Do users need speed, confidence, or delight most?
- Will a custom interaction save effort, or only add personality?
- Does the domain reward experimentation or punish ambiguity?

## Context Modifiers

Before choosing a pattern, check whether the environment changes what "best" means:

- mobile-first vs desktop-first
- high-bandwidth vs low-bandwidth
- novice-heavy vs expert-heavy
- high-trust vs low-trust
- regulated or public-sector vs commercial or startup
- individual work vs approval-heavy collaboration

The same pattern can succeed in one environment and fail in another. Adapt the structure to the actual conditions rather than the market label alone.

## Pattern Guide

### Dashboard Layout

- Use for multi-signal monitoring, status review, summaries, and operational awareness
- Best for: analytics, admin, operations, finance, management surfaces
- Strength: support scanning across multiple signals
- Risk: become cluttered if every metric looks equally important
- Good move: create one dominant view, then group secondary information by task or frequency

### Wizard Or Stepper

- Use for complex, multi-step flows with dependencies, approvals, or high-stakes submission
- Best for: onboarding, applications, setup, compliance-heavy tasks
- Strength: reduce uncertainty by narrowing attention
- Risk: feel slow if steps are trivial or hidden information appears too late
- Good move: show progress, allow review, and keep each step coherent

### Single-Page Form

- Use for short forms or when users need rapid completion without navigation overhead
- Best for: basic data capture, profile edits, short requests
- Strength: preserve momentum
- Risk: become overwhelming when validation, help, or edge cases pile up
- Good move: group fields visually and surface help inline

### Table-Centered Workspace

- Use for dense data, comparison, bulk action, and expert workflows
- Best for: enterprise operations, inventory, approvals, CRM, reporting
- Strength: maximize scan efficiency and control
- Risk: fail novices without filters, labeling, or hierarchy
- Good move: pair the table with strong filters, saved views, and a clear detail pane

### Card-Based Summary

- Use for browsing distinct entities when image, summary, or mixed content matters
- Best for: content discovery, commerce, portfolios, lightweight summaries
- Strength: easy chunking and comparison at a glance
- Risk: waste space and reduce density in operational tools
- Good move: avoid card grids for heavy admin work unless each card is the unit of action

### Tabs

- Use for closely related sections with equal status and quick switching
- Best for: settings, profile areas, grouped details
- Strength: reduce page sprawl without hiding the mental model
- Risk: hide key content if users do not notice them or if tab labels are vague
- Good move: keep tab count limited and labels literal

### Drawer Or Side Panel

- Use for secondary inspection, edits, or contextual detail without losing the primary workspace
- Best for: admin tools, review flows, comparison tasks
- Strength: preserve context
- Risk: create cramped forms or nested complexity
- Good move: reserve drawers for secondary work, not mission-critical primary tasks

### Modal

- Use for short, focused tasks, confirmations, or interruptions that truly require full attention
- Best for: destructive actions, short forms, explicit decisions
- Strength: isolate attention
- Risk: break flow, hide context, and punish errors when overused
- Good move: keep modal tasks small and escapable

### Search-First Experience

- Use when users know what they want and value speed over browsing
- Best for: knowledge bases, internal tools, large catalogs
- Strength: compress navigation effort
- Risk: fail newcomers who do not know the right terms
- Good move: pair search with good defaults, suggestions, and fallback browsing paths

### Filter-Driven Exploration

- Use when users refine large sets by attributes, status, or relevance
- Best for: commerce, directories, content libraries, admin queues
- Strength: support narrowing without changing mental model
- Risk: become overwhelming with too many filter dimensions
- Good move: prioritize a small set of high-value filters and show active filter state clearly

### Approval Workflow

- Use when actions require review, delegation, or traceable decision-making
- Best for: procurement, HR, compliance, institutional processes
- Strength: make responsibility and status visible
- Risk: bury urgency, ownership, or next steps in process language
- Good move: show stage, owner, blockers, and available action in one view

### CRUD Management Surface

- Use when users repeatedly create, edit, inspect, and archive records
- Best for: internal systems, admin portals, CMS, inventory tools
- Strength: give stable operational structure
- Risk: devolve into generic admin clutter with weak hierarchy
- Good move: optimize the list-detail rhythm and make record state unmistakable

## Progressive Disclosure Moves

Use these before removing features:

- hide advanced controls until intent is clear
- prefill obvious defaults
- reveal guidance only near the decision point
- split high-stakes tasks into stages
- summarize first, expand on demand
- offer basic and advanced paths when audiences differ

## Simplicity Tests

- If an interface looks clean but leaves users unsure, it is oversimplified.
- If an interface is dense but every region has a clear role, it may be healthy complexity.
- If users must remember hidden context, the design is too clever.
- If experts must open three layers to do a routine task, the design is too polite.

## Creativity Gate

Add motion, illustration, narrative transitions, or 3D only if they do at least one of the following:

- clarify state
- reinforce hierarchy
- reduce intimidation
- create motivation
- improve memorability
- strengthen brand expression without slowing the task

Reject the idea if it mainly adds novelty, delay, or ambiguity.
