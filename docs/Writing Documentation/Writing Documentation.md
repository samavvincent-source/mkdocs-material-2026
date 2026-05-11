# Getting Started to Document

One of the biggest advantages of using MkDocs is how simple the content creation process feels once the initial setup is complete.

Unlike traditional documentation tools that depend heavily on complex editors or XML structures, MkDocs primarily works with Markdown files. This makes the writing experience lightweight, fast, and easy to maintain.

---

## Where Documentation Content is Stored

All documentation content is typically written inside the `docs/` directory.

Example project structure:

```text
knowledge-base/
│
├── docs/
│   ├── index.md
│   ├── installation.md
│   ├── troubleshooting.md
│   └── project-structure.md
│
└── mkdocs.yml
```

Each Markdown (`.md`) file usually represents a separate documentation page.

---

## Creating a New Documentation Page

To add a new topic, create a new Markdown file inside the `docs/` directory.

Example:

```text
docs/networking-basics.md
```

Once the file is created, content can be written directly using Markdown syntax.

Example:

```markdown
# Networking Basics

This section explains the fundamentals of networking.
```

After saving the file, MkDocs automatically rebuilds the documentation website when live reload is enabled.

---

## Adding the Page to Navigation

Creating the Markdown file alone does not automatically add it to the website navigation menu.

Navigation is managed inside the `mkdocs.yml` configuration file.

Example:

```yaml
nav:
  - Home: index.md
  - Networking Basics: networking-basics.md
```

This creates a visible navigation entry in the documentation website.

---

## Understanding Markdown

Markdown is a lightweight markup language designed for writing formatted text using simple syntax.

Instead of using complex formatting tools, Markdown uses readable text patterns.

Example:

```markdown
# Heading

## Subheading

- Bullet point
- Another bullet point

**Bold Text**

`Inline code`
```

This simplicity is one of the major reasons Markdown became widely adopted in modern documentation workflows.

---

## Common Markdown Elements

### Headings

```markdown
# Main Heading
## Section Heading
### Subsection Heading
```

---

### Bullet Lists

```markdown
- Item 1
- Item 2
- Item 3
```

---

### Numbered Lists

```markdown
1. Step One
2. Step Two
3. Step Three
```

---

### Bold Text

```markdown
**Bold Text**
```

---

### Inline Code

```markdown
`python -m mkdocs serve`
```

---

### Code Blocks

````markdown
```powershell
python -m mkdocs serve --livereload
```