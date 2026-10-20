# ☘️ CEPA Logic PRO v13 — Context-Aware Behaviour Engine
<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/labs/cepa/cepa-banner.png" alt="CEPA Logic Banner" width="100%">
</p>
## Overview

CEPA Logic PRO v13 describes an experimental context-aware behavioural engine developed within the AdBuster Hybrid Engine research project.

The approach explores how audio characteristics, machine learning classifications, behavioural states, temporal patterns, and control constraints can be combined to support contextual volume-control decisions.

The research architecture brings together three complementary components:

- **Digital Signal Processing (DSP):** measures and processes audio signal characteristics.
- **Machine Learning (ML):** provides audio classification results.
- **CEPA Logic:** evaluates contextual relationships and determines whether a response may be appropriate.

This page describes the experimental architecture and its intended behaviour. It does not imply that every mechanism is implemented in the publicly downloadable AdBuster PRO application.

## Context Layers

### 1. Machine Learning Context

The experimental architecture considers the following audio categories:

- **AD:** advertisement-related audio.
- **MUSIC:** music and its natural dynamic variations.
- **TALK:** spoken content.
- **NORMAL:** audio without a specific detected category.

These classifications may influence subsequent contextual decisions.

Illustrative example:

```python
ml_flags = {
    "is_ad": ad_mode,
    "is_dialog": (ml_label == "TALK"),
    "is_music": is_music
}
```

This example illustrates a possible representation of ML context. It does not independently confirm that the complete mechanism is active in the public application.

### 2. Signal Perception Context

CEPA can use signal measurements to evaluate changes in audio behaviour.

- **RMS:** signal energy over a measurement window.
- **STD:** signal variability.
- **DELTA:** changes between measurements.
- **RANGE:** the spread between signal extremes.

These measurements can support the analysis of spikes, drift, trends, and stable periods. They do not independently identify advertisements, music, or dialogue.

### 3. Behavioural State Context

The experimental state model includes:

- NORMAL
- AD
- TALK
- MUSIC
- TRANSITION_UP
- TRANSITION_DOWN
- RETURN

Each state may apply different decision rules to similar signal measurements. Actual transitions and state priorities depend on the implementation being evaluated.

### 4. Time-of-Day Context

The research model includes time-dependent operating parameters for:

- Morning
- Afternoon
- Evening
- Night

These parameters may influence selected operating thresholds. Their actual effect depends on the configuration and implementation of the relevant software version.

### 5. User Interaction Context

Manual user adjustments may take priority over automatic control.

Illustrative example:

```python
if manual_mode:
    return
```

This represents a possible way to suspend automatic processing while manual mode is active. The actual behaviour must be verified against the relevant implementation.

### 6. Spike Context

Spike analysis concerns sudden changes in signal measurements.

The intended objective is to distinguish isolated impulses, such as short transitions or sudden noises, from sustained changes in audio behaviour.

A spike alone does not establish that an advertisement is present. Any corrective action depends on the surrounding context and the applicable decision rules.

### 7. Drift and Trend Context

Drift describes gradual, persistent deviation from a reference level. Trend analysis examines directional changes across multiple measurements.

The intended approach is to evaluate persistent changes over time and avoid unnecessary corrections caused by minor fluctuations.

Any corrective action depends on the current signal, contextual state, configured limits, and the implementation being tested.

### 8. Silence Context

Audio inactivity may require separate handling from ordinary signal fluctuations.

An experimental implementation may use an inactivity interval to determine whether fallback behaviour is appropriate.

Silence does not automatically indicate an advertisement or justify a volume reduction. Any fallback action must be defined and verified for the relevant implementation.

## Experimental Context Model — 16 Categories

The CEPA Logic PRO v13 research model describes sixteen contextual and control categories:

1. **ML classification:** AD, MUSIC, TALK, and NORMAL labels.
2. **Signal behaviour:** RMS, STD, DELTA, and RANGE measurements.
3. **Time-of-day context:** time-dependent operating parameters.
4. **User interaction:** manual override and user control.
5. **Spike analysis:** sudden changes in signal measurements.
6. **Drift analysis:** gradual and persistent deviation.
7. **Trend analysis:** directional changes over time.
8. **Content context:** interpretation of music, advertisements, dialogue, and ordinary audio.
9. **Safety constraints:** volume limits and command cooldowns.
10. **Action-rate limits:** restrictions on excessive or repeated commands.
11. **Silence handling:** audio inactivity and potential fallback behaviour.
12. **IR error handling:** management of infrared command failures or temporary blocks.
13. **ML hold:** persistence or stabilisation of classification decisions.
14. **AD hold:** persistence of advertisement-related decisions.
15. **Deadzone and stable zone:** tolerance for minor fluctuations and stable signal conditions.
16. **Preset context:** configured parameters, including volume limits and sensitivity zones.

These categories describe the experimental model. They should not be interpreted as sixteen independently implemented software layers unless the architecture and source code confirm that distinction.

## Contextual Decision Process

The intended processing concept can be summarised as:

**Context → Pattern Analysis → Decision → IR Command**

Context provides information about the current situation. Pattern analysis evaluates signal behaviour over time. The decision stage determines whether an action is justified. The final stage may issue an infrared volume-control command.

This is a conceptual representation of the research approach, not a guarantee that every stage is implemented identically in every software release.

## Relationship to CEPA Pattern Analysis

This page describes the broader context-aware engine and its contextual inputs.

For the detailed description of the eleven behavioural patterns associated with the experimental v13 framework, see [[CEPA Pattern Analysis]].

The two documents serve different purposes: this page describes the engine's contextual model, while the pattern analysis document describes the behavioural patterns evaluated within that model.

## Relationship to AdBuster PRO

AdBuster PRO provides the practical application context for research into real-time TV volume stabilisation.

Experimental Hybrid Engine v13 mechanisms may exist in research code, laboratory builds, or development branches without being included in the publicly downloadable application.

Only functionality confirmed in the relevant source code and tested in the corresponding release should be described as an implemented public feature.

## Summary

CEPA Logic PRO v13 explores context-aware behavioural control by combining signal measurements, ML classifications, behavioural states, temporal analysis, user interaction, and control constraints.

Its central research principle is to evaluate events in context rather than react automatically to every isolated change in loudness.

This page documents the experimental architecture and its intended behaviour. It does not guarantee that every listed mechanism is implemented in the public AdBuster PRO application.
