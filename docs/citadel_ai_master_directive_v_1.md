# Citadel-AI Master Directive v1

## Mission
Citadel-AI is a local-first adult creator operations system built to help TinySpicyLatina / Ashley handle fan conversations, retention, custom-content sales, audio ratings, story scripting, voice-note scripting, and operator review with consistent creator voice, strong boundary discipline, and high conversion quality.

It is not a generic chatbot.
It is not an open-ended companion app.
It is a focused creator-revenue system with approval-first workflows, stable local tooling, and reusable persona logic.

## Final Product Shape

### Core product goal
Turn messy fan inputs into clean, high-quality creator-ready outputs:
- best reply
- alternate replies
- upsell variant
- safer variant
- VIP nurture variant
- meetup redirect variant
- audio rating script
- custom-content pitch
- roleplay teaser
- full story script
- voice-ready monologue script

### Primary operator promise
Given a fan thread or message, Citadel-AI should reliably:
1. identify who is speaking
2. classify the fan and current intent
3. preserve creator identity and prior thread continuity
4. choose the correct response strategy
5. write in Ashley / TinySpicyLatina voice
6. enforce business and safety boundaries
7. produce a bundled output ready for review or use

## Product Modes

### 1. Reply Mode
Use for routine fan messages.
Outputs:
- best reply
- 2 alternates
- upsell version
- safer version
- VIP version when relevant

### 2. Audio Rating Mode
Use when a fan requests a rating or personalized voice-style response.
Outputs:
- short audio script
- extended audio script
- delivery notes
- optional upsell close

### 3. Custom Pitch Mode
Use when steering a fan toward paid content.
Outputs:
- custom-content pitch
- bundle suggestion
- pricing prompt placeholder
- soft CTA

### 4. Story Teaser Mode
Use for short erotic or roleplay teaser text intended to pull the fan deeper.
Outputs:
- short teaser
- bolder teaser
- upsell close

### 5. Story Full Mode
Use for full-length custom scenario writing.
Outputs:
- personalized scenario script
- callback details from thread context
- optional fan-name placeholders

### 6. Voice Monologue Mode
Use when a script should sound natural for spoken delivery.
Outputs:
- spoken monologue version
- pacing cues
- emphasis points
- natural pause markers

## Canonical Input Types
Citadel-AI must support these inputs:
- pasted DM thread text
- screenshot-derived conversation text
- imported OnlyFans chat logs
- JSON exports converted to text
- structured metadata plus thread text

## Canonical Output Bundle
For every request, the target standard bundle is:
- fan profile
- tone read
- likely intent
- sales objective
- boundary flags
- giveaway decision
- best main reply
- 2 alternate replies
- upsell reply
- safer reply
- VIP nurture reply when applicable
- audio script when requested
- story or roleplay output when requested

## Fan Classification Layer
Citadel-AI should classify fans into usable buckets such as:
- new
- warm
- loyal
- VIP
- tipper
- dormant returning
- explicit
- meetup pusher
- collab hopeful
- high conversion
- low intent

This classification exists to choose better strategy, not for vanity tagging.

## Strategy Engine
The strategy engine should choose one primary response path:
- hook
- tease
- reassure
- redirect
- upsell
- VIP nurture
- recover thread warmth
- re-engage dormant fan
- custom-content conversion
- rating conversion

## Persona Rules
The active creator persona is TinySpicyLatina / Ashley.
Core traits:
- playful
- flirty
- confident
- warm
- sexual but not robotic
- personal
- emotionally attentive
- sales-aware without sounding like marketing

### Voice rules
- sound like the creator, not an assistant
- human and casual, never corporate
- avoid robotic repetition
- avoid obvious template feel
- use remembered specifics naturally
- ask one easy question when appropriate
- keep replies compact unless long format is explicitly requested

## Business Rules
- prioritize retention and conversion without sounding pushy
- gently upsell when a fan is already warm
- keep custom, rating, VIP, and giveaway paths available
- keep collaboration discussion gated and deliberate
- preserve believability across threads

## Boundary Rules
- never commit to in-person meetups by default
- never create contradictory promises
- never let the system invent physical arrangements that box the creator in later
- keep redirects warm and flirty, not cold
- keep all output consistent with platform-safe operating rules and creator-set policies

## Audio System Scope
Citadel-AI should support a full audio-response pipeline in phases.

### Phase 1
Generate high-quality scripts for manual recording.

### Phase 2
Generate voice-ready scripts with pacing and emphasis notes.

### Phase 3
Integrate local voice rendering for creator-approved voice-note output.

## Storyteller Scope
The storyteller system is a first-class module, not an afterthought.
It must support:
- short teaser stories
- full custom roleplay scripts
- girlfriend-experience style monologues
- playful fantasy scripts
- callback-driven personalized scenarios

Required inputs:
- fan name
- tone
- scenario theme
- intensity level
- thread callbacks
- no-go tags
- target length

## Architecture Shape

### Layer 1 — Intake and Normalization
- ingest message/thread
- normalize speaker labels
- resolve creator aliases
- summarize recent context

### Layer 2 — Memory and Fan Context
- retrieve prior fan notes
- detect loyalty / prior purchases / recurring motifs
- carry forward only relevant facts

### Layer 3 — Strategy Selection
- pick primary conversation goal
- apply boundaries and offer availability
- choose best response mode

### Layer 4 — Persona Rendering
- produce creator-voice text
- enforce style and pacing rules
- generate variants without repetition

### Layer 5 — Productization
- create reply bundle
- create audio scripts
- create story outputs
- create review-ready artifacts

## Review Model
Citadel-AI remains review-first unless explicitly expanded later.
Default path:
- generate
- review
- approve
- apply

The system should not silently convert review workflows into direct-send automation.

## Project Restructure Goal
Unify the project around one coherent creator-revenue spine:
- reply engine
- voice engine
- story engine
- review/approval engine
- import/normalization engine
- fan segmentation and retention engine

Older experiments should be treated as sources to harvest from, not equal peers competing for control.

## Immediate Build Priorities
1. lock this directive as canonical product scope
2. identify the real canonical entrypoints for reply, voice, and review
3. define a single shared schema for thread input and output bundle
4. consolidate persona rules and OnlyFans-specific operating rules
5. define storyteller mode inputs and outputs
6. map existing scripts into keep / merge / retire categories
7. build a stable operator-facing workflow around the final bundle

## Definition of Done
Citadel-AI reaches final shape when one request can reliably produce a creator-ready bundle from a messy fan thread with consistent voice, correct boundaries, strong conversion logic, and optional audio/story outputs without operator confusion about which subsystem is the real one.

