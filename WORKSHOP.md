# 1-Hour Web Development Workshop
**Semantic HTML, Accessibility, Form Validation & CSS Layout**

## Workshop Overview
**Duration:** 60 minutes
**Level:** Beginner to Intermediate
**Prerequisites:** Basic HTML, CSS, and JavaScript knowledge

## Learning Objectives
By the end of this workshop, you will be able to:
- Write semantic HTML that improves accessibility and SEO
- Implement ARIA attributes for enhanced screen reader support
- Validate forms using JavaScript with proper user feedback
- Center and layout content using modern CSS techniques (Flexbox & Grid)

---

## Part 1: Semantic HTML & Accessibility (20 minutes)

### What is Semantic HTML? (5 min)

Semantic HTML uses tags that clearly describe their meaning to both the browser and the developer.

**Key Semantic Elements:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Semantic HTML Example</title>
</head>
<body>
    <header>
        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <article>
            <h1>Main Article Title</h1>
            <section>
                <h2>Section 1</h2>
                <p>Content goes here...</p>
            </section>
            <section>
                <h2>Section 2</h2>
                <p>More content...</p>
            </section>
        </article>

        <aside>
            <h3>Related Information</h3>
            <p>Sidebar content...</p>
        </aside>
    </main>

    <footer>
        <p>&copy; 2025 Your Website</p>
    </footer>
</body>
</html>
```

**Why Use Semantic HTML?**
- **Accessibility:** Screen readers can navigate content more effectively
- **SEO:** Search engines better understand page structure
- **Maintainability:** Code is easier to read and maintain
- **Future-proof:** Better compatibility with new technologies

### ARIA Basics (5 min)

ARIA (Accessible Rich Internet Applications) enhances accessibility when semantic HTML isn't enough.

**Common ARIA Attributes:**

```html
<!-- ARIA Roles -->
<div role="banner">Site header content</div>
<div role="navigation">Menu items</div>
<div role="main">Primary content</div>

<!-- ARIA States & Properties -->
<button aria-expanded="false" aria-controls="menu">
    Toggle Menu
</button>

<div id="menu" aria-hidden="true">
    <!-- Menu content -->
</div>

<!-- ARIA Labels -->
<button aria-label="Close dialog">×</button>

<input type="search" aria-describedby="search-help">
<span id="search-help">Search our product catalog</span>
```

**When to Use ARIA:**
- ✅ When semantic HTML isn't sufficient
- ✅ For dynamic content updates
- ✅ Custom interactive widgets
- ❌ Don't use if semantic HTML exists (e.g., don't add `role="button"` to `<button>`)

### Accessible Forms & Navigation (5 min)

**Accessible Form Example:**

```html
<form action="/submit" method="POST">
    <div class="form-group">
        <label for="username">Username</label>
        <input
            type="text"
            id="username"
            name="username"
            required
            aria-required="true"
            aria-describedby="username-help"
        >
        <span id="username-help" class="help-text">
            Must be 3-20 characters
        </span>
    </div>

    <div class="form-group">
        <label for="email">Email Address</label>
        <input
            type="email"
            id="email"
            name="email"
            required
            aria-required="true"
        >
    </div>

    <fieldset>
        <legend>Notification Preferences</legend>
        <div>
            <input type="checkbox" id="email-notif" name="notifications" value="email">
            <label for="email-notif">Email notifications</label>
        </div>
        <div>
            <input type="checkbox" id="sms-notif" name="notifications" value="sms">
            <label for="sms-notif">SMS notifications</label>
        </div>
    </fieldset>

    <button type="submit">Submit Form</button>
</form>
```

### Accessibility Checklist (5 min)

**Quick Accessibility Checklist:**

- [ ] **Labels:** Every form input has an associated `<label>`
- [ ] **Alt Text:** All images have descriptive `alt` attributes (empty `alt=""` for decorative images)
- [ ] **Heading Hierarchy:** Use `<h1>` through `<h6>` in order, don't skip levels
- [ ] **Keyboard Navigation:** All interactive elements are keyboard accessible
- [ ] **Color Contrast:** Text has sufficient contrast (WCAG AA: 4.5:1 for normal text)
- [ ] **Focus Indicators:** Visible focus states for keyboard users
- [ ] **Language:** Declare language with `<html lang="en">`
- [ ] **Skip Links:** Provide "skip to main content" link for keyboard users

```html
<!-- Skip Link Example -->
<a href="#main-content" class="skip-link">Skip to main content</a>

