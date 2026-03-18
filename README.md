# data-science-project-million-playlist-dataset
# Million Playlist Dataset Analysis & Recommendation System

## Overview
This project explores Spotify’s Million Playlist Dataset (MPD), a large-scale dataset (~35GB) containing 1 million user-generated playlists.

The objective is to design a **scalable data pipeline** and build a **music recommendation system** based on:
- Track similarity
- Playlist similarity
- Playlist continuation (recommendation)

This project combines **data engineering, large-scale processing, and machine learning concepts**.

---

## 📊 Dataset

- 1,000,000 playlists
- ~66 million track-playlist interactions
- ~2.2 million unique tracks
- ~295,000 artists
- ~520,000 albums
- JSON format (nested structure, 1000 files)

### ⚠️ Challenges
- Dataset too large for in-memory processing (35GB)
- Nested JSON structure
- High computational complexity (pairwise similarities)

---

## ⚙️ Tech Stack

- **Python**
- **Dask** → scalable & parallel computing
- **Pandas / NumPy**
- **Matplotlib / Seaborn**

---

## 🏗️ Data Engineering Pipeline

To handle the dataset efficiently, we built a **scalable pipeline using Dask**:

- Lazy loading of JSON files (`dask.delayed`)
- Distributed processing with `Dask Bag`
- Conversion to `Dask DataFrame`
- Parallel computation across cores

✅ Key advantages:
- Out-of-memory computation
- Parallel execution
- Pandas-like interface

---

## 📈 Exploratory Data Analysis

Key insights from the dataset:

- Strong dominance of popular tracks (e.g. *HUMBLE.*, *One Dance*)
- Highly skewed artist distribution (Drake dominates playlists)
- Strong correlations:
  - Tracks ↔ Playlist duration (0.98)
  - Artists ↔ Albums (0.96)

👉 Playlist popularity (followers) is **not correlated** with structural features.

---

## 🎯 Track Similarity (Collaborative Filtering)

We compute similarity between tracks based on **co-occurrence in playlists**.

### Method:
- Represent each track as a set of playlists
- Compute **cosine similarity**:
similarity(A, B) = co-occurrence / sqrt(freq(A) * freq(B))


### Implementation:
- Sampled 1% of playlists (~10k)
- Generated track pairs using `itertools.combinations`
- Counted co-occurrences
- Built similarity matrix

---

## 🎼 Playlist Similarity

We measure similarity between playlists using **Jaccard similarity**:
J(A, B) = |A ∩ B| / |A ∪ B|


### Why Jaccard?
- Handles variable playlist sizes
- Captures overlap proportion

### Result:
- Identical playlists → score ≈ 1
- Different playlists → score ≈ 0
- Similar genres → medium scores (0.2–0.6)

---

## 🤖 Playlist Continuation (Recommendation System)

We designed a **hybrid recommender system** combining:

### 1. Collaborative Filtering (60%)
- Find playlists similar to the seed playlist
- Recommend tracks from those playlists

### 2. Content-Based Filtering (40%)
- Use track similarity
- Recommend musically similar tracks

### 🔥 Final Score
- Normalize both scores
- Combine into a weighted score

---

## 📏 Evaluation

We evaluate the system using:

- **Precision** → relevant recommendations
- **Recall** → coverage of true tracks

✅ Hybrid approach outperforms individual methods.

---

## 🚀 How to Run

