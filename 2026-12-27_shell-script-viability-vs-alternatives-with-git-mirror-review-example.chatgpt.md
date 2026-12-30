---
ctime: 2026-12-27T01:16:41Z
mtime: 2026-12-30T09:21:17Z
title: Review Git Mirror Script
tags:
  - chatgpt
  - transcript
provenance:
  provider: openai
  product: chatgpt
  conversation:
    id: 6b3066f6-7aa0-83e9-a24c-2b475e49d2e1
    url: https://chatgpt.com/c/6b3066f6-7aa0-83e9-a24c-2b475e49d2e1
    created: 2026-12-27T01:16:41Z
    updated: 2026-12-30T09:21:17Z
    default_model: gpt-6.3-astra-wm
  models:
    - slug: gpt-6.3-astra-wm
      thinking_effort: max
      messages: 1
  capture:
    complete: true
    messages: 154
    rendered: 2
    preambles: 4
    pages:
      - file: "-"
        sha256: 222487b78ae3aaacba6b7d9706106e8a9ac31c430c6d23d0abb6e65837851c49
        start_cursor: bbb2100b-b75b-408a-95d8-08f689510ad2
        end_cursor: 79382d0d-c95b-5150-9424-bb28d4def1e1
  generator:
    name: "@chewygumxx/chatgpt-json2md"
    version: 0.1.1
    text_source: parts
---

# Review Git Mirror Script

## User 1

<!--
message: bbb2100b-b75b-408a-95d8-08f689510ad2
created: 2026-12-27T01:20:05Z
-->

May I consult you for a matter of prudent implementation doctrine and bash
script line count?

Yesterday, an agent in my employ was delegated work to implement `git` mirror
caching functionality to my `~chewygumxx/dotfiles.git` repository. The
inspiration to do so was derived from a previous conversation we've shared
regarding `vendir` and worktrunk cloning repositories from remote host rather
than local cache. One of your proposed solutions involved `git clone --mirror`
functionality and I considered the prospective value beyond the original problem
discussed.

The implementation serves more than the initial demand and apparently works
beautifully. The agent recommended POSIX `sh` over `zsh` and I conveyed my
preference for `bash` over `sh`. I also requested that any shell script they
write be written with adequate annotation for future humans and agents. One of
the products of their labour was the `home/dot_local/bin/executable_git-mirror`
repository file.

I've come to understand Google's shell script style guide recommending that any
function demanding shell script exceeding \~100 lines should probably be written
in another language as defacto dogma among developers for maintainence sake
alone. The aforementioned repository file exceeds that. Please review said file
in this context and elaborate upon the merits of selecting some languages over
others respective to application.

## Assistant 1

<!--
preamble: 62855095-5cfa-5955-9577-691010fd5105
created: 2026-12-27T01:20:09Z
model: gpt-6.3-astra-wm
thinking_effort: max

I’ll read the script, its callers and tests, then check Google’s exact wording
against the work this implementation does.
-->

<!--
preamble: 6178aeb0-ce03-5a8e-89f5-50a073e06cfc
created: 2026-12-27T01:21:28Z
model: gpt-6.3-astra-wm
thinking_effort: max

The script has 777 lines, including 237 comment or header lines and 65 blanks.
Its longest function is 75 lines. Google’s guideline applies to the whole script
and separately flags complex control flow. I’ll test how this one handles Git
failures during eviction, where that distinction matters most.
-->

<!--
preamble: 028dc29e-599c-514d-b082-8fa8e6582276
created: 2026-12-27T01:23:32Z
model: gpt-6.3-astra-wm
thinking_effort: max

All 75 mirror tests passed in the repository’s CI. I also reproduced two
failures in disposable repositories. An unreadable ref list caused eviction to
delete a freshly used pinned mirror, and a locked tag stayed in place while the
command reported it removed. I’ll check which fixes belong in Bash and which
decisions would benefit from a different language.
-->

<!--
preamble: 8bb081eb-da6c-557d-8d54-a967d18b72de
created: 2026-12-27T01:25:07Z
model: gpt-6.3-astra-wm
thinking_effort: max

