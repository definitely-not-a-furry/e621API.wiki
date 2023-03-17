# Basics

cat dog
 Search for posts that are tagged with both cat and dog. Tags are separated by spaces.

red_panda african_wild_dog
Words within each tag are separated by underscores.

~cat ~dog
Search for posts that are tagged either cat or dog (or both). May not work well when combined with other syntaxes.

-chicken
Search for posts that don't have the chicken tag.

fox -chicken
Search for posts that are tagged with fox and are not tagged with chicken.

african_*
Search for posts with any tag that starts with african_, such as african_wild_dog or african_golden_cat. May not work well when combined with other syntaxes.
Limit one wildcard per search.

# Sorting

Here's an easy table of sorting modifiers:

Search | What it does | Search | What it does
-- | -- | -- | --
order:id | Oldest to newest | order:random | Orders posts randomly *
order:score | Highest score first | order:score_asc | Lowest score first
order:favcount | Most favorites first | order:favcount_asc | Least favorites first
order:tagcount | Most tags first | order:tagcount_asc | Least tags first
order:comment_count | Most comments first | order:comment_count_asc | Least comments first
order:comment_bumped | Posts with the newest comments | order:comment_bumped_asc | Posts that have not been commented on for the longest time
order:mpixels | Largest resolution first | order:mpixels_asc | Smallest resolution first
order:filesize | Largest file size first | order:filesize_asc | Smallest file size first
order:landscape | Wide and short to tall and thin | order:portrait | Tall and thin to wide and short
order:change | Sorts by last update sequence |   |  
order:duration | Video duration longest to shortest | order:duration_asc | Video duration shortest to longest

* If you need deterministic results, add randseed:123 to your search. Passing the same seed will return the same set of random posts. This supports pagination, and the following pages will contain no duplicates.

# User-Based Metatags

These metatags are used to search for posts based on user-related information.

The basic form is metatag:username (e.g., favoritedby:Bob)  
Search | What it does  
 -- | --
user:user|Posts uploaded by user
user:!17633 | Posts uploaded by a user with the ID # 17633, rather than the name "17633"
fav:user|Posts favorited by user
approver:user|Posts approved by user
deletedby:user|Posts deleted by user
commenter:user|Posts commented on by user
noteupdater:user|Posts with notes updated by user

* Change last 'user' with any username