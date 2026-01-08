# Matching Quiz Generator with Structured Output

An AI-powered matching quiz generator that uses OpenAI's GPT-4o-mini model with structured JSON output to create educational matching quizzes from any content.

## Overview

This tool helps educators and curriculum designers automatically generate interactive matching quizzes from educational content. It leverages OpenAI's structured output feature to ensure consistent, well-formatted quiz data that can be easily integrated into learning management systems or educational applications.

## Features

- **Structured JSON Output**: Uses OpenAI's JSON schema validation to guarantee consistent quiz format
- **Customizable Content**: Generate quizzes from any educational material
- **Iterative Refinement**: Modify and expand existing quizzes with additional pairs
- **Educational Feedback**: Includes both correct and incorrect feedback for each matching pair
- **Distractor Items**: Supports unused items to increase quiz difficulty

## Quiz Structure

Each generated quiz includes:

| Field | Description |
|-------|-------------|
| `prompt` | Main question or instruction for the quiz |
| `short_column_label` | Label for the items to be matched (left column) |
| `complex_column_label` | Label for the descriptions/definitions (right column) |
| `matching_pairs` | Array of 3-5 item pairs with incorrect feedback |
| `unused_short_items` | 1-3 distractor items that don't match anything |
| `correct_feedback` | Encouraging message when all matches are correct |


## Example Output

```json
{
    "prompt": "Match the AI/ML term with its definition",
    "short_column_label": "Term",
    "complex_column_label": "Definition",
    "matching_pairs": [
        {
            "short_item": "Perceptron",
            "complex_item": "An early type of neural network component that can decide whether an input belongs to a specific class",
            "incorrect_feedback": "Check this pair again. This is one of the earliest neural network components from the 1950s."
        },
        {
            "short_item": "Deep Learning",
            "complex_item": "A subset of machine learning using multilayered neural networks trained on vast amounts of data",
            "incorrect_feedback": "Try again. This term refers to the use of multiple neural network layers."
        }
    ],
    "unused_short_items": ["CNN", "RNN", "LSTM"],
    "correct_feedback": "Excellent work! You've correctly matched all the AI and machine learning terms!"
}
```