<style>
.skip-link {
    position: absolute;
    top: -40px;
    left: 0;
    background: #000;
    color: #fff;
    padding: 8px;
    z-index: 100;
}

.skip-link:focus {
    top: 0;
}
</style>
```

---

## Part 2: JavaScript Form Validation (20 minutes)

### Client-Side vs Server-Side Validation (3 min)

**Client-Side Validation:**
- ✅ Immediate feedback to users
- ✅ Reduces server load
- ✅ Better user experience
- ❌ Can be bypassed (never trust alone)

**Server-Side Validation:**
- ✅ Secure and cannot be bypassed
- ✅ Required for data integrity
- ❌ Slower feedback (requires round trip)

**Best Practice:** Always use both! Client-side for UX, server-side for security.

### Basic Form Validation (12 min)

**HTML Structure:**

```html
<form id="signup-form" novalidate>
    <div class="form-group">
        <label for="name">Full Name</label>
        <input type="text" id="name" name="name" required>
        <span class="error" id="name-error"></span>
    </div>

    <div class="form-group">
        <label for="email">Email</label>
        <input type="email" id="email" name="email" required>
        <span class="error" id="email-error"></span>
    </div>

    <div class="form-group">
        <label for="password">Password</label>
        <input type="password" id="password" name="password" required>
        <span class="error" id="password-error"></span>
    </div>

    <div class="form-group">
        <label for="confirm-password">Confirm Password</label>
        <input type="password" id="confirm-password" name="confirm-password" required>
        <span class="error" id="confirm-password-error"></span>
    </div>

    <button type="submit">Sign Up</button>
</form>
```

**JavaScript Validation:**

```javascript
// Get form and input elements
const form = document.getElementById('signup-form');
const nameInput = document.getElementById('name');
const emailInput = document.getElementById('email');
const passwordInput = document.getElementById('password');
const confirmPasswordInput = document.getElementById('confirm-password');

// Validation functions
function validateName(name) {
    if (name.trim().length < 2) {
        return 'Name must be at least 2 characters long';
    }
    return '';
}

function validateEmail(email) {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailRegex.test(email)) {
        return 'Please enter a valid email address';
    }
    return '';
}

function validatePassword(password) {
    if (password.length < 8) {
        return 'Password must be at least 8 characters long';
    }
    if (!/[A-Z]/.test(password)) {
        return 'Password must contain at least one uppercase letter';
    }
    if (!/[0-9]/.test(password)) {
        return 'Password must contain at least one number';
    }
    return '';
}

function validateConfirmPassword(password, confirmPassword) {
    if (password !== confirmPassword) {
        return 'Passwords do not match';
    }
    return '';
}

// Display error message
function showError(input, message) {
    const errorElement = document.getElementById(`${input.id}-error`);
    errorElement.textContent = message;
    input.classList.add('invalid');
    input.classList.remove('valid');
    input.setAttribute('aria-invalid', 'true');
}

// Clear error message
function clearError(input) {
    const errorElement = document.getElementById(`${input.id}-error`);
    errorElement.textContent = '';
    input.classList.remove('invalid');
    input.classList.add('valid');
    input.setAttribute('aria-invalid', 'false');
}

// Real-time validation (optional)
nameInput.addEventListener('blur', () => {
    const error = validateName(nameInput.value);
    if (error) {
        showError(nameInput, error);
    } else {
        clearError(nameInput);
    }
});

emailInput.addEventListener('blur', () => {
    const error = validateEmail(emailInput.value);
    if (error) {
        showError(emailInput, error);
    } else {
        clearError(emailInput);
    }
});

passwordInput.addEventListener('blur', () => {
    const error = validatePassword(passwordInput.value);
    if (error) {
        showError(passwordInput, error);
    } else {
        clearError(passwordInput);
    }
});

confirmPasswordInput.addEventListener('blur', () => {
    const error = validateConfirmPassword(passwordInput.value, confirmPasswordInput.value);
    if (error) {
        showError(confirmPasswordInput, error);
    } else {
        clearError(confirmPasswordInput);
    }
});

