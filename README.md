# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

### DATE: 24-11-2026

### REGISTER NUMBER : 212224060156

## Aim:

To compare different prompting techniques and evaluate their effectiveness in solving a real-world engineering problem by using an IoT-based predictive maintenance scenario. The responses generated using naïve and improved prompts are compared based on relevance, accuracy, completeness, clarity, feasibility, and usefulness.

## AI Tools Required:

* ChatGPT
* Google Gemini

# EXPERIMENT OVERVIEW

In this experiment, an engineering problem related to **IoT-Based Predictive Maintenance in Smart Manufacturing** is selected. The same problem is given to AI systems using different prompting techniques. The generated responses are compared to understand how prompt clarity, context, role definition, examples, and output requirements influence the quality of AI-generated solutions.

## Project Title:

**IoT-Based Predictive Maintenance System for Smart Manufacturing**

## Problem Statement:

Manufacturing industries experience unexpected machine failures that result in production delays, increased maintenance costs, and reduced productivity. Traditional maintenance methods may depend on fixed schedules or manual inspection.

The proposed project uses IoT sensors and embedded controllers to continuously monitor machine parameters such as temperature, vibration, pressure, and energy consumption. The collected data can be analyzed to detect abnormal conditions and predict possible equipment failures before they occur.

The objective is to reduce unexpected downtime, improve machine availability, and increase manufacturing efficiency.

## Selected Engineering Scenario:

A manufacturing plant wants to implement an IoT-based predictive maintenance system for critical machines.

The system should:

* Monitor machine parameters in real time.
* Detect abnormal machine conditions.
* Predict possible equipment failures.
* Generate maintenance alerts.
* Reduce unexpected downtime.
* Improve machine availability.
* Support remote monitoring.

---

# EXPERIMENT PROCEDURE

## Step 1 – Select the Engineering Problem

The selected engineering problem is:

**"How can an IoT-based predictive maintenance system be designed to detect machine abnormalities and reduce unexpected downtime in a manufacturing plant?"**

---

## Step 2 – Write the Base Prompt

### Technique 1 – Naïve / Straightforward Prompt

**AI Tool: ChatGPT**

**Prompt:**

```text
How can IoT be used for predictive maintenance in a manufacturing plant?
```

### Actual Output – ChatGPT:

```text
IoT can be used for predictive maintenance in a manufacturing plant by connecting sensors to machines to collect real-time data such as temperature, vibration, pressure, and energy consumption.

The collected data can be analyzed to identify abnormal machine behavior and predict possible failures. When unusual conditions are detected, the system can generate alerts for maintenance teams.

This allows maintenance to be performed before a machine fails, reducing unexpected downtime, improving equipment reliability, and increasing production efficiency.
```

---

## Step 3 – Apply Different Prompting Techniques

### Technique 2 – Role-Based / Persona Prompting

**AI Tool: ChatGPT**

**Prompt:**

```text
You are an Industrial IoT Engineer. Design a practical predictive maintenance solution for a manufacturing plant using IoT sensors and embedded controllers. Explain the sensors required, data collection process, communication method, data analysis, failure prediction, maintenance alerts, and expected benefits. Present the solution using clear headings.
```

### Actual Output – ChatGPT:

```text
### IoT-Based Predictive Maintenance Solution

1. Sensors Required:
Temperature sensors, vibration sensors, pressure sensors, current sensors, and energy monitoring sensors can be installed on critical machines.

2. Data Collection:
The sensors continuously collect machine-condition data and send it to an embedded controller or IoT gateway.

3. Communication:
The gateway can transmit the collected data to an edge or cloud platform using suitable industrial communication protocols.

4. Data Analysis:
Real-time and historical sensor data can be analyzed to identify abnormal patterns in machine operation.

5. Failure Prediction:
Predictive analytics can identify patterns associated with possible machine failures and generate early warnings.

6. Maintenance Alerts:
When abnormal conditions are detected, the system can send alerts to maintenance personnel through a dashboard or notification system.

7. Expected Benefits:
The system can reduce unexpected downtime, improve equipment reliability, support remote monitoring, reduce maintenance costs, and improve production efficiency.
```

---

### Technique 3 – Structured Prompting

**AI Tool: ChatGPT**

**Prompt:**

```text
Solve the following engineering problem:

Problem: A manufacturing plant experiences frequent unexpected machine failures.

Design an IoT-based predictive maintenance solution.

Your answer must contain:
1. Problem analysis
2. Required IoT sensors
3. Data collection method
4. Communication architecture
5. Data processing
6. Failure prediction
7. Alert mechanism
8. Expected benefits
9. Possible challenges

Use a numbered structure and provide practical engineering recommendations.
```

### Actual Output – ChatGPT:

