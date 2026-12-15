# scotthiller.org

Plain HTML and CSS served by GitHub Pages from the `main` branch. There is no build step.

## Update workflow

1. Edit the file you want to change (pages are ordinary HTML; `assets/style.css` holds all styling).
2. Add new documents next to the page that links to them (for example `teaching/ec2150/`), keeping file names without spaces.
3. Preview by opening `index.html` in a browser, or run `python -m http.server` in this folder and visit http://localhost:8000.
4. Commit and push to `main`. The site updates in a minute or two.

```
git add -A
git commit -m "Update EC 2150 readings"
git push
```

## Notes

- `CNAME` holds the custom domain. Do not delete it.
- `.nojekyll` turns off Jekyll so files are served exactly as they are.
- Do not post answer keys, exams, or anything with student information here. The repository is public.
- To add a profile link (SSRN, RePEc, ORCID, Faculty Success), search the pages for `TODO`.
