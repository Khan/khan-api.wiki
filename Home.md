The Khan Academy API gives developers access to all types of Khan Academy data. It's a RESTful API, and all data is returned via JSON.

### Version

The current API version is 1.0. Documentation for [API v0.1](https://sites.google.com/a/khanacademy.org/forge/for-developers/technical/api) is also available. v0.1 is deprecated, and support will be discontinued on October 31, 2011.

### JSONP

All of the methods below return [JSONP](http://en.wikipedia.org/wiki/JSONP) if you add the `&callback=yourFunction` parameter to your request.

## Authentication

The Khan Academy API uses an [OAuth](http://oauth.net/) flow for authentication and authorization. We support multiple identity providers (Facebook and Google), so the individual flow for each user logging into the Khan Academy through your application may be slightly different. However, we handle all of that behind the scenes for you, and as a developer you only need to worry about implementing the following OAuth flow. 

Have no fear! There are tons of [OAuth client libraries](http://oauth.net/code/) out there that will help you set up each request's required OAuth parameters described below without much work.

You'll need to [[get a consumer token and secret]] for your app before you can start authenticating users. Once you have your consumer token and secret...

### 1. Getting a request token

The first thing you'll need to do is grab a request token. You do this by opening the user's browser window at or redirecting to our request token url with appropiate OAuth parameters.

`/api/auth/request_token`    

**Results**  
Navigates user through request token retrieval and authorization for the identity provider of their choice. Redirects to callback url specified by `oauth_callback` (or `/api/auth/default_callback` if a custom callback url is not provided) with additional OAuth parameters identifying the request token in the query string.

**Parameters**  
`oauth_consumer_key` (required) - Your app's consumer key  
`oauth_nonce` (required) - Random 64-bit, unsigned number encoded as an ASCII string in decimal format. The nonce/timestamp pair should always be unique.  
`oauth_version` (required) - OAuth version used by your app. Must be "1.0" for now.  
`oauth_signature` (required) - String generated using the referenced signature method.  
`oauth_signature_method` (required) - Signature algorithm (currently only support "HMAC-SHA1")  
`oauth_timestamp` (required) - Integer representing the time the request is sent. The timestamp should be expressed in number of seconds after January 1, 1970 00:00:00 GMT.  
`oauth_callback` (optional) - URL to redirect to after request token is received and authorized by the user's chosen identity provider.  

**Results Example**
Once the request token is received and authorized, your user's browser will be redirected to oauth_callback url with `oauth_token`, `oauth_secret`, and, if a non-default callback url was provided, `oauth_verifier` parameters. Your app should detect this redirect and grab these parameters from the query string for use in the next step.  

For example, your user will be redirected to: `http://www.khanacademy.org/api/auth/default_callback?oauth_token=6acEfEnhsyFdS6Er&oauth_secret=T3cz27eck39Afw3`

_Choosing a provider_  
[[http://i.imgur.com/n2Gl1.png|frame]]  

_Getting an authorized request token_   
[[http://i.imgur.com/vqjGL.png|frame]]

### 2. Getting an access token

Next, you'll need to exchange your request token for an access token. You don't need the user's browser for this step. You just make a request to our access token url with the proper OAuth parameters, and if successful the response will contain your access token.

`/api/auth/access_token`    

**Results**  
Takes request token and exchanges it for an access token which can be used to make authenticated requests. 

**Parameters**  
`oauth_consumer_key` (required) - Your app's consumer key  
`oauth_token` (required) - Previously authorized request token  
`oauth_nonce` (required) - Random 64-bit, unsigned number encoded as an ASCII string in decimal format. The nonce/timestamp pair should always be unique.  
`oauth_version` (required) - OAuth version used by your app. Must be "1.0" for now.  
`oauth_signature` (required) - String generated using the referenced signature method.  
`oauth_signature_method` (required) - Signature algorithm (currently only support "HMAC-SHA1")  
`oauth_timestamp` (required) - Integer representing the time the request is sent. The timestamp should be expressed in number of seconds after January 1, 1970 00:00:00 GMT.  
`oauth_callback` (optional, required if oauth_callback was supplied in the request_token step) - URL to redirect to after request token is received and authorized by the user's chosen identity provider. This url must match the callback url provided in the request_token step, if it was provided.  
`oauth_verifier` (optional, required if oauth_callback was supplied in the request_token step) - Verifier code provided in the response to the request_token step, if an oauth_callback was originally provided.

**Results Example**  
`oauth_token=4nQCEEnhsyh65Zd6&oauth_token_secret=WzBC3t7eck3v2a7Q`

### 3. Making authenticated API calls

Now that you have your access token, you can make requests to any of the methods that require authentication. You do so by using your OAuth client to make the request, including the following required OAuth parameters and an appropriate signature.

**Parameters**  
`oauth_consumer_key` (required) - Your app's consumer key  
`oauth_token` (required) - Your shiny new access token  
`oauth_nonce` (required) - Random 64-bit, unsigned number encoded as an ASCII string in decimal format. The nonce/timestamp pair should always be unique.  
`oauth_version` (required) - OAuth version used by your app. Must be "1.0" for now.  
`oauth_signature` (required) - String generated using the referenced signature method.  
`oauth_signature_method` (required) - Signature algorithm (currently only support "HMAC-SHA1")  
`oauth_timestamp` (required) - Integer representing the time the request is sent. The timestamp should be expressed in number of seconds after January 1, 1970 00:00:00 GMT.  

**Results Example**  
Results vary depending on method being called. If you pass an invalid access token, you'll receive a `401 Unauthorized` response.

### Invalid and expired tokens

Tokens may be invalidated or expired by Google or Facebook for various reasons. In the event that you receive a 401 when providing your access token, it is up to your app to ask the user to authenticate again.

## Methods

### Videos and Playlists

`/api/v1/playlists`  

**Results**  
Retrieve a list of all playlists in the library

**Results Example**
<pre>[
    {
        "api_url": "http://www.khanacademy.org/api/playlistvideos?playlist=Developmental+Math", 
        "description": "Worked developmental math examples from the Monterey Institute.  These start pretty basic and would prepare a student for the Algebra I worked examples", 
        "kind": "Playlist", 
        "readable_id": "", 
        "title": "Developmental Math", 
        "url": "http://gdata.youtube.com/feeds/api/playlists/50D1D09ABE9CE271", 
        "youtube_id": "50D1D09ABE9CE271"
    }, 
    ...
]</pre>

<br/><br/><br/>

`/api/v1/playlists/<playlist_title>/videos`  

**Results**  
Retrieve a list of all videos in the playlist identified by `<playlist_title>`

**Results Example**
<pre>[
    {
        "date_added": "Sun Feb 20 16:31:12 2011", 
        "description": "Introduction to evolution, variation in a population and natural selection", 
        "duration": 1059, 
        "ka_url": "http://www.khanacademy.org/video/introduction-to-evolution-and-natural-selection", 
        "keywords": "evolution, natural, selection, variation, biology", 
        "kind": "Video", 
        "playlists": [
            "Biology"
        ], 
        "position": 1, 
        "readable_id": "introduction-to-evolution-and-natural-selection", 
        "title": "Introduction to Evolution and Natural Selection", 
        "url": "http://www.youtube.com/watch?v=GcjgWov7mTM&feature=youtube_gdata_player", 
        "views": 200730, 
        "youtube_id": "GcjgWov7mTM"
    }, 
    ...
]</pre>

<br/><br/><br/>

`/api/v1/playlists/<playlist_title>/exercises`  

**Results**  
Retrieve a list of all exercises associated with any videos in the playlist identified by `<playlist_title>`

**Results Example**
<pre>[
    {
        "covers": [
            "special_derivatives", 
            "power_rule"
        ], 
        "h_position": 21, 
        "kind": "Exercise", 
        "live": true, 
        "name": "chain_rule_1", 
        "prerequisites": [
            "special_derivatives", 
            "shifting_and_reflecting_functions"
        ], 
        "seconds_per_fast_problem": 12.0, 
        "short_display_name": "Chain Ru. 1", 
        "summative": false, 
        "v_position": 5
    }, 
    ...
]</pre>

<br/><br/><br/>

`/api/v1/playlists/library`

**Results**  
Retrieve hierarchical organization of all playlists in the library, along with all videos. This represents the entire Khan Academy video library. Playlists are organized into groups and sub-groups such as "Math" and "Developmental Math," respectively. The general organization follows the "jump to playlist" bar of links found on the www.khanacademy.org homepage.

**Note**  
This method honors `ETag` and `If-None-Match` headers. If your client makes use of these headers, you don't have to worry about repeatedly downloading the entire library unless library content has changed since your last download.

**Results Example**
<pre>[
    {
        "name": "Math"
        "items": [
            {
                "name": "Arithmetic", 
                "playlist": {
                    "api_url": "http://www.khanacademy.org/api/playlistvideos?playlist=Arithmetic", 
                    "description": "The most basic of the math playlists.  Start here if you have very little background in math fundamentals (or just want to make sure you do).  After watching this playlist, you should be ready for the pre-algebra playlist.", 
                    "kind": "Playlist", 
                    "title": "Arithmetic", 
                    "url": "http://gdata.youtube.com/feeds/api/playlists/301908982CBFE20D", 
                    "videos": [
                        {
                            "date_added": "Sun Feb 20 16:30:25 2011", 
                            "description": "More practice carrying with multiple digit numbers", 
                            "duration": 529, 
                            "ka_url": "http://www.khanacademy.org/video/addition-4", 
                            "keywords": "addition, carrying", 
                            "kind": "Video", 
                            "playlists": [
                                "Arithmetic"
                            ], 
                            "position": 5, 
                            "readable_id": "addition-4", 
                            "title": "Addition 4", 
                            "url": "http://www.youtube.com/watch?v=fOXo4p4WDKM&feature=youtube_gdata_player", 
                            "views": 43644, 
                            "youtube_id": "fOXo4p4WDKM"
                        }, 
                        ...
                    ]
                }
            },
            ...
        ]
    },
    ...
]</pre>


<br/><br/><br/>

`/api/v1/playlists/library/list`

**Results**  
Retrieve flat list of all playlists in the library, along with all videos. This represents the entire Khan Academy video library.

**Note**  
This method honors `ETag` and `If-None-Match` headers. If your client makes use of these headers, you don't have to worry about repeatedly downloading the entire library unless library content has changed since your last download.

**Results Example**
<pre>[
    {
        "api_url": "http://www.khanacademy.org/api/playlistvideos?playlist=Developmental+Math", 
        "description": "Worked developmental math examples from the Monterey Institute.  These start pretty basic and would prepare a student for the Algebra I worked examples", 
        "kind": "Playlist", 
        "title": "Developmental Math", 
        "url": "http://gdata.youtube.com/feeds/api/playlists/50D1D09ABE9CE271", 
        "videos": [
            {
                "date_added": "Sun Feb 20 16:39:02 2011", 
                "description": "U01_L1_T1_we1 Place Value 1", 
                "duration": 145, 
                "ka_url": "http://www.khanacademy.org/video/place-value-1", 
                "keywords": "U01_L1_T1_we1, Place, Value", 
                "kind": "Video", 
                "playlists": [
                    "Developmental Math"
                ], 
                "position": 1, 
                "readable_id": "place-value-1", 
                "title": "Place Value 1", 
                "url": "http://www.youtube.com/watch?v=jxA8MffVmPs&feature=youtube_gdata_player", 
                "views": 48912, 
                "youtube_id": "jxA8MffVmPs"
            },
            ...
        ]
    },
    ...
]</pre>

<br/><br/><br/>

`/api/v1/exercises`  

**Results**  
Retrieve a list of all exercises in the library

**Results Example**
<pre>[
    {
        "covers": [
            "special_derivatives", 
            "power_rule"
        ], 
        "h_position": 21, 
        "kind": "Exercise", 
        "live": true, 
        "name": "chain_rule_1", 
        "prerequisites": [
            "special_derivatives", 
            "shifting_and_reflecting_functions"
        ], 
        "seconds_per_fast_problem": 12.0, 
        "short_display_name": "Chain Ru. 1", 
        "summative": false, 
        "v_position": 5
    }, 
    ...
]</pre>


<br/><br/><br/>

`/api/v1/exercises/<exercise_name>`  

**Results**  
Retrieve exercise identified by `<exercise_name>`

**Results Example**
<pre>{
    "covers": [
        "multiplication_1"
    ], 
    "h_position": 12, 
    "kind": "Exercise", 
    "live": true, 
    "name": "logarithms_1", 
    "prerequisites": [
        "exponents_3"
    ], 
    "proficient": false, 
    "review": false, 
    "seconds_per_fast_problem": 8.0, 
    "short_display_name": "Log. 1", 
    "suggested": true, 
    "summative": false, 
    "v_position": 3
}</pre>


<br/><br/><br/>

`/api/v1/exercises/<exercise_name>/videos`  

**Results**  
Retrieve a list of all videos associated with exercise identified by `<exercise_name>`

**Results Example**
<pre>[
    {
        "date_added": "Sun Feb 20 16:48:03 2011", 
        "description": "An introduction to logarithms", 
        "duration": 587, 
        "ka_url": "http://www.khanacademy.org/video/introduction-to-logarithms", 
        "keywords": "logarithm, math, khan, academy", 
        "kind": "Video", 
        "playlists": [
            "Pre-algebra", 
            "My Top Videos"
        ], 
        "readable_id": "introduction-to-logarithms", 
        "title": "Introduction to Logarithms", 
        "url": "http://www.youtube.com/watch?v=mQTWzLpCcW0&feature=youtube_gdata_player", 
        "views": 171986, 
        "youtube_id": "mQTWzLpCcW0"
    },
    ...
]</pre>

<br/><br/><br/>

`/api/v1/videos/<youtube_id>/exercises`  

**Results**  
Retrieve a list of all exercises associated with video identified by `<youtube_id>`

**Results Example**
<pre>[
    {
        "covers": [
            "multiplication_1"
        ], 
        "h_position": 12, 
        "kind": "Exercise", 
        "live": true, 
        "name": "logarithms_1", 
        "prerequisites": [
            "exponents_3"
        ], 
        "seconds_per_fast_problem": 8.0, 
        "short_display_name": "Log. 1", 
        "summative": false, 
        "v_position": 3
    },
    ...
]</pre>

<br/><br/><br/>

`/api/v1/users`  

**Results**  
Retrieve user data about for the user identified by the `email` parameter. [[Requires authentication]]. The logged-in user can only retrieve information about herself and her students.

**Parameters**  
`email` (required) - the email address (coach or student id) of user, or "me" for currently logged in user

**Results Example**
<pre>{
    "all_proficient_exercises": [
        "addition_1", 
        "subtraction_1", 
        "multiplication_0.5"
    ], 
    "coaches": [
        "yourcoach@gmail.com"
    ], 
    "joined": "Sun Nov  7 22:53:46 2010", 
    "kind": "UserData", 
    "last_activity": "Wed May  4 06:41:10 2011", 
    "last_login": "Sun Nov  7 22:53:46 2010", 
    "map_coords": "-0.149799096981:0.727492487312:8", 
    "points": 9188, 
    "proficient_exercises": [
        "addition_1", 
        "subtraction_1", 
        "multiplication_0.5"
    ], 
    "suggested_exercises": [
        "addition_2", 
        "subtraction_2"
    ], 
    "total_seconds_watched": 105, 
    "user": "you@gmail.com"
}
</pre>

<br/><br/><br/>

`/api/v1/users/me`  

**Results**  
Retrieve user data about the currently logged in user. [[Requires authentication]].

**Results Example**
<pre>(same as /api/v1/users above)</pre>


<br/><br/><br/>

`/api/v1/users/videos`  

**Results**  
Retrieve list of UserVideo objects representing all videos watched by a specific user. Includes information about the amount of each video watched, points received, and more. [[Requires authentication]]. The logged-in user can only retrieve information about herself and her students.

**Parameters**  
`email` (required) - the email address (coach or student id) of user, or "me" for currently logged in user

**Results Example**
<pre>[
   {
        "completed": false, 
        "duration": 172, 
        "kind": "UserVideo", 
        "last_second_watched": 20, 
        "last_watched": "Mon Feb 28 00:39:32 2011", 
        "points": 44, 
        "seconds_watched": 10, 
        "user": "you@gmail.com",
        "video": {
            "date_added": "Sun Feb 20 16:39:42 2011", 
            "description": "U03_L2_T2_we1 Multiplying Decimals", 
            "duration": 172, 
            "ka_url": "http://www.khanacademy.org/video/multiplying-decimals", 
            "keywords": "U03_L2_T2_we1, Multiplying, Decimals", 
            "kind": "Video", 
            "playlists": [
                "Developmental Math"
            ], 
            "readable_id": "multiplying-decimals", 
            "title": "Multiplying Decimals", 
            "url": "http://www.youtube.com/watch?v=JEHejQphIYc&feature=youtube_gdata_player", 
            "views": 9837, 
            "youtube_id": "JEHejQphIYc"
        }
    },
    ...
]</pre>

<br/><br/><br/>

`/api/v1/users/videos/<youtube_id>`  

**Results**  
Retrieve UserVideo object representing a specific video, identified by `<youtube_id>`, watched by a specific user. Includes information about the amount of video watched, points received, and more. [[Requires authentication]]. The logged-in user can only retrieve information about herself and her students.

**Parameters**  
`email` (required) - the email address (coach or student id) of user, or "me" for currently logged in user

**Results Example**
<pre>{
    "completed": false, 
    "duration": 478, 
    "kind": "UserVideo", 
    "last_second_watched": 90, 
    "last_watched": "Thu Dec 23 15:08:14 2010", 
    "points": 16, 
    "seconds_watched": 10, 
    "user": "you@gmail.com", 
    "video": {
        "date_added": "Sun Feb 20 16:27:08 2011", 
        "description": "(Ax+By)(Ax+By)", 
        "duration": 478, 
        "ka_url": "http://www.khanacademy.org/video/level-1-multiplying-expressions", 
        "keywords": "Algebra", 
        "kind": "Video", 
        "playlists": [
            "Algebra"
        ], 
        "readable_id": "level-1-multiplying-expressions", 
        "title": "Level 1 multiplying expressions", 
        "url": "http://www.youtube.com/watch?v=Sc0e6xrRJYY&feature=youtube_gdata_player", 
        "views": 43821, 
        "youtube_id": "Sc0e6xrRJYY"
    }
}
</pre>

<br/><br/><br/>

`/api/v1/users/exercises`  

**Results**  
Retrieve list of UserExercise objects representing all exercises engaged by a specific user. Includes information about the number of problems attempted, current streak, longest streak, and more. [[Requires authentication]]. The logged-in user can only retrieve information about herself and her students.

**Parameters**  
`email` (required) - the email address (coach or student id) of user, or "me" for currently logged in user

**Results Example**
<pre>[
    {
        "exercise": "subtraction_1", 
        "first_done": "Mon Feb 28 00:17:35 2011", 
        "kind": "UserExercise", 
        "last_done": "Thu Apr 21 19:25:11 2011", 
        "last_review": "Thu Apr 21 19:25:10 2011", 
        "longest_streak": 26, 
        "proficient_date": "Mon Feb 28 17:35:25 2011", 
        "seconds_per_fast_problem": 4.0, 
        "streak": 26, 
        "summative": false, 
        "total_done": 26, 
        "user": "you@gmail.com"
    }, 
    ...
]</pre>

<br/><br/><br/>

`/api/v1/users/exercises/<exercise_name>`  

**Results**  
Retrieve UserExercise object representing a specific exercise, identified by `<exercise_name>`, engaged by a specific user. Includes information about the number of problems attempted, current streak, longest streak, and more. [[Requires authentication]]. The logged-in user can only retrieve information about herself and her students.

**Parameters**  
`email` (required) - the email address (coach or student id) of user, or "me" for currently logged in user

**Results Example**
<pre>{
    "exercise": "scientific_notation", 
    "first_done": "Mon Feb 28 00:46:48 2011", 
    "kind": "UserExercise", 
    "last_done": "Mon Feb 28 01:14:43 2011", 
    "last_review": "Mon Jan  1 00:00:00 0001", 
    "longest_streak": 1, 
    "proficient_date": "", 
    "seconds_per_fast_problem": 11.0, 
    "streak": 1, 
    "summative": false, 
    "total_done": 2, 
    "user": "http://facebookid.khanacademy.org/1305017"
}
</pre>


<br/><br/><br/>

`/api/v1/users/playlists`  

**Results**  
Retrieve list of UserPlaylist objects representing all playlists watched by a specific user. Includes information about the total number of seconds watched in each playlist, the last time each playlist was watched, and more. [[Requires authentication]]. The logged-in user can only retrieve information about herself and her students.

**Parameters**  
`email` (required) - the email address (coach or student id) of user, or "me" for currently logged in user

**Results Example**
<pre>[
    {
        "kind": "UserPlaylist", 
        "last_watched": "Wed Apr 27 20:39:47 2011", 
        "playlist": {
            "api_url": "http://www.khanacademy.org/api/playlistvideos?playlist=Algebra", 
            "description": "Topics covered from very basic algebra all the way through algebra II.  This is the best algebra playlist to start at if you've never seen algebra before.  Once you get your feet wet, you may want to try some of the videos in the \"Algebra I Worked Examples\" playlist.", 
            "kind": "Playlist", 
            "title": "Algebra", 
            "url": "http://gdata.youtube.com/feeds/api/playlists/7AF1C14AF1B05894", 
            "youtube_id": "7AF1C14AF1B05894"
        }, 
        "seconds_watched": 49, 
        "title": "Algebra", 
        "user": "you@gmail.com"
    },
    ...
]</pre>

<br/><br/><br/>

`/api/v1/users/playlists/<playlist_title>`  

**Results**  
Retrieve UserPlaylist object representing a specific playlist, identified by `<playlist_title>`, watched by a specific user. Includes information about the total number of seconds watched in each playlist, the last time each playlist was watched, and more. [[Requires authentication]]. The logged-in user can only retrieve information about herself and her students.

**Parameters**  
`email` (required) - the email address (coach or student id) of user, or "me" for currently logged in user

**Results Example**
<pre>{
    "kind": "UserPlaylist", 
    "last_watched": "Wed Apr 27 20:39:47 2011", 
    "playlist": {
        "api_url": "http://www.khanacademy.org/api/playlistvideos?playlist=Algebra", 
        "description": "Topics covered from very basic algebra all the way through algebra II.  This is the best algebra playlist to start at if you've never seen algebra before.  Once you get your feet wet, you may want to try some of the videos in the \"Algebra I Worked Examples\" playlist.", 
        "kind": "Playlist", 
        "title": "Algebra", 
        "url": "http://gdata.youtube.com/feeds/api/playlists/7AF1C14AF1B05894", 
        "youtube_id": "7AF1C14AF1B05894"
    }, 
    "seconds_watched": 49, 
    "title": "Algebra", 
    "user": "you@gmail.com"
}
</pre>
