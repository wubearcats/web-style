# Willamette Athletics web tools: style guide

Read this before designing or restyling an internal web tool. It covers staff-facing tools: schedules, records, forms,
admin pages. It does not cover touch kiosks, digital signage, broadcast graphics, camera/vMix control panels, or forms
embedded in another website.

- `assets/site.css`: the theme. Every color, size and component named here is defined there.
- `index.html`: the same system as a visual reference, with copyable HTML for each component.

## Starting a tool

1. Load Bootstrap 5.3.3 from jsDelivr, then a copy of `assets/site.css`, with a cache-busting `?v=<filemtime>`.
   Add the Bootstrap JS bundle only if the page uses the collapsing menu, a dropdown or another JS component.
2. Start from the page shell below. In PHP, split it into
   `includes/header.php` and `includes/footer.php`.
3. Build with Bootstrap's classes plus the ones below. Add tool-specific CSS only at the end of `site.css`, using the
   `--wu-*` variables. Don't add new hex colors or edit the shared part in one tool: change the master copy.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Visits — Tool Name</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css">
    <link rel="stylesheet" href="assets/site.css">
</head>
<body>
<nav class="navbar navbar-expand-md navbar-dark site-nav px-3">
    <a class="navbar-brand" href="/">Tool Name</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#nav" aria-controls="nav" aria-expanded="false" aria-label="Menu">
        <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="nav">
        <ul class="navbar-nav me-auto">
            <li class="nav-item"><a class="nav-link active" aria-current="page" href="/">Visits</a></li>
            <li class="nav-item"><a class="nav-link" href="/review">Review <span class="badge bg-warning">3</span></a></li>
        </ul>
        <span class="navbar-text">Signed-in Name</span>
    </div>
</nav>
<main class="site-main">
    <div class="page-head">
        <h1>Upcoming visits</h1>
        <a class="btn btn-primary" href="/visit">Add a visit</a>
    </div>
    <!-- alerts, tabs, filters, content -->
</main>
<footer class="site-footer">Willamette University Athletics · Tool Name</footer>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

With three links or fewer, use `navbar-expand flex-wrap` and drop the menu button, the collapse wrapper and the script.

If a strict Content-Security-Policy rules out Bootstrap, write the same look in plain CSS from the `--wu-*` variables.

When restyling an existing tool, change its appearance only. Keep field names, URLs, form actions and behavior.

## Look

White panels on warm paper, a cardinal bar with a gold rule, and thin gold lines for structure. Dense enough to work in,
with no decoration that doesn't carry information.

- Light mode only. No gradients, hero sections, background images, or animation beyond Bootstrap's own.
- No logo in the top bar: the tool's name is text.
- Corners are .25rem. Shadows are only the faint ones already on cards, the bar and menus.
- Icons are optional. If one helps, use Bootstrap Icons 1.11.3 beside a text label. An icon-only button needs an
  `aria-label` and a `title`.

## Color

| Variable | Hex | Use |
|---|---|---|
| `--wu-red` | `#791716` | Top bar, headings, links, primary button |
| `--wu-red-dark` | `#5a1110` | Hover and pressed |
| `--wu-red-tint` | `#f6ecea` | Background of a bad tag |
| `--wu-gold` | `#c0ac7e` | Rules, borders, fills. Text only on red |
| `--wu-gold-dark` | `#7a6639` | Gold as text: table headers, secondary buttons |
| `--wu-gold-tint` | `#f4efe3` | Row hover, card caps, info alerts, disabled fields |
| `--wu-ink` | `#2a2422` | Body text |
| `--wu-label` | `#5a4f47` | Form labels |
| `--wu-muted` | `#6b6058` | All secondary text. Nothing lighter |
| `--wu-paper` | `#faf8f4` | Page background |
| `--wu-line` | `#e4ddd0` | Borders and dividers |
| `--wu-field` | `#d6cdbd` | Input borders |
| `--wu-off` | `#ece6da` | "To do" chip |
| `--wu-green` | `#2f6a4a` | Done, live |
| `--wu-orange` | `#e07b1f` | Scheduled. Fill only, with ink text |
| `--wu-amber` | `#e0a800` | Needs a look. Borders and fills only |
| `--wu-amber-tint` | `#fff6d6` | Background of a flagged tag |
| `--wu-amber-ink` | `#6b5200` | Amber as text |
| `--wu-danger` | `#b02a37` | Errors and destructive actions |

- Brand red means "Willamette" or "act here", never "error". Errors use `--wu-danger` and say what is wrong.
- Never show a state by color alone: pair it with a word, a letter or an icon.
- Text must reach 4.5:1 contrast. `--wu-gold`, `--wu-amber` and `--wu-orange` all fail as text on light backgrounds.

## Type

- One family everywhere: Bootstrap's system font stack. No web fonts and no serif headings.
- `--wu-mono` is for marks, times being compared, codes and raw data only.
- One `h1` per page (1.75rem). Sections are `<h2 class="h4">`, which adds the gold block. Subsections and parts of a form
  are `<h2 class="h5">` or `<h3 class="h5">`, in ink.
