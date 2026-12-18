# ☘️ Fallback Logic — AdBuster PRO

<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/labs/cepa/cepa-banner.png" alt="CEPA Logic Banner" width="100%">
</p>

**Project:** CEPA Logic  
**Version:** Experimental / implementation-dependent  
**Author:** D.P-G  
**Location:** Dublin, Ireland


<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/labs/fallback_logic.png" alt="Fallback Logic — Experimental CEPA PRO Model" width="100%">
</p>

<p align="center"><em>Conceptual diagram of fallback behaviour in the experimental CEPA PRO architecture.</em></p>


## Overview

This document describes an experimental fallback concept for CEPA PRO. It explores how a context-aware decision layer could respond when audio measurements or event classifications become uncertain, unstable, or ambiguous.

The purpose of fallback logic is to reduce unnecessary volume actions and favour conservative decisions when the available evidence is insufficient.

**Implementation status:** This document describes a proposed or experimental behaviour model. It does not, by itself, confirm that the fallback mechanism or every behaviour described below is implemented in a working build.

## What Fallback Represents

Fallback is a protective decision strategy that may be used when the system cannot reliably determine the current audio context.

Depending on the implementation, it may:

- restrict volume adjustments during uncertain conditions;
- prevent unnecessary upward volume corrections;
- reduce rapid or repeated control actions;
- wait for more stable measurements before making another decision.

The exact restrictions depend on the active control mode and the implementation being evaluated.

## Potential Trigger Conditions

Experimental fallback conditions may include:

- rapid transitions between audio contexts;
- noisy, distorted, or unstable input measurements;
- uncertain ML classifications;
- borderline feature values, where those features are supported by the implementation;
- conflicting evidence between measured loudness and the current context classification.

These are candidate conditions for the fallback model, not confirmation that each condition currently triggers fallback in AdBuster PRO.

## Possible Fallback Behaviour

A conservative fallback policy could restrict `VOL_UP` while allowing `VOL_DOWN`, particularly when there is sufficient evidence that the current audio may be too loud.

However, the permitted actions must be defined by the actual control rules. The behaviour may differ between normal operation and advertisement suppression, and must be verified against the relevant implementation.

Fallback should not be described as guaranteeing safe output levels or preventing every incorrect volume adjustment.

## Relationship with AD MODE

The experimental design may distinguish between two operating conditions:

- **AD MODE OFF:** normal content-control behaviour, subject to the active volume limits and decision rules.
- **AD MODE ON:** more restrictive upward-volume control may be appropriate while advertisement suppression is active.

Whether `VOL_UP` is blocked, whether `VOL_DOWN` remains available, and how stable zones reset fallback conditions must be confirmed through code review and testing.

## Practical Scenarios

### Example 1 — Uncertain ML Classification

An ML classifier produces an uncertain or inconsistent prediction. A fallback policy could temporarily restrict upward volume adjustments until the available evidence becomes more stable.

### Example 2 — Rapid Context Changes

The audio appears to transition rapidly between dialogue, music, normal content, and advertisements. A fallback policy could reduce repeated control actions while the context is reassessed.

### Example 3 — Noisy or Distorted Input

Noise, clipping, or unstable measurements reduce confidence in the current assessment. The system could defer non-essential adjustments until the input becomes more reliable.

These scenarios illustrate possible fallback behaviour; they are not evidence that these exact responses are implemented.

## Why Fallback Matters

Fallback is a useful design concept because it separates uncertain detection from decisions that may change the user's listening volume.

Its effectiveness depends on the implemented rules, volume limits, timing safeguards, and validation under realistic operating conditions.

## Relationship to Other CEPA Documentation

This document complements the experimental descriptions of MUSIC, DIALOG, NORMAL, ADS, and AD MODE behaviour.

Together, these materials describe aspects of the CEPA PRO research model. They should not be interpreted as proof that the complete pipeline is implemented in the publicly available AdBuster 2.0 prototype.

[← Back to Home](https://github.com/AdBusterOfficial/Adbuster--WinApp/wiki#-documentation)