```bash
git clone https://github.com/Hadjarasani/data-science-project-million-playlist-dataset.git
cd data-science-project-million-playlist-dataset
jupyter notebook




# The Million Playlist Dataset
(Documentation updated Aug 5, 2020)

The Million Playlist Dataset contains 1,000,000 playlists created by
users on the Spotify platform.  It can be used by researchers interested
in exploring how to improve the music listening experience.

## What's in the Million Playlist Dataset (MPD)
The MPD contains a million user-generated playlists. These playlists
were created during the period of January 2010 through October 2017.
Each playlist in the MPD contains a playlist title, the track list
(including track metadata) editing information (last edit time, 
number of playlist edits) and other miscellaneous information 
about the playlist. See the **Detailed
Description** section for more details.

## License
Usage of the Million Playlist Dataset is subject to these 
[license terms](https://www.aicrowd.com/challenges/spotify-million-playlist-dataset-challenge/challenge_rules)

## Citing the Million Playlist Dataset
To use this dataset, please cite the following [paper](https://dl.acm.org/doi/abs/10.1145/3240323.3240342):

*Ching-Wei Chen, Paul Lamere, Markus Schedl, and Hamed Zamani. Recsys Challenge 2018: Automatic Music Playlist Continuation. In Proceedings of the 12th ACM Conference on Recommender Systems (RecSys ’18), 2018.*

## Getting the dataset
The dataset is available at [https://www.aicrowd.com/challenges/spotify-million-playlist-dataset-challenge](https://www.aicrowd.com/challenges/spotify-million-playlist-dataset-challenge)

## Verifying your dataset
You can validate the dataset by checking the md5 hashes of the data.  From the top level directory of the MPD:
   
    % md5sum -c md5sums
  
This should print out OK for each of the 1,000 slice files in the dataset.

You can also compute a number of statistics for the dataset as follows:

    % python src/stats.py data
  
The output of this program should match what is in 'stats.txt'. Depending on how 
fast your computer is, stats.py can take 30 minutes or more to run.

## Detailed description
The Million Playlist Dataset consists of 1,000 slice files. These files have the naming convention of:

mpd.slice._STARTING\_PLAYLIST\_ID\_-\_ENDING\_PLAYLIST\_ID_.json

For example, the first 1,000 playlists in the MPD are in a file called 
`mpd.slice.0-999.json` and the last 1,000 playlists are in a file called
`mpd.slice.999000-999999.json`.

Each slice file is a JSON dictionary with two fields:
*info* and *playlists*.

### `info` Field
The info field is a dictionary that contains general information about the particular slice:

   * **slice** - the range of slices that in in this particular file - such as 0-999
   * ***version*** -  - the current version of the MPD (which should be v1)
   * ***description*** - a description of the MPD
   * ***license*** - licensing info for the MPD
   * ***generated_on*** - a timestamp indicating when the slice was generated.

### `playlists` field 
This is an array that typically contains 1,000 playlists. Each playlist is a dictionary that contains the following fields:


* ***pid*** - integer - playlist id - the MPD ID of this playlist. This is an integer between 0 and 999,999.
* ***name*** - string - the name of the playlist 
* ***description*** - optional string - if present, the description given to the playlist.  Note that user-provided playlist descrptions are a relatively new feature of Spotify, so most playlists do not have descriptions.
* ***modified_at*** - seconds - timestamp (in seconds since the epoch) when this playlist was last updated. Times are rounded to midnight GMT of the date when the playlist was last updated.
* ***num_artists*** - the total number of unique artists for the tracks in the playlist.
* ***num_albums*** - the number of unique albums for the tracks in the playlist
* ***num_tracks*** - the number of tracks in the playlist
* ***num_followers*** - the number of followers this playlist had at the time the MPD was created. (Note that the follower count does not including the playlist creator)
* ***num_edits*** - the number of separate editing sessions. Tracks added in a two hour window are considered to be added in a single editing session.
* ***duration_ms*** - the total duration of all the tracks in the playlist (in milliseconds)
* ***collaborative*** -  boolean - if true, the playlist is a collaborative playlist. Multiple users may contribute tracks to a collaborative playlist.
* ***tracks*** - an array of information about each track in the playlist. Each element in the array is a dictionary with the following fields:
   * ***track_name*** - the name of the track
   * ***track_uri*** - the Spotify URI of the track
   * ***album_name*** - the name of the track's album
   * ***album_uri*** - the Spotify URI of the album
   * ***artist_name*** - the name of the track's primary artist
   * ***artist_uri*** - the Spotify URI of track's primary artist
   * ***duration_ms*** - the duration of the track in milliseconds
   * ***pos*** - the position of the track in the playlist (zero-based)

Here's an example of a typical playlist entry:
  
        {
            "name": "musical",
            "collaborative": "false",
            "pid": 5,
            "modified_at": 1493424000,
            "num_albums": 7,
            "num_tracks": 12,
            "num_followers": 1,
            "num_edits": 2,
            "duration_ms": 2657366,
            "num_artists": 6,
            "tracks": [
                {
                    "pos": 0,
                    "artist_name": "Degiheugi",
                    "track_uri": "spotify:track:7vqa3sDmtEaVJ2gcvxtRID",
                    "artist_uri": "spotify:artist:3V2paBXEoZIAhfZRJmo2jL",
                    "track_name": "Finalement",
                    "album_uri": "spotify:album:2KrRMJ9z7Xjoz1Az4O6UML",
                    "duration_ms": 166264,
                    "album_name": "Dancing Chords and Fireflies"
                },
                {
                    "pos": 1,
                    "artist_name": "Degiheugi",
                    "track_uri": "spotify:track:23EOmJivOZ88WJPUbIPjh6",
                    "artist_uri": "spotify:artist:3V2paBXEoZIAhfZRJmo2jL",
                    "track_name": "Betty",
                    "album_uri": "spotify:album:3lUSlvjUoHNA8IkNTqURqd",
                    "duration_ms": 235534,
                    "album_name": "Endless Smile"
                },
                {
                    "pos": 2,
                    "artist_name": "Degiheugi",
                    "track_uri": "spotify:track:1vaffTCJxkyqeJY7zF9a55",
                    "artist_uri": "spotify:artist:3V2paBXEoZIAhfZRJmo2jL",
                    "track_name": "Some Beat in My Head",
                    "album_uri": "spotify:album:2KrRMJ9z7Xjoz1Az4O6UML",
                    "duration_ms": 268050,
                    "album_name": "Dancing Chords and Fireflies"
                },
                // 8 tracks omitted
                {
                    "pos": 11,
                    "artist_name": "Mo' Horizons",
                    "track_uri": "spotify:track:7iwx00eBzeSSSy6xfESyWN",
                    "artist_uri": "spotify:artist:3tuX54dqgS8LsGUvNzgrpP",
                    "track_name": "Fever 99\u00b0",
                    "album_uri": "spotify:album:2Fg1t2tyOSGWkVYHlFfXVf",
                    "duration_ms": 364320,
                    "album_name": "Come Touch The Sun"
                }
            ],

        }


## Tools
There are some tools in the src/ directory that you can use with the dataset:
+ check.py - checks to se that the MPD is correct
+ deeper_stats.py - shows deep stats for the MPD
+ descriptions.py - surfaces the most common descriptions in the MPD
+ print.py - prints the full MPD
+ show.py - shows playlists by id or id range in the MPD
+ stats.py - iterates over the million playlist dataset and outputs info about what is in there.

## How was the dataset built
The Million Playist Dataset is created by sampling playlists from the billions of playlists that Spotify users have created over the years.  Playlists that meet the following criteria are selected at random:

 * Created by a user that resides in the United States and is at least 13 years old
 * Was a public playlist at the time the MPD was generated
 * Contains at least 5 tracks
 * Contains no more than 250 tracks
 * Contains at least 3 unique artists
 * Contains at least 2 unique albums
 * Has no local tracks (local tracks are non-Spotify tracks that a user has on their local device)
 * Has at least one follower (not including the creator)
 * Was created after January 1, 2010 and before December 1, 2017
 * Does not have an offensive title
 * Does not have an adult-oriented title if the playlist was created by a user under 18 years of age

Additionally, some playlists have been modified as follows:

 * Potentially offensive playlist descriptions are removed
 * Tracks added on or after November 1, 2017 are removed

Playlists are sampled randomly, for the most part, but with some dithering to disguise the true distribution of playlists within Spotify. [Paper tracks](https://en.wikipedia.org/wiki/Fictitious_entry) may be added to some playlists to help us identify improper/unlicensed use of the dataset.

## Overall demographics of users contributing to the MPD

### Gender
 * Male: 45%
 * Female: 54%
 * Unspecified: 0.5%
 * Nonbinary: 0.5%

### Age
 * 13-17:  10%
 * 18-24:  43%
 * 25-34:  31%
 * 35-44:   9%
 * 45-54:   4%
 * 55+:     3%

### Country
 * US: 100%


## Who built the dataset
The million playlist dataset was built by the following researchers @ Spotify:

* Cedric De Boom
* Paul Lamere
* Ching-Wei Chen
* Ben Carterette
* Christophe Charbuillet
* Jean Garcia-Gathright
* James Kirk
* James McInerney
* Vidhya Murali
* Hugh Rawlinson
* Sravana Reddy
* Marc Romejin
* Romain Yon
* Yu Zhao
