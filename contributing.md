# Contribution Guidelines

Thanks for helping make Awesome Blood better. Please read this page before you open a pull request: it is short, and following it gets your entry merged faster.

## Scope

This list is about **[Blood](https://github.com/anomalyco/blood)**, the systems programming language from Anomaly.

[jkindrix/blood](https://github.com/jkindrix/blood) is a different language with the same name. It doesn't belong here, and neither does the 1997 game, unless the project is written in Blood.

## What gets accepted

- Projects written in Blood, tools for Blood and learning material about Blood.
- The project has a README that explains what it does and how to build or run it.
- Code projects have a license file.
- The project works with a current Blood release, or says clearly which version it targets.
- Articles and videos are substantial: a reader learns something they couldn't get from the official README.

The language is new, so we don't ask for a minimum star count or project age yet. We'll raise the bar as the ecosystem grows.

## What gets removed

- Malware, and tools made to attack systems without permission.
- Broken links, archived repositories and projects that no longer build.
- Empty repositories, placeholders and "coming soon" projects.
- Duplicates, forks without meaningful changes and spam.

If you see an entry like that, open an issue or a pull request that removes it.

## Adding an entry

1. Search the list first to make sure the project is not already there.
2. Add **one entry per pull request**. Title the pull request `Add project-name`.
3. Put the entry at the **bottom** of the most fitting category.
4. Use this format:

   ```md
   - [Name](https://github.com/owner/repo) - Short description.
   ```

   - The separator is a plain hyphen (`-`), not an en or em dash.
   - The description starts with a capital letter and ends with a period.
   - Keep it neutral and short: say what the project does, not how great it is. Avoid "A"/"An" at the start, "blazing fast", "the best", "powerful". Leave out speed claims such as "10x faster": they age quickly and we don't check them.
   - Don't repeat the project name or the word "Blood" when it adds nothing.
   - Link to the repository or the canonical page, not to a mirror or a shortened URL.

5. Add a marker after the link if it applies (see the legend at the top of the README):

   ```md
   - [Name](https://github.com/owner/repo) 🎖️ - Short description.
   ```

6. Check your change locally:

   ```sh
   npx awesome-lint README.md
   ```

## New categories

Propose a new category in a separate pull request, with at least three entries that would go into it. Add it to [llms.txt](llms.txt) too, the index that AI agents read; a new entry in an existing category needs no change there.

## Not sure?

[Open a suggestion issue](https://github.com/govard108/awesome-blood/issues/new?template=suggest-a-project.yml) and describe the project. We'll take it from there.

By contributing you agree to the [Code of Conduct](code-of-conduct.md) and to release your contribution under [CC0](license).
