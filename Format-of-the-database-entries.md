On this page we provide some practical information about the format of data files.

### Header

Each entry (data file) starts with the header providing essential information about the space, poperty or theorem
allowing it to be used in the deduction engine. Header starts and ends with the line containing just `---`.
Usually after the header there is also a blank line in the file.
In general, any entry in the header starts with name ended by a colon and the value after an abligatory space.
The important part is that the **identifiers have to exactly match** the respective **file names**.
While the address `https://topology.pi-base.org/spaces/S4` means the same as `https://topology.pi-base.org/spaces/S000004`, writting
`S4` as a space identifier in a database entry will cause an error. A correct identifier always consists of a letter and 6 digits.

### References

Below the fundamental parameters of the entry, there often are references, introduced by the `refs:` label.
Each citation on the list starts with `-` and consists of two lines. The `name:` property is self-explanatory.
For books and articles it is recommended to indicate the author(s) and year of publication in parentheses (e.g. `General Topology (Engelking, 1989)`).

$\pi$-Base accepts the following types of links:
* `doi:` DOI identifiers (the part after `https://doi.org/`) 
* `mr:` review number from [MathSciNet](https://mathscinet.ams.org/). Note that you should **remove leading zeros**.
* `zb:` [zbMath](https://zbmath.org/) identfier. In the header it should be in **quotation marks** (e.g. `zb: "0386.54001"`). Since zbMath is an open access database it is **recommended** form of citation, whenever possible. DOIs are acceptable if they are not linked on zbMath and provide a download of the text.
* `wikipedia:` name of a Wikipedia page, e.g. `Group_(mathematics)`. The name convention is `name: Group on Wikipedia`.
* `mathse:` numbers of questions/answers on [Mathematics StackExchange](https://math.stackexchange.com/).
Decide whether you cite the question or the answer and pick the appropriate number. For an answer the `name:` has commonly the form `Answer to "To be, or not to be?"`. Number of an answer can be found by clicking *Cite* underneath.
* `mo:` [MathOverflow](https://mathoverflow.net/) questions/answers. The same rules as above apply.

There is no general `url` or `href`.

### Links and references in the main text

Sources can be referenced in text by providing it in **double brackets** `{{type:id}}`. Do not pus space after the colon. You do not use quotation marks there as well. E.g. `{{zb:0386.54001}}` is the way to insert a link to *Counterexamples in topology* to the text.

In the text you can refer to other spaces/properties/theorems by typing `{S25}`, `{P53}` or `{T89}`.
Refering to spaces known to $\pi$-Base via links of this form is preferred over typing their names.
You can cite also the fact whether certain space satisfies given property by using `{S64|P133}`.

You can **test the links** of all (supported) types in the [preview window](https://topology.pi-base.org/dev/preview). It does not allow you to test the header (e.g. the `refs:` section), though.


### File organisation

*Under construction. It is quite slef-explanatory, though.*

#### Properties

#### Theorems

#### Sapces

#### Traits



### Notation advices

- Whenever dealing with intervals and **pairs** (tuples), the latter should be better denoted by $\langle x, y\rangle$ (`\langle` and `rangle`) than $(x,y)$.
If there is no need to care about the intervals, standard pair notation can be used.
- For open covers the `\mathscr` font is commonly used.