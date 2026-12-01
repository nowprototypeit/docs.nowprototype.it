# Now Prototype It Documentation

This is the repository for the documentation of Now Prototype It.

If you think the documentation could be clearer or more complete, please [raise an issue](https://github.com/nowprototypeit/nowprototypeit/issues) or submit a pull request. Thank you!

## Contributing

This repository uses topic-based authoring for documentation structure, and Docusaurus to generate the documentation site.

### Running locally

To run the documentation locally from this repo, open a terminal at the root and run:

```bash
npm run dev
```

### Adding new pages

To add a new page:

1. Create a new `.md` file in the `/docs` directory. Pages must be named in kebab-case. For example `my-new-page.md`.
2. Write your content in Markdown.
3. Add the page to the apppropriate space in `sidebars.js`, to make sure it appears in the sidebar.
4. Run the docs locally to validate that your changes work.

When adding new pages, please organise content so that it's easy to move and rename in future if needed.
