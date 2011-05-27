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