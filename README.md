

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 
chatgpt

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

## 1. AIM

To compare different prompting techniques and evaluate their effectiveness in solving a real-world engineering problem using ChatGPT. The generated responses are evaluated based on relevance, accuracy, completeness, clarity, feasibility, quality, depth, and usefulness.

## 2. AI TOOLS REQUIRED

1. ChatGPT – To generate engineering solutions using different prompting techniques.
2. Microsoft Word – To prepare the experiment documentation.
3. Draw.io – To prepare system architecture and flowchart diagrams.

## 3. EXPERIMENT OVERVIEW

In this experiment, a genuine engineering problem from a wearable fall detection system is selected. The same problem is given to ChatGPT using different prompting techniques.

The generated responses are compared to understand how changing the prompt structure affects the quality of AI-generated solutions.

The experiment uses five prompting techniques:

1. Naïve / Straightforward Prompting
2. Basic / Specific Prompting
3. Role-Based Prompting
4. Contextual Prompting
5. Output-Structured Prompting

The responses are evaluated based on relevance, accuracy, completeness, clarity, feasibility, quality, depth, and usefulness.

The main purpose is to understand how prompt clarity, context, role assignment, and output requirements influence the quality of AI-generated engineering solutions.

## 4. PROJECT TITLE AND PROBLEM STATEMENT

**Project Title: Energy-Efficient Wearable Fall Detection System**

### 4.1 Problem Statement

A wearable fall detection system continuously collects accelerometer data to monitor human movement and identify possible falls.

However, operating the sensor continuously at a high sampling frequency increases energy consumption and reduces battery life.

This creates a challenge in designing a wearable device that provides continuous monitoring while consuming less power.

### 4.2 Proposed Solution

Develop an Activity-Aware Adaptive Sampling (AAAS) mechanism that dynamically changes the accelerometer sampling frequency according to the user's physical activity.

The system uses lower sampling frequencies during minimal movement and higher sampling frequencies during suspicious movement to support fall detection.

### 4.3 Objectives

1. Reduce unnecessary sensor operations.
2. Improve battery efficiency.
3. Monitor human movement continuously.
4. Detect possible falls using accelerometer data.
5. Generate emergency notifications through Bluetooth Low Energy (BLE).
6. Reduce unnecessary data collection and processing.
7. Improve the overall efficiency of the wearable device.

## 5. SELECTED ENGINEERING SCENARIO

**Scenario:** Energy optimization in a wearable fall detection system.

The wearable device uses a three-axis accelerometer to collect movement data along the X, Y, and Z axes.

The proposed system identifies different activities and changes the sampling frequency accordingly.

### 5.1 Activity-Based Sampling Frequencies

| Human Activity | Proposed Sampling Frequency |
|---|---:|
| Sleeping | 6.25 Hz |
| Sitting / Standing | 12.5 Hz |
| Walking | 25 Hz |
| Running / Climbing Stairs | 50 Hz |
| Suspicious Movement | 100 Hz |

**Note:** These are initial proposed design values. They must be validated using the selected sensor and real-world testing.

### 5.2 Working Principle

1. The accelerometer collects three-axis movement data.
2. The microcontroller processes the acceleration values.
3. The activity recognition module identifies the user's movement.
4. The adaptive sampling controller selects an appropriate sampling frequency.
5. Suspicious movement triggers high-frequency monitoring.
6. The fall detection algorithm analyses the movement pattern.
7. If a fall is confirmed, an emergency alert is sent through BLE.
8. The system continues monitoring the user's movement.

## 6. BASE PROMPT – NAÏVE / STRAIGHTFORWARD PROMPTING

### 6.1 Prompt

How can I reduce energy consumption in wearable fall detection?

### 6.2 ChatGPT Generated Output

ChatGPT suggested the following methods:

1. Use low-power accelerometers.
2. Reduce unnecessary sensor sampling.
3. Use sleep mode in the microcontroller.
4. Optimize wireless communication using BLE.
5. Use lightweight fall detection algorithms.
6. Implement event-driven processing.
7. Use efficient battery management.

### 6.3 Suggested Basic Architecture

Low-Power Accelerometer → Microcontroller → Fall Detection Processing → Fall Confirmation → BLE Alert → Smartphone / Emergency Contact.

### 6.4 Observation

The base prompt provides general energy-saving methods but does not explain a specific adaptive sampling mechanism in detail.

It provides useful initial suggestions but lacks a detailed algorithm, activity-based sampling table, mathematical formulas, and implementation considerations.

