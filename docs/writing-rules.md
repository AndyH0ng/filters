# Writing rules

## Two kinds of rule

| Syntax | Does | Needs |
|---|---|---|
| `domain##selector` | hides elements | AdGuard's normal blocker; Safari compiles it once, so pages pay nothing |
| `domain#$#selector { css }` | injects CSS | the AdGuard Extra extension; used only to move or resize things hiding cannot |

Either kind can start with `[$path=/news/]` to apply only where the address path contains that text.

Prefer hiding. Use injection only when removing a distraction leaves a layout gap that needs closing.

## Finding a stable selector

Many sites ship hashed class names that change on every release. In order of preference:

1. an id (`#footer`) or a role plus aria-label (`[role="region"][aria-label="증시"]`)
2. a data attribute the site uses for its own logging (`[data-meta-ssuid="clip"]`)
3. an href prefix (`a[href^="https://store.google.com/"]`)
4. a class name prefix (`[class*="Layout-module__right_top"]`)

Avoid `:has()` and `:contains()`: they are slower and cannot run in Safari's native blocker.

## Verifying

Open the page in a browser, add the rule's CSS in the developer tools, and look at the result and at the layout around the hole it leaves. Date the section comment in `sites/<site>.txt` when you do. A rule that was never seen working is a guess; say so in its comment.

A domain rule runs on every page of the site, not just the one it was written for. Before committing, also look at:

- the home page and a section page
- a few other articles, on desktop and on a phone
- a narrow desktop window, scrolled sideways: nothing may be cut off without a way to reach it

Limit layout changes made for articles with `[$path=...]`.

## Typos that silently disable a rule

AGLint (the recommended preset) catches selectors that do not parse, such as the extra `#` after `#$#`. `scripts/lint` covers what AGLint does not:

- an extra `#` after `#$#` (`#$###id` instead of `#$##id`) makes the selector match nothing
- an injection block without `{ }` or with unbalanced braces
- a duplicate rule or a line that is neither a comment nor a rule
