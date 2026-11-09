# Pizza Planet Express — Contributing & Credits

**Page 4 of 4 · Collaboration and acknowledgements**

[1. Home](https://github.com/fausto-gonzalez/VCC_3/wiki/Home) | [2. Installation](https://github.com/fausto-gonzalez/VCC_3/wiki/02-Installation) | [3. Usage](https://github.com/fausto-gonzalez/VCC_3/wiki/03-Usage) | [4. Contributing & Credits](https://github.com/fausto-gonzalez/VCC_3/wiki/04-Contributing-and-Credits)

## On this page

- [Pizza Planet Express — Contributing \& Credits](#pizza-planet-express--contributing--credits)
  - [On this page](#on-this-page)
  - [Contributing](#contributing)
  - [Reporting bugs](#reporting-bugs)
  - [Proposing improvements](#proposing-improvements)
  - [Contribution workflow](#contribution-workflow)
  - [Quality checklist](#quality-checklist)
  - [Documentation guidelines](#documentation-guidelines)
  - [Credits](#credits)
    - [Third-party assets and tools](#third-party-assets-and-tools)
    - [Licensing](#licensing)

## Contributing

Contributions can improve the ordering experience, accessibility, visual design, source code, or documentation. Keep each contribution focused on one issue so that it is easy to review.

Read the [project overview](https://github.com/fausto-gonzalez/VCC_3/wiki/Home), complete the [local setup](https://github.com/fausto-gonzalez/VCC_3/wiki/02-Installation), and review the [customer journey](https://github.com/fausto-gonzalez/VCC_3/wiki/03-Usage) before making changes.

## Reporting bugs

Create a GitHub issue in the project repository with:

- A short, specific title, such as **Cart total does not update after removing a topping**.
- The affected page or feature.
- Steps to reproduce the issue.
- Expected behavior and actual behavior.
- Browser and device details.
- A screenshot or console error if useful, with personal information removed.

Check existing issues first to avoid duplicate reports. Distinguish an implemented feature that is broken from a feature that has not yet been built.

## Proposing improvements

Explain the customer problem, the proposed change, and how it supports the project mission. For larger changes, open an issue for discussion before starting implementation.

Possible improvements include clearer topping controls, better keyboard navigation, more informative delivery messages, and simpler reward explanations.

## Contribution workflow

The application contribution example below applies to the main `VCC_3` repository and assumes the shared branch is named `main` and the remote is named `origin`. Adjust these names to match the repository. Start with a clean working tree.

1. Update your local main branch:

   ```bash
   git switch main
   git pull --ff-only origin main
   ```

2. Create a branch for the change:

   ```bash
   git switch -c feature/pizza-builder
   ```

   Use a descriptive name, such as `fix/cart-total` or `docs/installation-guide`, for other tasks.

3. Make the change and verify the affected behavior.
4. Stage only the intended files and commit them:

   ```bash
   git add path/to/changed-file
   git commit -m "Add topping selection to pizza builder"
   ```

   Replace the example path and message with your actual changes.

5. Push the branch:

   ```bash
   git push -u origin feature/pizza-builder
   ```

6. Open a pull request targeting `main`. Describe what changed, link the related issue, and explain how the change was tested.
7. Respond to review feedback and update the same branch.
8. Merge after review and any required checks pass.

Contributors without repository write access can work in a fork and open a pull request from their fork.

## Quality checklist

Before requesting review:

- Verify that affected pages load and navigation works.
- Check the layout on a narrow screen and a desktop screen.
- Test keyboard access, visible focus, and form labels for changed controls.
- Confirm pizza selections, quantities, discounts, and totals remain consistent when affected.
- Check that validation messages explain how to correct errors.
- Confirm that demonstration orders and simulated tracking are clearly labeled.
- Remove debugging output and check for new console errors.
- Keep credentials, real customer details, and payment information out of commits.
- Update the wiki if setup instructions or customer behavior changed.

## Documentation guidelines

Wiki changes are committed and pushed separately in `VCC_3.wiki` on its `master` branch.

Keep these four files in the root of the separate `VCC_3.wiki` repository:

1. `Home.md`
2. `02-Installation.md`
3. `03-Usage.md`
4. `04-Contributing-and-Credits.md`

Maintain the shared navigation at the top and the previous/next links at the bottom. Link to the rendered GitHub Wiki page URLs without `.md`, while keeping `.md` on the actual filenames. Preserve section anchors when linking to a heading.

When renaming a page or heading, update every affected link. Keep setup assumptions and feature status accurate as the implementation develops.

## Credits

| Role or contribution | Credit |
| --- | --- |
| Student project owner | Fausto Gonzalez |
| Fictitious client | Pizza Planet Express, as supplied in the Assignment 3 client brief |
| Client concept and requirements | Assignment 3 brief |
| Wiki drafting assistance | OpenAI ChatGPT; final review and adaptation by the student |

Pizza Planet Express is a fictional educational project. No affiliation with an existing restaurant or entertainment brand is claimed.

### Third-party assets and tools

No external images, fonts, or code packages are bundled with these four wiki pages. Emoji are used as text.

When adding third-party assets to the application, record the asset name, creator, source URL, license, and any required attribution here. Credit collaborators for their actual contributions, and list tools and libraries once they are selected.

### Licensing

No project license was supplied with the brief. Consult the repository's license file, if one is added, before reusing or distributing its code and assets. Third-party materials retain their own license conditions.

---

**Previous:** [← 3. Usage](https://github.com/fausto-gonzalez/VCC_3/wiki/03-Usage)  
**Return to start:** [1. Home →](https://github.com/fausto-gonzalez/VCC_3/wiki/Home)
