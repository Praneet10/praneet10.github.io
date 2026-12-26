# praneet10.github.io

Source for my site of short data stories, made with R and Quarto: https://praneet10.github.io

## Add a story
1. Make a folder such as `stories/2027-01-court-pendency/` and copy `_templates/story-template.qmd` into it as `index.qmd`.
2. Put the story's data file in the same folder and read it with a relative path.
3. Write the story: a short opening, then a finding, a simple chart and a paragraph, repeated two or three times.
4. Click **Render** in RStudio. The first chart is saved as `chart-1.png` and is used as the thumbnail on the home page.

## Publish
Commit and push to `main`, then in the RStudio Terminal run:

    quarto publish gh-pages

Stories are frozen (`_freeze/`), so publishing never re-runs old code. Commit `_freeze/` along with your stories.
