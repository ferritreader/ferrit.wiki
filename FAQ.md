### Important notes
* Some content in this FAQ is adapted from the [libreddit README](https://github.com/spikecodes/libreddit/blob/57d304161b3af6bee4ff849f39d80e7a6d020510/README.md) as it had existed on June 24, 2022.
* Content is currently in flux. More information will be added to the wiki in anticipation of the release of v0.1.0.

***

## General questions

### What is Ferrit?

**Ferrit** is a front-end for Reddit, whose target audience is people who wish to view Reddit content without visiting Reddit directly.

Ferrit surfaces content from Reddit using their public-facing JSON API, which can be used by adding `.json` to the end of any Reddit URL (excluding URLs for user or subreddit management). Reddit makes almost all of their content available through this API.

Ferrit is a community-driven open-source project. Ferrit and Reddit maintain no relationship.

### What are the advantages to using Ferrit over Reddit?

* **Ferrit is fast.** It is written in [Rust](https://rust-lang.org), a performant and memory-safe language.
* **Ferrit is light.** The default experience requires no Javascript; Javascript is only required for HLS video playback. There are certainly no ads or tracking.
* **Ferrit is private.** Ferrit proxies all request for Reddit content, including video and audio media. Your browser never makes direct requests to Reddit. See [the section on Reddit on the Privacy wiki page](https://github.com/libbacon/ferrit/wiki/Privacy#reddit) for information on the data Reddit may or will collect from visitors, and therefore why a front-end like Ferrit would be preferable.
* **Ferrit is secure.** A strong [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) prevents any traffic between your browser and Reddit.

### What are the disadvantages to using Ferrit over Reddit?

While Ferrit is ideal for viewing Reddit content that is publicly available, it is not a 1-to-1 Reddit replacement for the following reasons:

* **Ferrit is read-only.** Ferrit is intended for those who lurk Reddit but don't contribute. As such, there is no ability to log into Reddit and do _all_ the things on Reddit you can as a user, namely submit posts or comments.
* **Ferrit doesn't support private or premium-only subreddits.** Ferrit cannot provide access to [subreddits that are private or premium-only](https://reddit.zendesk.com/hc/en-us/articles/360060416112-What-are-public-restricted-private-and-premium-only-communities-) since they are, by definition, not public. (This restriction does not apply to "quarantined" subreddits, to which Ferrit *does* provide access.)
* **Ferrit does not archive deleted, removed, or banned Reddit content.** Ferrit does not host any content, so it cannot provide access to content that no longer exists on Reddit.

### What is Ferrit's relationship to Libreddit?

Ferrit is a fork of [Libreddit](https://github.com/spikecodes/libreddit) by [spikecodes](https://github.com/spikecodes), for which development had stalled as of Summer 2022. With a pile of issues forming and instances in the official README no longer working, I and another developer forked the project to continue development of what I considered to be fantastic software. Since the fork, new features have made it into Ferrit, and dependencies are kept up-to-date.

Ferrit's fork begins at Libreddit commit [57d3041](https://github.com/spikecodes/libreddit/commit/57d304161b3af6bee4ff849f39d80e7a6d020510).

### Why the name "Ferrit"?

Two reasons:

1. A fork should distinguish itself from its original.
2. (Disclaimer: I am not a lawyer.) "Libreddit" is likely a violation of the [Reddit API Terms of Use §4(a)](https://archive.ph/qYYrT) which imposes a limitation on how the Reddit trademark can be used (in short: it can't be used by any application that uses the API at all without their permission).

Thus, my fork of Libreddit needed a new name. As such, I chose the name _Ferrit_, which is:

* derived from Latin _ferrum_ (== "iron") to reflect the software's Rust underpinnings.
* the German word for ferrite, [an allotrope of iron](https://en.wikipedia.org/wiki/Allotropes_of_iron#Alpha_iron_(%CE%B1-Fe)).

An earlier version of this project was _libbacon_, but I grew to dislike that name and made Ferrit the name of the project on October 9, 2022.

By pure coincidence, "Ferrit" is one letter removed from the name of the Rust mascot, [Ferris](https://rustacean.net/). "Ferris" might have been a subconscious influence but the resemblance was and is not deliberate.

## Downloading and hosting Ferrit

### I host a Libreddit instance. Can I use Ferrit as a drop-in-replacement?

Almost. Nearly all functionality remains the same, but the environment variables used to control default settings are now different to reflect the project name change. This is easily remediable by replacing the prefix `LIBREDDIT_DEFAULT_` in environment names to `FERRIT_DEFAULT_`. The name of the executable is now `ferrit` and no longer `libreddit`.

## Contributions

### How can I contribute?

* [Open an issue](https://github.com/libbacon/ferrit/issues/new/choose) to request a new feature or open a bug.
* Open a PR to contribute to the code base.

### Do you accept donations?

**No.** Ferrit does not accept donations. The best way to support the project is to contribute by adding code or raising issues. **Anyone who purports to represent Ferrit and solicits donations for the project is committing fraud.**

## Miscellaneous

### What is the best way to get in contact with the community?

We will set up a Matrix server soon. In the meanwhile, the lead developer [Daniel-Valentine](https://github.com/Daniel-Valentine) is active on the [Libreddit Matrix server](https://matrix.to/#/#libreddit:kde.org).