// Form submission validation
form.addEventListener('submit', (e) => {
    e.preventDefault(); // Prevent default submission

    let isValid = true;

    // Validate name
    const nameError = validateName(nameInput.value);
    if (nameError) {
        showError(nameInput, nameError);
        isValid = false;
    } else {
        clearError(nameInput);
    }

    // Validate email
    const emailError = validateEmail(emailInput.value);
    if (emailError) {
        showError(emailInput, emailError);
        isValid = false;
    } else {
        clearError(emailInput);
    }

    // Validate password
    const passwordError = validatePassword(passwordInput.value);
    if (passwordError) {
        showError(passwordInput, passwordError);
        isValid = false;
    } else {
        clearError(passwordInput);
    }

    // Validate confirm password
    const confirmError = validateConfirmPassword(passwordInput.value, confirmPasswordInput.value);
    if (confirmError) {
        showError(confirmPasswordInput, confirmError);
        isValid = false;
    } else {
        clearError(confirmPasswordInput);
    }

    // If all validations pass, submit the form
    if (isValid) {
        console.log('Form is valid! Submitting...');
        alert('Form submitted successfully!');
    } else {
        // Focus on first invalid field
        const firstInvalid = form.querySelector('.invalid');
        if (firstInvalid) {
            firstInvalid.focus();
        }
    }
});
```

**CSS for Validation Feedback:**

```css
.form-group {
    margin-bottom: 1.5rem;
}

label {
    display: block;
    margin-bottom: 0.5rem;
    font-weight: 600;
}

input {
    width: 100%;
    padding: 0.5rem;
    border: 2px solid #ddd;
    border-radius: 4px;
    font-size: 1rem;
}

input:focus {
    outline: none;
    border-color: #4CAF50;
}

input.invalid {
    border-color: #f44336;
}

input.valid {
    border-color: #4CAF50;
}

.error {
    display: block;
    color: #f44336;
    font-size: 0.875rem;
    margin-top: 0.25rem;
    min-height: 1.25rem;
}
```

### Validation Best Practices (5 min)

**User Experience Guidelines:**

1. **Real-time feedback:** Validate on blur or after user stops typing
2. **Clear error messages:** Be specific about what went wrong
3. **Positive feedback:** Show when fields are valid
4. **Accessibility:** Use ARIA attributes (`aria-invalid`, `aria-describedby`)
5. **Don't clear on focus:** Keep error messages visible while user corrects
6. **Focus management:** Move focus to first error on submission
7. **Progressive disclosure:** Show password strength as user types

**Common Validation Patterns:**

```javascript
// Email validation
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

// Phone number (US format)
const phoneRegex = /^\(?([0-9]{3})\)?[-. ]?([0-9]{3})[-. ]?([0-9]{4})$/;

// URL validation
const urlRegex = /^https?:\/\/(www\.)?[-a-zA-Z0-9@:%._\+~#=]{1,256}\.[a-zA-Z0-9()]{1,6}\b/;

// Strong password (min 8 chars, 1 uppercase, 1 lowercase, 1 number, 1 special)
const strongPasswordRegex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$/;
```

---

## Part 3: CSS Layout & Centering Content (15 minutes)

### Flexbox Centering (5 min)

**Horizontal & Vertical Centering with Flexbox:**

```html
<div class="flex-container">
    <div class="box">Centered Content</div>
</div>
```

```css
.flex-container {
    display: flex;
    justify-content: center;  /* Horizontal centering */
    align-items: center;      /* Vertical centering */
    height: 100vh;            /* Full viewport height */
    background-color: #f0f0f0;
}

.box {
    padding: 2rem;
    background-color: white;
    border-radius: 8px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}
```

**Flexbox Properties Quick Reference:**

```css
/* Container Properties */
.container {
    display: flex;
    flex-direction: row | row-reverse | column | column-reverse;
    justify-content: flex-start | flex-end | center | space-between | space-around | space-evenly;
    align-items: flex-start | flex-end | center | baseline | stretch;
    flex-wrap: nowrap | wrap | wrap-reverse;
    gap: 1rem; /* Space between items */
}

/* Item Properties */
.item {
    flex: 1; /* Shorthand for flex-grow, flex-shrink, flex-basis */
    align-self: auto | flex-start | flex-end | center | baseline | stretch;
}
```

### Grid Centering (5 min)

**Grid Layout for Centering:**

```html
<div class="grid-container">
    <div class="box">Centered with Grid</div>
</div>
```

```css
.grid-container {
    display: grid;
    place-items: center;  /* Center both horizontally and vertically */
    height: 100vh;
    background-color: #f0f0f0;
}

/* Alternative syntax */
.grid-container-alt {
    display: grid;
    justify-content: center;  /* Horizontal */
    align-content: center;    /* Vertical */
    height: 100vh;
}
```

**Grid Layout Quick Reference:**

```css
/* Grid Container */
.grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr); /* 3 equal columns */
    grid-template-rows: auto;
    gap: 1rem;

    /* Centering */
    justify-items: start | end | center | stretch;
    align-items: start | end | center | stretch;

    /* Shorthand for centering */
    place-items: center; /* align-items + justify-items */
}

