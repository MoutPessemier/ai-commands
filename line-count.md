---
description: Analyze project size with detailed line counts
---

Count all relevant lines in the project, categorizing by file type. Include code files, config files, test files, etc.

Exclude:

- node_modules and dependencies
- Build outputs (dist, build, .next, .expo)
- Generated files
- Binary files
- Default framework scaffolding

## Output Structure

### Project Size Summary

**Total Lines of Code:** [Number]
**Total Files Analyzed:** [Number]

### Breakdown by Language/Type

#### TypeScript/JavaScript

- **Source Files (.ts, .tsx, .js, .jsx):** [Number] lines across [Number] files
- **Test Files (.test.ts, .spec.ts, etc.):** [Number] lines across [Number] files
- **Type Definitions (.d.ts):** [Number] lines across [Number] files

#### Configuration

- **Package Config (package.json, tsconfig.json, etc.):** [Number] lines across [Number] files
- **Build Config (webpack, vite, etc.):** [Number] lines across [Number] files
- **Environment Config (.env.example, config files):** [Number] lines across [Number] files

#### Styling

- **CSS/SCSS/LESS:** [Number] lines across [Number] files
- **Styled Components (if in separate files):** [Number] lines across [Number] files

#### Documentation

- **Markdown Files (.md):** [Number] lines across [Number] files
- **Other Docs:** [Number] lines across [Number] files

### Code Distribution

**Production Code:** [Number] lines ([Percentage]%)
**Test Code:** [Number] lines ([Percentage]%)
**Configuration:** [Number] lines ([Percentage]%)
**Documentation:** [Number] lines ([Percentage]%)

**Test Coverage Ratio:** [Test lines / Production lines = X:1]

### Insights

- [Observation about code size]
- [Comment on test coverage based on lines]
- [Any files that seem unusually large]
- [Overall project health from size perspective]
