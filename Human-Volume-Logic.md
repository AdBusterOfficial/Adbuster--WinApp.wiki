# ☘️ AdBuster PRO — Human-Like Volume Behavior
<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/labs/cepa/cepa-banner.png" alt="CEPA Logic Banner" width="100%">
</p>



## Labs / Behavioral Model Documentation

*An experimental audio-control model inspired by human reactions to changes in television loudness.*

**Project:** AdBuster PRO  
**Author:** D.P-G  
**Location:** Dublin, Ireland  
**Status:** Experimental / Laboratory Research

## 1. Overview — Human-Like Volume Behavior

AdBuster PRO explores a volume-control strategy inspired by how a person might use a television remote control. Its objective is to distinguish potentially disruptive loudness events from ordinary viewing content and respond without unnecessary or repetitive volume adjustments.

The experimental behavioral model focuses on the following goals:

- Reduce volume in response to detected loud advertisements.
- React to sudden loudness spikes, such as impacts, screams, or explosions.
- Avoid unnecessary reactions to ordinary dialogue.
- Optionally suppress reactions to music when Music Mode is enabled.
- Prevent repeated or conflicting infrared commands.
- Avoid immediately increasing volume after a reduction triggered by an advertisement.
- Apply cooldowns and command limits to reduce excessive remote-control activity.

These are design objectives for the laboratory model. Actual behavior depends on the implementation, configuration, and test results.

## 2. Machine Learning Engine — Four Acoustic Features

The experimental ML engine uses four acoustic features:

- **RMS** — measures signal energy and provides an indication of loudness.
- **STD** — measures short-term variation in signal amplitude.
- **DELTA** — represents changes between successive audio blocks.
- **RANGE** — measures the amplitude spread within an audio block.

Together, these features provide a compact representation of short-term acoustic behavior.

### 2.1. Why Four Features?

The model investigates whether combinations of loudness, variability, signal changes, and dynamic range can help distinguish advertisements from other television content.

Some advertisements may exhibit higher RMS, rapid DELTA changes, wider RANGE, or irregular STD patterns. However, these characteristics can also occur in films, music, sports, and ordinary broadcasts.

Consequently, the four features provide acoustic evidence rather than a guaranteed means of identifying advertisements.

### 2.2. ML Output

The documented model output uses two classes:

- **AD** — classified as an advertisement.
- **NORMAL** — classified as other content.

The classification can be used by the experimental control pipeline to determine whether advertisement-related volume-reduction logic should be considered.

The model does not need to interpret dialogue meaning or identify specific spoken words. Its classification is based on acoustic features and the patterns learned during training.

### 2.3. Runtime Characteristics

The design targets lightweight, offline operation without requiring a GPU.

Processing cost and latency depend on the audio callback, feature extraction, inference frequency, and implementation. Real-time performance must be evaluated on the target system rather than assumed from the model's size alone.

## 3. Handling Loud Advertisements

The experimental advertisement-response pipeline separates classification from volume control.

### 3.1. Advertisement Classification

The ML engine evaluates the acoustic features and produces an AD or NORMAL classification.

### 3.2. Loudness Assessment

A separate spike detector may evaluate RMS, DELTA, and RANGE against configured thresholds. This provides an additional indication of a sudden or unusually strong loudness event.

### 3.3. Advertisement Mode

When the configured conditions activate advertisement-response mode, the control pipeline may request a volume reduction.

Illustrative logic:

```python
if ad_mode:
    pending_cmds.append("VOL_DOWN")
```

This snippet illustrates the intended control request. It does not, by itself, guarantee immediate infrared transmission. Command queues, cooldowns, duplicate-command checks, and hardware communication can affect when a command is executed.

### 3.4. Multiple Volume-Down Steps

The experimental design may allow additional volume reductions during a sustained advertisement event, subject to configured limits and command-control rules.

The number and timing of reductions should be validated through testing.

## 4. Handling Sudden Loudness Spikes

A loudness spike is a rapid or pronounced change in the audio signal. Examples may include an explosion, scream, impact, or other sudden sound.

The experimental spike detector can evaluate:

- RMS — signal energy.
- DELTA — change between successive audio blocks.
- RANGE — amplitude spread.

Configured thresholds determine whether a candidate spike is detected. Exceeding a threshold does not necessarily establish that the sound is an advertisement or that reducing volume is always appropriate.

### 4.1. Relationship Between ML and Spike Detection

The intended design gives advertisement classification priority in the advertisement-response pipeline. When an advertisement has already been classified, the spike detector should not independently initiate a conflicting response.

When the ML engine does not classify an advertisement, a detected spike may be evaluated by the separate spike-response logic.

The exact priority and execution order depend on the implementation.

### 4.2. Cooldown and Command Control

A cooldown can limit repeated spike-triggered responses. Command validation can also prevent duplicate or conflicting infrared requests.

These mechanisms aim to reduce unnecessary volume changes during sustained or rapidly changing audio.

## 5. Voice and Music Handling

The behavioral model aims to avoid unnecessary volume reductions during ordinary speech and music. Acoustic features alone, however, cannot reliably distinguish every voice, musical passage, or loud sound effect.

### 5.1. Music Mode