```text
1. Problem Analysis:
Unexpected machine failures cause production interruptions, increased maintenance costs, and reduced productivity.

2. Required IoT Sensors:
Temperature, vibration, pressure, current, and energy sensors can be used to monitor machine conditions.

3. Data Collection:
Sensors continuously collect machine parameters and transmit them to an embedded controller or IoT gateway.

4. Communication Architecture:
The IoT gateway can transmit sensor information to an edge or cloud platform through an appropriate communication network.

5. Data Processing:
Collected data can be filtered, stored, and analyzed to identify abnormal operating conditions.

6. Failure Prediction:
Predictive analytics can identify patterns indicating possible equipment failure and provide early warnings.

7. Alert Mechanism:
Maintenance alerts can be displayed on a monitoring dashboard and sent to responsible personnel when critical conditions are detected.

8. Expected Benefits:
The system can reduce unexpected downtime, improve machine availability, reduce maintenance costs, and increase production efficiency.

9. Possible Challenges:
Challenges include sensor installation, network reliability, data security, system integration, initial implementation cost, and maintaining accurate prediction models.
```

---

### Technique 4 – Few-shot Prompting

**AI Tool: ChatGPT**

**Prompt:**

```text
Use the following examples to identify suitable IoT sensors and their purposes.

Example 1:
Machine Parameter: Temperature
Sensor: Temperature Sensor
Purpose: Detect overheating.

Example 2:
Machine Parameter: Vibration
Sensor: Vibration Sensor
Purpose: Detect abnormal mechanical movement.

Example 3:
Machine Parameter: Electricity Consumption
Sensor: Energy Sensor
Purpose: Monitor energy usage.

Now design a sensor list for a predictive maintenance system in a manufacturing plant. Include the machine parameter, sensor, and purpose.
```

### Actual Output – ChatGPT:

| Machine Parameter  | Sensor             | Purpose                                     |
| ------------------ | ------------------ | ------------------------------------------- |
| Temperature        | Temperature Sensor | Detect overheating and abnormal temperature |
| Vibration          | Vibration Sensor   | Detect abnormal mechanical movement         |
| Pressure           | Pressure Sensor    | Detect unusual pressure conditions          |
| Current            | Current Sensor     | Identify abnormal electrical load           |
| Energy Consumption | Energy Sensor      | Monitor and optimize energy usage           |

---

### Technique 5 – Step-by-Step Problem-Solving Prompt

**AI Tool: ChatGPT**

**Prompt:**

```text
A manufacturing machine frequently fails without warning. Develop an IoT-based predictive maintenance solution.

Work through the engineering problem systematically by identifying:
- The problem
- Machine parameters to monitor
- Sensors required
- Data collection
- Data analysis
- Failure prediction
- Maintenance action
- Expected result

Give a concise engineering solution.
```

### Actual Output – ChatGPT:

```text
1. Problem:
Frequent unexpected machine failures cause production downtime.

2. Parameters to Monitor:
Temperature, vibration, pressure, motor current, and energy consumption.

3. Sensors:
Install appropriate sensors to continuously measure these parameters.

4. Data Collection:
Connect sensors to an embedded controller and IoT gateway.

5. Data Analysis:
Analyze real-time and historical data to identify abnormal machine behavior.

6. Failure Prediction:
Use predictive analytics to detect patterns associated with possible failures.

7. Maintenance Action:
Generate an alert when the system predicts a potential failure and schedule maintenance.

8. Expected Result:
The solution should reduce unexpected downtime, improve machine reliability, and increase production efficiency.
```

---

# Comparison of Naïve and Improved Prompts

| Aspect                  | Naïve Prompt  | Improved Prompt                       |
| ----------------------- | ------------- | ------------------------------------- |
| Context                 | Very limited  | Provides complete engineering context |
| Role                    | Not specified | Defines an Industrial IoT Engineer    |
| Requirements            | Not specified | Clearly lists required components     |
| Output Format           | Not specified | Numbered structure / table            |
| Technical Depth         | Basic         | Detailed                              |
| Practical Usefulness    | Moderate      | High                                  |
| Engineering Feasibility | General       | More practical                        |
| Completeness            | Low–Moderate  | High                                  |

---

# AI Tool Comparison

The prompts can also be tested using **ChatGPT and Google Gemini**.

| Prompt Technique    | ChatGPT                       | Google Gemini                 | Observation                                |
| ------------------- | ----------------------------- | ----------------------------- | ------------------------------------------ |
| Naïve Prompt        | General explanation           | General explanation           | Both provide basic information             |
| Persona Prompt      | Detailed engineering solution | Detailed engineering solution | Role improves technical context            |
| Structured Prompt   | Well-organized response       | Well-organized response       | Explicit requirements improve completeness |
| Few-shot Prompt     | Structured sensor table       | Structured sensor table       | Examples guide the output                  |
| Step-by-Step Prompt | Logical engineering workflow  | Logical engineering workflow  | Clear sequence improves usability          |

**Note:** The Google Gemini column should be updated with the actual responses obtained when the experiment is performed in Gemini. The table above describes the expected comparison and should not be treated as a recorded Gemini output.

---

# Evaluation Criteria

The responses are evaluated based on the following criteria:

| Criteria     | Score Range |
| ------------ | ----------: |
| Relevance    |         1–5 |
| Accuracy     |         1–5 |
| Completeness |         1–5 |
| Clarity      |         1–5 |
| Feasibility  |         1–5 |
| Usefulness   |         1–5 |
| **Total**    |      **30** |

