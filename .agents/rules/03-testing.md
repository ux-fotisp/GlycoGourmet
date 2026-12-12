---
trigger: glob
globs: "tests/**/*.ts, tests/**/*.js"
description: Vitest and Playwright conventions for this project.
---
# Testing
- Metabolic engine (Vitest): assert floating-point GL/macro math with absolute-difference tolerance, e.g. expect(Math.abs(actual - expected)).toBeLessThanOrEqual(1). Do not use toBeCloseTo or strict equality.
- Playwright: use text- or role-based locators, e.g. page.locator('text=Draft Audit Queue') or .locator('visible=true'). Never use brittle DOM paths.