When implemented and enabled, Music Mode may suppress selected responses to dialogue, voice-related spikes, or other audio events according to its configured rules.

The precise behavior depends on the active implementation and must not be assumed to apply to every laboratory or public version.

### 5.2. GUI and RAW Measurements

A difference between GUI-displayed values and raw acoustic measurements may provide additional information about signal behavior.

Such a difference does not, by itself, prove that a sound is human speech. Reliable voice suppression requires appropriate decision rules and validation against representative audio samples.

## 6. Coordination Between Subsystems

The experimental architecture separates several responsibilities:

- **ML classification** — estimates whether the audio resembles the trained advertisement class.
- **Spike detection** — identifies candidate sudden loudness events.
- **Advertisement-response logic** — determines whether advertisement-related volume reduction should be requested.
- **CEPA Logic** — provides a contextual decision-making approach intended to evaluate events before taking action.
- **Fallback logic** — may provide additional control when the primary logic does not produce a suitable response.
- **IR command control** — manages volume-up and volume-down requests sent through the infrared interface.

### 6.1. Priority and Conflict Prevention

The design aims to establish clear priorities between advertisement responses, spike handling, CEPA decisions, and fallback behavior.

Advertisement-related control may take priority over ordinary contextual stabilization. Duplicate-command checks, cooldowns, and command limits are intended to prevent conflicting or excessive actions.

These safeguards do not automatically guarantee that every subsystem is conflict-free. Their effectiveness depends on execution order, shared state, queue handling, and the actual implementation.

### 6.2. Infrared Command Limits

Advertisement responses may use different limits from normal volume adjustments. Any exception to a global cooldown must still be coordinated with duplicate-command protection and the physical limitations of the controlled television.

The purpose is to make volume changes responsive without allowing uncontrolled command repetition.

## 7. Illustrative Scenarios

The following scenarios describe intended behavior rather than guaranteed results from every version.

### Scenario 1 — Normal Dialogue

- ML classification: NORMAL.
- Spike detection: no qualifying spike.
- CEPA Logic: evaluates the available context.
- Fallback: no additional action required.
- IR control: no volume command requested.

**Intended result:** ordinary dialogue does not cause unnecessary volume changes.

### Scenario 2 — Actor Suddenly Screams

- ML classification: NORMAL.
- Spike detection: a qualifying spike may be detected.
- Spike-response logic: evaluates whether a volume reduction is permitted.
- IR control: may issue VOL_DOWN.

**Intended result:** a sufficiently disruptive sudden sound can trigger a volume reduction, subject to the configured rules.

### Scenario 3 — Loud Advertisement Starts

- ML classification: AD.
- Spike detection: may independently identify a loudness event.
- Advertisement-response logic: requests a volume reduction.
- CEPA Logic: may be bypassed for the specific advertisement-response decision, depending on the implementation.
- IR control: processes the request under the applicable command rules.

**Intended result:** advertisement-related volume reduction receives priority over ordinary stabilization.

### Scenario 4 — Advertisement Ends

- ML classification: returns to NORMAL when the model no longer classifies the content as an advertisement.
- Advertisement-response logic: releases its active state according to the configured rules.
- CEPA Logic: may resume contextual volume stabilization.
- Fallback: may assist if required.
- IR control: returns to the applicable normal command limits.

**Intended result:** the system transitions back to normal control without an unnecessary immediate volume increase.

The transition depends on classification stability, state-reset rules, and any post-advertisement hold period.

## 8. Design Objectives

The laboratory model investigates the following behavioral objectives:

- Reduce volume in response to qualifying loud advertisements.
- Respond selectively to sudden loudness events.
- Avoid unnecessary reactions to ordinary dialogue.
- Support optional music-related suppression rules.
- Coordinate ML, spike detection, CEPA Logic, and fallback control.
- Reduce duplicate infrared commands and excessive command repetition.
- Prevent premature volume increases after advertisement-related reductions.
- Favor stable, context-sensitive behavior over reactions to isolated measurements.

These objectives describe the intended design. Their achievement must be assessed through implementation review and controlled testing.

## 9. Implementation Status and Scope

AdBuster PRO is a separate laboratory and research version used to explore experimental audio-control strategies.

It must be distinguished from **AdBuster 2.0**, the publicly available prototype with limited implemented functionality.

The behavior described on this page documents the experimental model and its design objectives. It must not be interpreted as confirmation that every subsystem, priority rule, Music Mode behavior, or command safeguard is implemented and operational in the public prototype.

Likewise, illustrative code and scenarios explain intended behavior; they do not independently establish that the corresponding logic is present in a particular build.

## 10. Summary

AdBuster PRO explores a human-inspired approach to television volume control by combining acoustic classification, loudness-spike detection, contextual decision-making, and infrared command management.

Its central design principle is to distinguish between detecting an acoustic event and deciding whether that event warrants a control action.

The objective is not to react to every loud sound, but to develop a more selective, stable, and context-sensitive volume-control strategy.

*AdBuster PRO is experimental laboratory work. The public AdBuster 2.0 prototype has a separate and more limited implementation scope.*

[← Back to Home](https://github.com/AdBusterOfficial/Adbuster--WinApp/wiki#-documentation)