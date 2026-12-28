# Group-DNA
GroupDNA — Your WhatsApp Group Chat, Decoded

Project: GroupDNA (Week 1 Minor Project)
Developed by: Shubhashree M B 
Batch: October
Organization: The Unlox Academy

Project Overview

GroupDNA is a Python-based WhatsApp group chat analytics project. It analyzes exported WhatsApp group conversations and generates meaningful insights about group activity, participant behaviour, word usage, response patterns, silent streaks, and personality archetypes.

The main objective is to transform ordinary group chat messages into useful analytical insights.

Features

1. WhatsApp Chat Parser

- Parses timestamps, dates, and sender names.
- Handles multi-line messages.
- Identifies system messages, deleted messages, and media messages.
- Processes normal text messages for analysis.

2. Group Overview

- Displays the total number of messages.
- Identifies the number of participants.
- Calculates individual participant message counts.
- Calculates each participant's percentage contribution.

3. Most Active Day and Hour

- Identifies the busiest day in the group.
- Finds the hour with the highest messaging activity.
- Provides insights into group activity patterns.

4. Activity Heatmap

- Creates a 6 × 24 activity matrix using NumPy.
- Displays participant activity across different hours.
- Identifies night-time activity patterns.

5. Top Words Analysis

- Identifies the most frequently used words.
- Converts messages into lowercase.
- Removes punctuation and unnecessary words.
- Filters common English and Hindi function words.

6. Response Speed and Silent Streaks

- Calculates average response gaps between different senders.
- Measures the average time participants take to join conversations.
- Identifies each participant's longest consecutive silent streak in days.

7. Personality Archetype Detection

Analyzes participant messaging patterns and assigns personality archetypes using rule-based scoring.

The archetypes include:

- The Spammer
- The Group Mom
- The Night Owl
- The Storyteller
- The Drama Queen
- The Ghost
- The Comedian
- The Question Master
- The Early Bird
- The Lurker

Each participant receives one archetype based on the calculated scores.

8. Final Report

Generates a consolidated report containing:

- Group statistics
- Participant activity
- Most active day and hour
- Activity heatmap
- Top words
- Response-time analysis
- Silent streak analysis
- Personality archetype assignments

Technologies Used

- Python 3
- NumPy
- Jupyter Notebook
- Google Colab

Project Structure

GroupDNA/
│
├── GroupDNA_Shubhashree.ipynb
├── hostel_bois.txt
└── README.md

Files Description:

- "GroupDNA_Shubhashree.ipynb" – Contains the complete Python implementation and analysis.
- "hostel_bois.txt" – WhatsApp group chat export used as the input dataset.
- "README.md" – Project documentation.

Installation and Requirements

Requirements:

- Python 3
- NumPy
- Jupyter Notebook or Google Colab

Install NumPy using:

pip install numpy

How to Run the Project

Using Google Colab

1. Open Google Colab.
2. Upload "GroupDNA_Shubhashree.ipynb".
3. Upload the WhatsApp chat file "hostel_bois.txt".
4. Execute the notebook cells sequentially.
5. View the generated analysis and final report.

Using Jupyter Notebook

1. Install Python and Jupyter Notebook.
2. Place the notebook and dataset in the same folder.
3. Install NumPy.
4. Open the notebook.
5. Run all cells sequentially.

Input Dataset

The project uses a WhatsApp group chat exported as a ".txt" file.

Dataset filename:

"hostel_bois.txt"

The dataset contains timestamps, participant names, and messages that are processed to generate analytical insights.

Note: Chat data may contain private conversations and personal information. Obtain permission before sharing it publicly.

Output

The project generates a detailed WhatsApp group analytics report containing:

- Total messages and participants
- Individual participation statistics
- Most active day and hour
- Participant activity heatmap
- Frequently used words
- Average response gaps
- Longest silent streaks
- Personality archetype detection

Project Objective

The objective of GroupDNA is to explore how Python programming and data analysis can be used to understand communication patterns in WhatsApp groups.

It provides an interesting way to analyze group participation, identify activity trends, and understand different messaging behaviours.

Author

Shubhashree M B 
October Batch
The Unlox Academy

---

GroupDNA – Turning Group Chat Messages into Meaningful Insights.
