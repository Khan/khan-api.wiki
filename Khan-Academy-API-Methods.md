All methods below must be prefixed with a base URL of `http://www.khanacademy.org` (note the required `www.`).

* [Playlists and Videos](#playlists-and-videos)
  * [Playlists](#playlists)
  * [Videos](#videos)
* <a href="#exercises">Exercises</a>  
* <a href="#badges">Badges</a>  
* <a href="#users">Users and User Data</a>  
  * <a href="#user-videos">User Video History</a>  
  * <a href="#user-exercises">User Exercise History</a>  

## <a name="playlists-and-videos">Videos and Playlists</a>

### <a name="playlists">Playlists</a>

###/api/v1/playlists  
**Results**  
Retrieve a list of all playlists in the library

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/playlists)
<pre>[
    {
        "ka_url": "http://www.khanacademy.org/#developmental-math", 
        "description": "Worked developmental math examples from the Monterey Institute.  These start pretty basic and would prepare a student for the Algebra I worked examples", 
        "kind": "Playlist", 
        "title": "Developmental Math", 
        "url": "http://gdata.youtube.com/feeds/api/playlists/50D1D09ABE9CE271", 
        "youtube_id": "50D1D09ABE9CE271"
    }, 
    ...
]</pre>

<br/>

###/api/v1/playlists/&lt;playlist_title&gt;/videos  

**Results**  
Retrieve a list of all videos in the playlist identified by `<playlist_title>`

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/playlists/Calculus/videos)
<pre>[
    {
        "date_added": "2011-05-04T06:01:47Z", 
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

<br/>

###/api/v1/playlists/&lt;playlist_title&gt;/exercises  

**Results**  
Retrieve a list of all exercises associated with any videos in the playlist identified by `<playlist_title>`

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/playlists/Calculus/exercises)
<pre>[
    {
        "covers": [
            "special_derivatives", 
            "power_rule"
        ], 
        "h_position": 21, 
        "kind": "Exercise", 
        "ka_url": "http://www.khanacademy.org/exercises?exid=chain_rule_1", 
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

<br/>

###/api/v1/playlists/library  

**Results**  
Retrieve hierarchical organization of all playlists in the library, along with all videos. This represents the entire Khan Academy video library. Playlists are organized into groups and sub-groups such as "Math" and "Developmental Math," respectively. The general organization follows the "jump to playlist" bar of links found on the www.khanacademy.org homepage.

**Note**  
This method honors `ETag` and `If-None-Match` headers. If your client makes use of these headers, you don't have to worry about repeatedly downloading the entire library unless library content has changed since your last download.

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/playlists/library)

    [
        {
            "name": "Math"
            "items": [
                {
                    "name": "Arithmetic", 
                    "playlist": {
                        "ka_url": "http://www.khanacademy.org/#arithmetic", 
                        "description": "The most basic of the math playlists.  Start here if you have very little background in math fundamentals (or just want to make sure you do).  After watching this playlist, you should be ready for the pre-algebra playlist.", 
                        "kind": "Playlist", 
                        "title": "Arithmetic", 
                        "url": "http://gdata.youtube.com/feeds/api/playlists/301908982CBFE20D", 
                        "videos": [
                            {
                                "date_added": "2011-05-04T06:01:47Z", 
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
    ]

<br/>

###/api/v1/playlists/library/list  

**Results**  
Retrieve flat list of all playlists in the library, along with all videos. This represents the entire Khan Academy video library.

**Note**  
This method honors `ETag` and `If-None-Match` headers. If your client makes use of these headers, you don't have to worry about repeatedly downloading the entire library unless library content has changed since your last download.

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/playlists/library/list)

    [
        {
            "ka_url": "http://www.khanacademy.org/#developmental-math", 
            "description": "Worked developmental math examples from the Monterey Institute.  These start pretty basic and would prepare a student for the Algebra I worked examples", 
            "kind": "Playlist", 
            "title": "Developmental Math", 
            "url": "http://gdata.youtube.com/feeds/api/playlists/50D1D09ABE9CE271", 
            "videos": [
                {
                    "date_added": "2011-05-04T06:01:47Z", 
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
    ]

<br/>

### <a name="videos">Videos</a>

###/api/v1/videos/&lt;youtube_id&gt;

**Results**  
Retrieve the video identified by `<youtube_id>`

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/videos/jxA8MffVmPs)

```
{
    "date_added": "2011-02-20T16:39:02", 
    "description": "U01_L1_T1_we1 Place Value 1", 
    "download_url": "", 
    "duration": 145, 
    "ka_url": "http://www.khanacademy.org/video/place-value-1", 
    "keywords": "U01_L1_T1_we1, Place, Value", 
    "kind": "Video", 
    "playlists": [
        "Developmental Math"
    ], 
    "readable_id": "place-value-1", 
    "title": "Place Value 1", 
    "url": "http://www.youtube.com/watch?v=jxA8MffVmPs&feature=youtube_gdata_player", 
    "views": 57978, 
    "youtube_id": "jxA8MffVmPs"
}
```

<br/>


###/api/v1/videos/&lt;youtube_id&gt;/exercises  

**Results**  
Retrieve a list of all exercises associated with video identified by `<youtube_id>`

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/videos/jxA8MffVmPs/exercises)
<pre>[
    {
        "covers": [
            "multiplication_1"
        ], 
        "h_position": 12, 
        "kind": "Exercise", 
        "ka_url": "http://www.khanacademy.org/exercises?exid=logarithms_1", 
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

<br>

## <a name="exercises">Exercises</a>

###/api/v1/exercises  

**Results**  
Retrieve a list of all exercises in the library

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/exercises)
<pre>[
    {
        "covers": [
            "special_derivatives", 
            "power_rule"
        ], 
        "h_position": 21, 
        "kind": "Exercise", 
        "ka_url": "http://www.khanacademy.org/exercises?exid=chain_rule_1", 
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


<br/>

###/api/v1/exercises/&lt;exercise_name&gt;

**Results**  
Retrieve exercise identified by `<exercise_name>`

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/exercises/logarithms_1)
<pre>{
    "covers": [
        "multiplication_1"
    ], 
    "h_position": 12, 
    "kind": "Exercise", 
    "ka_url": "http://www.khanacademy.org/exercises?exid=logarithms_1", 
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


<br/>

###/api/v1/exercises/&lt;exercise_name&gt;/followup_exercises

**Results**  
Retrieve an array of all the exercises that list `<exercise_name>` as a prerequisite.

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/exercises/subtraction_1/followup_exercises)
<pre>[
    {
        "covers": [], 
        "creation_date": "2011-08-29T00:00:00Z", 
        "display_name": "Subtraction 1", 
        "h_position": 1, 
        "ka_url": "http://www.khanacademy.org/exercises?exid=subtraction_1", 
        "kind": "Exercise", 
        "live": true, 
        "name": "subtraction_1", 
        "num_milestones": 1, 
        "prerequisites": [
            "addition_1"
        ], 
        "relative_url": "/exercises?exid=subtraction_1", 
        "required_streak": 10, 
        "seconds_per_fast_problem": 4.0, 
        "short_display_name": "Sub. 1", 
        "summative": false, 
        "v_position": 5
    }, 
    ...
]</pre>


<br/>

###/api/v1/exercises/&lt;exercise_name&gt;/videos  

**Results**  
Retrieve a list of all videos associated with exercise identified by `<exercise_name>`

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/exercises/logarithms_1/videos)
<pre>[
    {
        "date_added": "2011-05-04T06:01:47Z", 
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


<br/>

## <a name="badges">Badges</a>

###/api/v1/badges  

**Results**  
Retrieve list of all badges. [Authentication](https://github.com/Khan/khan-api/wiki/Khan-Academy-API-Authentication) is optional. If authenticated, badges that have been earned by the specified user will contain extra UserBadge information about the context in which the badge was earned. Some badges may have missing descriptions or be completely hidden if a user is not logged in or has not yet earned the badge.  The logged-in user can only retrieve information about herself and her students.

**Parameters**  
`email` (optional) - the email address (coach or student id) of user. If not provided, defaults to currently logged in user.  

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/badges)
<pre>{
        "badge_category": 1, 
        "description": "Going Transonic", 
        "name": "greattimedproblembadge", 
        "points": 500, 
        "safe_extended_description": "Quickly & correctly answer 10 exercise problems in a row (time limit depends on exercise difficulty)", 
        /* The following user_badges property will only exist if an authenticated call is made and the user has earned this badge at least once. */
        "user_badges": [
            {
                "badge_name": "greattimedproblembadge", 
                "date": "2011-05-04T06:02:05Z", 
                "kind": "UserBadge", 
                "points_earned": 500, 
                "target_context": {
                    ... /* The target_context will contain either an Exercise or Playlist entity */ ...
                }, 
                "target_context_name": "Addition 1", 
                "user": "you@gmail.com"
            },
            ...
        ]
    }, 
    ...
</pre>

<br/>

###/api/v1/badges/categories  

**Results**  
Retrieve list of all badge categories, which are referenced in the results of both `/api/v1/badges` and `/api/v1/user`.

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/badges/categories)
<pre>[
    {
        "category": 0, 
        "chart_icon_src": "/images/badges/meteorite-small-chart.png", 
        "description": "Meteorite badges are common and easy to earn when just getting started.", 
        "icon_src": "/images/badges/meteorite-small.png", 
        "large_icon_src": "/images/badges/meteorite.png", 
        "type_label": "Meteorite"
    }, 
    {
        "category": 1, 
        "chart_icon_src": "/images/badges/moon-small-chart.png", 
        "description": "Moon badges are uncommon and represent an investment in learning.", 
        "icon_src": "/images/badges/moon-small.png", 
        "large_icon_src": "/images/badges/moon.png", 
        "type_label": "Moon"
    }, 
    ...
]</pre>

<br/>

###/api/v1/badges/categories/&lt;category&gt;  

**Results**  
Retrieve specific badge category identified by `<category>`.

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/badges/categories/1)
<pre>{
    "category": 1, 
    "chart_icon_src": "/images/badges/moon-small-chart.png", 
    "description": "Moon badges are uncommon and represent an investment in learning.", 
    "icon_src": "/images/badges/moon-small.png", 
    "large_icon_src": "/images/badges/moon.png", 
    "type_label": "Moon"
}</pre>

<br/>

## <a name="users">Users and user data</a>

###/api/v1/user  

**Results**  
Retrieve user data about the currently logged in user or the user identified by the `email` parameter. Requires [authentication](https://github.com/Khan/khan-api/wiki/Khan-Academy-API-Authentication). The logged-in user can only retrieve information about herself and her students.

**Parameters**  
`email` (optional) - the email address (coach or student id) of user. If not provided, defaults to currently logged in user.

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/user)
<pre>{
    "all_proficient_exercises": [
        "addition_1", 
        "subtraction_1", 
        "multiplication_0.5"
    ], 
    "badge_counts": {
        "0": 1, 
        "1": 1, 
        "2": 0, 
        "3": 0, 
        "4": 0, 
        "5": 1
    }, 
    "coaches": [
        "yourcoach@gmail.com"
    ], 
    "joined": "2011-02-04T06:01:47Z", 
    "kind": "UserData", 
    "last_activity": "2011-05-04T06:01:47Z", 
    "nickname": "Gob Bluth",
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
    "user_id": "you@gmail.com", 
    "prettified_user_email": "you@gmail.com"    
}
</pre>

<br/>

### <a name="user-videos">User Video History</a>

###/api/v1/user/videos  

**Results**  
Retrieve list of UserVideo objects representing all videos watched by a specific user. Includes information about the amount of each video watched, points received, and more. Requires [authentication](https://github.com/Khan/khan-api/wiki/Khan-Academy-API-Authentication). The logged-in user can only retrieve information about herself and her students.

**Parameters**  
`email` (optional) - the email address (coach or student id) of user. If not provided, defaults to currently logged in user.  
`dt_start` (optional) - the date/time (all dates are in UTC, `YYYY-mm-ddTHH:MM:SS` format) to start searching for logs (example: `2011-10-18T02:41:53` finds all UserVideo objects that were most recently watched since that date)  
`dt_end` (optional) - the date/time (all dates are in UTC, `YYYY-mm-ddTHH:MM:SS` format) to stop searching for logs (example: `2011-10-18T02:41:53` finds all UserVideo objects that were most recently watched before that date)

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/user/videos)
<pre>[
   {
        "completed": false, 
        "duration": 172, 
        "kind": "UserVideo", 
        "last_second_watched": 20, 
        "last_watched": "2011-05-04T06:01:47Z", 
        "points": 44, 
        "seconds_watched": 10, 
        "user": "you@gmail.com",
        "video": {
            "date_added": "2011-03-04T06:01:47Z", 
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

<br/>

###/api/v1/user/videos/&lt;youtube_id&gt;  

**Results**  
Retrieve UserVideo object representing a specific video, identified by `<youtube_id>`, watched by a specific user. Includes information about the amount of video watched, points received, and more. Requires [authentication](https://github.com/Khan/khan-api/wiki/Khan-Academy-API-Authentication). The logged-in user can only retrieve information about herself and her students.

**Parameters**  
`email` (optional) - the email address (coach or student id) of user. If not provided, defaults to currently logged in user.

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/user/videos/Sc0e6xrRJYY)
<pre>{
    "completed": false, 
    "duration": 478, 
    "kind": "UserVideo", 
    "last_second_watched": 90, 
    "last_watched": "2011-05-04T06:01:47Z", 
    "points": 16, 
    "seconds_watched": 10, 
    "user": "you@gmail.com", 
    "video": {
        "date_added": "2011-05-04T06:01:47Z", 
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

<br/>

###/api/v1/user/playlists  

**Results**  
Retrieve list of UserPlaylist objects representing all playlists watched by a specific user. Includes information about the total number of seconds watched in each playlist, the last time each playlist was watched, and more. Requires [authentication](https://github.com/Khan/khan-api/wiki/Khan-Academy-API-Authentication). The logged-in user can only retrieve information about herself and her students.

**Parameters**  
`email` (optional) - the email address (coach or student id) of user. If not provided, defaults to currently logged in user.

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/user/playlists)
<pre>[
    {
        "kind": "UserPlaylist", 
        "last_watched": "2011-05-04T06:01:47Z", 
        "playlist": {
            "ka_url": "http://www.khanacademy.org/#algebra", 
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

<br/>

###/api/v1/user/playlists/&lt;playlist_title&gt;  

**Results**  
Retrieve UserPlaylist object representing a specific playlist, identified by `<playlist_title>`, watched by a specific user. Includes information about the total number of seconds watched in each playlist, the last time each playlist was watched, and more. Requires [authentication](https://github.com/Khan/khan-api/wiki/Khan-Academy-API-Authentication). The logged-in user can only retrieve information about herself and her students.

**Parameters**  
`email` (optional) - the email address (coach or student id) of user. If not provided, defaults to currently logged in user.

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/user/playlists/Algebra)
<pre>{
    "kind": "UserPlaylist", 
    "last_watched": "2011-05-04T06:01:47Z", 
    "playlist": {
        "ka_url": "http://www.khanacademy.org/#algebra", 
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

<br/>

###/api/v1/user/videos/&lt;youtube_id&gt;/log  

**Results**  
Retrieve list of VideoLog entities representing a user's logs of each session of watching a particular video, identified by `youtube_id`. Includes information about when the log of watching a video was started, how long the session lasted, how many points were earned, and more. Requires [authentication](https://github.com/Khan/khan-api/wiki/Khan-Academy-API-Authentication). The logged-in user can only retrieve information about herself and her students. Returns maximum of 500 logs per request.

**Parameters**  
`email` (optional) - the email address (coach or student id) of user. If not provided, defaults to currently logged in user.  
`dt_start` (optional) - the date/time (all dates are in UTC, `YYYY-mm-ddTHH:MM:SS` format) to start searching for logs (example: `2011-10-18T02:41:53`)  
`dt_end` (optional) - the date/time (all dates are in UTC, `YYYY-mm-ddTHH:MM:SS` format) to stop searching for logs (example: `2011-10-18T02:41:53`)

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/user/videos/wD15pD5pCt4/log)
<pre>[
    {
        "kind": "VideoLog", 
        "playlist_titles": [
            "Organic Chemistry"
        ], 
        "points_earned": 29, 
        "seconds_watched": 20, 
        "time_watched": "2011-05-04T06:01:47Z", 
        "user": "you@gmail.com", 
        "video_title": "Ketone Naming"
    }, 
    ...
]</pre>

<br/>

### <a name="user-exercises">User Exercise History</a>

###/api/v1/user/exercises  

**Results**  
Retrieve list of UserExercise objects representing all exercises engaged by a specific user. Includes information about the number of problems attempted, current streak, longest streak, and more. Requires [authentication](https://github.com/Khan/khan-api/wiki/Khan-Academy-API-Authentication). The logged-in user can only retrieve information about herself and her students.

**Parameters**  
`email` (optional) - the email address (coach or student id) of user. If not provided, defaults to currently logged in user.

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/user/exercises)
<pre>[
    {
        "exercise": "subtraction_1", 
        "first_done": "2011-05-01T06:01:47Z", 
        "kind": "UserExercise", 
        "last_done": "2011-05-04T06:01:47Z", 
        "last_review": "2011-05-02T06:01:47Z", 
        "longest_streak": 26, 
        "proficient_date": "2011-05-03T06:01:47Z", 
        "seconds_per_fast_problem": 4.0, 
        "streak": 26, 
        "summative": false, 
        "total_done": 26, 
        "user": "you@gmail.com"
    }, 
    ...
]</pre>

<br/>

###/api/v1/user/exercises/&lt;exercise_name&gt;  

**Results**  
Retrieve UserExercise object representing a specific exercise, identified by `<exercise_name>`, engaged by a specific user. Includes information about the number of problems attempted, current streak, longest streak, and more. Requires [authentication](https://github.com/Khan/khan-api/wiki/Khan-Academy-API-Authentication). The logged-in user can only retrieve information about herself and her students.

**Parameters**  
`email` (optional) - the email address (coach or student id) of user. If not provided, defaults to currently logged in user.

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/user/exercises/scientific_notation)
<pre>{
        "exercise": "scientific_notation", 
        "exercise_model": {
            "covers": [], 
            "creation_date": "2011-08-29T00:00:00", 
            "display_name": "Scientific notation", 
            "h_position": 12, 
            "ka_url": "http://www.khanacademy.org/exercises?exid=scientific_notation", 
            "kind": "Exercise", 
            "live": true, 
            "name": "scientific_notation", 
            "prerequisites": [
                "exponents_3", 
                "exponent_rules"
            ], 
            "relative_url": "/exercises?exid=scientific_notation", 
            "required_streak": 10, 
            "seconds_per_fast_problem": 11.0, 
            "short_display_name": "Sci. Notat.", 
            "summative": "false", 
            "v_position": 5
        }, 
        "exercise_states": {
            "endangered": false, 
            "proficient": true, 
            "reviewing": false, 
            "struggling": false, 
            "suggested": false, 
            "summative": false
        }, 
        "first_done": "2011-10-11T00:32:55", 
        "kind": "UserExercise", 
        "last_done": "2011-10-11T00:38:08", 
        "last_review": "2011-10-11T00:05:42", 
        "longest_streak": 10, 
        "next_points": 15, 
        "point_display": "on", 
        "proficient_date": "2011-10-11T00:38:08", 
        "progress": 1.0, 
        "required_streak": 10, 
        "seconds_per_fast_problem": 11.0, 
        "streak": 10, 
        "streak_start": 0.012500000000000001, 
        "summative": false, 
        "total_correct": 12, 
        "total_done": 14, 
        "user": "you@gmail.com"
    }, 
</pre>

<br/>

###/api/v1/user/exercises/&lt;exercise_name&gt;/followup_exercises  

**Results**  
Retrieve an array of UserExercise objects for all exercises that list `<exercise_name>` as a prerequisite. Includes information about the number of problems attempted, current streak, longest streak, and more. Requires [authentication](https://github.com/Khan/khan-api/wiki/Khan-Academy-API-Authentication). The logged-in user can only retrieve information about herself and her students.

**Parameters**  
`email` (optional) - the email address (coach or student id) of user. If not provided, defaults to currently logged in user.

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/user/exercises/:exercise_name/followup_exercises)
<pre>
    [
        {
        "exercise": "scientific_notation", 
        "exercise_model": {
            "covers": [], 
            "creation_date": "2011-08-29T00:00:00", 
            "display_name": "Scientific notation", 
            "h_position": 12, 
            "ka_url": "http://www.khanacademy.org/exercises?exid=scientific_notation", 
            "kind": "Exercise", 
            "live": true, 
            "name": "scientific_notation", 
            "prerequisites": [
                "exponents_3", 
                "exponent_rules"
            ], 
            "relative_url": "/exercises?exid=scientific_notation", 
            "required_streak": 10, 
            "seconds_per_fast_problem": 11.0, 
            "short_display_name": "Sci. Notat.", 
            "summative": "false", 
            "v_position": 5
        }, 
        "exercise_states": {
            "endangered": false, 
            "proficient": true, 
            "reviewing": false, 
            "struggling": false, 
            "suggested": false, 
            "summative": false
        }, 
        "first_done": "2011-10-11T00:32:55", 
        "kind": "UserExercise", 
        "last_done": "2011-10-11T00:38:08", 
        "last_review": "2011-10-11T00:05:42", 
        "longest_streak": 10, 
        "next_points": 15, 
        "point_display": "on", 
        "proficient_date": "2011-10-11T00:38:08", 
        "progress": 1.0, 
        "required_streak": 10, 
        "seconds_per_fast_problem": 11.0, 
        "streak": 10, 
        "streak_start": 0.012500000000000001, 
        "summative": false, 
        "total_correct": 12, 
        "total_done": 14, 
        "user": "you@gmail.com"
        },
    ...,
    ...]
</pre>

<br />

###/api/v1/user/exercises/&lt;exercise_name&gt;/log  

**Results**  
Retrieve list of ProblemLog entities representing a user's logs of each problem done for a particular exercise, identified by `exercise_name`. Includes information about when the problem was done, if the answer was correct, if a hint was used, how long the student took to answer the problem, and more. Requires [authentication](https://github.com/Khan/khan-api/wiki/Khan-Academy-API-Authentication). The logged-in user can only retrieve information about herself and her students. Returns maximum of 500 logs per request.

**Parameters**  
`email` (optional) - the email address (coach or student id) of user. If not provided, defaults to currently logged in user.  
`dt_start` (optional) - the date/time (all dates are in ISO 8601 Combined UTC format, `YYYY-mm-ddTHH:MM:SSZ` format) to start searching for logs (example: `2011-10-18T02:41:53Z`)  
`dt_end` (optional) - the date/time (all dates are in ISO 8601 Combined UTC format, `YYYY-mm-ddTHH:MM:SSZ` format) to stop searching for logs (example: `2011-10-18T02:41:53Z`)

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/user/exercises/:exercise_name/log)
<pre>[
     {
        "attempts": [
            "\"7\""
        ], 
        "correct": true, 
        "count_attempts": 1, 
        "count_hints": 0, 
        "earned_proficiency": false, 
        "exercise": "addition_1", 
        "exercise_non_summative": "null", 
        "hint_after_attempt_list": [], 
        "hint_time_taken_list": [], 
        "hint_used": false, 
        "ip_address": "98.90.107.999", 
        "ka_url": "http://www.khanacademy.org/exercises?exid=addition_1&problem_number=24", 
        "kind": "ProblemLog", 
        "points_earned": 5, 
        "problem_number": 24, 
        "problem_type": "0", 
        "random_float": 0.66308677373591507, 
        "seed": "22", 
        "sha1": "5c80a11e191b98714329c25640301e1b9623f7f6", 
        "suggested": false, 
        "time_done": "2011-10-10T13:34:39", 
        "time_taken": 3, 
        "time_taken_attempts": [
            3
        ], 
        "user": "you@gmail.com"
    }
]</pre>