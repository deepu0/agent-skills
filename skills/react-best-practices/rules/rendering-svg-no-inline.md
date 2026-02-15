---
title: No Inline SVGs in Components
impact: MEDIUM
impactDescription: improves readability, reusability, and maintainability
tags: rendering, svg, components, icons, organization
---

## No Inline SVGs in Components

SVGs must never be written inline (raw `<svg>...</svg>` markup) directly inside component files. Instead, extract every SVG into its own dedicated React component file inside an `icons/` or `svg/` directory. Inline SVGs bloat component files, hurt readability, and make icons impossible to reuse. Centralized icon components enable consistency, reusability, and easier maintenance.

**Incorrect (inline SVG in component):**

```tsx
const MyComponent = () => (
  <div>
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none">
      <path d="M12 2L2 22h20L12 2z" stroke="currentColor" />
    </svg>
  </div>
)
```

**Correct (extracted icon component):**

```tsx
// components/icons/TriangleIcon.tsx
export const TriangleIcon = (props: React.SVGProps<SVGSVGElement>) => (
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" {...props}>
    <path d="M12 2L2 22h20L12 2z" stroke="currentColor" />
  </svg>
)

// components/icons/index.ts — barrel file for clean imports
export { TriangleIcon } from './TriangleIcon'

// Usage in component
import { TriangleIcon } from '@/components/icons'

const MyComponent = () => (
  <div>
    <TriangleIcon className="w-6 h-6" />
  </div>
)
```

**Guidelines:**

- Place all SVG icon components in a dedicated `components/icons/` or `components/svg/` directory.
- Each icon component should accept `React.SVGProps<SVGSVGElement>` and spread props onto the root `<svg>` element for flexibility (`className`, `width`, `height`, `fill`, `stroke`, etc.).
- Re-export all icon components from an `index.ts` barrel file for clean imports.
- Import icons using the barrel file: `import { IconName } from '@/components/icons'`.