## 7. IMPROVED PROMPTS USING DIFFERENT TECHNIQUES

### TECHNIQUE 1 – BASIC / SPECIFIC PROMPTING

**7.1 Improved Prompt**

Suggest a method to reduce energy consumption in wearable fall detection using adaptive accelerometer sampling rates. Explain the operating modes, sampling frequencies, algorithm, mathematical formula, and system architecture.

### 7.2 ChatGPT Generated Output

ChatGPT proposed an **Adaptive Accelerometer Sampling (AAS)** technique that dynamically changes the accelerometer sampling frequency according to the user's movement intensity.

**Operating Modes:**

| Mode | User Activity | Sampling Rate |
|---|---|---:|
| Low-Power Mode | Sleeping or minimal movement | 12.5 Hz |
| Normal Mode | Walking or regular activity | 25 Hz |
| High-Accuracy Mode | Sudden or suspicious movement | 100 Hz |

**Proposed Algorithm:**

1. Initialize the accelerometer at 12.5 Hz.
2. Collect X, Y, and Z-axis acceleration values.
3. Calculate acceleration magnitude.
4. Analyse movement intensity.
5. Adjust the sampling frequency according to movement.
6. Perform fall detection using high-frequency data.
7. Generate a BLE alert if a fall is confirmed.
8. Return to low-power mode when movement becomes minimal.

**Mathematical Formula:**

\[
A=\sqrt{a_x^2+a_y^2+a_z^2}
\]

Where:

- \(a_x\) = Acceleration along the X-axis.
- \(a_y\) = Acceleration along the Y-axis.
- \(a_z\) = Acceleration along the Z-axis.

**Architecture:**

Accelerometer → Data Collection → Acceleration Magnitude → Movement Analysis → Adaptive Sampling Controller → Fall Detection → BLE Alert.

**Observation:**

Basic Prompting produces a more focused and structured solution than the base prompt. It includes an algorithm, sampling table, and mathematical formula.

### TECHNIQUE 2 – ROLE-BASED PROMPTING

**7.3 Improved Prompt**

Act as a wearable computing researcher. Suggest an energy-efficient adaptive sampling mechanism for wearable fall detection using accelerometer data. Explain its operating modes, mechanism, and system architecture.

### 7.4 ChatGPT Generated Output

ChatGPT proposed a **Motion-Aware Adaptive Accelerometer Sampling (MAAS)** mechanism.

The main objective is to reduce accelerometer power consumption while maintaining reliable fall detection.

**Operating Modes:**

| Operating Mode | Detected Condition | Sampling Frequency |
|---|---|---:|
| Low-Power Mode | Sleeping or minimal movement | 12.5 Hz |
| Normal Monitoring Mode | Walking or regular movement | 25 Hz |
| High-Frequency Mode | Sudden or suspicious movement | 100 Hz |

**Proposed Mechanism:**

1. Collect X, Y, and Z-axis acceleration data.
2. Calculate acceleration magnitude.
3. Analyse the user's movement intensity.
4. Use an adaptive sampling controller.
5. Select the appropriate sampling frequency.
6. Execute the fall detection algorithm.
7. Confirm whether a fall has occurred.
8. Generate a BLE notification if a fall is confirmed.

**Architecture:**

Accelerometer → Data Acquisition → Signal Processing → Motion Intensity Analysis → Adaptive Sampling Controller → Fall Detection Algorithm → Fall Confirmation → BLE Notification.

**Observation:**

Role-Based Prompting gives the solution a technical perspective. It produces a structured explanation and introduces a named mechanism, but its implementation details are limited.

### TECHNIQUE 3 – CONTEXTUAL PROMPTING

**7.5 Improved Prompt**

I am developing a wearable fall detection system using accelerometer data. Currently, the sensor continuously collects data at a high sampling rate, increasing energy consumption and reducing battery life.

Suggest an adaptive sampling approach that changes the sampling frequency according to human activity. Include activity categories, mathematical formulas, a step-by-step algorithm, fall confirmation, and system architecture.

### 7.6 ChatGPT Generated Output

ChatGPT proposed an **Activity-Aware Adaptive Sampling (AAAS)** mechanism.

The approach dynamically changes the accelerometer sampling frequency according to the user's physical activity.

**Activity-Based Sampling Strategy:**

