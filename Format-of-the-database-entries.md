On this page we provide some practical information about the format of data files.

### Header

Each entry (data file) starts with the header providing essential information about the space, poperty or theorem
allowing it to be used in the deduction engine. Header starts and ends with the line containing just `---`.
Usually after the header there is also a blank line in the file.
In general, any entry in the header starts with name ended by a colon and the value after an abligatory space.
The important part is that the **identifiers have to exactly match** the respective **file names**.
While the address `https://topology.pi-base.org/spaces/S4` means the same as `https://topology.pi-base.org/spaces/S000004`, writting
`S4` as a space identifier in a database entry will cause an error. A correct identifier always consists of a letter and 6 digits.

### List of references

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

**Note** that both items for the reference (`name` and `doi`/`zb`/`mathse`/...) have to share the same size of indent.

### Links and references in the main text

Sources can be referenced in text by providing it in **double brackets** `{{type:id}}`.
Do not put space after the colon. You do not use quotation marks there as well.
E.g. `{{zb:0386.54001}}` is the way to insert a link to *Counterexamples in topology* to the text.
**References** cited in main body **should appear on the list in the header**.

In the text you can refer to other spaces/properties/theorems by typing `{S25}`, `{P53}` or `{T89}` (in **single backets**).
Refering to spaces known to $\pi$-Base via links of this form is preferred over typing their names.
You can cite also the fact whether certain space satisfies given property by using `{S64|P133}`.

To add other link you can use general Markdown notation `[link text](https://the.url/address)`. The common use of it is to
reference $\pi$-Base search, like in [Theorem 746](https://topology.pi-base.org/theorems/T000746) or [Theorem 773](https://topology.pi-base.org/theorems/T000773). We use link of the form `[(Explore)](...)`.
 

You can **test the links** of all (supported) types in the [preview window](https://topology.pi-base.org/dev/preview). It does not allow you to test the header (e.g. the `refs:` section), though.


### File organisation

It is quite straightforward and intuitive. Currently most (if not all) new files are created by copying
and modifying the existing ones. The most common mistake is probably forgetting about unifying file name with the respective identifier.

#### Properties
Properties (types of traits) have their files in `properties` folder of the repository.
File name is just property's identifier (`uid:`) with the `.md` extension.

```
---
uid: P000005
name: "$T_3$"
aliases:
  - Regular Hausdorff
  - T3
refs:
  - zb: "1052.54001"
    name: General Topology (Willard)
---

A space which is both {P11} and {P3}. 
Equivalently, a space that is both {P11} and {P1}.

Defined in 14.1 of {{zb:1052.54001}}.

----
#### Meta-properties

- The Kolmogorov quotient $\text{Kol}(X)$ is {P5} iff $X$ is {P11}.
- This property is hereditary.
```
The meta-properties section is optional.
More about these entries you can find [here](https://github.com/pi-base/data/wiki/Conventions-and-Style#meta-properties).


#### Theorems
Each theorem has its own file in `theorems` folder. They do not have names or aliases but the statement consisting of `if:` and `then:` parts.
If there is only one assumption, we do not need `and:` operator (example: `theorems/T000012.md`).

```
---
uid: T000456
if:
  and:
    - P000057: true
    - P000078: false
then:
  P000181: true
---

By definition.
```
The above example is [the theorem](https://topology.pi-base.org/theorems/T000456) that *countable* (P57) and *not finite* (P78) is *countably infinite* (P181).

#### Spaces
Are represented by subfolders of the `spaces` directory. Folder's name has to equal spaces' id.
The description is provided in the file named `README.md` which is very similar to definition of property.
For spaces appearing in *Counterexamples in topology* the optional entry `counterexamples_id:` appears.

#### Traits
Information whether a space has certain property is provided in a file stored in the subfolder `properties` of the spaces' folder.
The entry deciding property no.3 for space no.99 has to be stored in the file `spaces/S000099/properties/P000003.md`.
Parameters `space:` and `property:` have to exactly match ids of the space and the property, respectively.
The latter also coincides with the file name (without extension). 
```
---
space: S000064
property: P000026
value: true
refs:
- zb: "0386.54001"
  name: Counterexamples in Topology
---

$D$ is countable and dense.

See item #3 for space #72 in {{zb:0386.54001}}.
```
