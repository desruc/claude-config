---
name: pr-description
description: Write or edit a pull request's title and description. Use before running `gh pr create` or `gh pr edit` with a title or body, and whenever drafting pull request text for a reviewer.
---

# Pull request descriptions

A description tells a reviewer why this code is landing and what shape it has. The diff shows how each change was made, so the description sets the scene, gives the reason, outlines the change, and stops.

## Title

A Conventional Commits type followed by a plain descriptive sentence, such as `fix(auth): reject expired tokens`. Leave the type off if the repo sets `claude.conventionalPrTitles` to false in its git config.

## Shape

Use these parts in this order, and leave out any that have nothing to say:

1. **Background.** The situation a reviewer needs before the change makes sense, written for someone who hasn't seen the ticket. Give the reason the work is happening now: a deprecation, a bug and who it affects, a team convention, or a decision the team made. Describe what broke and who it affected, not the mechanics of how the code got there. The best reason often isn't in the code or the ticket. If you don't know it, ask me before drafting, or leave a placeholder if you can't ask.
2. **Summary.** Open with "This PR..." and sum up the change in a sentence or two, with why it's landing. Mention a design decision only where a reviewer would otherwise ask about it, and give the reason in a clause.
3. **Changes.** When the PR is a handful of targeted changes, list them under `## Changes`. Each bullet names one high-level change the way you'd describe it to a reviewer, in one or two short sentences. Add what the change means for the reviewer when that isn't obvious, and leave it off when it is. The list shows the shape of the PR. It doesn't follow the commits, and it names files, types and settings only when that name is the change. A detail that only matters to one bullet can go in a sub-bullet. When the change is one idea, or its parts only make sense together, keep it as prose in the summary and leave this section out.
4. **Side effects and limitations.** Short prose. Sum up side effects as a verdict ("a few minor changes in output, but nothing that should stop us from upgrading") rather than listing them. Say what this doesn't cover, so the description doesn't imply a complete fix. If a later PR in the stack covers it, say so in a clause ("happens in the next PR").
5. **Verification.** Under `## Verification`, the checks a reviewer can't see in CI, in one or two first-person lines. Say who ran each check ("I had Claude build a small console app..."), and say what wasn't checked. Leave out anything CI already shows, such as test counts.
6. **Stack.** When this PR has to ship together with others, end with a list of them under a line saying what they ship towards. Put "This PR" in its slot:

   > This is the second of three PRs that need to merge before we cut a new release:
   > - #41
   > - This PR
   > - #43

   The list covers the PRs that ship together, which isn't always the chain of base branches. Leave out rebase, retarget and CI-targeting details.
7. **Closing line.** Any line my other instructions require, such as a ticket reference, comes last.

A small PR can be a sentence of background and a sentence of what the PR does.

`## Changes` and `## Verification` are the only headings. Use a GitHub callout (`> [!NOTE]`, `> [!IMPORTANT]`) only for something a reviewer must see even if they only scan the description, such as a risk, a manual step or a behaviour change.

If the repo has a pull request template, fill in its sections in this style.

## Sentences and paragraphs

Write it the way you'd explain the change to a teammate. A sentence makes one point, and that point can carry its reason or its consequence. Words like "so", "because" and "but" link one sentence to the next, and they're what make the text flow. Avoid sentences that string several separate facts together with commas, because readers skim past them.

Start a new paragraph when the subject changes. Most paragraphs are two to four sentences, and a limitation can sit on its own in one. A paragraph longer than that is usually covering two subjects.

Too dense:

> A filled title comes from a commit subject, and since commit subjects here are plain sentences with no type prefix, the PR ended up with a non-Conventional title that becomes the commit on a squash merge.

Too choppy:

> A filled title comes from the commit subject. Commit subjects here have no type prefix. The title becomes the commit on a squash merge.

Better:

> A filled title is copied from the commit subject, and commit subjects here have no type prefix. On a squash merge, that title becomes the commit on main.

Prefer plain words ("rely on", "swap", "break") and plain explanations. "The OS picks a free port and nothing can grab it first" beats "the OS assigns the port at bind time and nothing can take it between choosing and binding".

## Examples

A draft that needed cutting:

