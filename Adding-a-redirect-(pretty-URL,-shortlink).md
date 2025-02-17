To create a redirect (pretty URL), for instance from `rladies.org/form/awesome-thing` to `horribly-long-random-airtable-link-that-we-might-change-anyway`, 

- create a Git branch.
- use the [redirect archetype](https://github.com/rladies/rladies.github.io/blob/main/themes/hugo-rladies/archetypes/redirect.md).
- fill it.
- save it under the correct name and location, for instance `content/form/awesome-thing.md` for `rladies.org/form/awesome-thing`.
- optional: test it locally.
- open a PR, test the redirect in the preview: `rladies.org/form/awesome-thing` should redirect to `horribly-long-random-airtable-link-that-we-might-change-anyway`.


When sharing a form link, please use `rladies.org/form/awesome-thing`, **not** `horribly-long-random-airtable-link-that-we-might-change-anyway`.