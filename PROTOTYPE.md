# P2 - Project Prototype

## Heroku URL

https://wbdv-harrisonjwong-project.herokuapp.com/

## Describe the API

Reddit is a social media and content aggregation site that allows users to comment and vote on content. Content on reddit is organized two ways: subreddits, and threads. First, content is generally divided into _subreddits_, where each hosts groups of content by topic. Then, in each _subreddit_, users can submit a _thread_ pertaining that topic. A _thread_ can link to another website (like a news article), contain an image, or just have text. 

In my prototype, I am allowing a user to search across all of reddit (any subreddit) for any thread based on what they enter in the search bar.

## The search criteria

Users can enter any text and it will be sent to the reddit search engine, and persisted in the url.

## Summary results

The results shows a list of threads returned by the reddit search engine. Each thread has a title which is displayed in the search results table as a link to the details page for that thread. Each result has a unique reddit ID that is not shown, but used when going to the details page.

## Details results

The details page gets details of a reddit thread based on the reddit ID passed in the URL.

The details page shows:

* The thread title
* A thumbnail, if the thread has one
* The date and time the thread was posted
* The subreddit it was posted to, and a link to that subreddit
* A link to the content (could be an image, a news article, or something else)
* The number of comments, and a link to the comments
* The number of upvotes, and the percent of upvotes out of votes total
* The number of awards (paid [real money] awards that can be given to a thread by a user)

Also, the depending on the type of thread, the details page may also show:

* A larger version of the thumbnail, if it is an image post
* The text inside of a text post

## Example queries:

### Example 1

Here, on the search page, I searched for `donut`. These are the titles of the reddit threads returned by the reddit search engine. The API URL is `https://www.reddit.com/search/.json?q=donut`.

![search results](https://raw.githubusercontent.com/harrisonjwong/wbdv-sp21-01-harrisonjwong-project/main/wiki-images/prototype-search-results.png)

I clicked on the `[Homemade] Glazed and Boston Cream Donuts` search result, and statistics about the thread are displayed. Also, we can see the thumbnail at the top, and the larger image at the bottom (since it is an image post). The API url is `https://www.reddit.com/m222u0/.json`, where `m222u0` is the reddit ID mentioned above.

![details page](https://raw.githubusercontent.com/harrisonjwong/wbdv-sp21-01-harrisonjwong-project/main/wiki-images/prototype-details.png)

Because reddit is a social media site, search results will change frequently based on what is currently considered "hot". As a result, searching something will not provide consistent results. The details page may also not be consistent, as the number of upvotes, comments, and awards changes based on user activity.

### Example 2

On the search page, I searched `biden`. The API URL is `https://www.reddit.com/search/.json?q=biden`. Here are the results:

![search results 2](https://raw.githubusercontent.com/harrisonjwong/wbdv-sp21-01-harrisonjwong-project/main/wiki-images/prototype-search-results-2.png)

I clicked the `Biden Signals Waning Taste for Bipartisanship Amid GOP Blowback` search result. The API URL is `https://www.reddit.com/mec1ud/.json` where `mec1ud` is the reddit ID. 

![details page 2](https://raw.githubusercontent.com/harrisonjwong/wbdv-sp21-01-harrisonjwong-project/main/wiki-images/prototype-details-2.png)