| Human Activity | Sampling Frequency | Operating Mode |
|---|---:|---|
| Sleeping | 6.25 Hz | Ultra-Low-Power |
| Sitting / Standing | 12.5 Hz | Low-Power |
| Walking | 25 Hz | Normal |
| Running / Climbing Stairs | 50 Hz | Active |
| Sudden / Suspicious Movement | 100 Hz | High-Frequency |

**Working Principle**

**Step 1 – Accelerometer Initialization**

Initialize a three-axis accelerometer and configure its initial sampling frequency.

**Step 2 – Collect Acceleration Data**

Collect acceleration values from the X, Y, and Z axes.

Calculate acceleration magnitude:

\[
A(t)=\sqrt{a_x^2+a_y^2+a_z^2}
\]

**Step 3 – Human Activity Recognition**

Analyse acceleration measurements over a short time window to identify the user's activity.

Calculate the standard deviation:

\[
\sigma_A=\sqrt{\frac{1}{N}\sum_{i=1}^{N}(A_i-\bar A)^2}
\]

Where:

- \(N\) = Number of collected samples.
- \(A_i\) = Individual acceleration magnitude.
- \(\bar A\) = Average acceleration magnitude.

A lightweight decision tree or threshold-based classifier can be used to classify activities.

**Step 4 – Dynamically Adjust Sampling Frequency**

- Sleeping: 6.25 Hz.
- Sitting / Standing: 12.5 Hz.
- Walking: 25 Hz.
- Running / Climbing stairs: 50 Hz.
- Suspicious movement: 100 Hz.

**Step 5 – Fall Detection**

When suspicious movement is detected, increase the sampling frequency to 100 Hz.

Analyse acceleration changes, possible impact, and post-impact inactivity.

If a fall is confirmed, generate an alert through Bluetooth Low Energy (BLE).

**Step 6 – Return to Low-Power Monitoring**

If no fall is detected, adjust the sampling frequency according to the user's activity and return to low-power monitoring when movement becomes minimal.

**Observation:**

Contextual Prompting generates a detailed and project-specific solution with multiple activity categories, mathematical formulas, and fall detection steps.

### TECHNIQUE 4 – OUTPUT-STRUCTURED PROMPTING

**7.7 Improved Prompt**

For an energy-efficient wearable fall detection system, design an adaptive accelerometer sampling solution.

Present the answer in the following structure:

1. Problem analysis.
2. Proposed method.
3. Activity-based sampling table.
4. Mathematical formulas.
5. Algorithm.
6. System architecture.
7. Expected advantages.
8. Limitations.

Use simple technical language and include practical implementation considerations.

### 7.8 ChatGPT Generated Output

ChatGPT provided a structured engineering solution.

**1. Problem Analysis**

Continuous high-frequency accelerometer operation increases power consumption and generates unnecessary sensor data.

**2. Proposed Method**

Use an activity-based adaptive sampling controller to select the accelerometer sampling frequency.

**3. Sampling Table**

| Activity | Sampling Rate |
|---|---:|
| Sleeping | 6.25 Hz |
| Sitting / Standing | 12.5 Hz |
| Walking | 25 Hz |
| Running | 50 Hz |
| Suspicious Movement | 100 Hz |

**4. Mathematical Formula**

\[
A=\sqrt{a_x^2+a_y^2+a_z^2}
\]

**5. Algorithm**

1. Initialize the sensor.
2. Collect acceleration readings.
3. Calculate acceleration magnitude.
4. Recognize user activity.
5. Select the appropriate sampling frequency.
6. Analyse suspicious movement.
7. Confirm a possible fall.
8. Send a BLE notification when a fall is confirmed.

**6. Expected Advantages**

- Reduced unnecessary sampling.
- Improved battery efficiency.
- Continuous movement monitoring.
- Emergency notification support.

**7. Limitations**

- Low sampling frequencies may miss short-duration movements.
- Activity recognition may produce incorrect classifications.
- Sampling rates require real-world validation.

**Observation:**

Output-Structured Prompting improves the organization of the response by specifying the exact sections and expected information.

## 8. COMPARISON OF AI-GENERATED OUTPUTS

The following table compares the base prompt and four improved prompts generated using ChatGPT.

### 8.1 Detailed Evaluation Table

Scoring scale: 1 = Poor, 2 = Below Average, 3 = Average, 4 = Good, 5 = Excellent.

