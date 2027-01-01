---
title: Student Guide
layout: default
date: 2026-01-01
summary: Step-by-step instructions for adding your object and essay to the museum.
---

Guide for students
{: .m-kicker}

# How to add your work

{: .lede}
You do not need to know how to code. You will make your own copy of the museum, copy a template inside it, fill in the blanks, and send the result to your instructor. This page says what goes in the museum. [Add Your Work to a Class Site]({{ site.baseurl }}/docs/teaching/students) explains the GitHub steps in more detail, and is the place to look if you get stuck on one.

## Before you start

You need:

1. A free [GitHub](https://github.com) account.
2. The address of the museum's repository on GitHub, from your instructor.
3. Your pictures, saved as `.jpg` files under 1 MB each, with names in lowercase and hyphens (`grandmothers-suitcase.jpg`).

## Step 1. Get your own copy and open the editor

1. **Fork the museum's repository and turn on your preview site.** [Get your own copy]({{ site.baseurl }}/docs/teaching/students#step-1-get-your-own-copy) takes you through both. A fork is your own complete copy, so nothing you do in it can disturb the museum or anyone else's work.
2. Go to your copy on GitHub. The address should show your own username.
3. Press the **`.`** (period) key on your keyboard. An editor opens in your browser. If the key does nothing, replace `.com` with `.dev` in the address bar and press Enter.

You will see a list of folders on the left. The two you care about are **`objects`** and **`essays`**.

## Step 2. Copy the template

**To add an object**

1. Open the `objects` folder.
2. Right-click the **`_template`** folder and choose **Copy**, then right-click `objects` and choose **Paste**.
3. Right-click the new copy and choose **Rename**. Give it a short name in lowercase with hyphens, like `grandmothers-suitcase`. This name becomes part of the web address.

**To add an essay**, do the same thing in the `essays` folder.

## Step 3. Fill in the blanks

1. Open `index.md` inside your new folder.
2. At the top, between the two lines of `---`, are the "front matter" lines. Change the words after each colon.
3. Below that is the writing. Replace the sample text with your own.
4. Grey text inside `<!-- -->` is a note to you. You can delete it.

### Object fields

| Field | What to write | Required |
|---|---|---|
| `title` | The name of the object | Yes |
| `author` | Your name | Yes |
| `thumbnail` | The picture file, like `images/suitcase.jpg` | Yes |
| `summary` | One or two sentences about the object | Yes |
| `alt-text` | A description of the picture for people who cannot see it | Yes |
| `image-credit` | Where the picture came from | Yes |
| `maker`, `object-date`, `placename`, `medium`, `dimensions`, `collection`, `accession` | Facts for the label. Delete a line if you do not know it. | No |
| `year` | One number that places your object on the timeline. Use a minus sign for BCE (`-500`). | Yes |
| `region` | Africa, Asia, Americas, Europe or Middle East. Used by the filters. | Yes |
| `geo` | Two numbers that put your object on the map, like `[38.1026, 46.3646]`. Right-click the place in [Google Maps](https://maps.google.com) and click the numbers to copy them. Without this line, your object is not on the map. Leave it out if nobody knows where the object is from. | No |
| `tags` | One to three themes. Reuse tags other students have used, so the Tags page can group your work with theirs. | No |
| `published` | `false` hides your page. Delete the line when you are done. | No |

### Essay fields

| Field | What to write | Required |
|---|---|---|
| `title` | Your headline | Yes |
| `author` | Your name | Yes |
| `kicker` | A short label above the title | No |
| `summary` | One sentence that makes your argument | Yes |
| `lead-image`, `lead-image-alt`, `lead-image-caption` | The big picture at the top | Yes |
| `thumbnail` | The picture for your card | Yes |
| `objects` | The objects your essay is about (use the folder name as `slug`) | No |
| `position` | Order on the Essays page. Leave it, your instructor will set it. | No |

## Step 4. Add pictures

1. In the editor, open your folder's **`images`** folder.
2. Drag your picture files from your computer into it.
3. Use the file name in the blanks: `images/suitcase.jpg`.

Always write alt text and a credit. If you did not take the picture, say who did and link to the source.

## Step 5. Use the special blocks

You can copy these blocks into your writing. Change only the words inside the quotation marks.

**A picture with caption**

```
{% raw %}{% include essay/figure.html
  image-path="images/suitcase.jpg"
  alt-text="Describe the picture"
  caption="What it shows and where it came from."
  size="wide"
%}{% endraw %}
```

`size` can be `small`, `normal`, `wide`, or `full`.

**A feature card for an object**

```
{% raw %}{% include essay/object.html slug="bowl-with-dragons" note="Why it matters." %}{% endraw %}
```

**A "look closer" box readers can open**

```
{% raw %}{% include essay/look-closer.html title="Look closer: a detail" text="Explain it." %}{% endraw %}
```

**A pull quote**

```
{% raw %}{% include typography/pullquote.html text="One memorable sentence." %}{% endraw %}
```

## Writing tips

| Part | Length |
|---|---|
| Object description | 150 to 300 words |
| Essay | 800 to 1,500 words |
| Essay opening paragraph | 60 to 100 words |
| Essay sections | 2 to 4, each with a short heading |

Use `## Heading` for a section heading and `*word*` for italics. Leave a blank line between paragraphs.

## Step 6. Save and send

1. Click the **Source Control** icon on the left (a branch symbol).
2. Look at the list of changed files. Every one should be inside your own folder.
3. Type a short message, like "Add suitcase object", and click **Commit & Push**.
4. Wait a minute or two, then look at your page on your preview site. If it is not there, check that you deleted the `published: false` line.
5. When it is ready, open a pull request, which asks the museum to take in your work. [Hand it in]({{ site.baseurl }}/docs/teaching/students#step-3-hand-it-in) shows how.

Commit as often as you like before that last step. Nothing reaches the museum until you open the pull request, and your page joins it when your instructor merges.

## Troubleshooting

| Problem | Try this |
|---|---|
| My page does not appear | Check that `published: false` has been removed and that the folder name has no spaces or capital letters. |
| My picture is missing | Check the file name matches exactly, including `.jpg`. Check it is in your `images` folder. |
| The page is blank or broken | Check the `---` lines are at the top and after the front matter, and that every quotation mark has a partner. |
| A colon in my title breaks things | Put the title in quotation marks: `title: "Trade: A Story"`. |
| My block shows as text | Check it starts with `{% raw %}{% include{% endraw %}` and ends with `%}`. |

Still stuck? Ask your instructor and share the page name.
