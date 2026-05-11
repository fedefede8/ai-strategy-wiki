# Working on the Wiki

## Daily workflow

Edit files directly in `~/projects/ai-strategy-wiki/`, then commit and push:

```bash
cd ~/projects/ai-strategy-wiki

# make your changes to index.html or pyramid.html

git add -A
git commit -m "update: describe what changed"
git push
```

GitHub Pages rebuilds automatically — changes are live in ~1 minute.

---

## Commit message conventions

Use a short prefix so the history stays readable:

| Prefix | Use for |
|--------|---------|
| `update:` | content changes (new data, revised text) |
| `add:` | new section, new page, new chart |
| `fix:` | broken layout, wrong data, typo |
| `style:` | visual/CSS changes only |
| `data:` | updated numbers (earnings, capex, etc.) |

Examples:
```
update: add Q2 2026 capex data for all four companies
add: new page on TSMC supply chain
fix: pyramid diagram broken on mobile
data: update Meta 2026 guidance to $145B midpoint
style: increase chart height on infra section
```

---

## Adding a new page

1. Copy an existing page as a starting point:
   ```bash
   cp pyramid.html tsmc.html
   ```

2. Edit the content in `tsmc.html`

3. Add a nav link in **every** existing page. In `index.html` and `pyramid.html`, find the `<nav>` block and add:
   ```html
   <a class="nav-pill" href="tsmc.html">TSMC</a>
   ```

4. Commit and push:
   ```bash
   git add -A
   git commit -m "add: TSMC deep-dive page"
   git push
   ```

---

## Updating content

Open the relevant HTML file and edit the text directly. The files are self-contained — no build step, no dependencies to install. A text editor is all you need.

For the **CapEx chart**, the data is in the `<script>` block near the bottom of `index.html`. Search for `capexChart` — the numbers are in plain arrays, one per company.

---

## Going back to an older version

### View the history
```bash
git log --oneline
```

Output looks like:
```
4ff7207 Remove surge deploy script, add README
5e0092f Initial commit — AI strategy wiki + pyramid diagram
```

### See what changed in a specific commit
```bash
git show 4ff7207
```

### Recover a single file from a past commit
```bash
git checkout 5e0092f -- index.html
```
This restores `index.html` to how it looked at that commit, without touching anything else. Then commit the rollback:
```bash
git commit -m "fix: revert index.html to pre-capex-chart version"
```

### Roll back everything to a past commit
```bash
git revert 4ff7207
```
This creates a new commit that undoes the changes — safe, keeps the full history intact.

---

## Tagging meaningful versions

When the site reaches a milestone worth naming (e.g. after a major update), tag it:

```bash
git tag -a v1.0 -m "First public version — wiki + pyramid + capex chart"
git push origin v1.0
```

Suggested tag names:
- `v1.0` — first stable public version
- `v1.1` — after adding a new data update
- `v2.0` — major redesign or new section

View all tags:
```bash
git tag
```

Check out a tagged version (read-only, to review):
```bash
git checkout v1.0
git checkout master   # to go back to current
```

---

## Keeping the source in sync

The source of truth is `~/projects/ai-strategy-wiki/`. If you ever edit files elsewhere (e.g. `~/research/`), copy them back before committing:

```bash
cp ~/research/ben_thompson_wiki.html ~/projects/ai-strategy-wiki/index.html
git add -A && git commit -m "update: sync latest edits from research folder"
git push
```