| Evaluation Criteria | Naïve | Basic | Role-Based | Contextual | Output-Structured |
|---|---:|---:|---:|---:|---:|
| Relevance | 3 | 5 | 5 | 5 | 5 |
| Accuracy | 4 | 4 | 4 | 5 | 4 |
| Completeness | 3 | 4 | 3 | 5 | 5 |
| Clarity | 4 | 5 | 4 | 4 | 5 |
| Feasibility | 4 | 4 | 4 | 4 | 4 |
| Usefulness | 3 | 4 | 3 | 5 | 5 |
| **Total (/30)** | **21** | **26** | **23** | **28** | **28** |

*Scoring note: These are illustrative qualitative scores assigned by evaluating the generated responses. They are not independently measured benchmark results.*

### 8.2 Quality, Accuracy and Depth Comparison

The experiment also compares the responses based on the three important evaluation parameters mentioned in the experiment instructions.

| Prompting Technique | Quality | Accuracy | Depth | Overall Observation |
|---|---:|---:|---:|---|
| Naïve | 3 | 4 | 2 | General suggestions |
| Basic | 5 | 4 | 4 | Focused technical solution |
| Role-Based | 4 | 4 | 3 | Technical perspective |
| Contextual | 5 | 5 | 5 | Detailed project-specific solution |
| Output-Structured | 5 | 4 | 5 | Organized and complete solution |

*Scores are illustrative qualitative evaluations, not experimentally measured benchmark results.*

## 9. ANALYSIS OF RESULTS

### 9.1 Analysis of Individual Prompting Techniques

**1. Naïve / Straightforward Prompting**

The base prompt produces general information about reducing energy consumption. It suggests low-power sensors, sleep modes, BLE, and lightweight algorithms.

However, it does not provide a detailed adaptive sampling solution.

**2. Basic / Specific Prompting**

Basic Prompting clearly specifies adaptive accelerometer sampling. It provides operating modes, a mathematical formula, and a step-by-step algorithm.

**3. Role-Based Prompting**

Role-Based Prompting provides a technical explanation from the perspective of a wearable computing researcher. It introduces a named mechanism and improves the technical presentation.

**4. Contextual Prompting**

Contextual Prompting explains the existing problem and provides detailed information about activity recognition, adaptive sampling, and fall confirmation.

It gives the most complete project-specific explanation.

**5. Output-Structured Prompting**

Output-Structured Prompting specifies the required response format. It produces an organized engineering solution with clear sections, expected advantages, and limitations.

### 9.2 Impact of Prompt Clarity on Quality

Prompt clarity has an important influence on the relevance and organization of AI-generated responses.

When a prompt clearly explains the engineering problem, ChatGPT can generate a more focused solution.

For example, the naïve prompt only asks how to reduce energy consumption, whereas the contextual prompt explains the sensor operation, battery problem, activity categories, and expected solution.

Therefore, contextual prompts produce more relevant and detailed engineering suggestions.

### 9.3 Impact of Prompt Clarity on Accuracy

Providing technical details and constraints helps reduce irrelevant suggestions.

The basic and contextual prompts specify adaptive accelerometer sampling, which helps ChatGPT generate solutions related to the selected engineering problem.

However, AI-generated formulas, sensor specifications, sampling frequencies, and implementation methods must still be verified through technical references and hardware testing.

### 9.4 Impact of Prompt Clarity on Depth

The depth of the response improves when the prompt specifies the expected technical information.

The naïve prompt generates general suggestions, while the contextual prompt generates:

- Activity-based sampling frequencies.
- Mathematical formulas.
- Activity recognition methods.
- Adaptive sampling algorithms.
- Fall confirmation mechanisms.
- BLE communication architecture.

### 9.5 Does ChatGPT Consistently Provide Better Results with Improved Prompts?

Generally, improved prompts provide more relevant and detailed responses.

However, simple prompts can be equally effective for basic questions, definitions, and initial brainstorming.

For complex engineering problems, contextual and output-structured prompts are more useful because they provide technical details and clearly define the expected output.

### 9.6 Overall Analysis

Contextual Prompting and Output-Structured Prompting achieved the highest qualitative scores of 28/30.

Contextual Prompting provides stronger problem-specific technical details, while Output-Structured Prompting produces a more organized response.

The Naïve Prompt is useful for initial brainstorming, whereas improved prompts are more suitable for detailed engineering problem-solving.

## 10. FINAL SELECTED PROMPTING TECHNIQUE

**Selected Technique: Contextual + Output-Structured Prompting**

Contextual Prompting combined with Output-Structured Prompting is selected as the final approach because it provides both detailed problem understanding and a well-organized engineering solution.

