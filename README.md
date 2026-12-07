
# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios
# NAME: MITHRASHREE U
# REG:212225060154
# DATE: 07-12-2026
### AI Tools Required: 
chatgpt

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

## 1. AIM

To compare different prompting techniques using ChatGPT and evaluate their effectiveness in solving an engineering problem.

## 2. AI TOOLS REQUIRED

1. ChatGPT – Generating engineering solutions.
2. Microsoft Word – Documentation.
3. Draw.io – Architecture and flowchart diagrams.

## 3. EXPERIMENT OVERVIEW

The same engineering problem is given to ChatGPT using five prompting techniques:

1. Naïve Prompting
2. Basic Prompting
3. Role-Based Prompting
4. Contextual Prompting
5. Output-Structured Prompting

The responses are compared based on quality, accuracy, depth, clarity, and usefulness.

## 4. PROJECT TITLE AND PROBLEM STATEMENT

**Project Title: Energy-Efficient Wearable Fall Detection System**

A wearable fall detection system continuously collects accelerometer data. High-frequency sampling increases power consumption and reduces battery life.

**Proposed Solution:** Activity-Aware Adaptive Sampling (AAAS), which changes the sensor sampling frequency according to the user's activity.

**Objectives:**
- Reduce power consumption.
- Improve battery efficiency.
- Monitor human movement.
- Detect possible falls.
- Send emergency alerts through BLE.

## 5. SELECTED ENGINEERING SCENARIO

The system uses a three-axis accelerometer to identify human activities and adjust its sampling frequency.

| Activity | Proposed Sampling Rate |
|---|---:|
| Sleeping | 6.25 Hz |
| Sitting / Standing | 12.5 Hz |
| Walking | 25 Hz |
| Running / Climbing Stairs | 50 Hz |
| Suspicious Movement | 100 Hz |

**Working Principle:**

1. Collect acceleration data.
2. Identify human activity.
3. Select the appropriate sampling frequency.
4. Analyse suspicious movement.
5. Confirm a possible fall.
6. Send an emergency alert through BLE.

*Note: Sampling frequencies are proposed values and require testing.*

## 6. BASE PROMPT – NAÏVE PROMPTING

**Prompt:**

How can I reduce energy consumption in wearable fall detection?

**ChatGPT Output:**

- Use low-power sensors.
- Reduce unnecessary sampling.
- Use microcontroller sleep modes.
- Optimize BLE communication.
- Use lightweight algorithms.

**Observation:** The response provides general suggestions but lacks implementation details.

## 7. IMPROVED PROMPTS AND AI OUTPUTS

### Technique 1 – Basic / Specific Prompting

**Prompt:**

Suggest a method to reduce energy consumption in wearable fall detection using adaptive accelerometer sampling. Explain the sampling rates, algorithm, and architecture.

**Output:**

ChatGPT suggested an adaptive sampling method that changes the frequency according to movement.

**Algorithm:**
1. Initialize the accelerometer.
2. Collect X, Y, Z values.
3. Calculate acceleration magnitude.
4. Identify movement intensity.
5. Adjust the sampling frequency.
6. Detect possible falls.
7. Send a BLE alert when a fall is confirmed.

**Formula:**

\[
A=\sqrt{a_x^2+a_y^2+a_z^2}
\]

**Observation:** Provides a focused solution with a formula and algorithm.

### Technique 2 – Role-Based Prompting

**Prompt:**

Act as a wearable computing researcher. Design an energy-efficient adaptive sampling mechanism for a wearable fall detection system.

**Output:**

ChatGPT proposed a Motion-Aware Adaptive Sampling mechanism.

- Low-power mode for minimal movement.
- Normal mode for walking.
- High-frequency mode for suspicious movement.
- Fall confirmation before sending an alert.

**Architecture:**

Accelerometer → Data Processing → Activity Recognition → Adaptive Sampling → Fall Detection → BLE Alert.

**Observation:** Provides a technical explanation from an engineering perspective.

### Technique 3 – Contextual Prompting

**Prompt:**

I am developing a wearable fall detection system. Continuous high-frequency accelerometer sampling increases power consumption. Suggest an activity-based adaptive sampling method with formulas, an algorithm, and fall confirmation.

**Output:**

