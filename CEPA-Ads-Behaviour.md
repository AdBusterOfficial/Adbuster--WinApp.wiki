# ☘️ CEPA Logic PRO — ADS Behaviour

<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/labs/cepa/cepa-banner.png" alt="CEPA Logic Banner" width="100%">
</p>


This document describes an experimental ADS behaviour scenario within the AdBuster laboratory research branch.

Advertisements may differ from dialogue, music, and regular television content in loudness, dynamic range, compression, sound effects, and transitions. These characteristics can contribute to the contextual evaluation of an audio event.

Within the CEPA Logic PRO research model, ADS is treated as a distinct context in which a significant increase in loudness may warrant a corrective response.

<br>

![CEPA Logic PRO — ADS Behaviour](https://github.com/AdBusterOfficial/Adbuster--WinApp/blob/main/labs/cepa_ads_behaviour.png)



## Real-Time Example

**Current level:** 52  
**Baseline:** 34  
**Difference:** +18  
**Context:** ADS  
**Kind:** IMPACT  
**ADS margin:** 3.0  
**Illustrative decision:** VOL_DOWN

In this example, the measured level is 18 units above the stated baseline. The event is classified as `IMPACT` within the ADS context.

The comparison is:

`Difference = 52 − 34 = 18`

`18 > 3.0`

Under the illustrative decision rule, the difference exceeds the ADS margin and a `VOL_DOWN` action is selected.

Whether the action is immediate, whether additional conditions apply, and whether an infrared command is successfully executed depend on the actual implementation.

The values illustrate a behavioural scenario; they are not independently verified runtime measurements.

## Behavioural Interpretation

Within this research scenario, the ADS context may consider:

- Sudden increases in measured loudness
- Short or sustained deviations from a baseline
- Events classified as `IMPACT`
- The relationship between the observed difference and a decision margin
- Whether a volume correction is appropriate

`IMPACT`, `SPIKE_SHORT`, `SPIKE_LONG`, and `BAD_LOUDNESS` are behavioural labels whose definitions depend on the relevant model and implementation.

A more responsive decision rule may be useful when an abrupt loudness increase is detected. However, whether trend evaluation is bypassed or additional checks are applied must be established from the actual source code.

## Decision Logic

The example evaluates the following information:

- Baseline level
- Current measured level
- Difference between the two values
- Behaviour classification
- ADS context
- Decision margin

The illustrated rule is:

`Difference > ADS margin → VOL_DOWN`

This rule explains the example but does not establish that all ADS events follow the same path or that every detected advertisement triggers a volume reduction.

## Implementation Status and Scope

This page documents an ADS behaviour scenario associated with CEPA Logic PRO research.

AdBuster 2.0 is the publicly available prototype with limited implemented functionality. AdBuster PRO is a separate laboratory and R&D version and is not publicly available.

The example should not be interpreted as confirmation that the described classifications, aggressive decision margins, immediate response path, or complete ADS control sequence are implemented in the public prototype.

## Summary

The ADS behaviour scenario illustrates how contextual classification and a decision margin could be used to evaluate a substantial loudness increase and select a possible volume-reduction action.

Its purpose is to explain the relationship between observed audio measurements, behavioural classification, context, and decision-making. Actual response timing and effectiveness depend on the implementation and validation results.

[← Back to Home](https://github.com/AdBusterOfficial/Adbuster--WinApp/wiki#-documentation)