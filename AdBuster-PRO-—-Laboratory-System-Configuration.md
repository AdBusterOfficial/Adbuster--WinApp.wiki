<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>AdBuster PRO — Laboratory System Configuration</span></h1><p><strong><span>Author:</span></strong><span> D.P-G</span><br><strong><span>Project:</span></strong><span> CEPA Logic / AdBuster PRO</span><br><strong><span>Location:</span></strong><span> Dublin, Ireland</span><br><strong><span>Document Type:</span></strong><span> Technical Configuration Reference</span><br><strong><span>Scope:</span></strong><span> Laboratory and R&amp;D Version</span></p><h2><span>1. Purpose</span></h2><p><span>This document describes the configuration parameters, control mechanisms, and supporting components used in the laboratory version of AdBuster PRO.</span></p><p><span>The configuration brings together machine-learning-based audio classification, CEPA contextual decision logic, volume-control safeguards, audio processing, time-dependent thresholds, and infrared command management.</span></p><p><span>The purpose of this reference is to document the laboratory system's configuration and explain the roles of its principal settings and variables.</span></p><h2><span>2. Implementation Status</span></h2><p><span>This document describes the laboratory version of AdBuster PRO and its Hybrid AD-CEPA configuration.</span></p><p><span>The listed parameters and control mechanisms apply to the laboratory build. They must not be interpreted as features, settings, or implementation details available in the publicly released AdBuster 2.0 prototype.</span></p><p><span>AdBuster 2.0 is a publicly available prototype with limited implemented functionality. AdBuster PRO is a separate laboratory and research version used to develop, test, and evaluate additional solutions.</span></p><h2><span>3. Machine Learning Configuration</span></h2><p><span>The ML component analyses extracted audio features and provides classification information to the surrounding control logic.</span></p><p><span>The laboratory configuration includes the following parameters:</span></p>
Parameter | Value | Purpose
-- | -- | --
ML_AD_PROB_THRESHOLD | 0.69 | Probability threshold used for AD classification
ML_AD_REQUIRED | 6 | Required detection count for the configured AD decision logic
ML_AD_HISTORY_MAX | 12 | Maximum number of entries retained in the ML history
ML_INFERENCE_INTERVAL | 0.10 s | Configured interval between inference operations
AD_HOLD_SECONDS | 0.20 s | Configured AD hold duration
ml_enabled | True | Enables the ML component
ad_mode_ml | Runtime state | ML-related advertising mode state
last_ad_detection_time | Runtime state | Records the time of the latest AD detection
ML_DEBUG_INTERVAL | 1.0 s | Configured interval for ML debugging output