It includes:

1. Existing system problem.
2. Proposed adaptive sampling mechanism.
3. Activity-based sampling frequencies.
4. Mathematical formulas.
5. Step-by-step algorithm.
6. System architecture.
7. Expected advantages and limitations.
8. Engineering validation requirements.

This combination is suitable for complex engineering problems because it explains the problem clearly and specifies the expected technical output.

## 11. REFINED / FINAL PROMPT

### Final Prompt Given to ChatGPT

I am developing an Energy-Efficient Wearable Fall Detection System using a three-axis accelerometer and a microcontroller.

Currently, the accelerometer continuously collects data at a high sampling frequency, increasing power consumption and reducing battery life.

Act as an experienced wearable computing and embedded systems engineer.

Design an Activity-Aware Adaptive Sampling (AAAS) mechanism that dynamically changes the accelerometer sampling frequency according to human activity.

Consider the following activities:

- Sleeping
- Sitting or Standing
- Walking
- Running or Climbing Stairs
- Sudden or Suspicious Movement

Use the proposed sampling frequencies of 6.25 Hz, 12.5 Hz, 25 Hz, 50 Hz, and 100 Hz respectively as initial design values.

Provide the solution using the following structure:

1. Problem Analysis.
2. Proposed System Design.
3. Hardware and Software Requirements.
4. Activity-Based Sampling Table.
5. Mathematical Formulas.
6. Human Activity Recognition.
7. Adaptive Sampling Algorithm.
8. Fall Detection and Confirmation.
9. Complete System Architecture.
10. Python or Embedded C Implementation Approach.
11. Testing and Validation Plan.
12. Expected Advantages and Limitations.

Explain the solution in simple technical language. Include practical implementation considerations, possible false alarms, and methods to validate detection accuracy and power consumption.

Clearly distinguish proposed design values from experimentally verified results.

## 12. COMPLETE ENGINEERING SYSTEM DESIGN

### 12.1 Complete System Architecture

The proposed system consists of a three-axis accelerometer, microcontroller, adaptive sampling controller, fall detection algorithm, BLE communication module, and smartphone application.

**Complete System Architecture Diagram**

```text
       HUMAN BODY MOVEMENT
                |
                v
       THREE-AXIS ACCELEROMETER
             (X, Y, Z)
                |
                v
          DATA ACQUISITION
                |
                v
          SIGNAL PROCESSING
        (Magnitude Calculation)
                |
                v
        ACTIVITY RECOGNITION
                |
                v
     ADAPTIVE SAMPLING CONTROLLER
                |
       +--------+--------+
       |        |        |
       v        v        v
     6.25 Hz  12.5 Hz   25 Hz
     Sleeping Sitting   Walking
       |        |        |
       +--------+--------+
                |
          50 Hz / 100 Hz
                |
                v
          FALL DETECTION
             ALGORITHM
                |
                v
          FALL CONFIRMATION
                |
           +----+----+
           |         |
           v         v
        NO FALL    FALL DETECTED
           |         |
           v         v
      CONTINUE     BLE ALERT
      MONITORING       |
                       v
                  SMARTPHONE
                       |
                       v
                EMERGENCY CONTACT
```

**Explanation of System Architecture**

1. **Human Body Movement:** The wearable device monitors the movement of the user.
2. **Three-Axis Accelerometer:** Collects acceleration measurements along X, Y, and Z axes.
3. **Data Acquisition:** Transfers sensor readings to the microcontroller.
4. **Signal Processing:** Calculates acceleration magnitude and movement variations.
5. **Activity Recognition:** Identifies sleeping, sitting, walking, running, and suspicious movement.
6. **Adaptive Sampling Controller:** Dynamically changes the sensor sampling frequency.
7. **Fall Detection Algorithm:** Analyses movement patterns and identifies possible falls.
8. **Fall Confirmation:** Checks impact and post-impact inactivity to reduce false alarms.
9. **BLE Communication:** Sends an emergency notification to a connected smartphone.
10. **Smartphone Application:** Displays the fall alert and forwards the notification to an emergency contact.

### 12.2 Hardware Architecture

The hardware architecture describes how the electronic components are connected to build the wearable device.

**Hardware Block Diagram**

