# ☘️ CEPA Logic Threshold Evolution

<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/labs/cepa/cepa-banner.png" alt="CEPA Logic Banner" width="100%">
</p>



**From Dynamic AVG − 2 to Calibrated Baseline, Manual Override and Auto-Correction**

**Author:** D.P-G  
**Project:** CEPA Logic  
**Location:** Dublin, Ireland  
**Document type:** Technical evolution note

## 1. Previous Design — Dynamic ML Threshold (AVG − 2)

An earlier CEPA Logic design explored a fully dynamic ML threshold based on a smoothed acoustic baseline.

The proposed model used:

- **Threshold formula:** `AVG − 2`
- **Baseline:** a smoothed acoustic average over approximately 20 minutes
- **Refresh interval:** approximately 5 minutes
- **Design objective:** allow the threshold to follow changing listening conditions over time

This approach was intended to reduce the need for manual calibration. It represents an earlier design concept, not the threshold formula used in the later calibrated threshold model described below.

## 2. Calibrated Threshold Model — Manual Override and Auto-Correction

In the calibrated threshold model described in this document, the threshold is not calculated directly using `AVG − 2`. Instead, calibration establishes the initial threshold, with manual adjustment and limited automatic correction available.

The model includes the following elements:

- **Initial calibration:** establishes the starting threshold.
- **Manual adjustment:** the GUI slider allows the user to change the active threshold.
- **Active threshold:** stored in `latest_threshold`.
- **Long-term buffer:** `hour_buffer` provides smoothed level information for automatic adjustment.
- **Automatic correction:** the threshold can be adjusted in steps of one unit.

The correction logic is represented by:

```python
if avg < latest_threshold - 1:
    latest_threshold -= 1
elif avg > latest_threshold + 1:
    latest_threshold += 1
```

The actual behaviour depends on the surrounding implementation, including how `avg` is calculated and how the correction logic is scheduled.

The purpose of this approach is to make limited adjustments without continually replacing the calibrated threshold with a newly calculated average.

## 3. Calibration and Manual Override

The threshold model combines an initial calibrated value with user control and automatic adjustment.

Its intended sequence is:

1. **Calibration:** establish the initial threshold.
2. **Manual override:** allow the user to change the threshold using the GUI slider.
3. **Temporary manual mode:** pause automatic correction for a defined interval after a manual adjustment.
4. **Resumed auto-correction:** allow limited automatic adjustments to continue after the manual interval ends.

The duration of manual mode, the conditions for resuming automatic correction, and the exact relationship between the buffer and the active threshold are implementation-specific.

This hybrid approach is different from the earlier `AVG − 2` proposal. It combines a calibrated starting point with manual control and limited automatic correction.

## 4. Manual Mode — GUI Override

When the user moves the slider, the intended behaviour is to:

- set the active threshold to the selected value;
- temporarily suspend automatic correction;
- resume automatic correction after the manual-control interval.

Manual adjustment provides user control over the threshold. It does not, by itself, replace the wider CEPA Logic methodology.

The exact timing and state transitions should be confirmed against the relevant source code before being presented as verified runtime behaviour.

## 5. Relationship to Detection and Stabilization

Threshold evolution concerns how a threshold is established and adjusted. It should be distinguished from the separate processes of audio measurement, ML classification, contextual interpretation and volume control.

The earlier design and the calibrated threshold model describe different approaches to threshold management. A change in threshold calculation does not, on its own, establish that every other detection or stabilization component is active or unchanged.

Features such as ad detection, spike handling, ML classification and behaviour-specific control must be documented according to the implementation in which they have been verified.

## 6. Summary

The threshold design evolved from an experimental dynamic formula to a model based on calibration, manual override and limited auto-correction.

- **Earlier concept:** dynamic threshold using `AVG − 2`.
- **Later model described here:** calibrated baseline, GUI adjustment and automatic corrections in steps of one unit.
- **Key distinction:** the later model does not rely on the original `AVG − 2` formula.
- **Technical consideration:** the actual behaviour depends on the implementation of calibration, buffer calculations, manual mode and correction scheduling.

This document records the evolution of the threshold approach. It does not imply that every described mechanism is implemented in the publicly available AdBuster 2.0 prototype.

## 7. Implementation Status

This is a technical evolution note describing the development of the threshold design, from the earlier experimental formula to a model based on calibration, manual override and limited auto-correction.

**AdBuster 2.0** is the publicly available prototype with limited implemented functionality. **AdBuster PRO** is a separate laboratory and research version and is not publicly available. Experimental designs and implementation details associated with PRO should not be assumed to be present in the public prototype.

[← Back to Home](https://github.com/AdBusterOfficial/Adbuster--WinApp/wiki#-documentation)