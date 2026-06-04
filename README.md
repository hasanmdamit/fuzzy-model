# Fuzzy Logic Controller Academic Demo

## Abstract

This repository contains an interactive academic demonstration of a fuzzy logic controller. The implementation visualizes a PD-type fuzzy control strategy using Mamdani inference and centroid defuzzification. The goal is to illustrate the fundamental operations of fuzzy rule evaluation, fuzzy aggregation, and defuzzification through a real-time browser-based interface.

## Repository Structure

- `fuzzy_logic_controller.html` — primary interactive demonstration page, containing all logic, visualization, and interaction code.
- `fuzzy_demo/index.html` — a duplicate view of the demo, ideal for separate deployment or classroom presentation.
- `README.md` — this academic overview and usage guide.
- `DEEP_TECH_DOC.md` — comprehensive technical documentation with theoretical foundations and implementation details.

## Purpose and Scope

This project is intended for academic review and demonstration purposes. It serves as an introductory example of a fuzzy controller that:

- accepts two continuous inputs,
- evaluates a rule base with 25 fuzzy inference rules,
- aggregates output fuzzy sets,
- computes a crisp control output using centroid defuzzification,
- visualizes the process with input/output membership graphs and a control surface.

## Core Concepts Demonstrated

- **Fuzzy linguistic variables**: error (`e`) and derivative of error (`ė`).
- **Triangular membership functions** for all fuzzy terms.
- **Mamdani fuzzy inference** with `min`-based rule firing.
- **Max aggregation** across output fuzzy sets.
- **Centroid defuzzification** for crisp output computation.
- **Interactive rule base editing** via a 5×5 rule table.

## System Overview

This system is a fuzzy PD controller. It uses linguistic rules to infer output behavior instead of explicit analytical equations. The architecture consists of:

- Input fuzzification,
- Rule evaluation,
- Output set aggregation,
- Defuzzification,
- Visualization and interaction.

## Running the Demo

1. Open `fuzzy_logic_controller.html` in a modern web browser.
2. Alternatively, open `fuzzy_demo/index.html`.
3. For best results, run the file from a local web server, such as VS Code Live Server or a simple Python HTTP server.

## Using the Demo

- Adjust the `Error e` slider to change the system error.
- Adjust the `Derivative ė` slider to change the rate of error change.
- Click or drag on the control surface to update both inputs simultaneously.
- Click any rule cell in the 5×5 rule table to cycle the output fuzzy term for that rule.
- Use the `Demo` button to animate the inputs continuously.

## Academic Notes

- The demo is intentionally not a machine learning model.
- It is a rule-based fuzzy control system.
- The control surface approximates a PD-like response through fuzzy interpolation.
- The output is computed over the continuous range `[-1, +1]`.

## Recommended Presentation Flow

1. Introduce fuzzy sets and membership functions.
2. Explain the meaning of `e` and `ė`.
3. Show the 5×5 rule table and describe how each cell corresponds to a linguistic rule.
4. Demonstrate how rule firing and aggregation produce the output membership shape.
5. Explain centroid defuzzification and point to the resulting `u` value.

## Further Reading

For detailed theory and implementation, see `DEEP_TECH_DOC.md`. That document contains the mathematical formulas, algorithmic flow, and architecture diagrams needed for academic evaluation.