```text
       +---------------------------+
       |       POWER SUPPLY        |
       |   Rechargeable Battery    |
       +-------------+-------------+
                     |
                     v
       +---------------------------+
       |      MICROCONTROLLER      |
       |                           |
       |  Adaptive Sampling        |
       |  Activity Recognition     |
       |  Fall Detection           |
       +------+--------------+-----+
              |              |
              v              v
    +----------------+  +----------------+
    | THREE-AXIS     |  | BLE MODULE     |
    | ACCELEROMETER  |  | Wireless       |
    |                |  | Communication |
    +----------------+  +-------+--------+
                                |
                                v
                       +----------------+
                       |  SMARTPHONE    |
                       | Emergency App  |
                       +----------------+
```

**Hardware Components and Functions**

| Component | Function |
|---|---|
| Three-axis accelerometer | Measures body movement |
| Microcontroller | Processes sensor readings |
| Rechargeable battery | Supplies electrical power |
| BLE module | Sends wireless emergency alerts |
| Smartphone | Displays emergency notifications |

### 12.3 Software Architecture

The software architecture describes the program modules executed by the microcontroller.

**Software Block Diagram**

```text
       +--------------------------+
       |     SYSTEM INITIALIZE    |
       +------------+-------------+
                    |
                    v
       +--------------------------+
       |  SENSOR DATA COLLECTION  |
       +------------+-------------+
                    |
                    v
       +--------------------------+
       |    SIGNAL PROCESSING     |
       +------------+-------------+
                    |
                    v
       +--------------------------+
       |   ACTIVITY RECOGNITION   |
       +------------+-------------+
                    |
                    v
       +--------------------------+
       | ADAPTIVE SAMPLING MODULE |
       +------------+-------------+
                    |
                    v
       +--------------------------+
       |    FALL DETECTION        |
       +------------+-------------+
                    |
                    v
       +--------------------------+
       |    FALL CONFIRMATION     |
       +------------+-------------+
                    |
                    v
       +--------------------------+
       |      BLE ALERT           |
       +------------+-------------+
                    |
                    v
       +--------------------------+
       |    SMARTPHONE APP        |
       +--------------------------+
```

### 12.4 Hardware Requirements

| Hardware | Purpose |
|---|---|
| MPU6050 or LIS3DH accelerometer | Three-axis acceleration measurement |
| ESP32 microcontroller | Sensor processing and BLE communication |
| Rechargeable Li-ion battery | Power supply |
| Smartphone | Receives emergency alerts |
| Connecting wires / PCB | Hardware connections |

**Note:** MPU6050 and LIS3DH are possible sensor choices. Their power consumption, supported data rates, and low-power features must be checked before final selection.

### 12.5 Software Requirements

1. Arduino IDE or ESP-IDF for microcontroller programming.
2. Embedded C/C++ for sensor processing.
3. Python for offline data analysis and algorithm testing.
4. Bluetooth Low Energy for wireless communication.
5. Smartphone application for receiving emergency notifications.

### 12.6 Mathematical Formulas

**1. Acceleration Magnitude**

\[
A(t)=\sqrt{a_x^2+a_y^2+a_z^2}
\]

It calculates the total acceleration magnitude from three axes.

**2. Mean Acceleration**

\[
\bar A=\frac{1}{N}\sum_{i=1}^{N}A_i
\]

It calculates the average acceleration over a selected window.

**3. Standard Deviation**

\[
\sigma_A=\sqrt{\frac{1}{N}\sum_{i=1}^{N}(A_i-\bar A)^2}
\]

It measures the variation in acceleration and helps identify movement intensity.

**4. Sampling Interval**

\[
T_s=\frac{1}{f_s}
\]

Where:

- \(T_s\) = Sampling interval.
- \(f_s\) = Sampling frequency.

For example, at 100 Hz:

\[
T_s=\frac{1}{100}=0.01\text{ seconds}
\]

### 12.7 Adaptive Sampling Algorithm

**Step-by-Step Algorithm**

1. Start the wearable device.
2. Initialize the accelerometer and microcontroller.
3. Set the initial sampling frequency.
4. Collect acceleration data.
5. Calculate acceleration magnitude.
6. Analyse the acceleration values over a time window.
7. Identify the user's physical activity.
8. Select the appropriate sampling frequency.
9. If suspicious movement is identified, switch to 100 Hz.
10. Analyse impact and post-impact inactivity.
11. Confirm whether a fall has occurred.
12. If a fall is confirmed, send a BLE alert.
13. If no fall is confirmed, continue monitoring.
14. Repeat the process continuously.

**Pseudocode**