ChatGPT proposed Activity-Aware Adaptive Sampling (AAAS).

| Activity | Sampling Rate |
|---|---:|
| Sleeping | 6.25 Hz |
| Sitting / Standing | 12.5 Hz |
| Walking | 25 Hz |
| Running | 50 Hz |
| Suspicious Movement | 100 Hz |

The system identifies activity, adjusts the sampling rate, and analyses impact and post-impact inactivity to confirm a fall.

**Observation:** Produces a detailed solution based on the actual project problem.

### Technique 4 – Output-Structured Prompting

**Prompt:**

Design an adaptive sampling solution for wearable fall detection. Present the answer under problem analysis, proposed method, sampling table, formulas, algorithm, architecture, advantages, and limitations.

**Output:**

ChatGPT generated an organized solution containing:

- Problem analysis.
- Adaptive sampling method.
- Mathematical formula.
- Step-by-step algorithm.
- System architecture.
- Advantages and limitations.

**Observation:** Produces a clear and well-organized engineering response.

## 8. COMPARISON OF AI-GENERATED OUTPUTS

Scoring: 1 – Poor, 2 – Below Average, 3 – Average, 4 – Good, 5 – Excellent.

| Criteria | Naïve | Basic | Role-Based | Contextual | Structured |
|---|---:|---:|---:|---:|---:|
| Relevance | 3 | 5 | 5 | 5 | 5 |
| Accuracy | 4 | 4 | 4 | 5 | 4 |
| Completeness | 3 | 4 | 3 | 5 | 5 |
| Clarity | 4 | 5 | 4 | 4 | 5 |
| Feasibility | 4 | 4 | 4 | 4 | 4 |
| Usefulness | 3 | 4 | 3 | 5 | 5 |
| **Total /30** | **21** | **26** | **23** | **28** | **28** |

*Scores are illustrative qualitative evaluations.*

### Quality, Accuracy and Depth

| Technique | Quality | Accuracy | Depth |
|---|---:|---:|---:|
| Naïve | 3 | 4 | 2 |
| Basic | 5 | 4 | 4 |
| Role-Based | 4 | 4 | 3 |
| Contextual | 5 | 5 | 5 |
| Output-Structured | 5 | 4 | 5 |

## 9. ANALYSIS OF RESULTS

- **Naïve:** Provides general suggestions.
- **Basic:** Gives a focused technical solution.
- **Role-Based:** Improves technical presentation.
- **Contextual:** Provides detailed, project-specific information.
- **Output-Structured:** Organizes the solution clearly.

**Overall Analysis:** Contextual and Output-Structured Prompting achieved the highest scores of 28/30. Improved prompts generally provide more relevant and detailed answers.

## 10. FINAL SELECTED PROMPTING TECHNIQUE

**Selected Technique: Contextual + Output-Structured Prompting**

This combination is selected because it provides a clear understanding of the problem and an organized technical solution.

## 11. REFINED FINAL PROMPT

I am developing an Energy-Efficient Wearable Fall Detection System using a three-axis accelerometer and a microcontroller.

Continuous high-frequency sampling increases power consumption and reduces battery life.

Act as an embedded systems engineer and design an Activity-Aware Adaptive Sampling mechanism using these proposed sampling rates:

- Sleeping – 6.25 Hz
- Sitting / Standing – 12.5 Hz
- Walking – 25 Hz
- Running – 50 Hz
- Suspicious Movement – 100 Hz

Explain the problem, proposed solution, hardware, software, formulas, algorithm, system architecture, fall confirmation, testing, advantages, and limitations in simple technical language.

Clearly distinguish proposed values from experimentally verified results.

## 12. SYSTEM ARCHITECTURE

**Block Diagram:**

```text
Human Body Movement
        |
        v
Three-Axis Accelerometer
        |
        v
Data Collection
        |
        v
Signal Processing
        |
        v
Activity Recognition
        |
        v
Adaptive Sampling Controller
        |
        v
Fall Detection Algorithm
        |
        v
Fall Confirmation
        |
        v
BLE Communication
        |
        v
Smartphone / Emergency Contact
```

**Hardware Requirements:**

