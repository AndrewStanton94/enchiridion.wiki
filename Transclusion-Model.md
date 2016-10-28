Following Nelson's original design, content will be kept separate from the description of the transclusion structure.
My equivalent of the Edit Decision List (EDL) will be implemented with json. This will be easy to navigate and will support metadata.

The links will return either a nested transclusion list or content.

# Block Components
## Type
### standard
This will contain content created by an author of the document.

Represented by the `p` tag.

Leaf node

### transclusion
Quoting data from other sources.

Represented by the `blockquote` tag.

### parallel **Partial**
For streams that can be read in parallel.

Need to handle nesting.

*Child elems need more flexbox styling.*

Represented by

    section #parallel
        section

# Inline components
Would this be useful?

# Data
Handle a string.

Need to handle multiple options
Use [mimetypes](https://www.sitepoint.com/web-foundations/mime-types-complete-list/) and [language codes](https://en.wikipedia.org/wiki/Language_code)
Likely to use ISO 639‑3 