<p><span>The minimum action intervals are also listed in the CEPA configuration because they are relevant to volume-control timing.</span></p><p><span>The trigger parameters are included as configuration references; their precise numerical values and operational effects should be taken from the relevant laboratory source configuration.</span></p><h2><span>8. Spike-Detection Component</span></h2><p><span>The laboratory configuration includes variables associated with the spike-detection component:</span></p><ul><li><p><code><span>last_spike_time</span></code></p></li><li><p><code><span>spike_counter</span></code></p></li></ul><p><span>In the documented Hybrid 3 configuration, the spike engine is disabled. The presence of these variables does not, by itself, mean that the spike-detection component is active.</span></p><p><span>This distinction is important when interpreting runtime behaviour or comparing different experimental configurations.</span></p><h2><span>9. Demonstration and Supporting Reference</span></h2><p><span>The following repository document provides a related reference for real-time calibration:</span></p><p><a href="https://github.com/AdBusterOfficial/Adbuster--WinApp/blob/main/demos/AdBuster_Hybrid_real_time_calibration.md"><span>AdBuster Hybrid — Real-Time Calibration</span></a></p><p><span>The demonstration should be treated as supporting material for the laboratory configuration. Specific parameter values and behaviour should be attributed to the same build or configuration only where the source and demonstration establish that relationship.</span></p><h2><span>10. Configuration Interpretation</span></h2><p><span>The parameters described in this document represent several interacting parts of the laboratory system:</span></p><ol start="1"><li><p><strong><span>ML classification</span></strong><span> provides audio-classification information.</span></p></li><li><p><strong><span>CEPA logic</span></strong><span> supports contextual interpretation and volume-control decisions.</span></p></li><li><p><strong><span>Timing and stability controls</span></strong><span> regulate when actions may occur.</span></p></li><li><p><strong><span>Audio and GUI state</span></strong><span> provides measurements and runtime information.</span></p></li><li><p><strong><span>Time-dependent thresholds</span></strong><span> allow configuration to vary across the day.</span></p></li><li><p><strong><span>IR command handling</span></strong><span> manages volume-control commands and associated error timing.</span></p></li><li><p><strong><span>Experimental components</span></strong><span> may remain present in the codebase while disabled in a particular configuration.</span></p></li></ol><p><span>The complete behaviour depends on the active laboratory build and the interaction between its components. Individual parameter values should not be interpreted as independent guarantees of system performance.</span></p><h2><span>11. Relationship to CEPA Logic</span></h2><p><span>This configuration illustrates how CEPA-related contextual decision logic can operate alongside machine-learning classification and conventional control mechanisms in an experimental system.</span></p><p><span>ML classification and CEPA interpretation have distinct roles. Classification provides information about observed audio, while the contextual decision layer helps determine how the system should respond within the configured control framework.</span></p><p><span>The laboratory configuration is therefore a reference for research and development, not a specification of the functionality available in the public prototype.</span></p><h2><span>12. Scope and Limitations</span></h2><p><span>This document describes a particular laboratory configuration, not every possible AdBuster PRO experiment or revision.</span></p><p><span>Parameter values may change as the laboratory system evolves. Variables may also be present for compatibility, diagnostics, or experimental purposes without being active in every build.</span></p><p><span>For reproducibility, configuration values should be checked against the relevant source revision and demonstration before being used as evidence of a specific runtime behaviour.</span></p><h2><span>13. Summary</span></h2><p><span>The AdBuster PRO laboratory configuration combines ML classification, CEPA contextual logic, volume-control timing, audio-processing state, time-dependent thresholds, and infrared command management.</span></p><p><span>Documenting these elements separately helps clarify their roles and supports technical analysis of the experimental system.</span></p><p><strong><span>AdBuster PRO remains a separate laboratory and R&amp;D version. The publicly available AdBuster 2.0 prototype has a more limited implementation scope.</span></strong></p></body></html><!--EndFragment-->
</body>
</html># AdBuster PRO — Laboratory System Configuration

**Author:** D.P-G  
**Project:** CEPA Logic / AdBuster PRO  
**Location:** Dublin, Ireland  
**Document Type:** Technical Configuration Reference  
**Scope:** Laboratory and R&D Version

## 1. Purpose

This document describes the configuration parameters, control mechanisms, and supporting components used in the laboratory version of AdBuster PRO.

The configuration brings together machine-learning-based audio classification, CEPA contextual decision logic, volume-control safeguards, audio processing, time-dependent thresholds, and infrared command management.

The purpose of this reference is to document the laboratory system's configuration and explain the roles of its principal settings and variables.

## 2. Implementation Status

This document describes the laboratory version of AdBuster PRO and its Hybrid AD-CEPA configuration.

The listed parameters and control mechanisms apply to the laboratory build. They must not be interpreted as features, settings, or implementation details available in the publicly released AdBuster 2.0 prototype.

AdBuster 2.0 is a publicly available prototype with limited implemented functionality. AdBuster PRO is a separate laboratory and research version used to develop, test, and evaluate additional solutions.

## 3. Machine Learning Configuration

The ML component analyses extracted audio features and provides classification information to the surrounding control logic.

The laboratory configuration includes the following parameters:

