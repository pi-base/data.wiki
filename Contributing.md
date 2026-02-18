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
whatever changes you'd like. 

It's good to change the branch name from `main` to something like
`UserName/describe-your-contribution`. (Please do not use the `|` character or anything else
that is not allowed in a Windows filename.)
Then you can "commit & push" your changes to that branch on your fork.

![image](https://github.com/pi-base/data/assets/1559632/3306fed3-9ac0-4b47-845b-feb6b324dc5f)

When editing, be sure to review [our conventions](https://github.com/pi-base/data#conventions) on notation
and naming, and read below on information about references, our review criteria, etc.

Once you're happy with your changes, you can
[open up all pull request for review](https://help.github.com/articles/creating-a-pull-request-from-a-fork/).
Then one of our volunteer reviewers will check your work and discuss the proposed changes
and any required effort necessary before they can be merged into the main data repository.

After you've made one or two contributions, you will likely be invited to make branches directly
on the pi-base/data repository, so they are available to preview using https://topology.pi-base.org/dev

## Labels

We encourage the use of labels for pull requests and issues. Namely, if you add a space, it is good to add the ```space``` label and so on.

The ```easy``` label is meant for pull requests that can be reviewed quickly, for example: Fixing typos, add some simple traits, add a theorem which is immediate from the definitions, etc..
In particular, the ```easy``` should **not** be applied when adding a new space or property or some proof needs outside reading (i.e. references a paper).

## References

Contributions should generally reference a peer-reviewed publication, along with a Mathematical Reviews link
or DOI link. Sometimes Wikipedia references are also appropriate.
The recommended form of reference to a publication is [zbMath](https://zbmath.org/) link.

pi-Base is not a forum for peer review, so
to contribute improvements not directly reflected in the literature, we encourage you to ask (and self-answer
if necessary) an appropriate question on either <https://math.stackexchange.com/> or <https://mathoverflow.net/>,
and use that as your citation.

## Reviewers

Once you have been invited to help maintain the pi-Base (usually after one or two accepted pull requests)
you are also welcome to help review new contributions!

Info for reviewers is at [this page](https://github.com/pi-base/data/wiki/Reviewing). 

## Licensing

The copyright of all data in this repository
is owned by Steven Clontz and James Dabbs and licensed for free public use under
[CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). By contributing to the pi-Base,
you agree that you grant Steven Clontz and James Dabbs an unlimited non-exclusive license
to use your contribution as part of the pi-Base data repository.
Please see [LICENSE.md](https://github.com/pi-base/data/blob/master/LICENSE.md) for details.

# AI Policy

The $\pi$-Base community has adopted the following policy on the use of AI/LLMs (adapted from [mathlib](https://leanprover-community.github.io/contribute/index.html#use-of-ai)'s policy):

Using artificial intelligence tools to generate code is becoming more and more common. While this can be practical, their use also poses ethical, ecological, legal and social concerns. We recognise that there are strong differences in opinion on this topic, and do not enforce a strict ban. That said, while individual action alone will not address these concerns, we ask you to consider the effects of your AI use and if it is truly necessary.

If you use artificial intelligence (such as, by using github's copilot mode, asking an LLM like ChatGPT or using an agent like Codex, Claude or Gemini), please explain this in the PR description. Explain which tool(s) you used and how you used it. This provides useful context for reviewers: tools make different mistakes than humans, so knowing this makes it easier to spot common errors.

In particular, submissions that are the unedited output of an AI tool will be closed without review. These tools should be used only to provide a starting point for a contribution, or possibly to help with editing. However, contributions should ultimately be the work of a human who understands and can vouch for their work.