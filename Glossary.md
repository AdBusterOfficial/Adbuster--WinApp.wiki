# ☘️ Glossary

<p align="center">
  <img src="https://raw.githubusercontent.com/AdBusterOfficial/Adbuster--WinApp/main/labs/cepa/cepa-banner.png" alt="CEPA Logic Banner" width="100%">
</p>

This glossary defines the key technical terms, analytical concepts, and system components used in the AdBuster PRO project and CEPA Logic framework.

## Audio Signal Analysis

- **RMS (Root Mean Square)** — a numerical measure of signal magnitude over a defined analysis window, used to estimate audio level.
- **STD (Standard Deviation)** — a measure of the variation of observed values within a defined window.
- **DELTA** — the change in a measured value relative to an earlier observation.
- **RANGE** — the difference between the maximum and minimum values within an analysis window.
- **Audio Signal** — a time-varying representation of sound captured or processed by the system.
- **Audio Level** — a numerical representation of the measured magnitude of an audio signal.
- **Analysis Window** — a defined interval of audio samples or observations used to calculate features.
- **Audio Feature** — a measurable characteristic extracted from an audio signal for analysis or classification.
- **Feature Extraction** — the process of calculating numerical characteristics from audio data.
- **Signal Smoothing** — the reduction of rapid fluctuations in a measured signal to produce more stable observations.
- **Temporal Variation** — changes in signal characteristics over time.
- **Noise** — unwanted or irrelevant signal components that may affect measurements or decisions.
- **Threshold** — a configured boundary used to evaluate a measurement or condition.
- **Deadzone** — a defined region in which small changes are ignored to reduce unnecessary responses.
- **Stability** — the ability of a system to maintain consistent behaviour despite fluctuations in its input.

## Machine Learning and Event Detection

- **ML (Machine Learning)** — computational methods that learn patterns from data and use them to make predictions or classifications.
- **Classifier** — a model that assigns an observation to one of a set of predefined classes.
- **AD Detection** — the identification of audio segments classified as advertisements or exhibiting advertisement-related characteristics.
- **AD Probability** — a model-generated estimate of how strongly an observation supports the advertisement class.
- **ML Confidence** — a model output representing its estimated support for a particular prediction; its interpretation depends on the model and calibration.
- **Feature Vector** — a collection of numerical features representing an observation for model input.
- **Training Dataset** — a collection of labelled or unlabelled examples used to develop a machine-learning model.
- **Model Inference** — the process of applying a trained model to new input data.
- **Classification Window** — the interval or collection of observations used to determine an event class.
- **Temporal Confirmation** — the use of multiple observations over time to help confirm a potential event.
- **False Positive** — an incorrect detection in which an observation is classified as a target event when it is not one.
- **False Negative** — a missed detection in which a target event is not identified.
- **Precision** — the proportion of positive predictions that are correct.
- **Recall** — the proportion of actual positive cases that are correctly detected.

## CEPA Logic and Contextual Analysis

- **CEPA (Contextual Event Pattern Analysis)** — the contextual analysis and decision framework developed for interpreting events, patterns, and their relationships over time.
- **CEPA Logic** — the project-specific analytical approach that evaluates contextual relationships and behavioural patterns when making decisions.
- **Context** — the surrounding conditions and recent observations that influence how an event is interpreted.
- **Contextual Analysis** — the interpretation of an observation in relation to its surrounding conditions rather than in isolation.
- **Event** — an observation or change that may be relevant to the system's analysis or behaviour.
- **Event Pattern** — a recurring or meaningful arrangement of observations over time.
- **Temporal Pattern** — a pattern defined by the timing, duration, order, or recurrence of observations.
- **Context Shift** — a change in the conditions or behavioural pattern used to interpret subsequent observations.
- **Behavioural State** — a defined operating condition used to describe the system's current interpretation of observed behaviour.
- **Decision Layer** — the part of a system responsible for evaluating information and determining an appropriate response.
- **Decision Logic** — the rules and analytical processes used to select an action based on available information.
- **Temporal Context** — information about when observations occur and how they relate to previous observations.
- **Return Behaviour** — the observed transition back towards a previous or expected state after a change.
- **Adaptive Response** — a response whose timing or behaviour depends on the conditions observed by the system.
- **NO SPIKE Mode** — a project-specific operating mode intended to reduce unnecessary reactions to isolated audio-level spikes.
- **Dialogue Protection** — a project-specific objective of avoiding inappropriate volume adjustments during speech or dialogue.
- **Music Behaviour** — the observed characteristics of audio classified or interpreted as music, relevant to avoiding inappropriate control responses.