| Parameter | Value | Purpose |
|---|---:|---|
| `ML_AD_PROB_THRESHOLD` | `0.69` | Probability threshold used for AD classification |
| `ML_AD_REQUIRED` | `6` | Required detection count for the configured AD decision logic |
| `ML_AD_HISTORY_MAX` | `12` | Maximum number of entries retained in the ML history |
| `ML_INFERENCE_INTERVAL` | `0.10` s | Configured interval between inference operations |
| `AD_HOLD_SECONDS` | `0.20` s | Configured AD hold duration |
| `ml_enabled` | `True` | Enables the ML component |
| `ad_mode_ml` | Runtime state | ML-related advertising mode state |
| `last_ad_detection_time` | Runtime state | Records the time of the latest AD detection |
| `ML_DEBUG_INTERVAL` | `1.0` s | Configured interval for ML debugging output |

These settings belong to the documented laboratory configuration. Their exact runtime effects depend on how the corresponding variables and decision logic are used in the active build.

## 4. CEPA Logic and Volume Control

The CEPA component provides contextual decision and control logic around observed audio behaviour. Its purpose is to help determine when a volume-control action is appropriate, rather than relying exclusively on isolated audio measurements.

The laboratory configuration includes the following parameters:

| Parameter | Value | Purpose |
|---|---:|---|
| `threshold` | `12` | Main configured threshold |
| `latest_threshold` | `12` | Current threshold value |
| `deadzone` | `6.0` | Configured deadzone for volume-control decisions |
| `stable_zone` | `7.0` | Configured stability-zone boundary |
| `MIN_INTERVAL_DOWN` | `3.5` s | Minimum configured interval between volume-down actions |
| `MIN_INTERVAL_UP` | `4.0` s | Minimum configured interval between volume-up actions |
| `COOLDOWN` | `4.0` s | Configured cooldown interval |
| `FALLBACK_INTERVAL` | `4.0` s | Configured interval used by fallback logic |
| `MAX_ACTIONS_PER_WINDOW` | `2` | Maximum configured actions within the relevant control window |
| `cepa_enabled` | `True` | Enables CEPA logic |
| `cepa_ad_block` | `True` | Enables the configured advertising-related control block |
| `last_command_time` | Runtime state | Tracks the time of the last command |
| `volume_down_count` | Runtime state | Tracks volume-down actions |
| `volume_up_count` | Runtime state | Tracks volume-up actions |
| `action_times` | Runtime state | Stores action timing information |
| `manual_mode` | Runtime state | Indicates manual-control mode |
| `manual_mode_until` | Runtime state | Records the end of the manual-mode interval |

These settings support timing control, volume-action management, and the coordination of CEPA decisions with other system components.

## 5. Audio Processing and GUI State

The laboratory build maintains audio-processing and interface state used by its measurement and control pipeline.

| Variable | Purpose |
|---|---|
| `smooth_gui` | Smoothed value associated with the GUI measurement |
| `latest_gui` | Latest GUI measurement value |
| `latest_raw` | Latest raw measurement value |
| `level_smooth` | Smoothed audio-level state |
| `hour_buffer` | Buffer used by the configured audio-history or calibration logic |
| `hour_buffer_time` | Timing information associated with the buffer |
| `auto_mode` | Automatic operating-mode state |
| `music_mode` | Music-mode state |
| `ignore_voice` | State used by the configured voice-handling logic |
| `selected_device` | Selected audio input device |
| `last_audio_time` | Time of the latest recorded audio-processing update |

The names above describe the roles associated with the variables. Buffer duration, update behaviour, and the precise relationship between audio measurements and GUI values are determined by the active implementation.

## 6. Time-Dependent Thresholds

The laboratory configuration defines different threshold values for different times of day.

| Period | Threshold |
|---|---:|
| Morning | `13` |
| Afternoon | `15` |
| Evening | `14` |
| Night | `12` |

The configuration also includes:

- `get_time_threshold()` — obtains the threshold associated with the relevant time period.
- `get_time_label()` — obtains the label associated with the current time period.

