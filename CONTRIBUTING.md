# Contributing to Restaurant POS System

Thank you for your interest in contributing to the Restaurant POS System! This document provides guidelines and instructions for contributing.

## Code of Conduct

- Be respectful and constructive
- Welcome diverse perspectives
- Report issues responsibly
- Help others in a professional manner

## Getting Started

### 1. Fork the Repository
```bash
# Click "Fork" button on GitHub
```

### 2. Clone Your Fork
```bash
git clone https://github.com/yourusername/restaurant-pos.git
cd restaurant-pos
```

### 3. Add Upstream Remote
```bash
git remote add upstream https://github.com/original-owner/restaurant-pos.git
```

### 4. Create Feature Branch
```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/bug-description
# or
git checkout -b docs/documentation-update
```

## Development Workflow

### Install Dependencies
```bash
npm install
```

### Start Development Server
```bash
npm run serve
```

### Make Your Changes

1. **Code Style**: Follow existing code patterns
2. **Naming**: Use meaningful, descriptive names
3. **Comments**: Add comments for complex logic
4. **Testing**: Manually test your changes thoroughly

### Important Standards

#### Vue Components
- Use Composition API (modern approach)
- Include proper prop validation
- Add JSDoc comments for complex logic
- Use scoped styles

```vue
<script setup>
import { ref, computed } from 'vue'

/**
 * Component description
 * @param {Object} props - Component props
 * @param {String} props.title - Display title
 */
const props = defineProps({
  title: {
    type: String,
    required: true
  }
})

const count = ref(0)

const doubled = computed(() => count.value * 2)
</script>
```

#### Pinia Stores
- Use consistent naming (useXStore)
- Document state properties
- Keep actions focused and single-purpose
- Always persist data to localStorage after mutations

```javascript
import { defineStore } from 'pinia'

export const useExampleStore = defineStore('example', {
  state: () => ({
    items: JSON.parse(localStorage.getItem('items') || '[]')
  }),
  
  actions: {
    /**
     * Add new item to store
     * @param {Object} item - Item to add
     */
    addItem(item) {
      // Implementation
      this.saveItems()
    },
    
    saveItems() {
      localStorage.setItem('items', JSON.stringify(this.items))
    }
  }
})
```

#### File Organization
```
src/
├── assets/          # Static images
├── components/      # Reusable components
├── layouts/         # Layout wrappers
├── pages/           # Page components
├── router/          # Routes
├── stores/          # Pinia stores
├── App.vue
└── main.js
```

### Commit Messages

Write clear, descriptive commit messages:

```
# Good ✅
git commit -m "Add item search functionality to ItemsPage"
git commit -m "Fix cart total calculation for multiple items"
git commit -m "Update README with deployment instructions"

# Bad ❌
git commit -m "fix"
git commit -m "update"
git commit -m "changes"
```

**Format**:
- Start with verb: Add, Fix, Update, Remove, Refactor
- Keep it concise (< 50 characters)
- Use lowercase
- No period at end

### Code Quality

#### Before Committing
```bash
# Lint your code
npm run lint

# Auto-fix style issues
npm run lint -- --fix
```

#### Checklist
- [ ] No console.log() statements
- [ ] No debugger statements
- [ ] No commented-out code
- [ ] Variables/functions properly named
- [ ] No magic numbers (use constants)
- [ ] Error handling implemented
- [ ] Responsive design tested
- [ ] Dark mode tested

## Testing

### Manual Testing Checklist

#### New Feature
- [ ] Works on desktop (Chrome, Firefox, Safari, Edge)
- [ ] Works on mobile view
- [ ] Works in dark mode
- [ ] No console errors
- [ ] Data persists after refresh
- [ ] Properly documented

#### Bug Fix
- [ ] Issue is resolved
- [ ] No new bugs introduced
- [ ] Tested in multiple browsers
- [ ] Tested on mobile view

## Submitting Changes

### 1. Push to Your Fork
```bash
git push origin feature/your-feature-name
```

### 2. Create Pull Request

On GitHub:
- Click "Compare & pull request"
- Title: Clear description of changes
- Description: Explain what and why
- Link related issues: "Fixes #123"
- Reference any documentation changes

### Pull Request Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Refactor