## Volume Stabilization and Control

- **Volume Stabilization** — the process of reducing unwanted changes in perceived playback loudness through controlled volume adjustments.
- **Volume Control** — the mechanism used to increase or decrease the playback volume of a television or other audio device.
- **VOL+ / VOL−** — commands used to increase or decrease the device's volume.
- **Control Action** — an instruction issued by the system to change the state of a controlled device.
- **Control Loop** — a process in which observations inform decisions and actions, with subsequent observations used to assess the resulting behaviour.
- **Response Delay** — the time between detecting a condition and issuing or executing a response.
- **Hold Time** — a configured period during which a decision or control condition remains active.
- **Hysteresis** — the use of different conditions for entering and leaving a state to reduce repeated switching near a boundary.
- **Overshoot** — a control response that exceeds the intended target or adjustment.
- **Drift** — a gradual, unwanted change in system behaviour or output over time.
- **Command Execution** — the process of carrying out a requested device-control operation.
- **Command Confirmation** — evidence that a command was received or executed; sending a command alone does not necessarily confirm its success.

## System Architecture and Integration

- **Hybrid Engine** — a system architecture combining multiple analytical or processing approaches, such as signal processing, machine learning, and contextual decision logic.
- **DSP (Digital Signal Processing)** — the computational processing and analysis of digital signals.
- **Local Processing** — processing performed on the user's device rather than relying on a remote service.
- **Offline Operation** — operation without requiring an active internet connection for the relevant functionality.
- **Microphone Input** — audio data captured through a connected microphone for processing by the application.
- **IR (Infrared)** — electromagnetic radiation used by compatible remote-control systems to transmit commands.
- **IR Command** — an infrared signal representing a device-control instruction.
- **Broadlink** — a family of devices that can transmit compatible infrared remote-control commands.
- **Flask Bridge** — a local service implemented using Flask that can connect the application to supported device-control operations.
- **Real-Time Processing** — processing performed within the timing constraints required for the intended application.
- **Latency** — the delay between an input, its processing, and the resulting output or action.
- **Configuration Parameter** — a setting that controls how a component operates.
- **Event Logging** — the recording of selected system events, decisions, state transitions, or execution results for inspection and analysis.
- **SQLite** — a lightweight, file-based relational database engine suitable for storing structured local data.
- **R&D (Research and Development)** — activities focused on investigating, testing, and improving a system or its components.

## Evaluation and Reliability

- **Accuracy** — the proportion of all evaluated predictions that are correct.
- **Stability vs. Accuracy** — the distinction between making correct individual predictions and maintaining consistent, appropriate system behaviour over time.
- **Robustness** — the ability to maintain acceptable behaviour under varying input conditions.
- **Regression** — an unintended deterioration in behaviour or performance after a change to the system.
- **Validation** — the process of evaluating whether a system or model meets defined requirements using appropriate test data or scenarios.
- **False Trigger** — an unnecessary system response caused by an incorrect or inappropriate detection.
- **Suppression** — the deliberate prevention or reduction of a response under specified conditions.
- **Recovery** — the process of returning to an expected operating state after a disturbance or control action.
- **Repeatability** — the ability to obtain consistent results when the same test conditions are applied.
- **Observability** — the ability to inspect internal system behaviour through available measurements, logs, and state information.

---

*Note: CEPA Logic, NO SPIKE Mode, Dialogue Protection, and other project-specific terms describe concepts or objectives within the AdBuster PRO project. Their precise implementation and behaviour depend on the relevant software version and configuration.*

[← Back to Home](https://github.com/AdBusterOfficial/Adbuster--WinApp/wiki#-documentation)