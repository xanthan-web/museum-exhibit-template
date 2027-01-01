---
title: Instructor Guide
layout: default
date: 2026-01-01
summary: How to set up, customize, and manage the museum with a class.
---

Guide for instructors
{: .m-kicker}

# Running the museum

{: .lede}
Everything you need to set up the site, make it yours, and prepare students.

## 1. Set up

1. On GitHub, click **Use this template**, then **Create a new repository**. Make it public.
2. Go to **Settings, Pages** and choose **Deploy from a branch**, then select **main** and **/ (root)**. The site appears at `https://USERNAME.github.io/REPOSITORY`.
3. Open `_config.yml` and change:
   - `title` and `tagline`: the museum's name.
   - Leave the site address unset; GitHub Pages supplies it.
   - `museum.credit` and `museum.course`: shown in the footer.

Press **`.`** on the repository page to open the editor in your browser. You will be copying folders, which GitHub's own pages cannot do.

[Run a Class Project]({{ site.baseurl }}/docs/teaching/) covers what is the same for every class site: privacy, planning the weeks, and reviewing work. This page covers the museum.

## 2. Make it yours

| To change | Edit |
|---|---|
| Colors | First make the theme your own: in `assets/css/themes`, copy `museum.css`, name the copy `my-museum.css`, and set `theme_css: my-museum` in `_config.yml`. Keep the word `museum` in the name. Then edit **THE PALETTE** block at the top of your copy. |
| Fonts | The same file, **THE FONTS** block. Change the Google Fonts link and the two names. |
| Menu | `_data/nav-top.yml` |
| Home page | `index.md`. Set `spotlight:` to an object's folder name to change the **Object of the week**. |
| Exhibitions (rooms) | Copy `exhibitions/_template`, rename it, and list objects and essays by folder name. Set `position` for the order. |
| Guided routes | `_data/routes.yml`: each route has a title, minutes, description and a list of object folder names. |
| Timeline and filters | Automatic. They use each object's `year` and `region`. Eras: before 500 BCE, 500 BCE to 500 CE, 500 to 1500 CE, after 1500 CE. |
| About page | `about.md` |
| Footer | `museum.credit` and `museum.course` in `_config.yml` |

Palette changes apply everywhere. Keep text and background contrast high so pages stay readable.

### Adding a guided route

Routes appear on the **Plan Your Visit** page. To add one:

1. Open `_data/routes.yml`.
2. Copy a whole block (from `- title:` to the last stop) and paste it below the others.
3. Change the words after each colon:

```yaml
- title: Small and powerful
  minutes: 20
  description: One sentence telling visitors what this walk is about.
  stops:
    - mitanni-cylinder-seal
    - tsuba-sword-guard
    - scarab-of-queen-tiye
```

4. Each line under `stops` is an **object folder name** (the folder inside `objects/`), in the order visitors should see them. Keep the dashes and the two-space indents exactly as shown.
5. Save. The new route appears on the Visit page. If a stop does not show, check the folder name for typos.

To remove a route, delete its whole block.

### Adding an exhibition (room)

An exhibition is a themed room built from objects students have already added. Do this after the objects exist.

1. In the `exhibitions` folder, copy the `_template` folder and rename the copy (lowercase, dashes, like `trade-and-travel`).
2. Open the `index.md` inside it and change `title`, `curator`, `summary` and `position` (the order on the Exhibitions page; lower numbers come first).
3. Set `thumbnail` to the path of any object's picture, like `/objects/bowl-with-dragons/images/bowl-with-dragons.jpg`.
4. Under `objects:`, list each stop with `slug` (the object's folder name) and `note` (one sentence on why it belongs). Copy the two-line pair for more stops. Order matters.
5. Under `essays:`, list essay folder names to recommend, or delete those lines.
6. Write a short introduction below the dashes.
7. Delete the `published: false` line when it is ready.

The room's stops, object count and each object's "Seen in" section fill in automatically.

### Editing the museum entrance

In `index.md`, change the `hero` title and introduction at the top. Set
`spotlight` to an object's folder name. Below the front matter, edit the
headings and paragraphs as Markdown. The include lines assemble the displays;
you can move whole section pairs to change their order.

Exhibition pages work the same way: write the introduction in Markdown and
list object folder names and notes under `objects` in the front matter.

### Choosing the Object of the Week

Open `index.md`. Change `spotlight:` to an object's folder name and `spotlight-note:` to one sentence about why it is featured. Update it weekly if you like.

### Timeline, regions and eras

These are automatic. Each object needs `year` (a number, negative for BCE) and `region` (Africa, Asia, Americas, Europe or Middle East). An object missing `year` is listed last on the timeline, under "Undated", and one missing `region` will not match the region filter. Check these first if an object seems to be missing. The map uses `geo`, which is optional; an object without it is not on the map.

## 3. Clear the samples

Delete the folders inside `objects`, `essays` and `exhibitions` that do not start with `_`, clear `_data/routes.yml`, and set `spotlight:` on `index.md` to one of your own objects. Keep the `_template` folders, because students copy them. The essay and exhibition templates borrow the sample objects `bowl-with-dragons` and `buddha-head` and the sample essay `borrowed-forms`, so first change those names in both templates to ones of your own, or keep the three samples until you have some. Plan rooms after students have added their objects: a room is a curated path through them.

## 4. Prepare students

- Share the [Student Guide]({{ site.baseurl }}/instructions) before the first lab.
- Run a 20-minute demo: fork the museum, open the editor, copy the template, change the title, commit.
- Have each student make a practice edit with `published: false`.
- Give shared tags in advance (for example, `trade`, `belief`, `daily-life`) so the [Tags page]({{ site.baseurl }}/tags) groups them well.
- Tell students where images may come from. Museum open-access collections are a good source.

## 5. Suggested timeline

| Week | Activity |
|---|---|
| 1 | Accounts, forks and preview sites, practice edit |
| 2 | Choose objects, collect images and facts |
| 3 | Draft object pages |
| 4 | Review and publish objects |
| 5 to 7 | Draft essays |
| 8 | Review and publish essays |

## 6. Review work

Students work in their own forks and send you a pull request when they are ready. On the museum's repository, open the **Pull requests** tab and choose one, read its **Files changed** tab, leave comments, and click **Merge** when it is right. The site rebuilds in about two minutes.

For a small group you trust to keep to their own folders, you can add students under **Settings, Collaborators** instead. They then edit the museum itself, with no fork and no pull request. It is fewer steps, but every commit is published at once and there is no review, so tell them to skip the fork in the Student Guide.

Checklist before merging:

- Folder name is lowercase with hyphens.
- `published: false` is removed.
- Every image has alt text and a credit.
- Facts are cited in Sources.
- Images are under 1 MB each.
- Essay length is within the guide.

## 7. Accessibility and rights

- Require alt text on every image.
- Only use images you may reuse, and credit them.
- Check that links open and make sense when read alone.

## 8. Troubleshooting

| Problem | Try this |
|---|---|
| Build failed | Open the **Actions** tab, then the failed run. The message names the file and line. Usually a missing quotation mark or `---`. |
| Styles missing | Remove any old `baseurl` override from `_config.yml`; GitHub Pages supplies the correct address. |
| Essay not on the Essays page | The file must be `essays/NAME/index.md` and have no `published: false`. |
| Map is empty | Objects need a `geo` field. See `map.md` and the Xanthan docs. |
