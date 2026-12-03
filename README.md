# Ai4Testers feedback.

If you test our published work and find something, this is where it counts.
Every finding is read, reproduced against its Evidence, fixed in a named edition and credited to you, if you wish.

## What you can report on.

| Module. | What it covers. | Where it is published. |
|---|---|---|
| Paper. | "Drift Testing for Conversational AI", the method paper on Behavior Drift Analysis (BDA). | [Zenodo, all versions](https://doi.org/10.5281/zenodo.23861761). |
| Ontology. | The Ai4Testers Ontology for AI Behavior Testing, Core edition: terms, relations, rules, SHACL shapes and fixtures. | [Zenodo, all editions](https://doi.org/10.5281/zenodo.24354609). |
| Build Drift Bench. | The dataset of Baseline and New Answer pairs with their expected result words. | [Hugging Face](https://huggingface.co/datasets/Ai4Testers/build-drift-bench). |
| Product. | The Ai4Testers product, for its users. | [ai4testers.com](https://ai4testers.com). |
| Something else. | The website, the newsletter, the talks or anything that fits nowhere above. | [ai4testers.com](https://ai4testers.com). |

## How to report a finding.

1. Open [a new issue](../../issues/new/choose) and pick the module.
2. Fill in the form: one finding per issue, with the version or edition you checked.
3. Give the Evidence, so that anyone can reproduce it: the exact input, what you expected, what you got, and any file, fixture or screenshot that shows it.
4. Accept the [Feedback Terms](FEEDBACK-TERMS.md) in the form.

Comments are welcome on every issue, from the reporter and from anyone who can add Evidence.

## What happens next.

| Label. | What it means. |
|---|---|
| `status: new` | Not read yet. |
| `status: needs info` | We need more Evidence to reproduce it. |
| `status: confirmed` | Reproduced: the finding holds good on its Evidence. |
| `status: planned` | Accepted for a named edition, shown as the issue's milestone. |
| `status: fixed` | Fixed in a published edition, named in the issue. |
| `status: not planned` | Read and decided against, with the reason given in the issue. |
| `status: duplicate` | Already reported, linked to the first report. |

The kind of finding is labeled too: `type: error`, `type: gap`, `type: suggestion` or `type: question`.
The module is labeled `asset: paper`, `asset: ontology`, `asset: build-drift-bench`, `asset: product` or `asset: other`.

## Credit.

Reporters of confirmed findings may be credited by name in the edition notes.
Tell us in the form how you would like to be named, or leave it blank not to be named.

## Private reports.

Do not post confidential or personal data here: everything in this repository is public.
For anything private, write to ashwin.palaparthi@ai4testers.com.

## What this repository is not.

This repository holds feedback only.
The paper, the Ontology and Build Drift Bench are published on Zenodo and Hugging Face under their own licenses, and nothing here changes them.
Submitting feedback does not make you an author, co-author or owner of any Ai4Testers work; see the [Feedback Terms](FEEDBACK-TERMS.md).
