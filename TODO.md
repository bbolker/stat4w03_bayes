# TODO

## Skeptical priors

- Look further into Harrell's definition of a "skeptical" prior. He gives it informally in the [datamethods thread](https://discourse.datamethods.org/t/what-are-credible-priors-and-what-are-skeptical-priors/580): mean 0 on the log scale, with the variance chosen so that P(large effect), or P(effect < 1/that), is about 0.05.
    - Does it match Spiegelhalter et al.'s definition [@spiegelhalterBayesian1994]?
        - Their version sounds like "5% probability of an effect larger than the SESOI", which seems quite strong if the SESOI really is the *smallest* effect size of interest. Check what their reference effect actually is: is it the smallest effect of interest, or the effect the trial was designed/powered to detect (the alternative hypothesis)?
    - Does Harrell give other examples or versions elsewhere online? Places to look:
        - Bluesky posts
        - fharrell.com blog posts
        - course notes (BBR, RMS)
        - his GitHub notes ([harrelfe/skills](https://github.com/harrelfe/skills), `bayes/references/priors.md`)
    - Does @leeEmbracingBayesianMethods2026 (Lee, Harrell, LaVange and Spiegelhalter) discuss skeptical priors?
- Cite in README: @spiegelhalterBayesian1994; maybe also Greenland's log-F papers (@greenlandGeneralized2003, @greenlandPrior2007, @greenlandBayesian2009)

## SESOI terminology (not really for this course)

- Find alternative terms for "smallest effect size of interest" (SESOI)

## Housekeeping

- Zotero duplicates to merge: "Introducing the Metalog Distributions" (item 33229 plus a later import); Greenland & Mansournia 2015 (items 270 and 1808)
- Zotero item types: change the two Keelin OSF preprints (2021, 2023) from "Document" to "Preprint"
- Spiegelhalter et al. 1994 entry has only the first page (357); find the full page range
- Check that the Better BibTeX key of the Zotero item for Greenland 2007 (item 32924) matches `greenlandPrior2007` in `bayes.bib`
