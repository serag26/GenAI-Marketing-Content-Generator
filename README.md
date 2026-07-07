# 🚀 AI Marketing Content Generator using Gemini

## Overview

The AI Marketing Content Generator is a Generative AI application that automatically creates engaging marketing content using Google's Gemini API.

Users provide product information, choose a target platform and tone, and the application generates customized marketing copy using prompt engineering and configurable inference parameters.

Unlike a basic text generator, this project also evaluates the generated content, produces marketing hashtags, measures readability, and generates multiple content variations.

---

## Features

- Dynamic Prompt Engineering
- Platform-Specific Marketing Content
- Multiple Writing Tones
- AI-Powered Marketing Copy Generation
- Automatic Call-To-Action (CTA)
- AI-Generated Marketing Hashtags
- AI Content Evaluation (Brand Consistency, Tone, Creativity & Persuasiveness)
- Readability Score Analysis
- Creativity Level Indicator
- Multiple Marketing Copy Variations
- Export Generated Content to Text File

---

## Technologies Used

- Python
- Google Gemini API
- Google Colab
- Prompt Engineering
- Large Language Models (LLMs)
- TextStat
- Pandas

---

## Project Workflow

```
User Input
      │
      ▼
Dynamic Prompt Builder
      │
      ▼
Gemini 2.5 Flash
      │
      ▼
Marketing Copy Generation
      │
      ├── AI Generated Hashtags
      ├── AI Content Evaluation
      ├── Readability Analysis
      ├── Creativity Indicator
      ├── Multiple Content Variations
      └── Export to Text File
```

---

## Input Parameters

- Product Name
- Product Description
- Platform
  - Instagram
  - LinkedIn
  - Email
- Tone
  - Professional
  - Friendly
  - Funny
- Creativity Level (Temperature)

---

## AI Concepts Demonstrated

- Prompt Engineering
- Dynamic Prompt Templates
- Variable Injection
- Large Language Models (LLMs)
- Text Generation
- Inference
- Temperature Tuning
- Top-P Sampling
- Tone Transformation
- AI-as-a-Judge Evaluation

---

## Sample Features

### Marketing Copy

Generates platform-specific promotional content based on the selected tone.

### AI Evaluation

The generated content is automatically scored for:

- Brand Consistency
- Tone Consistency
- Persuasiveness
- Creativity

### Readability Analysis

Calculates the Flesch Reading Ease score using the TextStat library.

### Multiple Variations

Creates Professional, Friendly, and Highly Creative versions of the same marketing copy.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/GenAI-Marketing-Content-Generator.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook using Google Colab or Jupyter Notebook.

---

## Future Improvements

- Streamlit Web Interface
- PDF Export
- Image Generation Support
- Brand Voice Profiles
- Multilingual Content Generation
- Social Media Scheduling

---

## Author

Sera Gunjikar