```text
START

Initialize accelerometer
Initialize microcontroller
Initialize BLE

Set sampling rate = 12.5 Hz

WHILE device is ON:

    Read X, Y, Z acceleration

    Calculate acceleration magnitude

    Analyze movement intensity

    Identify user activity

    IF activity == Sleeping:
        Set sampling rate = 6.25 Hz

    ELSE IF activity == Sitting:
        Set sampling rate = 12.5 Hz

    ELSE IF activity == Walking:
        Set sampling rate = 25 Hz

    ELSE IF activity == Running:
        Set sampling rate = 50 Hz

    ELSE IF activity == Suspicious:
        Set sampling rate = 100 Hz

        Analyze impact and inactivity

        IF fall is confirmed:
            Send BLE emergency alert

        ELSE:
            Continue monitoring

END WHILE

STOP
```

**Implementation Note:** In an actual embedded system, the accelerometer's hardware data-rate configuration, FIFO, and interrupt features should be used where available. A low-power wake-up mechanism and buffered data can help avoid missing short-duration events when the normal sampling rate is low.

### 12.8 Fall Detection and Confirmation

The fall detection module analyses acceleration patterns to identify a possible fall.

**Fall Detection Process**

1. Monitor acceleration magnitude.
2. Identify unusual acceleration changes.
3. Detect a possible impact.
4. Analyse movement after the impact.
5. Check for a period of inactivity.
6. Confirm the fall using combined conditions.
7. Send an emergency notification through BLE.

**False Alarm Reduction**

- Use multiple sensor conditions instead of a single threshold.
- Check post-impact inactivity.
- Include a short user cancellation period.
- Use activity recognition to distinguish normal movements.
- Test the algorithm with different users and activities.

### 12.9 Complete Software Flowchart

```text
              START
                |
                v
         Initialize System
                |
                v
       Initialize Accelerometer
                |
                v
       Collect X, Y, Z Data
                |
                v
    Calculate Acceleration Magnitude
                |
                v
       Recognize Human Activity
                |
                v
      Select Sampling Frequency
                |
                v
       Analyze Fall Indicators
                |
                v
          Is Fall Suspected?
             /       \
           NO         YES
           |           |
           v           v
      Continue     Increase Sampling
      Monitoring      to 100 Hz
                         |
                         v
                  Confirm the Fall
                         |
                         v
                  Is Fall Confirmed?
                     /       \
                   NO         YES
                   |           |
                   v           v
              Resume       Send BLE Alert
              Monitoring       |
                               v
                          Smartphone
                               |
                               v
                      Continue Monitoring
```

**Note:** The system should return to the monitoring loop after processing an event rather than permanently stopping after a single fall decision.

### 12.10 Python or Embedded C Implementation Approach

The proposed system can be implemented using Embedded C/C++ on an ESP32 microcontroller.

**Implementation Modules:**

1. Sensor initialization module.
2. Acceleration data collection module.
3. Signal processing module.
4. Human activity recognition module.
5. Adaptive sampling controller.
6. Fall detection module.
7. BLE communication module.

Python can be used to analyse recorded accelerometer data, test activity classification, calculate accuracy, and compare sampling strategies before deploying the algorithm on hardware.

## 13. ENGINEERING VALIDATION

The proposed engineering solution must be validated before actual deployment.

### 13.1 Proposed Test Cases

| Test Case | Input Condition | Expected Output |
|---|---|---|
| TC01 | Sleeping | Select 6.25 Hz |
| TC02 | Sitting / Standing | Select 12.5 Hz |
| TC03 | Walking | Select 25 Hz |
| TC04 | Running | Select 50 Hz |
| TC05 | Suspicious Movement | Select 100 Hz and analyse movement |
| TC06 | No fall confirmed | Continue monitoring |
| TC07 | Fall confirmed | Generate BLE alert |
| TC08 | Normal activity resumes | Adjust sampling frequency |

### 13.2 Performance Evaluation

1. **Power Consumption:** Measure the energy consumed by the sensor and microcontroller.
2. **Battery Life:** Compare fixed-rate sampling with adaptive sampling.
3. **Detection Accuracy:** Evaluate correct fall detection.
4. **False Alarm Rate:** Measure incorrect fall alerts during normal activities.
5. **Response Time:** Measure the time taken to generate an emergency notification.
6. **Sampling Reliability:** Verify whether the sensor correctly changes its sampling frequency.

### 13.3 Validation Methods

