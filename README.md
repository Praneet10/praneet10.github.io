# praneet10.github.io

Source for my portfolio site, built with R and Quarto: https://praneet10.github.io

Layout follows a project-blog style:

- `projects/` holds longer analyses (one folder per project)
- `data_vizs/` holds single-chart posts (one folder per post)
- `_templates/viz-template.qmd` is the starting point for a new post

## Add a post
1. Make a folder such as `data_vizs/2027-01-india-gdp/` and copy `_templates/viz-template.qmd` into it as `index.qmd`.
2. Put the post's data file in the same folder and read it with a relative path.
3. Fill in the title, description, date, categories, and the three sections (About the Data, How I made this graphic, Session Info).
4. Click **Render** in RStudio. The last code chunk saves `thumbnail.png`, which is the chart at the top of the post and on the listing pages.

## Publish
Commit and push to `main`, then in the RStudio Terminal run:

    quarto publish gh-pages

Posts are frozen (`_freeze/`), so publishing never re-runs old code. Commit `_freeze/` along with your posts.
