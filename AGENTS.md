# Trailforge builder guide

When stuck, uncertain, or recovering from context loss, reread the canonical PRD (or the governing mission or specification if no PRD exists), confirm the intended outcome and acceptance criteria, then continue within the approved scope.

## What this is

Help procurement teams discover opportunities, pursue active solicitations and learn from historical records.

## Read first

[README.md](README.md) · [STATE.md](STATE.md) · [MISSION.md](MISSION.md) · [MEMORY.md](MEMORY.md)

[PRD.md](docs/PRD.md) · [CANONICAL_VISION.md](docs/CANONICAL_VISION.md) · [PRD_ALIGNMENT.md](docs/PRD_ALIGNMENT.md) · [UI_VISION.md](docs/UI_VISION.md) · [ARCHITECTURE.md](docs/ARCHITECTURE.md)

## Product rules

Expiration alone cannot establish an award. Check the official source, preserve document versions and protect supplier information.

## Verify

From the repository root, follow the [setup instructions](README.md), then run `npm test`. Use disposable fixtures and report any missing prerequisites.

## Safety

- Production deploys need the owner's go-ahead.
- Tests never touch production or retained data.
- No secrets, credentials or customer data in Git or logs.
- Paid providers stay within their configured spend caps.
- No destructive data actions or history rewrites without the owner's go-ahead.

## Working practice

Finish the authorized outcome and measure the simplest baseline first. If results stall, revisit assumptions and retain failed evidence. Keep independent checks separate and update [status](STATE.md), [mission](MISSION.md) and [lessons](MEMORY.md) when their evidence changes.
