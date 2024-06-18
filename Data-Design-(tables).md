Main Record table (_KV_ARTICLES_) Columns:
* ARTICLE_ID - Integer
* TITLE - String
* RETRIEVED_ON - Timestamp
* PUBLISHED_ON - Timestamp
* WEB_URL - String
* SOURCE_ID - Integer
* SUMMARY - String

***

Source Types table (_KV_SOURCES_) Columns:
* SOURCE_ID - Integer
* SOURCE_DESC - String

***

Article Content table (_KV_ARTICLE_TEXT_) Columns:
* ARTICLE_ID - Integer, FK from KV_ARTICLES
* ARTICLE_TEXT - CLOB or BLOB, will contain the text extracted from the article for re-indexing as needed.  Since it'll be accessed rarely, we should store it compressed (gzip) as either a CLOB (base64 string) or BLOB (raw bytes) to save disk space.  Likewise, we're putting it in a separate table so queries on KV_ARTICLES aren't bogged down by it.

***

YouTube Video Timestamp table (_KV_VIDEO_TIMESTAMPS_) Columns:
* ARTICLE_ID - Integer, FK from KV_ARTICLES
* TIMESTAMPS - CLOB or BLOB, see ARTICLE_TEXT in the table above.  In that table, we'll separate the dialog from the timestamps for easy searching, but this table will contain the timestamps.  The idea is if a search is performed on a phrase, we can check the line number in KV_ARTICLE_TEXT with the phrase against the line number here to find the point in the video where it is said and display it in the results.

***

Tag/Category Table (_KV_TAGS_) Columns:
* TAG_ID - Integer
* TAG_NAME - String

***

Tag Article Link Table (_KV_ARTICLE_TAGS_) Columns:
* ARTICLE_ID - Integer, FK from KV_ARTICLES
* TAG_ID - Integer, FK from KV_TAGS

***

Article Group Table (_KV_GROUPINGS_) Columns:
* GROUP_ID - Integer
* GROUP_NAME - String

***

Article Group Link Table (_KV_ARTICLE_GROUPINGS_) Columns:
* GROUP_ID - Integer, FK from KV_GROUPINGS
* ARTICLE_ID - Integer, FK from KV_ARTICLES