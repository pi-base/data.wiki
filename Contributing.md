You'll need to log in or [join GitHub](https://www.github.com/join/) to contribute.

## Discussions

Not sure where to begin? Head over to our [Discussion board](https://github.com/pi-base/data/discussions) and start a new thread!
We're always happy to have new community members join the conversation.

[Here is the thread for discussing these guidelines in particular.](https://github.com/pi-base/data/discussions/322)

## Opening an Issue

If you have a specific improvement you'd like to see made to the pi-Base, you can always
[open an Issue](https://github.com/pi-base/data/issues) that includes the following information:

- All spaces/properties/theorems related to your improvement, including their IDs (e.g. S012345).
  Links to <https://topology.pi-base.org> are encouraged.
- A description of the changes you'd recommend.

After discussion of your suggestion, any contributor can make a "Pull Request" (see below) to
implement your improvement. 

## Make a Pull Request

To add a pull request implementing any changes to the repository, [fork](https://github.com/pi-base/data/fork)
this project to your own account, which creates a copy of <https://github.com/pi-base/data/> to
something like <https://github.com/StevenClontz/pibase-data/>.

The easiest way to edit your fork of the repository is to use GitHub.**dev**.
For example, if your fork is located at <https://github.com/StevenClontz/pibase-data>, you can either edit the URL to say
<https://github.dev/StevenClontz/pibase-data> (note the `.dev`), or press the period key on your physical keyboard
while viewing the repository to be redirected automatically. This opens a file editor in your web browser where you can make
whatever changes you'd like. Then you can "commit & push" those changes to your fork.

![image](https://github.com/pi-base/data/assets/1559632/3306fed3-9ac0-4b47-845b-feb6b324dc5f)

When editing, be sure to review [our conventions](https://github.com/pi-base/data#conventions) on notation
and naming, and read below on information about references, our review criteria, etc.

Once you're happy with your changes, you can
[open up all pull request for review](https://help.github.com/articles/creating-a-pull-request-from-a-fork/).
Then one of our volunteer reviewers will check your work and discuss the proposed changes
and any required effort necessary before they can be merged into the main data repository.

## References

Contributions should generally reference a peer-reviewed publication, along with a Mathematical Reviews link
or DOI link. Sometimes Wikipedia references are also appropriate.

pi-Base is not a forum for peer review, so
to contribute improvements not directly reflected in the literature, we encourage you to ask (and self-answer
if necessary) an appropriate question on either <https://math.stackexchange.com/> or <https://mathoverflow.net/>,
and use that as your citation.

## Managing pull request branches

Currently the pi-Base automatically compiles a preview of each branch on the `pi-base/data` repository.
This does not include branches opened on forks of the repository (to prevent compiling untrusted data which
could have unwanted or illegal content). So after a pull request is seen to be legitimate, a reviewer
may duplicate the content of a pull request to a new branch via these steps.

First, use GitHub.dev to open the pull request.

![image](https://github.com/pi-base/data/assets/1559632/1d3446a9-ae93-45d1-b815-17ca87de5e9a)

![image](https://github.com/pi-base/data/assets/1559632/b72ad1a2-a7eb-4a9f-b851-e4446297d239)

Then use the bottom toolbar to create a new branch based on the PR.

![image](https://github.com/pi-base/data/assets/1559632/a5a1e93f-da85-4b4a-a6c7-b286cdf56b6e)

Back at github.com you can see the new branch and confirm it compiled.

![image](https://github.com/pi-base/data/assets/1559632/6992fd49-87f9-4e2f-b557-6a60845d8369)

![image](https://github.com/pi-base/data/assets/1559632/4aa18441-d3f0-4ddb-93c7-b8310dd13dc8)

You can now also use the new branch name you created to preview the pull request at
https://topology.pi-base.org/dev

![image](https://github.com/pi-base/data/assets/1559632/7a7e425c-3930-4b90-b449-2140afe72850)

![image](https://github.com/pi-base/data/assets/1559632/2e1f838a-d449-46b1-b5ed-54ba26cc1fe6)

At this point, you can approve and merge the original pull request, request that the contributor
make changes to their pull request, or close their pull request and re-open a new pull request
with the branch owned by pi-base to continue the contribution there (where it will be
built and previewed).

## Reviewing Checklist

The golden rules:

- New volunteers should be especially encouraged and thanked for their contributions.
- Contributions that add verifyable mathematical knowledge to the pi-Base with appropriate
  references should be merged as soon as possible.
  - If the PR could nonetheless could be improved (e.g. a better choice of naming, a more
    useful description), those improvements should be proposed in a separate issue/PR
    (whether by encouraging the original contirbutor, or directly by the reviewer).
- If minor errors (e.g. typos) are found, the reviewer can edit the PR
  directly before accepting and merging the PR.

Contributions that edit/add a "trait" (pair of an existing space/property) are typically acceptable
unless the trait is already deduced by existing theorems.

Since there are infinitely-many possible spaces and properties, the introduction of new spaces and
properites have a higher bar to meet. Likewise, we have some requirements on new theorems in order
to ensure high-quality automated deductions.

### Requirements for a new property

- The property should be of interest to researchers, whether it appears in the peer-reviewed literature
  or another scholarly venue such as MathOverflow.
- The contribution should also include added traits and/or theorems that allows the pi-Base to deduce
  whether or not this property holds for multiple spaces.

### Requirements for a new space

- The space should be of interest to researchers, whether it appears in the peer-reviewed literature
  or another scholarly venue such as MathOverflow.
- The space should generally provide an example/counter-example that is not currently represented
  in the pi-Base (e.g. it is a space that is X and Y but not Z, and the pi-Base does not already
  know of such an example). So the contribution should include sufficient traits/theorems to
  provide this.

### Requirements for a new theorem

- The thoerem should be of the form `AND(list of props) => prop`.
  - Tip: a theorem of the form `P or Q => R` can be split into two theorems `P => R` and `Q => R`.
    Likewise `P => Q or R` and be rewritten as `P and ~Q => R`, and so on.
- The theorem should not be deducible from existing theorems.
  - Tip: if the theorem `P and Q => R` can be deduced, a search for `P and Q and ~R` in pi-Base
    will point this out.
- If a new theorem makes other theorems redundant, consider whether the other theorems should instead
  be edited to be generalized.

## Reviewers

These are our current reviewers. Please feel free to contact us with any questions
via our [Discussion board](https://github.com/pi-base/data/discussions).

- Chris Caruvana, @ccaruvana
- Steven Clontz, @StevenClontz
- Patrick Rabau, @prabau
- Lynne Yengulalp, @lyengulalp

## Licensing

The copyright of all data in this repository - including any merged user contributions -
is owned by Steven Clontz and James Dabbs and licensed for free public use under
[CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).
Please see [LICENSE.md](https://github.com/pi-base/data/blob/master/LICENSE.md) for details.