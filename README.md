# Bright Tree — Learning Resource Recommender

Bright Tree is a desktop learning-support application that I started in grade 11. It asks students about their grade level, learning habits, goals, and subject needs, then recommends suitable study methods and online resources.

This repository preserves the original prototype as evidence of my early product-building journey. The code is intentionally presented close to the version used for the school science and engineering competition.

## Project facts

- Built independently with Python and Pygame.
- **8,394 lines** in the original application source.
- Covers **11 school subjects**.
- Curates **135 learning resources**.
- Packaged into two Windows executable versions during development.
- Received an **Encouragement Award** at a school-level science and engineering competition.

## Why it is rule-based

The first concept was to use student data with Linear Regression. At that stage, I did not yet have enough machine-learning experience to build and validate the model responsibly, so I replaced it with explicit decision rules. The application still delivered the intended user flow: collect inputs and return relevant study content.

That decision became an important lesson: a simpler, understandable method that works is often better than an unvalidated model.

## Features

- Student grade selection for grades 10–12.
- Questions about study habits and learning preferences.
- Subject-specific resource recommendations.
- Learning-method suggestions such as Pomodoro, mind maps, visualization, and note-taking.
- Direct links to external learning websites.
- Local Pygame desktop interface.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python src/bright_tree.py
```

Run the command from the repository root so Pygame can resolve the image files used by the original code.

## Repository structure

```text
.
├── src/
│   └── bright_tree.py
├── *.jpg / *.png
│   └── original interface images
├── requirements.txt
└── README.md
```

## Limitations

- Decision rules were not learned from a labeled dataset.
- External learning links may change over time.
- The original source is monolithic and predates my current coding practices.
- The interface was designed for a fixed desktop resolution.

## Planned modernization

- Separate data, recommendation logic, and interface layers.
- Store resources in a structured dataset instead of hard-coded branches.
- Collect consented feedback and define a measurable recommendation objective.
- Compare a rules baseline with appropriate classification or ranking methods.
- Add automated tests and cross-platform packaging.

## Author

**Phung Gia Khanh**  
Independent developer and project author.
