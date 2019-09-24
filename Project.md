
# DATA 

    Datasets should contain following data:
    -user reviews + user ratings of music albums
    -songtitles of albums
    -metadata (eg. genre, duration)

# DATASETS 

    Possible datasets:

    Amazon dataset for Digital Music Purchase reviews https://s3.amazonaws.com/amazon-reviews-pds/tsv/amazon_reviews_us_Digital_Music_Purchase_v1_00.tsv.gz
    - (Problem) Needs to be crossreferenced with another dataset for metadata

    XX Million song dataset https://labrosa.ee.columbia.edu/millionsong/
    - (Problem) 280gb

    musicbrainz.org 
    - Download the VM network
    - Run a command or two to get access
    - Free, easy to setup  
    - They go a little further by containerizing the DB and a couple other apps against the OS, so you mess everything up as easily
    - Runs PostgreSQL, and it's 1 command sitting in your home directory to allow remote queries

    pitchfork.com
    - Python Wrapper to download reviews https://github.com/michalczaplinski/pitchfork

    wikidata.com
    - Metadata source

# ENTITIES

    Song
    - Title
    - Genre 
    - Duration

    Artist
    - Name
    - Genre
    - Brief description

    Album
    - Tracklist
    - Release Date

    Reviewer
    - Name
    - User/Professional
    - Review list

    Review
    - Score
    - Description
    - 

# HANDLING DATASETS

 OpenRefine http://openrefine.org/
  - Clean, Aggregate, Crossreference data