> The test projects were still on xUnit 2, for no deliberate reason. xUnit v3 ships under a new package ID (`xunit.v3`), so Renovate never offered the move. We want v3 now because publishing the specification tests as a Native AOT executable needs it, and that comes later as part of adding Native AOT support to the provider.
>
> This PR moves both test projects to xUnit v3 running on Microsoft.Testing.Platform (MTP) instead of VSTest, with no AOT features turned on. From 4.0, `xunit.v3` defaults to MTP, and on the .NET 10 SDK `dotnet test` refuses to run such a project through VSTest. The SDK only uses MTP when `global.json` opts in, and that setting applies to every test project in the repo.
>
> `Microsoft.NET.Test.Sdk` and `xunit.runner.visualstudio` stay, because xUnit recommends keeping them until every IDE we use runs tests through MTP, and they don't interfere with it. `coverlet.collector` is removed, since it's a VSTest data collector that can't run under MTP and CI never collected coverage. CI now reports through GitHubActionsTestLogger's MTP extension with `--report-github`. The tests also pass xUnit's cancellation token to cancellable calls, which v3's analyzer warns about.
>
> Locally, all 305 tests pass (234 unit and 71 specification), the same count as on xUnit 2, both through `dotnet test` and through VSTest directly. With the GitHub Actions environment simulated, the CI test command writes the step summary, and when tests are made to fail it emits an `::error` annotation per theory case with the full case name. This PR's own run is the first time the new command runs on a real GitHub runner.
>
> xUnit v3 formats some theory arguments differently, so a few test names change. Long string arguments are now cut at 50 characters before escaping rather than after, and an emoji argument shows as itself instead of as escape codes. All specification case names are unchanged. A filtered `dotnet test` now also exits with code 8 when a project matches no tests.

The same PR after editing:

> xUnit 2 was deprecated on NuGet in January 2025 and only gets security fixes. It has been on our Renovate dependency dashboard ever since.
>
> This PR moves both test projects to `xUnit v3` running on Microsoft.Testing.Platform (MTP) instead of VSTest. This is because `xunit.v3` defaults to MTP, and on the .NET 10 SDK `dotnet test` refuses to run it through VSTest. We use MTP in our main product, and its developer docs say never to re-add VSTest packages.
>
> There are a few minor changes in output, but nothing that should stop us from upgrading.

The draft's background explained where the PR sat in a plan. The edit gives a reason a reviewer can check (the deprecation) and a team convention the draft couldn't have known. The package changes and test-name differences became a one-line verdict, and the verification paragraph went because CI shows it.

A PR with a list of changes, in a stack:

> #41 makes the provider safe to trim and compile with Native AOT, but nothing in CI runs the provider once it's compiled that way. A change that brought back reflection-based JSON would pass every existing test and only break for apps published with Native AOT.
>
> This PR publishes the specification tests as a Native AOT executable and runs it in CI after the normal tests and before packing, so a regression blocks the package.
>
> ## Changes
>
> - The project moves to `xunit.v3.aot` and sets `PublishAot`. Trim and AOT warnings fail the publish, including ones from dependencies.
> - `PublishAot` also applies Native AOT's runtime settings to `dotnet test`, so the specification tests always run with reflection-based JSON turned off.
> - The executable runs with `--report-github`, so a failing case gets its own annotation, as in the normal test run.
> - The README and CONTRIBUTING now describe the AOT support and how to run the AOT tests locally.
>
> ## Verification
>
> - I checked `--report-github` by setting `GITHUB_ACTIONS=true` locally, and it annotated a fixture I'd broken on purpose.
>
> This is the last of three PRs that need to merge before we cut a new release:
> - #41
> - #42
> - This PR

Each bullet is a sentence or two naming a change, plus what it means for the reviewer when that isn't obvious. None of them mention the warning codes or MSBuild properties behind the change. Verification covers the one check CI can't show.

## Leave out

- Commit-by-commit walkthroughs, file lists and implementation detail. Keep a detail only if the reviewer would approve differently without it.
- Headings other than `## Changes` and `## Verification`, and bold labels.
- Ticket numbers as explanations. Say what the work enables instead ("lets the settings page build on it").
- Pull requests someone else authored, unless one is the reason for this work. Mentioning a PR can ping its author.
- Em dashes, "not X but Y" contrasts, staged openers ("Quick note:") and closing lines that restate the point.

## Revising

When revising a description, cut before you add. A revision that makes it longer needs a reason. Check that every claim, especially in Verification, still holds for the latest commit.

## Facts and opinions

Only state facts you've verified, such as the cause of a bug or how often it happens. If the description needs something you haven't checked, or a view I haven't given, ask me rather than guessing. If you can't ask, leave a clear placeholder like `[why is this landing now?]` and tell me it's there.

Before handing the description over, apply the humanizer skill (if installed) in embedded mode.
