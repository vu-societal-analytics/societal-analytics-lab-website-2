# Societal Analytics Lab website

This is the source of the Societal Analytics Lab website. It is built with [Hugo](https://gohugo.io/) 0.170.1. Most edits only need a small text file, and you can do them in your browser on GitHub.

## What do you want to change?

Find your change on the left, then go to the file and the section of this guide on the right.

```mermaid
flowchart LR
    Q["What do you want to change?"]

    Q --> A["Event"]
    Q --> B["Blog post"]
    Q --> C["Service or vacancy"]
    Q --> D["Team member"]
    Q --> E["Project or tool"]
    Q --> F["Text on a main page"]
    Q --> I["Image"]
    Q --> J["PDF, slides, data<br/>or other file"]
    Q --> G["Menu, email or social links"]
    Q --> H["Colours or fonts"]

    A --> A1["content/events/<br/>See section 1"]
    B --> B1["content/blogs/<br/>See section 2"]
    C --> C1["content/services/<br/>See section 3"]
    D --> D1["data/team.yaml<br/>See section 4"]
    E --> E1["data/projects.yaml<br/>See section 5"]
    F --> F1["layouts/<br/>See section 6"]
    I --> I1["assets/images/<br/>See section 8"]
    J --> J1["static/files/<br/>See section 9"]
    G --> G1["hugo.toml<br/>See section 7"]
    H --> H1["static/css/style.css<br/>See section 7"]
```

## How to make a change

```mermaid
flowchart LR
    S1["1. Open the file<br/>on GitHub"] --> S2["2. Click the pencil<br/>and edit"]
    S2 --> S3["3. Click<br/>Commit changes"]
    S3 --> S4{"4. Actions tab:<br/>green check?"}
    S4 -- "Yes" --> S5["5. Look at<br/>the website"]
    S4 -- "No" --> S6["Open the failed run,<br/>read the error, fix it"]
    S6 --> S2
```

- **New text file:** open the folder, then choose **Add file** and **Create new file**.
- **New image:** open the folder, then choose **Add file** and **Upload files**.
- **Commit to the `main` branch.** The site is published from there automatically.

## The parts of a page file

Events, blog posts and services are `.md` files with two parts:

```markdown
---
title: "Settings go between the two lines of dashes"
date: "2026-12-01"
---

The text of the page goes here, in Markdown.
```

- Keep both `---` lines, and keep the quotation marks around the values.
- The file name becomes the web address. Don't rename a file that is already online, or existing links to it will break.

| To get | Write |
|---|---|
| **Bold** | `**Bold**` |
| A heading | `## Heading` |
| A link | `[text](https://example.org)` |
| A list | Start each line with `- ` |
| A new paragraph | Leave an empty line |

Use Markdown and not HTML, because Hugo leaves HTML tags out of the page.

## 1. Events

**Add an event:** create `content/events/<yyyymmdd>_<name>.md`, for example `20270315_workshop.md`:

```markdown
---
title: "R-Workshop: Spatial data in R"
date: "2026-12-01"
type: "workshop"
hybrid: true
when: "March 15th 2027, 16:00 to 18:00"
summary: "One or two sentences for the events list."
upcoming: true
---

The full description of the event.
```

| Setting | What it does |
|---|---|
| `date` | The day you add the event. **Don't use a future date**, because Hugo hides the page until that day. |
| `type` | `workshop`, `film`, `talk` or `community` |
| `hybrid` | Optional. Shows a "hybrid" label in the list of past events. |
| `when` | The day and time of the event, as visitors will read it |
| `upcoming` | `true` shows the event in the banner on the Home and Events pages |

The banner shows one event at a time, and other upcoming events are not listed on the Events page. Set `upcoming: true` only on the next event.

**After the event:** delete the `upcoming: true` line and change `date` to the day of the event. It then moves to "Past events" under the right year.

## 2. Blog posts

**Add a post:** create `content/blogs/<yyyymmdd>_<name>.md`:

```markdown
---
title: "How to install AmCAT on your own server"
date: "2026-12-01"
category: "tools"
author: "Your Name"
summary: "One sentence that says what the reader will learn."
---

The full text of the post.
```

- `category` is `tools`, `computing` or `funding`.
- The post with the newest `date` becomes the "Latest post" banner. A post with a future date stays hidden.

## 3. Services and vacancies

**Edit a service:** open its file in `content/services/`. The `summary` appears in the lists, and the text below the dashes appears on the service's own page. `weight` sets the order, with the lowest number first. `aboutsummary` is an optional different summary for the About page.

**Add a vacancy:** create a file in `content/services/`:

```markdown
---
title: "Vacancy: student assistant"
summary: "Apply before March 1st, 2027."
weight: 5
vacancy: true
expiryDate: "2027-03-02"
---

The full text of the vacancy.
```

The vacancy is left out the first time the site is published after its `expiryDate`. If nobody has made a change since then, open the **Actions** tab, choose the "Deploy site to GitHub Pages" workflow and click **Run workflow**. Only one vacancy is shown at a time.

## 4. Team

Edit `data/team.yaml`. Copy an existing person and change the values:

```yaml
core:
  - name: Kasper Welbers
    initials: KW
    image: team/kasper.jpg
    role: Lab co-director
    bio: Associate professor at the department of communication science.
    link: https://research.vu.nl/en/persons/kasper-welbers
interns:
  - name: Saori Maeda
```

- **Photo:** upload a square photo of about 400 x 400 pixels to `static/images/team/`, then add the `image` line. Without that line, the initials are shown.
- **Interns** only need a name.
- **Remove someone** by deleting all of their lines.
- Use spaces and not tabs, and line everything up as in the example. If a value contains a colon followed by a space, put quotation marks around it.

## 5. Projects

Edit `data/projects.yaml`. The projects appear on the Home page and in the table on the About page.

```yaml
- name: AmCAT
  summary: Data validation and text analysis infrastructure for large collections of documents.
  link: https://amcat4.labs.vu.nl/
  linklabel: Visit AmCAT
  stack: "The languages and frameworks it uses"
```

If `stack` is empty, the About page shows "to fill in".

## 6. Text on the main pages

| Page | File |
|---|---|
| Home | `layouts/index.html` |
| Services | `layouts/services/list.html` |
| Team | `layouts/team/list.html` |
| About | `layouts/about/list.html` |
| Events | `layouts/events/list.html` |
| Blog | `layouts/blogs/list.html` |
| Contact | `layouts/contact/list.html` |

1. Open the file and search for the sentence you want to change.
2. Change only the words. Leave everything inside `< >` and `{{ }}` as it is, except for the text of the contact block below.

Some text is stored elsewhere:

- **Introduction on Services and Blog:** the `lead` line in `content/services/_index.md` and `content/blogs/_index.md`.
- **Contact block at the bottom of a page:** the quoted words after `"title"` and `"text"` in the line that starts with `{{ partial "cta.html"`.
- **Descriptions of the event types:** `data/eventtypes.yaml`.
- **Names of the blog categories:** the `label` lines in `data/blogcategories.yaml`. Don't change the `key` lines there or in `data/eventtypes.yaml`, because the pages refer to them.

## 7. Menu, contact details and style

| What | Where |
|---|---|
| Menu items and their order | `[[menus.main]]` blocks in `hugo.toml` |
| Email address, member form, social links | `[params]` in `hugo.toml` |
| Footer | `layouts/partials/footer.html` |
| Colours, fonts and spacing | `static/css/style.css` (change colours in `static/css/theme.css` too, if that file exists) |

These changes affect every page, so check the whole site afterwards.

## 8. Images

For events, blog posts and services, upload the image to `assets/images/`. Hugo resizes it when the site is published. Originals should be at least 1200 pixels wide.

**Main image at the top of the page:** add these lines between the dashes:

```yaml
image: "workshop.jpg"
imageAlt: "Participants at the R workshop"
```

**Image within the text:**

```markdown
![Participants at the R workshop](workshop.jpg)
```

The words between the square brackets describe the image for people who can't see it.

| Write | Result |
|---|---|
| `workshop.jpg` | Cropped to 1200 x 675 pixels |
| `poster.png#fit` | The whole image, up to 675 pixels high |
| `poster.png#w400` | The whole image, 400 pixels wide |
| `events/workshop.jpg` | An image in the subfolder `assets/images/events/` |
| `https://example.org/photo.jpg#w400` | An image from another website |

File names must match exactly, including capital letters. Avoid spaces in file names.

## 9. PDFs, slides, data and other files

Upload files that are not images to `static/files/`. Don't put them in `assets/`, because links to them there give a 404 error.

Then link to the file from the page. Leave out the word `static` and start with `/`:

```markdown
[Download the slides](/files/slides.pdf)
```

| Where the file is | What you write |
|---|---|
| `static/files/slides.pdf` | `/files/slides.pdf` |
| `static/files/blogs/data.csv` | `/files/blogs/data.csv` |

- File names must match exactly, including capital letters. Avoid spaces in file names.
- GitHub accepts files up to 25 MB in the browser. For larger files, link to a service such as Zenodo or OSF.
- Everything in `static/` is public, even if no page links to it.

## Preview on your own computer (optional)

1. [Install Hugo](https://gohugo.io/installation/).
2. Download or clone this repository and open a terminal in its folder.
3. Run `hugo server` and open the address it shows, usually http://localhost:1313/.

The preview updates each time you save a file.

## When something goes wrong

| Problem | What to check |
|---|---|
| The change isn't online | Is there a green check in the **Actions** tab? If so, wait a few minutes and reload the page. |
| A new event or post is missing | Is its `date` in the future? |
| "Image not found" error | Does the file name match exactly, and is the file in `assets/images/`? |
| A link to a file gives a 404 error | Is the file in `static/files/`, and does the link start with `/files/`? |
| "Raw HTML omitted" warning | Replace the HTML tags in that file with Markdown. |
| An error in a `.yaml` file | Check the spaces at the start of the lines, and add quotation marks around text with a colon. |
| You want to undo a change | Open the file, click **History**, and copy back the earlier text. |
