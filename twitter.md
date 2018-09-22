# Example Tweet

This is an example tweet containing all the information you can get using the Twitter API:

The string to the key "text" only contains a truncated status text of max. 140 characters. If the status is truncated the whole text can be found under "extended_tweet" \ "full_text".

```
{
  "created_at": "Sat Sep 22 13:02:35 +0000 2018",
  "id": 1043485711687663600,
  "id_str": "1043485711687663617",
  "text": "@BlaugranesBarca Absolutely. If there is a current player that can sit at that table it is Ronaldo only.  Leaving M… https://t.co/Zi4byAIU7O",
  "display_text_range": [
    17,
    140
  ],
  "source": "<a href=\"http://twitter.com/download/android\" rel=\"nofollow\">Twitter for Android</a>",
  "truncated": true,
  "in_reply_to_status_id": 1043288798916948000,
  "in_reply_to_status_id_str": "1043288798916947968",
  "in_reply_to_user_id": 404981938,
  "in_reply_to_user_id_str": "404981938",
  "in_reply_to_screen_name": "BlaugranesBarca",
  "user": {
    "id": 4298888969,
    "id_str": "4298888969",
    "name": "Juan Garcia",
    "screen_name": "newjersey08",
    "location": "United States",
    "url": null,
    "description": "Family man. Retired military. Boricua. Barca Cule & Miami Hurricane for life. Member Penya FCB NYC.",
    "translator_type": "none",
    "protected": false,
    "verified": false,
    "followers_count": 25,
    "friends_count": 12,
    "listed_count": 0,
    "favourites_count": 1282,
    "statuses_count": 904,
    "created_at": "Fri Nov 27 18:31:21 +0000 2015",
    "utc_offset": null,
    "time_zone": null,
    "geo_enabled": false,
    "lang": "en",
    "contributors_enabled": false,
    "is_translator": false,
    "profile_background_color": "C0DEED",
    "profile_background_image_url": "http://abs.twimg.com/images/themes/theme1/bg.png",
    "profile_background_image_url_https": "https://abs.twimg.com/images/themes/theme1/bg.png",
    "profile_background_tile": false,
    "profile_link_color": "1DA1F2",
    "profile_sidebar_border_color": "C0DEED",
    "profile_sidebar_fill_color": "DDEEF6",
    "profile_text_color": "333333",
    "profile_use_background_image": true,
    "profile_image_url": "http://pbs.twimg.com/profile_images/954793295909138433/yKJGw8m6_normal.jpg",
    "profile_image_url_https": "https://pbs.twimg.com/profile_images/954793295909138433/yKJGw8m6_normal.jpg",
    "default_profile": true,
    "default_profile_image": false,
    "following": null,
    "follow_request_sent": null,
    "notifications": null
  },
  "geo": null,
  "coordinates": null,
  "place": null,
  "contributors": null,
  "retweeted_status": { XXX },
  "is_quote_status": false,
  "extended_tweet": {
    "full_text": "@BlaugranesBarca Absolutely. If there is a current player that can sit at that table it is Ronaldo only.  Leaving Messi out of top 3 for any award is ridiculous. To say a player who won three trophies and lead all of Europe in scoring and was in top 5 in assists also, is unbelievable.",
    "display_text_range": [
      17,
      285
    ],
    "entities": {
      "hashtags": [],
      "urls": [],
      "user_mentions": [
        {
          "screen_name": "BlaugranesBarca",
          "name": "BarcaBlaugranes",
          "id": 404981938,
          "id_str": "404981938",
          "indices": [
            0,
            16
          ]
        }
      ],
      "symbols": []
    }
  },
  "quote_count": 0,
  "reply_count": 0,
  "retweet_count": 0,
  "favorite_count": 0,
  "entities": {
    "hashtags": [],
    "urls": [
      {
        "url": "https://t.co/Zi4byAIU7O",
        "expanded_url": "https://twitter.com/i/web/status/1043485711687663617",
        "display_url": "twitter.com/i/web/status/1…",
        "indices": [
          117,
          140
        ]
      }
    ],
    "user_mentions": [
      {
        "screen_name": "BlaugranesBarca",
        "name": "BarcaBlaugranes",
        "id": 404981938,
        "id_str": "404981938",
        "indices": [
          0,
          16
        ]
      }
    ],
    "symbols": []
  },
  "favorited": false,
  "retweeted": false,
  "filter_level": "low",
  "lang": "en",
  "timestamp_ms": "1537621355350"
}
```


