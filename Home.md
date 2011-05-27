The Khan Academy API gives developers access to all types of Khan Academy data. It's a RESTful API, and all data is returned via JSON.

### Version

The current API version is 1.0. Documentation for [API v0.1](https://sites.google.com/a/khanacademy.org/forge/for-developers/technical/api) is also available. v0.1 is deprecated, and support will be discontinued on October 31, 2011.

### JSONP

All of the methods below return [JSONP](http://en.wikipedia.org/wiki/JSONP) if you add the `&callback=yourFunction` parameter to your request.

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
    {
        "api_url": "http://www.khanacademy.org/api/playlistvideos?playlist=Calculus", 
        "description": "Topics covered in the first two or three semesters of college calculus.  Everything from limits to derivatives to integrals to vector calculus. Should understand the topics in the pre-calculus playlist first (the limit videos are in both playlists)", 
        "kind": "Playlist", 
        "readable_id": "", 
        "title": "Calculus", 
        "url": "http://gdata.youtube.com/feeds/api/playlists/19E79A0638C8D449", 
        "youtube_id": "19E79A0638C8D449"
    }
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
    {
        "date_added": "Fri Mar 25 14:02:30 2011", 
        "description": "Ape Clarification - that they have no tails", 
        "duration": 64, 
        "ka_url": "http://www.khanacademy.org/video/ape-clarification", 
        "keywords": "ape, great, lesser, tail, primate", 
        "kind": "Video", 
        "playlists": [
            "Biology"
        ], 
        "position": 2, 
        "readable_id": "ape-clarification", 
        "title": "Ape Clarification", 
        "url": "http://www.youtube.com/watch?v=oFGkYA_diDA&feature=youtube_gdata_player", 
        "views": 17116, 
        "youtube_id": "oFGkYA_diDA"
    }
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
    {
        "covers": [], 
        "h_position": 19, 
        "kind": "Exercise", 
        "live": true, 
        "name": "power_rule", 
        "prerequisites": [
            "derivatives_1", 
            "multiplying_expressions_1"
        ], 
        "seconds_per_fast_problem": 14.0, 
        "short_display_name": "Power Rule", 
        "summative": false, 
        "v_position": 3
    }
]</pre>

<br/><br/><br/>

`/api/v1/playlists/library`

**Results**  
Retrieve entire heirarchical organization of all playlists and videos in the library. Playlists are organized into groups and sub-groups such as "Math" and "Developmental Math," respectively. The general organization follows the "jump to playlist" bar of links found on the www.khanacademy.org homepage.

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
                    "readable_id": "", 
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