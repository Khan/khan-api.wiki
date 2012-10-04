The Khan Academy API gives developers access to nearly all types of Khan Academy data via a RESTful API that outputs easy-to-parse JSON.

## Overview 

At the highest levels, the API will give you information about [Every Playlist](http://www.khanacademy.org/api/v1/playlists). You can use the titles of each playlist to discover the videos within individual playlists (i.e. [Algebra](http://www.khanacademy.org/api/v1/playlists/Algebra/videos), [Banking and Money](http://www.khanacademy.org/api/v1/playlists/Banking%20and%20Money/videos), [Biology](http://www.khanacademy.org/api/v1/playlists/Biology/videos), etc). Or, you can use the playlists to give you info about exercises for each (i.e. [Precalculus](http://www.khanacademy.org/api/v1/playlists/Precalculus/exercises), [Trigonometry](http://www.khanacademy.org/api/v1/playlists/Trigonometry/exercises), [Arithmetic](http://www.khanacademy.org/api/v1/playlists/Arithmetic/videos), etc).

Exercises and Videos are related, so you can ask make a specific api call to find out about a video like [Absolute Value](http://www.khanacademy.org/api/v1/videos/frBJEYvyd-8) or you can ask for that video's [related exercises](http://www.khanacademy.org/api/v1/videos/frBJEYvyd-8/exercises).

Similarly, you can ask about the [Absolute Value Exercise](http://www.khanacademy.org/api/v1/exercises/absolute_value) and in much the same way as in the video example above, find the [exercise's related videos](http://www.khanacademy.org/api/v1/exercises/absolute_value/videos).

You can use these unauthenticated api calls to get information about nearly all of the Khan Academy's library organized in Playlists, or as individual videos or exercises. In addition, you can also retrieve information about the Badges we award via the exercise dashboard.

Authenticated api calls will give you information about the logged in user (either a student or a coach/parent), such as videos seen, exercises completed, playlist progress and so forth. This repository's [README](https://github.com/Khan/khan-api) includes helpful instructions (and a python script) for authenticated api calls. Try it out!

## Getting Started

Just point your browser at [[http://www.khanacademy.org/api/v1/playlists]], and you've already made your first API call. Pretty easy. You have instant access to all of our public playlist and exercise data, and once authenticated you can access private user data and history.

## Methods

Browse our [full list of all API methods](https://github.com/Khan/khan-api/wiki/Khan-Academy-API-Methods) to check out the video, exercise, and user history data available to you.  

## Authentication

The Khan Academy API uses an OAuth flow for [authenticating users](https://github.com/Khan/khan-api/wiki/Khan-Academy-API-Authentication). You don't have to authenticate unless you're trying to access user-specific data, like `/api/v1/user/exercises`.

## Examples

This repository's [source](https://github.com/Khan/khan-api#readme) contains more detailed examples of using and authenticating against the API.

## API Explorer

The [API Explorer](http://api-explorer.khanacademy.org/) demonstrates the responses from most major API methods. It lets you choose a method, tweak parameter values, and see the JSON response.

You'll need to connect via OAuth for any methods that require authentication. If you don't want to, all such methods will return **401 Unauthorized**, but other methods will work as intended.

The explorer doesn't support POST methods.

## Other

### JSONP

All API methods return [JSONP](http://en.wikipedia.org/wiki/JSONP) if you add a callback parameter (`&callback=yourFunction`) to your request.

### Version

The current API version is 1.0. Documentation for [API v0.1](https://sites.google.com/a/khanacademy.org/forge/for-developers/technical/api) is also available. v0.1 is deprecated, and support will be discontinued on October 31, 2011.

### Terms of Service and Brand Usage Policy

And finally, what you've all been waiting for...the [Khan Academy API Terms of Service](http://www.khanacademy.org/about/api-tos) and [Trademark and Brand Usage Policy](http://khanacademy.desk.com/customer/portal/articles/730026)!