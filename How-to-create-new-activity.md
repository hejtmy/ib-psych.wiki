
## Folder structure
Each activity is saved in its separate folder. Examples can be seen [here](https://github.com/hejtmy/ib-psych/tree/master/content/activities).

Each folder HAS TO INCLUDE  one *index.md* file and optionally can include *files* folder if there are some files necessary for the activity.

## Index.md header
Index.md file has a *header* portion which needs this exact definition (including the + signs)

```toml
+++
title="Name of the activity"
description="brief one sentence description of the activity"
+++
```

And is follwed by markdown contents of the page. Look at an raw example [here](https://raw.githubusercontent.com/hejtmy/ib-psych/master/content/activities/evaluating-research/index.md) and how it eventually renders [here](https://hejtmy.github.io/ib-psych/activities/evaluating-research/).

## Index.md markdown content
Markdown is not programming language, it is more like a text "structure". Its description, purpose and features can be found [here](https://guides.github.com/features/mastering-markdown/)

Importantly, markdown is TEXT only. Which means, you should write it in a text editor, not WYSIWYG editors like MS Word or similar. Notepad++, Atom, VS Code, Sublime or similar software are good options.
Markdown supports italics, headers, tables, lines etc.

Alternatively, you can write markdown in online editor as for example [StackEdit](https://stackedit.io/).

## Including files
If you want to include images or the videos in the text itself, please upload them to another service (imgur, vimeo, youtube) and then share them in a markdown style
```markdown
I want to show this image
![caption](link to image)
```
Including files fo the activity is done through the *files* folder. Put any required files in the folder. To show them pop up on a website, just add `{{%attachments%}}` somewhere in the *index.md* code. You will see the files being listed at that particular point.

## Shortcodes
Part of the markdown text are so called "shortcodes". They allow injecting html into your text and form text boxes, insert videos and other elements. You already know one - attachment. The most useful ones are *attachments, notice, button, expand*. Complete list can be found [here](https://learn.netlify.com/en/shortcodes/)

### attachments
full showcase can be found [here](https://learn.netlify.com/en/shortcodes/attachments/)

### notice
full notice showcase is [here](https://learn.netlify.com/en/shortcodes/notice/)

```markdown
I want to make a nice colourful box of type XXXX - the template supports note, tip, info, warning boxes
{{%notice XXXXX%}}
This text will show in a nice box
{{% /notice %}}
And this line above closes the box
```

### expand
full expand showcase is [here](https://learn.netlify.com/en/shortcodes/notice/)

```markdown
I want to make a nice colourful box of type XXXX - the template supports note, tip, info, warning boxes
{{%notice XXXXX%}}
This text will show in a nice box
{{% /notice %}}
And this line above closes the box
```