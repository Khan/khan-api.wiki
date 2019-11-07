**Removal notice**: On January 6, 2020, we will be removing many of the Khan Academy APIs. The remaining endpoints will be removed on July 1, 2020. See timing for specific endpoints below.
In the future, if you’re looking for information about the progress of your students or children, check out the reports available from Teacher Dashboard section of our site.

Removal timing:

| **Endpoints**       | **When removed:**     |
|---------------------|-----------------------|
| /api/v1/badges/*    | January 6, 2020       |
| /api/v1/user/*      | January 6, 2020       |
| /api/v1/playlists/* | January 6, 2020       |
| /api/v1/topictree   | July 1, 2020          |
| /api/v1/topic/*     | July 1, 2020          |
| /api/v1/videos/*    | July 1, 2020          |
| /api/v1/exercises/* | July 1, 2020          |

## Overview 

At the highest levels, the API will give you information about the content covered by Khan Academy. You can use the names of each topic to discover the videos within individual topics (e.g. [Overview and History of Algebra](http://www.khanacademy.org/api/v1/topic/overview_hist_alg/videos), [Banking and Money](http://www.khanacademy.org/api/v1/topic/banking-and-money), [Circulatory and Pulmonary Systems](http://www.khanacademy.org/api/v1/topic/circulatory-pulmonary/videos), etc). Or, you can use the topic names to give you info about exercises for each (e.g. [Trigonometric Functions](http://www.khanacademy.org/api/v1/topic/cc-geometry-trig/exercises), [SAT Math Level 1](http://www.khanacademy.org/api/v1/topic/sat-math-level-1/videos), [Tests for Convergence and Divergence](http://www.khanacademy.org/api/v1/topic/convergence-divergence-tests/exercises), etc). You can also access the full [Topictree](http://www.khanacademy.org/api/v1/topictree) (warning: ~30MB).

Exercises and videos are related, so you can make a specific api call to find out about an exercise like the [Absolute Value Exercise](http://www.khanacademy.org/api/v1/exercises/absolute_value) and find the [exercise's related videos](http://www.khanacademy.org/api/v1/exercises/absolute_value/videos).

You can use these unauthenticated api calls to get information about nearly all of the Khan Academy's library organized by topic, or as individual videos or exercises. In addition, you can also retrieve information about the Badges we award via the exercise dashboard.

Authenticated api calls will give you information about the logged in user (either a student or a coach/parent), such as videos seen, exercises completed, playlist progress and so forth. This repository's [README](https://github.com/Khan/khan-api) includes helpful instructions (and a python script) for authenticated api calls. Try it out!

## Getting Started

Just point your browser at [[http://www.khanacademy.org/api/v1/topictree]], and you've already made your first API call. Pretty easy. You have instant access to all of our public playlist and exercise data, and once authenticated you can access private user data and history.

## Methods

Check out the [API Explorer](http://api-explorer.khanacademy.org/) to see (and experiment with) all of our API calls. The explorer contains the latest documentation for each call.

## Authentication

The Khan Academy API uses an OAuth flow for [authenticating users](https://github.com/Khan/khan-api/wiki/Khan-Academy-API-Authentication). You don't have to authenticate unless you're trying to access user-specific data, like `/api/v1/user/exercises`.

## Examples

This repository's [source](https://github.com/Khan/khan-api#readme) contains more detailed examples of using and authenticating against the API.

## Other

### JSONP

All API methods return [JSONP](http://en.wikipedia.org/wiki/JSONP) if you add a callback parameter (`&callback=yourFunction`) to your request.

### Version

The current API version is 1.0. The previous 0.1 version is now deprecated and unsupported.

### Terms of Service and Brand Usage Policy

And finally, what you've all been waiting for...the [Khan Academy API Terms of Service](http://www.khanacademy.org/about/api-tos) and [Trademark and Brand Usage Policy](http://khanacademy.desk.com/customer/portal/articles/730026)!