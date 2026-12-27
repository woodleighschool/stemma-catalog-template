# stemma-catalog-template

A starter [Stemma catalog](https://woodleighschool.github.io/stemma/catalogs) with a few apps configured for a local [Munki](https://www.munki.org/munki/) repository.

## First Plan

With [mise](https://mise.jdx.dev/) activated, preview a single package for the `testing` catalog in `munki-repo/`.

```sh
mise trust
mise install --locked github:woodleighschool/stemma
mise run check
stemma update MacSoftware/epson-drivers
stemma plan MacSoftware/epson-drivers
```

Keep the [definitions](software/) you need, run `stemma update` and commit `stemma.lock/` with them.

[Publishing](https://woodleighschool.github.io/stemma/publishing) | [Catalog Skill](https://woodleighschool.github.io/stemma/commands#agents)