- Numbers in columns use tabular figures (`.table` already does).
- Smallest text is .75rem.

## Page structure

- **Top bar** (`nav.navbar.site-nav`): tool name linking home, then the main pages, then the signed-in person's name in
  gold at the right. Mark the current page with `active` and `aria-current="page"`. With more than three links, use
  `navbar-expand-md` and the menu button. Put admin pages in one "Admin" dropdown, or link them directly if there are
  only a few. Counts that need action are a `badge bg-warning` in the link.
- **Page head** (`.page-head`): the `h1` at left; at right, the page's one main button or a `.status-line`.
- **Order below it**: alerts, tabs, filters, content.
- **Width**: `site-main` is 1100px. Add `wide` (1600px) only for tables that need the columns.
- **Footer**: `Willamette University Athletics · <Tool name>`.
- **Browser title**: `<Page> — <Tool name>`.

## Components

- **Buttons.** One `btn-primary` per page or form, for the main action. Everything else is `btn-outline-secondary`.
  Destructive actions are `btn-outline-danger`, placed away from Save. Never fill a destructive button: solid red already
  means "primary". Use `btn-sm` in tables. Links navigate, buttons act.
- **Forms.** Label above every field (`form-label`), never a placeholder or floating label in its place. Help goes below
  in `form-text`. Lay out with `row g-3`; full width on phones. Mark the optional fields, not the required ones. Use
  native date, time and select inputs. A long or grouped form goes in cards.
- **Tables** for things people compare across columns. Wrap in `<div class="card table-responsive">`, with
  `table table-hover mb-0`. Left-align text and right-align numbers with `text-end`. The first or name column is the link
  to the item. `tr.attention` adds an amber edge; `tr.cancelled` strikes the row out. Add a tag or text saying why.
- **Row list** (`a.list-row`, under `h2.day-head`) for items people scan and open, one link per row.
- **Cards** for a group of related fields or facts. Don't nest cards or put a single table cell's worth of content in one.
- **Facts** (`dl.facts`) for label and value pairs.
- **Tabs** (`nav nav-pills`) switch between views of the same thing, such as sports. When they won't fit on a phone, use
  a select instead.
- **Filters** (`form.filters`): selects that submit on change by GET, so the filtered page has its own URL.
- **Status**: `.status` for a short sentence on one item, `.tag` for a category or flag, `.chip` for one-letter
  steps in a process (always with a key on the page), `.badge` for counts only.
- **Alerts** at the top of the page: `success` for what was just done, `info` for no change, `warning` for something to
  look at, `danger` for something that failed.
- **Confirming**: native `confirm()` for anything that deletes, publishes or sends. Prefer a page to a modal for editing.
- **Slow requests** (over about a second): disable the button and change its label ("Saving…"). Use `.busy-overlay` when
  the whole page has to wait.

## Behavior

- Check input on the server and return the form with everything the person typed. Show problems in one `alert-danger`
  above the form, and mark each field with `is-invalid`.
- After a successful POST, redirect, then show the result as an alert.
- Warn before leaving a form with unsaved changes.
- Show people only what they can use. If they have no access, say so and say who can give it.

## Phones

Coaches use these on phones, so check every page at 375px. Nothing but a table may scroll sideways. The main tables a
coach uses should be a row list or get `table-stack`, which turns each row into a block (add `data-label` to cells that
need their heading); admin tables may scroll. Buttons people tap
often should not be `btn-sm`.

## Accessibility

Keep the focus outline. Every input has a label, or an `aria-label` if it is a filter. Images have `alt` text. Table
headers use `<th scope="col">`. Everything works with a keyboard.

## Writing

- Plain words, sentence case, no exclamation marks. Speak to the person as "you".
- Buttons say what they do: "Add a visit", "Delete visit", "Approve and schedule". Never "Submit" or "OK".
- Results are short and specific: "Added jsmith.", "Not deleted: 3 events use this opponent."
- Errors say what to do: "Post time must be a 24-hour time like 9:00 or 13:30."
- Confirmations name the thing and the consequence: "Delete this visit and its recruits? This can't be undone."
- Empty states say what goes there: "No upcoming visits. Add one, and its welcome image goes on the screens on the day."
- Dates: `Sat, Oct 3` in lists, `Saturday, October 3, 2026` in headings, with the year whenever it isn't the current
  season. Times: `7:00 PM`. Unknown times: `TBA`.

## Checklist

- [ ] Top bar, page head and footer match the page shell
- [ ] One filled button; destructive actions outlined in `--wu-danger`
- [ ] No hex colors outside `:root`, no extra fonts, no Bootstrap blue
- [ ] No state shown by color alone
- [ ] Empty, error and no-access states are written
- [ ] Looked at in a browser at 375px and at full width