## Testing Done
- [ ] Desktop testing
- [ ] Mobile testing
- [ ] Dark mode testing
- [ ] All features working

## Related Issues
Fixes #123

## Screenshots (if applicable)
Add screenshots of changes

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-reviewed my own code
- [ ] Added comments for complex logic
- [ ] Tested on multiple browsers
- [ ] No new warnings generated
```

### 3. Review Process

- Maintainers will review your PR
- Provide feedback or request changes
- Update your code as needed
- PR will be merged once approved

## Bug Reports

### Reporting Bugs

When reporting a bug, include:

1. **Title**: Clear, specific bug description
2. **Description**: Detailed explanation
3. **Steps to Reproduce**: Exact steps to reproduce
4. **Expected Behavior**: What should happen
5. **Actual Behavior**: What actually happens
6. **Environment**:
   - OS (Windows, macOS, Linux)
   - Browser (Chrome, Firefox, etc.)
   - Node version
7. **Screenshots**: If applicable
8. **Logs**: Any error messages from console

### Bug Report Template
```markdown
## Bug Description
[Clear description of the bug]

## Steps to Reproduce
1. [Step 1]
2. [Step 2]
3. [Step 3]

## Expected Behavior
[What should happen]

## Actual Behavior
[What actually happens]

## Environment
- OS: [e.g., Windows 10, macOS 12]
- Browser: [e.g., Chrome 100, Firefox 99]
- Node version: [e.g., 16.0.0]

## Screenshots
[If applicable, add screenshots]

## Error Log
[Copy error from browser console]
```

## Feature Requests

### Suggesting Enhancements

1. **Use clear title**: Summarize the enhancement
2. **Provide description**: Why this feature would be useful
3. **Give examples**: How it would work
4. **Explain benefits**: Why it's valuable
5. **Discuss implementation**: Any ideas on how to implement

### Enhancement Template
```markdown
## Feature Description
[Clear description of what you want]

## Use Case
[How would this be used?]

## Proposed Solution
[How you might implement this]

## Alternative Solutions
[Other approaches considered]

## Additional Context
[Any other relevant information]
```

## Documentation

### Updating Documentation

1. Keep docs in sync with code changes
2. Update README if user-facing changes
3. Update relevant docs/ files
4. Add examples if introducing new functionality
5. Fix typos and improve clarity

### Documentation Guidelines
- Use clear, simple language
- Include code examples
- Add links to related sections
- Keep formatting consistent
- Proofread before submitting

## Style Guide

### JavaScript/Vue
```javascript
// Use const by default, let for reassignment
const value = 'example'
let count = 0

// Use arrow functions
const add = (a, b) => a + b

// Template literals for strings
const message = `Hello, ${name}!`

// Destructuring
const { name, email } = user

// Async/await over .then()
async function fetchData() {
  try {
    const response = await api.get('/data')
    return response.data
  } catch (error) {
    console.error('Error:', error)
  }
}
```

### Vue Templates
```vue
<!-- Use v-if sparingly, prefer computation -->
<div v-if="isVisible">...</div>

<!-- Include keys for v-for -->
<div v-for="item in items" :key="item.id">...</div>

<!-- Use meaningful event names -->
@click="handleItemClick"
@submit="onFormSubmit"
```

### CSS/SCSS
```scss
// Use meaningful class names
.card-header { }
.btn-primary { }

// Nest selectors logically
.card {
  .card-header {
    // nested styles
  }
}

// Use variables for colors/sizes
$primary-color: #1976D2
$spacing-unit: 8px
```

## Performance Tips

- Use `computed` for derived state
- Lazy-load heavy components
- Minimize localStorage operations
- Optimize images
- Use CSS over JavaScript animations
- Avoid watchers, use computed

## Accessibility

- Use semantic HTML elements
- Add alt text to images
- Ensure proper heading hierarchy
- Test with keyboard navigation
- Use ARIA labels when needed
- Maintain color contrast

## Questions?

- Check existing documentation
- Review closed issues
- Open a discussion
- Contact maintainers

## Recognition

Contributors will be recognized in:
- CONTRIBUTORS.md file
- Release notes
- GitHub contributors page

Thank you for contributing! 🎉