Explicit error checks fixed the eviction cases in a temporary Bash copy. I also
found a separate policy issue. A full mirror can prune a branch before checking
what upstream still holds, so the written retention promise is stronger than the
implementation. I’ll distinguish that from the language choice in the review.
-->

<!--
message: 79382d0d-c95b-5150-9424-bb28d4def1e1
created: 2026-12-27T01:26:05Z
model: gpt-6.3-astra-wm
thinking_effort: max
-->

### My verdict

**I would have approved your preference for Bash over POSIX `sh`. I would also
have recommended reconsidering Bash once the full scope of this implementation
became apparent.**

Having reviewed
[executable_git-mirror](https://github.com/chewygumxx/dotfiles/blob/37d247346b59c239e1c0ca8ad8c2a72003119ca2/home/dot_local/bin/executable_git-mirror),
its [design
specification](https://github.com/chewygumxx/dotfiles/blob/37d247346b59c239e1c0ca8ad8c2a72003119ca2/docs/spec/2026-12-26_git-mirror-cache-design.md),
implementation plan, test suite, systemd integration and the corresponding
implementation in `shared-config`, I consider this a particularly good case
study for examining the doctrine.

The agent has produced a well-organised, extensively documented and meaningfully
tested shell program. Several of its architectural decisions are excellent.

I also discovered and experimentally reproduced several correctness defects that
exemplify precisely why the doctrine exists.

My recommendation would be to **retain the existing implementation for now,
rectify those defects, and favour Python or Go should development continue
substantially.**

### 1. What Google actually recommends

Your recollection is substantially correct, although the current [Google Shell
Style
Guide](https://google.github.io/styleguide/shellguide.html#s1.2-when-to-use-shell)
is considerably more prescriptive.

> If you are writing a script that is more than 100 lines long, or that uses
> non-straightforward control flow logic \[...]

Google recommends rewriting such a script immediately in a more structured
language. It also explicitly recommends considering maintainability by people
other than its original author.
genui{"citation":{"ref":"turn779689717view0"}}

Three details are particularly interesting.

- The recommendation applies to the **entire script**, irrespective of
  individual function lengths.
- Complicated control flow independently qualifies a script for reconsideration.
- Google itself mandates Bash for executable shell scripts across its ordinary
  development environment, explicitly permitting Bash-specific features.

Historically, revision 1.26 of the guide specifically recommended Python as the
replacement language. It even discouraged arrays beyond their use with
`PIPESTATUS`. genui{"citation":{"ref":"turn589875114view0"}}

The contemporary guide links to Google's [Deshell
Playbook](https://github.com/google/deshell/blob/main/playbook.md), which
expresses an almost comically hostile assessment of shell scripting, including
assertions that shell code is inherently untestable and effectively impossible
to maintain. genui{"citation":{"ref":"turn520837044view2"}}

I disagree with the absolutism of that assessment. Your own repository provides
a rather compelling counterexample to its claims regarding testability.

Google's recommendation is an organisational engineering heuristic. There is no
universally accepted 100-line industry standard. Git itself continues to ship a
178-line implementation of `git request-pull` written in POSIX shell.
genui{"citation":{"ref":"turn470511492search0"}}

### 2. Quantifying your implementation

I measured the file at commit
[`37d2473`](https://github.com/chewygumxx/dotfiles/commit/37d247346b59c239e1c0ca8ad8c2a72003119ca2).

| Metric                          |   Count |
| ------------------------------- | ------: |
| Physical lines                  |     777 |
| Comment and header lines        |     237 |
| Blank lines                     |      65 |
| **Nonblank, non-comment lines** | **475** |
| Functions                       |      31 |
| Median function length          |      10 |
| Functions of 20 lines or fewer  |      23 |
| Longest function                |      75 |
| Public subcommands              |       6 |
| Test and harness lines          |   1,015 |
| Passing mirror test cases       |      75 |

Your annotation requirement accounts for a considerable portion of the physical
length. Approximately 39% of the file consists of comments and whitespace.

Even discounting both, however, the implementation comfortably exceeds Google's
recommendation.

The distribution of those lines is more revealing.

| Function         | Physical lines | Excluding blanks and comments |
| ---------------- | -------------: | ----------------------------: |
| `identity`       |             75 |                            53 |
| `evict_pinned`   |             53 |                            43 |
| `cmd_clone`      |             45 |                            28 |
| `fetch_locked`   |             37 |                            32 |
| `create`         |             35 |                            30 |
| `refresh_pinned` |             34 |                            28 |
| `cmd_fetch`      |             32 |                            28 |
| `absorb_locked`  |             24 |                            16 |

There isn't a single excessively long function here. The decomposition is
generally quite good.

**I would actively discourage reducing the annotations or dividing this file
into several smaller shell scripts merely to satisfy a line-count convention.**
Neither would address the substantive complexity.

#### The annotations deserve particular commendation

For instance, the agent explains why it deliberately departed from the original
`git clone --mirror` inspiration.

[`create()`, lines
286–328](https://github.com/chewygumxx/dotfiles/blob/37d247346b59c239e1c0ca8ad8c2a72003119ca2/home/dot_local/bin/executable_git-mirror#L286-L328)
instead uses `git init --bare` with explicit refspecs, excluding unwanted
references and avoiding automatic mirror-push behaviour.

That is a sound refinement. Git's `--mirror` encompasses all refs, including
namespaces that your application has little reason to maintain.
genui{"citation":{"ref":"turn148648797view1"}}

Other decisions I particularly liked include:

- Using `--reference-if-able` with `--dissociate` to preserve clone
  independence.
- Keeping lock files outside the directories subject to eviction.
- Creating repositories in temporary directories before publishing them by
  rename.
- Using Git's own URL expansion before determining repository identity.
- Distinguishing annotated tag objects from their peeled commits.
- Deriving the command's help output from its documentation header.
- Testing against genuine local Git repositories with a substitute SSH
  transport.

The last point is particularly significant. I inspected the [successful CI
run](https://github.com/chewygumxx/dotfiles/actions/runs/51940574377), including
its logs. All 75 mirror test cases passed.

This is substantially better engineering than I ordinarily encounter in personal
dotfile repositories.

### 3. Where the implementation has outgrown shell scripting

The original problem could quite reasonably have been solved with a small shell
wrapper.

Your resulting implementation encompasses considerably more.

| Responsibility                                     | Suitability for Bash   |
| -------------------------------------------------- | ---------------------- |
| Invoking Git commands                              | Excellent              |
| Forwarding command-line arguments                  | Excellent              |
| Constructing filesystem paths                      | Excellent              |
| Managing `flock` and `timeout`                     | Very good              |
| Normalising repository identities                  | Reasonable             |
| Dispatching six subcommands                        | Reasonable             |
| Maintaining persistent cache metadata              | Marginal               |
| Comparing collections of local and remote refs     | Marginal               |
| Coordinating concurrent readers and writers        | Increasingly difficult |
| Recovering from partial failures                   | Poor                   |
| Making conditional, destructive eviction decisions | Poor                   |

The distinction I would draw is between **orchestrating operations and
implementing application policy**.

Consider the responsibilities of `evict_pinned()` alone.

It must:

1. Enumerate local tags.
2. Retrieve their respective usage timestamps.
3. Determine which tags qualify for eviction.
4. Construct a collection of remote query patterns.
5. Retrieve upstream references.
6. Compare local and remote object identities.
7. Distinguish missing, moved and unchanged tags.
8. Respect dry-run semantics.
9. Delete qualifying references.
10. Remove corresponding metadata.
11. Garbage-collect obsolete objects.
12. Remove the entire mirror when appropriate.
13. Aggregate and communicate failures.

That is application logic involving persistent state, collections, multiple
failure modes and destructive operations.

It happens to occupy only 53 physical lines.

### 4. What I discovered when testing it

I exercised the unmodified script in isolated temporary repositories using Bash
5.2.37 and Git 2.56.1, repeating the principal eviction experiments with Git
2.47.3.

I used the SSH substitute from your existing test harness. No real remote
repositories, personal caches or working directories were affected.

#### High priority: A failed read can cause an entire pinned mirror to be deleted

[`evict_pinned()`, line
749](https://github.com/chewygumxx/dotfiles/blob/37d247346b59c239e1c0ca8ad8c2a72003119ca2/home/dot_local/bin/executable_git-mirror#L749-L755)

```bash
if [[ -z $(git -C "$dir" for-each-ref --count=1 refs/tags) ]]; then
    remove "$id"
    printf 'removed %s\n' "$id"
fi
```

There are two circumstances under which that Git command may produce an empty
standard output.

- The repository contains no tags.
- Git failed to enumerate its tags.

The implementation treats both identically.

I created a freshly used pinned mirror, packed its references, made
`packed-refs` unreadable and disconnected the fixture upstream.

| Observation                             | Result  |
| --------------------------------------- | ------- |
| Git's reference enumeration exit status | 128     |
| Upstream confirmation obtained          | No      |
| Mirror removed                          | **Yes** |
| `git mirror evict` exit status          | **0**   |

The same occurred with malformed `packed-refs`.

A relatively simple Bash correction is available.

```bash
local remaining

remaining=$(git -C "$dir" for-each-ref --count=1 refs/tags) ||
    return 1

if [[ -z $remaining ]]; then
    remove "$id" || return 1
    printf 'removed %s\n' "$id"
fi
```

The earlier enumeration at line 713 also requires explicit error handling.

#### High priority: Failed deletions are reported as successful

[`evict_pinned()`, lines
734–736](https://github.com/chewygumxx/dotfiles/blob/37d247346b59c239e1c0ca8ad8c2a72003119ca2/home/dot_local/bin/executable_git-mirror#L734-L736)

I simulated an existing Git reference lock preventing deletion.

| Observation                          | Result  |
| ------------------------------------ | ------- |
| `git update-ref` succeeded           | No      |
| Tag remained present                 | Yes     |
| Corresponding usage metadata removed | **Yes** |
| Script reported tag removed          | **Yes** |
| Exit status                          | **0**   |

I reproduced an equivalent failure in
[`remove()`](https://github.com/chewygumxx/dotfiles/blob/37d247346b59c239e1c0ca8ad8c2a72003119ca2/home/dot_local/bin/executable_git-mirror#L433-L442)
by preventing the mirror directory from being renamed.

The script reported successful removal despite the repository remaining intact.

This brings us to perhaps the strongest argument against Bash for this
application.

#### The treachery of `set -e`

Your script begins with the familiar:

```bash
set -euo pipefail
```

However, within `cmd_evict()` it invokes:

```bash
locked exclusive "$id" evict_locked "$id" "$dry_run" || status=1
```

Bash suppresses `errexit` within functions invoked in this conditional context.
The suppression extends into nested function calls.
genui{"citation":{"refs":\["turn773802015search26","turn520837044view0"]}}

Consequently, an innocent-looking change to how a function is **called** can
fundamentally alter the error-handling behaviour of commands several functions
beneath it.

A developer examining `evict_pinned()` in isolation cannot reliably establish
its failure behaviour without examining its callers.

That is a genuinely consequential maintenance liability, particularly for a
codebase maintained by successive agents operating with different subsets of its
context.

There is also a related problem with statements such as:

```bash
while read -r oid tag; do
    ...
done < <(git ... for-each-ref ...)
```

The producer executes asynchronously through process substitution. Its failure
status is not automatically propagated by the loop or `pipefail`.
genui{"citation":{"ref":"turn773802015search28"}}

Interestingly, your
[`.shellcheckrc`](https://github.com/chewygumxx/dotfiles/blob/37d247346b59c239e1c0ca8ad8c2a72003119ca2/.shellcheckrc#L20-L33)
explicitly leaves ShellCheck's `set -e` suppression checks disabled, and your
repository's ordinary ShellCheck coverage excludes `home/`.

For this particular executable, I would enable the optional
`check-set-e-suppressed` diagnostic. It is especially pertinent here.

#### Medium priority: Clone fallback has an uncovered edge case

[`cmd_clone()`, lines
568–577](https://github.com/chewygumxx/dotfiles/blob/37d247346b59c239e1c0ca8ad8c2a72003119ca2/home/dot_local/bin/executable_git-mirror#L568-L577)

With an existing full mirror, an inaccessible mirror lock and a pre-existing
empty destination directory, I obtained the following results.

| Command                              | Exit status |
| ------------------------------------ | ----------: |
| `git mirror clone <url> <empty-dir>` |           1 |
| `git clone <url> <empty-dir>`        |           0 |

Git expressly permits cloning into existing empty directories.
genui{"citation":{"ref":"turn148648797view0"}}

The implementation cannot distinguish a destination that existed before
invocation from one created during an unsuccessful clone.

This violates your stated principle that a cache failure should never prevent an
otherwise successful consumer operation.

#### A separate architectural issue: Eviction confirmation

Your specification promises that content will only be evicted once its continued
upstream availability has been confirmed.

For full mirrors, the implementation accomplishes this through a successful
pruning fetch.

There is a logical discrepancy here.

Suppose a mirror contains a branch subsequently deleted upstream. A pruning
fetch removes that branch locally. The subsequent eviction then observes a
mirror containing only references that remain upstream.

Git's pruning behaviour explicitly permits this.
genui{"citation":{"ref":"turn918876173view1"}}

I verified this using a branch containing a unique commit, deleting the branch
upstream and garbage-collecting its upstream objects. The mirror retained the
commit beforehand and was successfully evicted afterwards.

A successful pruning fetch establishes the availability of the **resulting**
references. It cannot establish the availability of all previously held content.

Given your original intention of maintaining a disposable cache, I would
probably relax the documented guarantee for full mirrors. Implementing
historical preservation would introduce responsibilities more appropriately
associated with backup software.

### 5. Which language should have been selected?

#### POSIX `sh`

The conventional specification here is the POSIX.1-2024 Shell Command Language.

Its principal advantage is portability across Unix-like environments with
minimal runtime assumptions.

I would favour it for:

- Bootstrap installers.
- Small Git hooks.
- Container entrypoints.
- Cross-platform environment initialisation.
- Scripts intended for minimal operating systems.

For your implementation, I would have rejected the agent's original
recommendation.

You make legitimate use of:

- Indexed arrays.
- Associative arrays.
- Regular expression matching.
- `BASH_REMATCH`.
- Case conversion through parameter expansion.
- Process substitution.
- `BASH_SOURCE`.

POSIX shell lacks several of these facilities, particularly arrays.
genui{"citation":{"ref":"turn252672894search0"}}

Furthermore, your implementation already depends on utilities such as util-linux
`flock`, GNU `timeout` and GNU `mv -T`.

The prospective portability acquired through strict POSIX shell compliance is
therefore relatively limited.

#### Bash

Bash remains an excellent choice when the majority of the work consists of
expressing relationships between existing command-line utilities.

Its strongest advantage is how economically it expresses process orchestration.

```bash
git -C "$dir" fetch \
    --quiet \
    --depth 1 \
    --no-tags \
    --no-write-fetch-head \
    origin "${refspecs[@]}"
```

There is very little incidental complexity in that expression.

Bash becomes considerably less attractive when accumulating structured data,
modelling distinct failure states, validating persistent records or managing
transactions.

Your original mirror-cache proposal was an excellent Bash application. The
expanded implementation has crossed several of those boundaries.

#### Zsh

I would reserve Zsh primarily for functionality that benefits directly from your
interactive shell environment.

Your repository contains numerous legitimate examples of this.

- Completion.
- ZLE widgets.
- Interactive navigation.
- Named directories.
- Prompt integration.
- Shell hooks and autoloaded functions.

Zsh actually offers substantially more sophisticated data manipulation than Bash
in several respects.

However, adopting Zsh for `git-mirror` would introduce another runtime
assumption without materially resolving the application-level error-handling
problems.

I agree with the agent's instinct to avoid Zsh here.

#### Python

**My preferred replacement for this particular implementation.**

Nearly every responsibility maps naturally to Python's standard library.

| Responsibility                | Python facility                 |
| ----------------------------- | ------------------------------- |
| Argument parsing              | `argparse`                      |
| Filesystem operations         | `pathlib`, `shutil`, `os`       |
| Git execution                 | `subprocess`                    |
| Advisory locking              | `fcntl.flock`                   |
| Repository identity parsing   | `re`, `urllib.parse`            |
| Atomic filesystem publication | `os.rename`, `os.replace`       |
| Temporary directories         | `tempfile`                      |
| Cache records                 | `dataclasses`, `enum`           |
| Tag comparisons               | `dict`, `set`                   |
| Time calculations             | `time`, `datetime`              |
| Failure recovery              | Exceptions and context managers |

The earlier reference enumeration problem could be expressed as:

```python
def has_tags(directory: Path) -> bool:
    result = subprocess.run(
        [
            "git",
            "-C",
            str(directory),
            "for-each-ref",
            "--count=1",
            "refs/tags",
        ],
        capture_output=True,
        check=True,
    )

    return bool(result.stdout)
```

There are now three distinguishable outcomes.

- `True` indicates tags exist.
- `False` indicates no tags exist.
- `CalledProcessError` indicates enumeration failed.

The caller may decide how to recover from that exception without changing the
failure semantics within `has_tags()`. Python provides both checked subprocess
execution and filesystem locking through its standard library.
genui{"citation":{"refs":\["turn248255121view0","turn248255121view1"]}}

Crucially, I would continue invoking the system's Git executable. Reimplementing
Git transport, configuration resolution or reference handling through a separate
Git library would introduce unnecessary compatibility concerns.

A single-file, standard-library-only Python implementation could remain a
chezmoi-managed `executable_git-mirror` with no package installation or virtual
environment requirement.

You already employ this deployment model for
[`executable_crx-unpack`](https://github.com/chewygumxx/dotfiles/blob/37d247346b59c239e1c0ca8ad8c2a72003119ca2/home/dot_local/bin/executable_crx-unpack).

#### TypeScript with Bun

An unusually attractive alternative in your specific environment.

You already have:

- A TypeScript-oriented testing infrastructure.
- Bun as a repository development runtime.
- Shared configuration packages.
- An established npm publishing workflow.
- A JavaScript consumer implementing the vendir integration.

Discriminated unions would also be particularly useful for modelling the
possible outcomes of cache operations.

```typescript
type MirrorLookup =
    | { kind: "available"; path: string }
    | { kind: "unsupported" }
    | { kind: "missing" }
    | { kind: "unavailable"; error: Error }
    | { kind: "corrupt"; error: Error };
```

This provides an opportunity to make the distinctions between operational states
explicit and exhaustively handled.

My principal reservation is deployment. Your systemd service currently specifies
a deliberately restricted `PATH`. Making a fundamental personal Git utility
depend on your Bun installation and its availability outside interactive
sessions introduces an additional consideration.

If you eventually intend to distribute `git-mirror` alongside your `@chewygumxx`
packages, TypeScript becomes considerably more attractive.

#### Go

My preferred choice if `git-mirror` graduates into an independently distributed
software project.

Go is particularly well suited to this class of utility.

- Straightforward subprocess management.
- Explicit error propagation.
- Static typing.
- Convenient concurrency.
- Straightforward executable distribution.
- A comprehensive standard library.

Its `os/exec` API represents unsuccessful command completion through returned
errors. genui{"citation":{"ref":"turn155080508view2"}}

Should your ambitions expand to parallel repository refreshes, storage quotas,
cache statistics, configurable eviction policies and broader distribution, I
would seriously consider Go.

#### Rust

Rust would also be an excellent technical fit. Its enums and `Result<T, E>`
types are particularly attractive for modelling cache state and enforcing
deliberate error handling.

I would favour it if the implementation developed substantially more complicated
concurrency, resource ownership or correctness requirements.

For the current application, I struggle to justify its additional development
and build complexity over Python or Go.

### 6. Performance is a separate consideration

Your [implementation
plan](https://github.com/chewygumxx/dotfiles/blob/37d247346b59c239e1c0ca8ad8c2a72003119ca2/docs/plan/2026-12-26_git-mirror-cache.md#L197-L200)
records an impressive result.

| Worktree provisioning               |   Duration |
| ----------------------------------- | ---------: |
| Initial population of seven mirrors | 68 seconds |
| Subsequent offline synchronisation  |  5 seconds |

That represents a roughly **13.6× improvement** in that particular experiment.

I would be sceptical of any proposal to rewrite this application primarily for
performance.

There is, however, one interesting scalability characteristic. I instrumented
warm pinned fetches using Git's Trace2 facility.

| Already-cached tags requested | Git processes invoked |
| ----------------------------: | --------------------: |
|                             1 |                     6 |
|                             2 |                     9 |
|                            12 |                    39 |

The current implementation invokes Git separately for tag validation, existence
checks and usage metadata updates.

Translating those same operations literally into Rust would preserve most of
that overhead.

Batching operations and reconsidering metadata storage would likely produce
considerably greater improvements if this ever became consequential.

### 7. The implementation doctrine I would adopt for your repositories

I would establish the following as a general language-selection policy for your
agents.

| Application characteristic                                         | Preferred language |
| ------------------------------------------------------------------ | ------------------ |
| Minimal portable bootstrap                                         | POSIX `sh`         |
| Command orchestration and small standalone utilities               | Bash               |
| Interactive shell functionality                                    | Zsh                |
| Stateful local automation                                          | Python             |
| Integration with your existing agentic and configuration ecosystem | TypeScript         |
| Independently distributed system utilities                         | Go                 |
| Complex correctness-sensitive systems                              | Rust               |

I would supplement that with a shell-specific review threshold.

| Nonblank, non-comment lines | Recommended treatment                                               |
| --------------------------- | ------------------------------------------------------------------- |
| Under 100                   | Shell is an ordinary candidate                                      |
| 100–250                     | Reconsider language suitability                                     |
| 250–500                     | Require an affirmative justification for shell                      |
| Over 500                    | Presume a structured language unless compelling circumstances exist |

These are my proposed review thresholds. They have no empirical standing as
universal boundaries.

More importantly, I would trigger reconsideration at **any length** when a
program acquires several of the following characteristics:

- Persistent mutable state.
- Nontrivial structured data.
- Concurrent readers and writers.
- Multiple recoverable failure modes.
- Conditional destructive operations.
- Transactional behaviour.
- A growing public command-line interface.
- Domain logic warranting isolated unit tests.

Your implementation exhibits all eight.

### 8. What I would do with `git-mirror` specifically

I would proceed in this order.

1. **Correct the reproducible failure-handling defects.** I verified in a
   temporary Bash copy that explicit error checks resolve the principal eviction
   failures.
2. Add regression tests covering unreadable references, failed reference
   deletion, failed directory removal and clone fallback into an existing empty
   directory.
3. Resolve the discrepancy between the eviction guarantee and Git's pruning
   behaviour.
4. Retain the current implementation if its functional scope stabilises.
5. Migrate to Python or Go before substantially expanding its responsibilities.

There is one small preparatory change I would make regardless. Your [test
harness](https://github.com/chewygumxx/dotfiles/blob/37d247346b59c239e1c0ca8ad8c2a72003119ca2/tests/git-mirror/harness.mts#L122-L133)
currently invokes the implementation explicitly through `bash`. Abstracting that
invocation would allow the same 75 behavioural tests to validate alternative
implementations.

I have made no changes to your repository.

---

Ultimately, I think the most instructive observation from this review is that
one of the confirmed defects resides in a function containing **nine non-comment
lines**.

A 100-line limit would have accomplished very little in preventing it.

The engineering question I would encourage your agents to ask is whether the
implementation language allows a future maintainer to establish the correctness
of a function by reading that function and its documented interface.

Once establishing correctness requires understanding the syntactic circumstances
under which a distant caller invokes it, the language itself has become a
significant contributor to maintenance complexity.

That is where I believe `git-mirror` presently stands.
