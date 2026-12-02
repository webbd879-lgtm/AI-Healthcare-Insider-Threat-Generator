# AI Healthcare Insider Threat Generator

## Project Overview
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/webbd879-lgtm/AI-Healthcare-Insider-Threat-Generator/blob/main/Cybersecurity_AI_Scenario_Generator_ipynb_.ipynb)
This project explores the use of generative artificial intelligence to develop fictional healthcare insider threat scenarios. The project is based on the Rochester challenge, which focuses on generative AI, originality, and constraint satisfaction.

## Project Objective

The purpose of this project is to determine whether AI can assist with developing cybersecurity scenarios that meet specific requirements while demonstrating differences from existing examples.

## Technologies Used

- Python
- Google Colab
- FLAN-T5 Large
- all-MiniLM-L6-v2
- Transformers
- Sentence Transformers
- Scikit-learn
- Pandas

## Scenario Requirements

Each cybersecurity scenario contains three components:

- Incident description
- Explanation of how the incident was discovered
- Associated security risk

## Installation and Execution

1. Click the **Open in Colab** button located in the Project Overview section of this README.
2. Once the notebook opens in Google Colab, select **Runtime → Run all**.
3. Allow the required Python libraries and AI models to download.
4. Review the completed cybersecurity scenarios, constraint satisfaction scores, and novelty scores.

The notebook automatically installs the required Python libraries during the first step. No additional model training is required.

The notebook automatically installs the required Python libraries during the first step. No additional model training is required.

## Project Results

| Scenario | Constraint Satisfaction | Novelty Score |
|---|---:|---:|
| Hospital Employee | 100% | 30.57% |
| Hospital Nurse | 100% | 17.47% |
| Hospital Administrator | 100% | 30.33% |
| Average | 100% | 26.12% |

These results demonstrate that cybersecurity scenarios can meet established requirements while exhibiting different levels of novelty.

## Limitations

The project evaluated three fictional cybersecurity scenarios. AI generated the detection statements, while the incident descriptions and security risks were written manually. Constraint satisfaction was evaluated using keyword matching, and novelty was measured against three fictional reference examples rather than the AI model's complete training dataset.

The results reflect the original project execution. Results may vary depending on the software and model versions used.

## Academic Purpose

This project was developed as part of a doctoral-level course at Marymount University. All cybersecurity scenarios are fictional, and no confidential patient information was used.
