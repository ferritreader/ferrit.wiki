### Important notes

* Some content in this FAQ is adapted from the [libreddit README](https://github.com/spikecodes/libreddit/blob/57d304161b3af6bee4ff849f39d80e7a6d020510/README.md) as it had existed on June 24, 2022.

## Reddit

This section documents Reddit's data collection practices as outlined in their [privacy policy](https://www.redditinc.com/policies/privacy-policy) and [cookie notice](https://www.redditinc.com/policies/cookies), providing a justification for why a user would use a front-end like Ferrit to view Reddit content rather than visiting Reddit directly.

### Logging

According to Reddit's [privacy policy](https://www.redditinc.com/policies/privacy-policy), they "may [automatically] log information", including:
- IP address
- User-agent string
- browser type
- operating system
- referral URLs
- device information (e.g. device IDs)
- device settings
- pages visited
- links clicked
- requested URL
- search terms

### Location

The same privacy policy continues to describe that location data may be collected through the use of:
- GPS _(consensual)_
- Bluetooth _(consensual)_
- content associated with a location _(consensual)_
- your IP Address

### Cookies

Reddit's [cookie notice](https://www.redditinc.com/policies/cookies) documents the array of cookies used by Reddit including/regarding:
- authentication
- functionality
- analytics and performance
- advertising
- third-party cookies
- third-party site

## Ferrit

For transparency, this section documents the ways Ferrit handles user privacy as of version v0.1.0.

### Logging

In production (when running the binary or hosting with Docker), Ferrit logs nothing. When debugging (running from source without `--release`, henceforth "debug mode"), Ferrit logs post IDs fetched to aid with troubleshooting.

Ferrit will only ever log post IDs if (1) it is running in debug mode; and (2) if the user requests to view (a) the comments or duplicates page for a post, or (b) a specific comment in a post's comment thread. Concretely, this means Ferrit, in and only in debug mode, logs post IDs only whenever a user makes an HTTP GET to any one of these endpoints:

* `/:post_id`
* `/r/:subreddit/comments/:post_id`
* `/r/:subreddit/comments/:post_id/:post_title`
* `/r/:subreddit/comments/:post_id/:post_title/:comment_id`
* `/comments/:post_id`
* `/comments/:post_id/comments`
* `/comments/:post_id/comments/:comment_id`
* `/comments/:post_id/:post_title`
* `/comments/:post_id/:post_title/:comment_id`
* `/r/:subreddit/duplicates/:post_id`
* `/r/:subreddit/duplicates/:post_id/:post_title`
* `/duplicates/:post_id`
* `/duplicates/:post_id/:post_title`

### Location

Ferrit collects no location data.

### Cookies

Ferrit uses optional cookies to store any configured settings in the settings menu at `/settings`. These are not cross-site cookies and the cookies hold no personal data.