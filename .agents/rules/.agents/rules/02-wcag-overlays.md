---
trigger: glob
globs: "src/components/**/*.jsx, src/components/**/*.tsx, src/pages/**/*"
description: WCAG 2.1 AA rules for modals, drawers and overlays.
---
# Accessibility (strict)
Every new modal, drawer or overlay MUST:
- close on Escape;
- use role="dialog" and aria-modal="true".
Applies to ClientOnboardingWizard, ClientCalibrationDrawer, Smart Swap Rule Editor and any new overlay. Use the unified modal pattern, not one-off implementations.
