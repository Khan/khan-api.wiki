All methods below must be prefixed with a base URL of `http://www.khanacademy.org` (note the required `www.`)

* <a href="#topics">Topics</a> 
* <a href="#videos">Videos</a> 
* <a href="#exercises">Exercises</a>  
* <a href="#badges">Badges</a>  
* <a href="#users">Users and User Data</a>  
  * <a href="#user-videos">User Video History</a>  
  * <a href="#user-exercises">User Exercise History</a>  

##<a name="topics">Topics</a>

###/api/v1/topic/&lt;topic_id&gt; 

**Results**  
Returns the topic data together with an abbreviated list of its children, where the id property references readable_id for videos, the name for exercises, and the id for topics.  "root" is the topic_id of the root of the tree

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/topic/addition-subtraction)
<pre>
{
  "children": [
    {
      "hide": false,
      "id": "addition_3",
      "kind": "Exercise",
      "title": "Addition 3",
      "url": "http://www.khanacademy.org/exercise/addition_3"
    },
    ...
  ],  
  "description": "Adding and subtracting positive and negative whole numbers. Starts with 1+1=2 and covers carrying, borrowing, and word problems.",
  "extended_slug": "math/arithmetic/addition-subtraction",
  "hide": false,
  "id": "addition-subtraction",
  "ka_url": "http://www.khanacademy.org/#addition-subtraction",
  "kind": "Topic",
  "relative_url": "/#addition-subtraction",
  "standalone_title": "Addition and subtraction",
  "tags": [],
  "title": "Addition and subtraction",
  "topic_page_url": "/math/arithmetic/addition-subtraction"
}
</pre>

<br/>

###/api/v1/topic/&lt;topic_id&gt;/videos 
**Deprecated route**  
/api/v1/playlists/&lt;playlist_title&gt;/videos

**Results**  
Retrieve a list of all videos in the topic identified by `<topic_id>`

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/topic/calculus/videos)
<pre>[
  {
    "date_added": "2012-02-16T21:32:49Z",
    "description": "Why we study differential calculus",
    "download_urls": {
      "m3u8": "http://s3.amazonaws.com/KA-youtube-converted/EKvHQc3QEow.m3u8/EKvHQc3QEow.m3u8",
      "mp4": "http://s3.amazonaws.com/KA-youtube-converted/EKvHQc3QEow.mp4/EKvHQc3QEow.mp4",
      "png": "http://s3.amazonaws.com/KA-youtube-converted/EKvHQc3QEow.mp4/EKvHQc3QEow.png"
    },
    "duration": 547,
    "ka_url": "http://www.khanacademy.org/video/newton-leibniz-and-usain-bolt",
    "keywords": "math, calculus, marquee",
    "kind": "Video",
    "position": 1,
    "readable_id": "newton-leibniz-and-usain-bolt",
    "relative_url": "/video/newton-leibniz-and-usain-bolt",
    "title": "Newton Leibniz and Usain Bolt",
    "url": "http://www.youtube.com/watch?v=EKvHQc3QEow&feature=youtube_gdata_player",
    "views": 75613,
    "youtube_id": "EKvHQc3QEow"
  },
  ...
]
</pre>

<br/>

###/api/v1/topic/&lt;topic_id&gt;/exercises  

**Old deprecated route**  
/api/v1/playlists/&lt;playlist_title&gt;/exercises

**Results**  
Retrieve a list of all exercises in the topic identified by `<topic_id>`

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/topic/calculus/exercises)
<pre>[
  {
    "covers": [],
    "creation_date": "2011-08-29T00:00:00Z",
    "description": null,
    "display_name": "Chain rule 1",
    "h_position": 54,
    "ka_url": "http://www.khanacademy.org/exercise/chain_rule_1",
    "kind": "Exercise",
    "live": true,
    "name": "chain_rule_1",
    "prerequisites": [
      "power_rule",
      "special_derivatives"
    ],
    "relative_url": "/exercise/chain_rule_1",
    "seconds_per_fast_problem": 10,
    "sha1": "dcf399dc0718b762a820dbace18f8a1c7e2a0b88",
    "short_display_name": "Chain Ru. 1",
    "summative": false,
    "tags": [],
    "v_position": -23
  },
  ...
]
</pre>

<br/>

###/api/v1/topictree 
**Old deprecated route**  
/api/v1/playlists/library/

**Results**  
Retrieve hierarchical organization of all topics in the library, along with their videos and exercises. This represents the entire Khan Academy content. Topics are organized into groups and sub-groups such as "Math" and "Algebra," respectively. The general organization follows the "jump to topic" bar of links found on the www.khanacademy.org homepage.

