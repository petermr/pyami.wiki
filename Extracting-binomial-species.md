# Binomial species

## background
The majority of species are mentioned in full once (e.g. in abstract or introduction) and then abbreviated. Example:

From ../CEVOpen/searches/oil186/PMC5132230/fulltext.pdf

>Toxicity on <i>Artemia salina</i> essential <i>Aeollanthus suaveolens</i> oil
>The toxicity test on <i>A. salina L.</i> is widely used in bioassay due to be fast, reliable, and low cost.
>Furthermore, the <i>A. salina</i> toxicity, shows good correlation with antitumor activities [27], pesticide
...
>Table 3 shows the mean mortality readings held in the 24 hour period the cytotoxic activity
>of essential oil from <i>A. suaveolens</i> sheet. 

## problem
The abbreviations <i>A. salina</i>  and  <i>A. suaveolens</i> have to be correctly expanded every time they are mentioned (The "A." is ambiguous and we have to replace it by the correct genus in each case. In this paper I think there are only 2 confusable species.

Another example:

>Background: The plants belonging to the Ocimum genus of the Lamiaceae family are considered to be a rich source
>of essential oils which have expressed biological activity and use in different area of human activity. There is a great
>variety of chemotypes within the same basil species. Essential oils from three different cultivars of basil, <i>O. basilicum var.
>purpureum</i>, <i>O. basilicum var. thyrsiflora</i>, and <i>O. citriodorum Vis.</i> were the subjects of our investigations.

Here we have to translate <i>O. basilicum</i> and <i>O. citriodorum</i> to their full names, neither of which is given. The genus can be identified as <i>Ocimum</i>.

or

>The yeasts (<i>Candida albicans WT-174</i> isolated
>from infected vaginal microbiota of hospitalized
>patients (clinical strain) and <i>Debariomyces hansenii</i> ...

with later:

>MIC of <i>O. x citriodorum</i>
>against <i>D. hansenii</i> and <i>C. guillermondii</i> were 1.56 and
>3.125 μL/mL, respectively (see Fig. 1).

# strategy


* extract all italic phrases , retaining the order.
* filter those which may be species or abbreviations.
* create heuristics to apply previous genus names to later abbreviations.

# method
* use `pyami` to extract all italic phrases. Should be possible using:
- `filter` with `XPath` (needs writing)
- `output` to a concatenated list (preserve order)
* for each abbreviatjon note species and genera *earlier*
* make mapping of abbreviations to possible genera
* if mappings are 1:1 resolve ambiguities
* If not, look up possible binomials in wikidata. If absent, abort.

# TODO
* write XPath filter in `pyami`
* create namespace in `Ctree` for extracted species
* create `CProject` aggregate of common species abbreviations (e.g. `E. coli`)

# TESTS
* extract italic phrases (schematic only - the details will refine)
````
pyami -p ${oil26} \
    --glob "*/sections/**/*_p.xml" \
    --filter "xpath('.//italic') \
    --combine list \
    --output ${home/italic/list.xml} \
````