These settings allow the laboratory system to use time-dependent threshold values rather than relying on a single value throughout the day.

## 7. Infrared Command Handling and Safety Controls

The system uses infrared commands to control TV volume through the configured hardware and command-handling components.

The laboratory configuration includes the following parameters and runtime state:

| Parameter or variable | Value or role |
|---|---|
| `IR_ERROR_BLOCK` | `2.0` s — configured blocking interval following an IR error |
| `last_ir_error_time` | Records the time of the latest IR error |
| `MIN_INTERVAL_DOWN` | `3.5` s — minimum configured interval between volume-down actions |
| `MIN_INTERVAL_UP` | `4.0` s — minimum configured interval between volume-up actions |
| `HIGH_TRIGGER` | High-level trigger parameter |
| `LOW_TRIGGER` | Low-level trigger parameter |

The minimum action intervals are also listed in the CEPA configuration because they are relevant to volume-control timing.

The trigger parameters are included as configuration references; their precise numerical values and operational effects should be taken from the relevant laboratory source configuration.

## 8. Spike-Detection Component

The laboratory configuration includes variables associated with the spike-detection component:

- `last_spike_time`
- `spike_counter`

In the documented Hybrid 3 configuration, the spike engine is disabled. The presence of these variables does not, by itself, mean that the spike-detection component is active.

This distinction is important when interpreting runtime behaviour or comparing different experimental configurations.

## 9. Demonstration and Supporting Reference

The following repository document provides a related reference for real-time calibration:

[[AdBuster Hybrid — Real-Time Calibration](https://github.com/AdBusterOfficial/Adbuster--WinApp/blob/main/demos/AdBuster_Hybrid_real_time_calibration.md)](https://github.com/AdBusterOfficial/Adbuster--WinApp/blob/main/demos/AdBuster_Hybrid_real_time_calibration.md)

The demonstration should be treated as supporting material for the laboratory configuration. Specific parameter values and behaviour should be attributed to the same build or configuration only where the source and demonstration establish that relationship.

## 10. Configuration Interpretation

The parameters described in this document represent several interacting parts of the laboratory system:

1. **ML classification** provides audio-classification information.
2. **CEPA logic** supports contextual interpretation and volume-control decisions.
3. **Timing and stability controls** regulate when actions may occur.
4. **Audio and GUI state** provides measurements and runtime information.
5. **Time-dependent thresholds** allow configuration to vary across the day.
6. **IR command handling** manages volume-control commands and associated error timing.
7. **Experimental components** may remain present in the codebase while disabled in a particular configuration.

The complete behaviour depends on the active laboratory build and the interaction between its components. Individual parameter values should not be interpreted as independent guarantees of system performance.

## 11. Relationship to CEPA Logic

This configuration illustrates how CEPA-related contextual decision logic can operate alongside machine-learning classification and conventional control mechanisms in an experimental system.

ML classification and CEPA interpretation have distinct roles. Classification provides information about observed audio, while the contextual decision layer helps determine how the system should respond within the configured control framework.

The laboratory configuration is therefore a reference for research and development, not a specification of the functionality available in the public prototype.

## 12. Scope and Limitations

This document describes a particular laboratory configuration, not every possible AdBuster PRO experiment or revision.

Parameter values may change as the laboratory system evolves. Variables may also be present for compatibility, diagnostics, or experimental purposes without being active in every build.

For reproducibility, configuration values should be checked against the relevant source revision and demonstration before being used as evidence of a specific runtime behaviour.

## 13. Summary

The AdBuster PRO laboratory configuration combines ML classification, CEPA contextual logic, volume-control timing, audio-processing state, time-dependent thresholds, and infrared command management.

Documenting these elements separately helps clarify their roles and supports technical analysis of the experimental system.

**AdBuster PRO remains a separate laboratory and R&D version. The publicly available AdBuster 2.0 prototype has a more limited implementation scope.**