/* Grid Items */
.grid-item {
    grid-column: 1 / 3; /* Span from column 1 to 3 */
    grid-row: 1 / 2;

    /* Self-alignment */
    justify-self: start | end | center | stretch;
    align-self: start | end | center | stretch;
}
```

### Traditional Centering Methods (3 min)

**Margin Auto (Horizontal Centering):**

```css
.center-block {
    width: 300px;
    margin: 0 auto; /* Centers horizontally */
}
```

**Text Centering:**

```css
.text-center {
    text-align: center;
}
```

**Absolute Positioning:**

```css
.absolute-center {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
}
```

### Common Centering Problems & Solutions (2 min)

| Problem | Solution |
|---------|----------|
| **Flexbox not centering** | Check parent has defined height |
| **Grid items not centered** | Use `place-items: center` on container |
| **Margin auto not working** | Element must have defined width |
| **Text not centering** | Check if parent is block-level element |
| **Absolute centering off** | Verify parent has `position: relative` |

**Troubleshooting Checklist:**

1. **Check parent container settings** (display, height, position)
2. **Use browser DevTools** to inspect computed styles
3. **Verify element display type** (block, inline, inline-block)
4. **Check for conflicting styles** (margins, padding, positioning)
5. **Test with border/background** to visualize actual element size

---

## Part 4: Hands-On Practice & Resources (5 minutes)

### Action Items

**Exercise 1: Semantic HTML Audit**
- [ ] Take an existing HTML page (or create one)
- [ ] Replace all `<div>` elements with appropriate semantic tags
- [ ] Add ARIA labels where needed
- [ ] Test with a screen reader (NVDA, JAWS, or VoiceOver)

**Exercise 2: Build a Validated Contact Form**
- [ ] Create a contact form with name, email, phone, and message fields
- [ ] Implement JavaScript validation for all fields
- [ ] Add real-time validation feedback
- [ ] Ensure proper error handling and accessibility

**Exercise 3: Layout Challenge**
- [ ] Create a card component centered on the page using Flexbox
- [ ] Create a 3-column grid layout with centered items
- [ ] Build a responsive navbar that centers navigation items

### Peer Review Activity
- Share your code with a partner
- Review each other's work for:
  - Semantic HTML usage
  - Accessibility compliance
  - Validation logic
  - Layout techniques
- Provide constructive feedback

### Useful Resources

**Documentation:**
- [MDN Web Docs](https://developer.mozilla.org/en-US/) - Comprehensive HTML, CSS, JavaScript reference
- [WebAIM](https://webaim.org/) - Web accessibility guides and resources
- [W3C ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/) - ARIA patterns and examples

**Tools:**
- [WAVE Browser Extension](https://wave.webaim.org/extension/) - Accessibility testing
- [axe DevTools](https://www.deque.com/axe/devtools/) - Automated accessibility testing
- [Lighthouse](https://developers.google.com/web/tools/lighthouse) - Built into Chrome DevTools

**CSS Layout Resources:**
- [CSS Tricks: Centering Guide](https://css-tricks.com/centering-css-complete-guide/)
- [Flexbox Froggy](https://flexboxfroggy.com/) - Interactive Flexbox learning game
- [Grid Garden](https://cssgridgarden.com/) - Interactive Grid learning game

**Validation Resources:**
- [HTML5 Pattern Attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/pattern)
- [Constraint Validation API](https://developer.mozilla.org/en-US/docs/Web/API/Constraint_validation)
- [Form Validation UX](https://www.smashingmagazine.com/2022/09/inline-validation-web-forms-ux/)

---

## Workshop Summary

**Key Takeaways:**

1. **Semantic HTML** improves accessibility, SEO, and code maintainability
2. **ARIA attributes** enhance accessibility for dynamic and custom components
3. **Client-side validation** improves UX but must be paired with server-side validation
4. **Flexbox and Grid** provide powerful, modern layout solutions
5. **Accessibility** should be considered from the start, not added later

**Next Steps:**

- Practice these concepts in your projects
- Test your websites with accessibility tools
- Join the a11y (accessibility) community
- Keep learning and stay updated with web standards

**Questions?** Open discussion and Q&A

---

**Workshop Notes:**
- All code examples are available in the repository
- Feel free to copy, modify, and use in your projects
- Connect with fellow participants for continued learning

**Feedback:** Please share your thoughts on this workshop to help improve future sessions!
