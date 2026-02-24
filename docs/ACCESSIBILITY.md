# Accessibility Guide

This guide outlines our commitment to making Stacks documentation inclusive and accessible to all developers.

## Why Accessibility Matters
Accessibility ensures that everyone, including people with visual, motor, or cognitive impairments, can learn and build on Stacks effectively.

## Guidelines for Contributors

### 1. Semantic Structure
Use headings in a logical, nested order (`#`, `##`, `###`). Do not skip heading levels (e.g., jumping from `H1` to `H3`).

### 2. Alternative Text
All images, diagrams, and charts must include descriptive `alt` text. 
- **Good**: `alt="Diagram showing the flow of a Stacks transaction from user to miner"`
- **Bad**: `alt="image"` or `alt="diagram"`

### 3. Descriptive Links
Avoid vague link text like "click here" or "read more". Use text that describes the destination.
- **Good**: [Learn more about PoX consensus](./learn/pox.md)
- **Bad**: To learn more, [click here](./learn/pox.md)

### 4. Color and Contrast
- Do not rely on color alone to convey meaning (e.g., "the red line indicates an error").
- Use high-contrast colors for text and diagrams. 

### 5. Code Accessibility
- Use proper syntax highlighting for all code blocks.
- Provide text-based explanations for complex code logic.

## Resources
- [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [A11y Project Checklist](https://www.a11yproject.com/checklist/)