**Note**  
This method honors `ETag` and `If-None-Match` headers. If your client makes use of these headers, you don't have to worry about repeatedly downloading the entire library unless library content has changed since your last download.

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/topictree)
<pre>
{
  "children": [
    {
      "children": [
        {
          "date_added": "2011-09-06T10:02:46Z",
          "description": "www.khanacademy.org",
          "download_urls": {
            "m3u8": "http://s3.amazonaws.com/KA-youtube-converted/UDA3fF6WsVQ.m3u8/UDA3fF6WsVQ.m3u8",
            "mp4": "http://s3.amazonaws.com/KA-youtube-converted/UDA3fF6WsVQ.mp4/UDA3fF6WsVQ.mp4",
            "png": "http://s3.amazonaws.com/KA-youtube-converted/UDA3fF6WsVQ.mp4/UDA3fF6WsVQ.png"
          },
          "duration": 473,
          "extra_properties": null,
          "ka_url": "http://www.khanacademy.org/video/thank-you-khan-academy",
          "keywords": "Khan, Academy, iMovie, export",
          "kind": "Video",
          "readable_id": "thank-you-khan-academy",
          "relative_url": "/video/thank-you-khan-academy",
          "title": "Thank You Khan Academy!",
          "url": "http://www.youtube.com/watch?v=UDA3fF6WsVQ&feature=youtube_gdata_player",
          "views": 44517,
          "youtube_id": "UDA3fF6WsVQ"
        },
        ...
      ]
      "description": "Collection of interviews with and presentations by Salman Khan.  Also a few other mentions of Khan Academy at other talks.",
      "extended_slug": "talks-and-interviews",
      "hide": false,
      "id": "talks-and-interviews",
      "ka_url": "http://www.khanacademy.org/#talks-and-interviews",
      "kind": "Topic",
      "relative_url": "/#talks-and-interviews",
      "standalone_title": "Khan Academy-Related Talks and Interviews",
      "tags": [],
      "title": "Talks and Interviews",
      "topic_page_url": "/talks-and-interviews"
    }
  ],
  "description": "All concepts fit into the root of all knowledge",
  "extended_slug": "root",
  "hide": true,
  "id": "root",
  "ka_url": "http://www.khanacademy.org/#root",
  "kind": "Topic",
  "relative_url": "/#root",
  "standalone_title": "The Root of All Knowledge",
  "tags": [],
  "title": "The Root of All Knowledge",
  "topic_page_url": "/root"
}
</pre>
<br/>

###/api/v1/playlists/library/list  (deprecated)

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

###/api/v1/videos/&lt;readable_id&gt;
**Deprecated route**  
/api/v1/videos/&lt;youtube_id&gt;

**Results**  
Retrieve the video identified by `<readable_id>`

**Results Example**
[(view in API Explorer)](http://api-explorer.khanacademy.org/#/api/v1/videos/adding-subtracting-negative-numbers)

```
{
  "date_added": "2011-02-20T16:51:16Z",
  "description": "Adding and subtracting negative numbers",
  "download_urls": {
    "m3u8": "http://s3.amazonaws.com/KA-youtube-converted/C38B33ZywWs.m3u8/C38B33ZywWs.m3u8",
    "mp4": "http://s3.amazonaws.com/KA-youtube-converted/C38B33ZywWs.mp4/C38B33ZywWs.mp4",
    "png": "http://s3.amazonaws.com/KA-youtube-converted/C38B33ZywWs.mp4/C38B33ZywWs.png"
  },
  "duration": 555,
  "extra_properties": null,
  "ka_url": "http://www.khanacademy.org/video/adding-subtracting-negative-numbers",
  "keywords": "Math, negative, numbers, CC_7_NS_1_c",
  "kind": "Video",
  "readable_id": "adding-subtracting-negative-numbers",
  "relative_url": "/video/adding-subtracting-negative-numbers",
  "title": "Adding/Subtracting negative numbers",
  "url": "http://www.youtube.com/watch?v=C38B33ZywWs&feature=youtube_gdata_player",
  "views": 313883,
  "youtube_id": "C38B33ZywWs"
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
]
</pre>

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
]
</pre>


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
}
</pre>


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
]
</pre>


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
]
</pre>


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
]
</pre>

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
}
</pre>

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
]
</pre>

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
]
</pre>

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
]
</pre>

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
]
</pre>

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
]
</pre>