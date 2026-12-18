# ☘️ CEPA Logic PRO — NORMAL Behaviour

<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/labs/cepa/cepa-banner.png" alt="CEPA Logic Banner" width="100%">
</p>


This document describes an experimental NORMAL behaviour scenario within the AdBuster laboratory research branch.

NORMAL represents regular television content, such as dialogue, programmes, and movies. In this scenario, the contextual decision model evaluates rising loudness and considers whether the change represents an undesirable deviation from the established baseline.

Unlike the MUSIC example, which explores tolerance for natural loudness variation, this scenario focuses on evaluating gradual upward drift.

<br>

![CEPA Logic PRO — NORMAL Behaviour](https://github.com/AdBusterOfficial/Adbuster--WinApp/blob/main/labs/cepa_normal_behaviour.png)



## Real-Time Example

**Current TV level:** 42  
**Baseline:** 35  
**Difference:** +7  
**Trend:** Rising  
**Context:** NORMAL  
**Kind:** DRIFT_UP  
**Reaction margin:** 2.25  
**Illustrative decision:** VOL_DOWN

The difference between the current level and baseline is:

`Difference = 42 − 35 = 7`

The example describes a rising trend classified as `DRIFT_UP`. The reaction margin is shown changing from 3.0 to 2.25, representing a proposed increase in sensitivity to upward drift.

Since `7 > 2.25`, the illustrative decision rule selects `VOL_DOWN`.

An infrared command would be sent to the control mechanism if the corresponding action were implemented and the required conditions were satisfied. The example does not independently confirm successful command execution or a resulting change in TV volume.

## Behavioural Interpretation

Within this research scenario, NORMAL behaviour may consider:

- Changes in measured loudness over time
- Deviation from an established baseline
- The direction and persistence of a trend
- The current contextual classification
- The reaction margin
- Whether corrective action is warranted

`DRIFT_UP` represents a model state associated with increasing loudness over time. Its precise detection criteria depend on the implementation.

A narrower reaction margin could make the decision model more sensitive to deviations. However, the effectiveness of this approach depends on how the margin is calculated and how ordinary programme dynamics are distinguished from undesirable drift.

## Decision Logic

The illustrated decision process considers:

- Baseline level
- Current measured level
- Difference between the two values
- Trend direction
- Context
- Behaviour classification
- Reaction margin

The example uses the following rule:

`Difference > Reaction margin → VOL_DOWN`

This explains the illustrated decision. It does not establish that every rising trend triggers a volume reduction or that the reaction margin is always adjusted in the same way.

## Implementation Status and Scope

This page documents a NORMAL behaviour scenario associated with CEPA Logic PRO research.

AdBuster 2.0 is the publicly available prototype with limited implemented functionality. AdBuster PRO is a separate laboratory and R&D version and is not publicly available.

The example should not be interpreted as confirmation that `DRIFT_UP`, adaptive reaction-margin adjustment, or the complete volume-control sequence is implemented in the public prototype.

## Summary

The NORMAL behaviour scenario illustrates how a contextual decision model could evaluate rising loudness against a baseline and reaction margin before selecting a possible corrective action.

Its purpose is to explain the relationship between trend, context, measured difference, and decision-making. Actual behaviour and effectiveness depend on the implementation and validation results.

[← Back to Home](https://github.com/AdBusterOfficial/Adbuster--WinApp/wiki#-documentation)