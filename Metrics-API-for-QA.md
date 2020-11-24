In  Altice we needed way for QA to test the metrics. For that we have added a API which will allow QA to add metrics in the influx. Below is the example on how to use the API. Influx DB is time series database, so when you use API to add/update metrics, it will affect the overall outcome of results. 

💡 - This API cannot be used in production. It can be only used on dev environment and local/development environment.

***

To Add/Update Metrics:
* Route:
  * **POST** - https://altice.dev.kargo.com/api/v1/advertisers/{{:advertiserId}}/markAsTest

* Payload:
  * ```json 
    [
       {
         "ADVERTISER_ID": "10",
         "BIDS": "4344",
         "CAMPAIGN_ID": "20",
         "CLICK_TRACKER": "0",
         "CREATIVE_ID": "75",
         "IMPRESSION_TRACKER": "3150",
         "KRAKEN_AD_TAG": "1419",
         "LINE_ITEM_ID": "1000000041",
         "MOAT_INVIEW_MEASURABLE": "1286",
         "MOAT_INVIEW_PIXEL": "694",
         "MOAT_INVIEW_VIEWABLE": "774",
         "MOAT_MEASURABLE_PIXEL": "1218",
         "PLACEMENT_ID": "33",
         "SERVES": "1465",
         "TIME_ID_UTC": "2020081900",
         "VIDEO_CLICK": "0",
         "VIDEO_COMPLETE": "0",
         "VIDEO_IMPRESSION": "0",
         "VIDEO_Q1": "0",
         "VIDEO_Q2": "0",
         "VIDEO_Q3": "0",
         "VIDEO_START": "0"
       }
    ]

* As long as below information is same  in the payload, influx will execute update operation otherwise it will add new entry in the DB:
  * ```json
    "ADVERTISER_ID": "10",
    "CAMPAIGN_ID": "20",
    "PLACEMENT_ID": "33",
    "CREATIVE_ID": "75",
    "LINE_ITEM_ID": "1000000041",
    "TIME_ID_UTC": "2020081900"

* To Clear Metrics:
  * Route:
    * **POST** - https://altice.dev.kargo.com/api/v1/test-metrics/clear



***

📌 - **From Confluence Page** : https://kargo1.atlassian.net/wiki/spaces/UT/pages/1557200965/Metrics+API+for+QA