- Test the system using different human activities.
- Record accelerometer readings for each activity.
- Compare fixed-frequency and adaptive-frequency operation.
- Measure current consumption under both operating conditions.
- Test BLE notifications using a connected smartphone.
- Repeat the tests to check consistency.

### 13.4 Performance Metrics

**1. Detection Accuracy**

\[
Accuracy=\frac{TP+TN}{TP+TN+FP+FN}\times100
\]

Where:

- TP = True Positive.
- TN = True Negative.
- FP = False Positive.
- FN = False Negative.

**2. Power Consumption**

\[
P=V\times I
\]

Where:

- P = Power in watts.
- V = Supply voltage.
- I = Current consumption.

**3. Energy Consumption**

\[
E=P\times t
\]

Where:

- E = Energy consumed.
- P = Power.
- t = Operating time.

**4. Power Saving Percentage**

\[
Saving(\%)=\frac{P_{fixed}-P_{adaptive}}{P_{fixed}}\times100
\]

Where:

- \(P_{fixed}\) = Average power consumption using fixed-rate sampling.
- \(P_{adaptive}\) = Average power consumption using adaptive sampling.

### 13.5 Experimental Validation Table

| Parameter | Fixed Sampling | Adaptive Sampling |
|---|---|---|
| Sampling frequency | Constant | Changes according to activity |
| Sensor operation | Continuous at selected rate | Activity-dependent |
| Data collection | Constant-rate collection | Variable-rate collection |
| Power consumption | To be measured | To be measured |
| Battery life | To be measured | To be measured |
| Fall detection accuracy | To be measured | To be measured |
| False alarm rate | To be measured | To be measured |

**Note:** The above are proposed engineering validation procedures. Actual performance values should be recorded only after hardware testing. The expected power-saving benefit must not be treated as a proven result until measurements are completed.

## 14. EXPECTED ADVANTAGES AND LIMITATIONS

### 14.1 Advantages

1. Reduces unnecessary sensor sampling.
2. Potentially improves battery life.
3. Supports continuous movement monitoring.
4. Provides activity-based sampling control.
5. Enables emergency notification through BLE.
6. Uses a lightweight algorithm suitable for wearable devices.
7. Reduces unnecessary data processing during low-activity periods.

### 14.2 Limitations

1. Low sampling frequencies may miss short-duration movements.
2. Incorrect activity classification may affect sampling selection.
3. False fall detection may occur during sudden movements.
4. BLE communication requires a connected smartphone or compatible receiver.
5. Actual power savings depend on sensor, microcontroller, and communication power consumption.
6. Sampling frequencies require experimental validation.

## 15. OBSERVATIONS

1. Naïve Prompting produces general information.
2. Basic Prompting provides a focused technical solution.
3. Role-Based Prompting improves the technical perspective.
4. Contextual Prompting provides detailed and problem-specific information.
5. Output-Structured Prompting improves the organization of the generated response.
6. Providing more context helps ChatGPT understand the engineering problem.
7. Specifying the expected output makes the response easier to evaluate and implement.
8. Improved prompts generally produce more relevant and detailed responses.
9. Simple prompts can be equally useful for basic questions and initial brainstorming.
10. AI-generated solutions require engineering validation before real-world use.

## 16. CONCLUSION

This experiment demonstrates how different prompting techniques influence the quality of AI-generated engineering solutions.

The same wearable fall detection problem was given to ChatGPT using five prompt styles: Naïve, Basic, Role-Based, Contextual, and Output-Structured Prompting.

The responses were evaluated based on relevance, accuracy, completeness, clarity, feasibility, quality, depth, and usefulness.

Contextual and Output-Structured Prompting achieved the highest qualitative scores of 28/30. Contextual Prompting provided a detailed understanding of the engineering problem, while Output-Structured Prompting generated a well-organized solution.

The proposed Activity-Aware Adaptive Sampling mechanism provides an engineering approach to adjusting accelerometer sampling frequency according to human activity.

Therefore, combining contextual information with a clearly defined output structure is an effective approach for obtaining useful AI-generated solutions for engineering problems.

## 17. RESULT

The experiment was successfully completed using ChatGPT with different prompting techniques for the Energy-Efficient Wearable Fall Detection System.

The generated responses were compared and evaluated. Contextual Prompting and Output-Structured Prompting achieved the highest qualitative evaluation scores of **28/30**.

Hence, the experiment demonstrates that well-structured prompts with sufficient problem context improve the relevance, completeness, clarity, quality, and usefulness of AI-generated engineering solutions.