| Component | Purpose |
|---|---|
| MPU6050 / LIS3DH | Measures movement |
| ESP32 | Processes sensor data |
| Rechargeable Battery | Power supply |
| BLE | Wireless communication |
| Smartphone | Receives alerts |

**Software Requirements:**
- Arduino IDE / ESP-IDF
- Embedded C/C++
- Python for data analysis
- BLE communication
- Smartphone application

## 13. MATHEMATICAL FORMULAS

**1. Acceleration Magnitude**

\[
A=\sqrt{a_x^2+a_y^2+a_z^2}
\]

**2. Mean Acceleration**

\[
\bar A=\frac{1}{N}\sum_{i=1}^{N}A_i
\]

**3. Standard Deviation**

\[
\sigma_A=\sqrt{\frac{1}{N}\sum_{i=1}^{N}(A_i-\bar A)^2}
\]

**4. Sampling Interval**

\[
T_s=\frac{1}{f_s}
\]

## 14. ADAPTIVE SAMPLING ALGORITHM

1. Start the system.
2. Initialize the accelerometer.
3. Collect X, Y, Z acceleration data.
4. Calculate acceleration magnitude.
5. Identify the user's activity.
6. Select the appropriate sampling frequency.
7. Increase sampling to 100 Hz for suspicious movement.
8. Analyse impact and post-impact inactivity.
9. Confirm the fall.
10. Send a BLE alert if a fall is confirmed.
11. Continue monitoring.

**Pseudocode:**

```text
START
Initialize sensor and BLE

WHILE device is ON:
    Read acceleration data
    Identify user activity

    IF sleeping:
        Set 6.25 Hz
    ELSE IF sitting:
        Set 12.5 Hz
    ELSE IF walking:
        Set 25 Hz
    ELSE IF running:
        Set 50 Hz
    ELSE IF suspicious movement:
        Set 100 Hz
        Analyse possible fall

        IF fall confirmed:
            Send BLE alert

END WHILE
STOP
```

*Implementation note: Actual hardware should use supported sensor data-rate settings, interrupts, and FIFO buffering where available.*

## 15. ENGINEERING VALIDATION

**Proposed Test Cases:**

| Test | Input | Expected Output |
|---|---|---|
| TC01 | Sleeping | 6.25 Hz |
| TC02 | Sitting | 12.5 Hz |
| TC03 | Walking | 25 Hz |
| TC04 | Running | 50 Hz |
| TC05 | Suspicious movement | 100 Hz |
| TC06 | No fall | Continue monitoring |
| TC07 | Confirmed fall | Send BLE alert |

**Performance Evaluation:**

- Power consumption
- Battery life
- Fall detection accuracy
- False alarm rate
- Alert response time

**Formulas:**

Power consumption:

\[
P=V\times I
\]

Energy consumption:

\[
E=P\times t
\]

Power saving:

\[
Saving(\%)=\frac{P_{fixed}-P_{adaptive}}{P_{fixed}}\times100
\]

*Actual performance must be measured through hardware testing.*

## 16. ADVANTAGES AND LIMITATIONS

**Advantages:**
1. Reduces unnecessary sensor sampling.
2. Potentially improves battery life.
3. Supports continuous monitoring.
4. Provides emergency alerts.
5. Reduces unnecessary data processing.

**Limitations:**
1. Low sampling rates may miss sudden movements.
2. Incorrect activity recognition may affect detection.
3. False alarms may occur.
4. BLE requires a connected receiver.
5. Actual power savings require testing.

## 17. OBSERVATIONS

1. Naïve Prompting gives general answers.
2. Basic Prompting improves relevance.
3. Role-Based Prompting gives a technical perspective.
4. Contextual Prompting provides detailed solutions.
5. Output-Structured Prompting improves clarity.
6. Clear prompts improve AI-generated responses.
7. Engineering solutions must be validated before implementation.

## 18. CONCLUSION

The experiment compared five prompting techniques using ChatGPT for a wearable fall detection system.

Contextual and Output-Structured Prompting achieved the highest qualitative scores of 28/30. These techniques produced detailed and organized engineering solutions.

Thus, providing sufficient context and clear output requirements improves AI-generated problem-solving responses.

## 19. RESULT

The experiment was successfully completed. Different prompting techniques were compared, and Contextual + Output-Structured Prompting was selected as the most effective approach for the given engineering problem.
