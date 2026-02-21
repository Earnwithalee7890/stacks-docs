# Stacks Documentation Style Guide

This guide outlines the standards and best practices for writing and formatting documentation for the Stacks ecosystem. Following these guidelines ensures consistency, clarity, and a professional tone across all pages.

## Tone and Voice

- **Clarity First**: Use simple, direct language. Avoid unnecessary jargon.
- **Action-Oriented**: Focus on what the developer can *do*. Use active verbs (e.g., "Deploy the contract" instead of "The contract can be deployed").
- **Professional yet Accessible**: Maintain a professional tone while being welcoming to developers of all backgrounds.
- **Inclusive**: Avoid gender-specific pronouns and use inclusive terminology.

## Formatting Standards

### Headings
- Use sentence case for headings (e.g., "Install the CLI" not "Install The CLI").
- Follow a logical hierarchy: `# H1` for page titles, `## H2` for major sections, `### H3` for subsections.
- Never skip heading levels.

### Code Blocks
- Always specify the language for syntax highlighting.
- Use inline backticks for single commands or variables: `npm install`.
- For multi-line examples, use fenced code blocks:
  ```bash
  $ npm install @stacks/cli
  $ stx init
  ```

### Links
- Use descriptive link text instead of "click here" or raw URLs.
- Prefer relative links for internal documentation to maintain portability.
- Use [GitHub Flavored Markdown](https://github.github.com/gfm/) for link formatting.

## Document Structure

1. **Title**: A clear, concise H1 at the top of the file.
2. **Introduction**: A brief overview of what the page covers.
3. **Prerequisites**: (If applicable) List any required tools or knowledge.
4. **Body Content**: Organized with logical H2 and H3 sections.
5. **Next Steps**: Provide links to related documentation or advanced topics.

## Best Practices

- **Keep it Updated**: Verify all steps and commands before submitting.
- **Use Visuals**: Include diagrams or screenshots for complex concepts.
- **Cross-Reference**: Link to related pages within the docs to help users navigate.
- **Check Your Links**: Use the automated link-checking tools provided in the repository.
