Personal Test Set - CIS 4397 Group 6 (Fake News Detector)

WHAT THIS IS
Our own test set of 20 public Reddit posts from 2026 (10 real, 10 fake), used to
check how well our model (trained on Fakeddit + FakeNewsNet) works on new posts
it has never seen. Every post has a headline, a picture, and post numbers
(score, comments, time). All posts were made in 2026, years after the Fakeddit
data was collected, so none of them can be in the training data.

FILES
  meta.csv   one row per post (columns match personal_test_template.csv)
  images/    the post's picture, named in the image_filename column

WHERE THE POSTS CAME FROM
  Real (label 0) - 10 posts
    r/nottheonion        6   (Fakeddit "real" subreddit)
    r/news               3
    r/worldnews          1
  Fake (label 1) - 10 posts
    r/TheOnion           7   (Fakeddit "fake" subreddit: satire)
    r/fakehistoryporn    1   (Fakeddit "fake" subreddit: false connection)
    r/PropagandaPosters  1   (Fakeddit "fake" subreddit: misleading content)
    r/lovethissmug       1

HOW WE LABELED THEM
- Posts from Fakeddit's subreddits get the same label Fakeddit gives that
  subreddit.
- 5 posts come from subreddits Fakeddit never used, to test the model on new
  sources. For these we used this rule:
    real = a post in a major news subreddit that links to a real news outlet,
           and we checked the story against other news coverage;
    fake = a parody post made to look like news (here, a made-up headline about
           a celebrity).

HOW WE COLLECTED THEM
Each member picked posts by hand, saved the post's own picture (not a
screenshot of the Reddit page), and copied the title, score, number of comments
and post time. Titles were turned into clean_title the same way Fakeddit does
it (lowercase, punctuation removed).

  Rafael - 6 real + 6 fake
  Asher  - 2 real + 2 fake (collected Nov 28, 2026)
  Shakir - 2 real + 2 fake (collected Dec 1, 2026)

KNOWN LIMITS OF THE DATA
- Scores were read from Reddit, where large numbers are rounded (e.g. 56k = 56000).
- upvote_ratio is not shown on Reddit, so it is blank. Our code fills a blank
  with the median value from the training data.
- Asher's created_utc values are estimates from the "days ago" label (set to
  midnight UTC of that day), and his post links were not recorded.
- Most real posts have much higher scores than the fake ones, because news
  subreddits are much bigger than satire subreddits. The model may pick up on
  this instead of the content.

PRIVACY AND CONSENT
Public posts only. We did not collect usernames, comments, or any personal
information. No audio or faces of group members are included.