## Evaluation of ChatGPT Responses

| Prompt Technique    | Relevance | Accuracy | Completeness | Clarity | Feasibility | Usefulness |     Total |
| ------------------- | --------: | -------: | -----------: | ------: | ----------: | ---------: | --------: |
| Naïve Prompt        |         4 |        4 |            3 |       5 |           4 |          4 | **24/30** |
| Persona Prompt      |         5 |        5 |            5 |       5 |           5 |          5 | **30/30** |
| Structured Prompt   |         5 |        5 |            5 |       5 |           5 |          5 | **30/30** |
| Few-shot Prompt     |         5 |        5 |            4 |       5 |           5 |          5 | **29/30** |
| Step-by-Step Prompt |         5 |        5 |            5 |       5 |           5 |          5 | **30/30** |

---

# Analysis and Observations

1. The naïve prompt produced a relevant but relatively general response.
2. Adding a specific role using Persona Prompting produced a more professional engineering-oriented response.
3. Structured prompts produced more complete answers because the required sections were explicitly specified.
4. Few-shot prompting helped the AI understand the expected relationship between machine parameters, sensors, and their purposes.
5. Step-by-step prompting produced a clear sequence from problem identification to maintenance action.
6. Prompt clarity had a significant effect on the depth and usefulness of the generated solution.
7. Simple prompts can work well for general questions, but engineering problems benefit from additional context, constraints, and output requirements.

---

# Final Selected Prompting Technique

**Selected Technique: Structured Prompting with Persona Pattern**

This combination was selected because it provides both:

* A suitable engineering perspective.
* Clear requirements and output structure.
* Better completeness.
* More practical recommendations.
* Easier evaluation of the generated solution.

---

# Refined / Final Prompt

**AI Tool: ChatGPT**

```text
You are an experienced Industrial IoT Engineer designing a predictive maintenance system for a manufacturing plant.

Problem:
The plant experiences frequent unexpected machine failures, resulting in production downtime and increased maintenance costs.

Design a practical IoT-based predictive maintenance solution using sensors and embedded controllers.

Your solution must include:
1. Problem analysis
2. Required sensors and their purposes
3. Data collection architecture
4. Embedded controller and IoT gateway
5. Communication method
6. Edge/cloud data processing
7. Anomaly and failure detection
8. Maintenance alert mechanism
9. Real-time monitoring
10. Expected improvements
11. Implementation challenges
12. Engineering recommendations

Present the answer using clear headings and tables wherever appropriate. Keep the solution technically realistic and suitable for an automotive manufacturing environment.
```

### Final Expected Output – ChatGPT:

```text
### IoT-Based Predictive Maintenance Solution

The proposed system uses IoT sensors installed on critical manufacturing machines to continuously monitor machine health.

### Sensors

Temperature sensors detect overheating, vibration sensors identify abnormal mechanical movement, pressure sensors monitor pressure changes, and current/energy sensors identify abnormal electrical behavior and energy consumption.

### Data Collection

Sensor readings are collected by an embedded controller and transmitted to an IoT gateway. The gateway forwards the data to an edge or cloud platform.

### Data Processing

The system processes real-time and historical sensor data to identify abnormal operating conditions. Predictive analytics can be used to identify patterns associated with potential machine failures.

### Failure Detection and Alerts

When abnormal behavior or a high probability of failure is detected, the system generates an alert for the maintenance team. The maintenance team can inspect the machine and schedule preventive maintenance before a major failure occurs.

### Monitoring

A dashboard can display machine status, sensor readings, alerts, equipment health, and maintenance information in real time.

### Expected Benefits

The system can reduce unexpected downtime, improve machine availability, support remote monitoring, reduce maintenance costs, and improve production efficiency.

### Challenges

Important challenges include sensor reliability, network connectivity, data security, system integration, initial installation cost, and maintaining accurate predictive models.
```

---

# Engineering Validation

The proposed solution is technically feasible because IoT sensors can continuously monitor machine parameters and embedded controllers can collect sensor data. An IoT gateway can transfer the data to an edge or cloud platform for analysis.

The solution should be validated using real manufacturing machine data. Important validation metrics include:

* Machine downtime before and after implementation.
* Failure prediction accuracy.
* False alarm rate.
* Machine availability.
* Maintenance cost reduction.
* Energy consumption.
* Production efficiency.

The system should first be tested on selected critical machines before being deployed throughout the manufacturing plant.

---

# Conclusion

Different prompting techniques were successfully applied to the same engineering problem. The experiment demonstrated that naïve prompts can provide basic solutions, while improved prompts containing context, roles, examples, structure, and specific requirements can generate more relevant, complete, and practically useful engineering solutions.

# OUTPUT

The engineering problem was successfully analyzed using different prompting techniques. The generated responses were compared based on relevance, accuracy, completeness, clarity, feasibility, and usefulness.

# RESULT:

Thus, the different prompting techniques were successfully executed and compared for an IoT-based predictive maintenance engineering problem. The refined structured-persona prompt produced the most comprehensive and practically useful solution.
