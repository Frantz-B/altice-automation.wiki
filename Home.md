Welcome to the altice-automation wiki!

* Testing out this wiki

* init npm
* after using `nvm use 12`
* npm install cypress --save-dev

***

ℹ️  - Make sure to grab bearer token from browser session
* **Creatives**
  * `Dev` - https://altice.dev.kargo.com/api/v1/creatives

* **Kraken Exporter** `Recommend Postman because lengthy payload`
  * `Prod` - https://altice.prod.kargo.com/api/v1/kraken-exporter?token=97hYCnj1UcQRjGaoznHC
  * `Dev` - https://altice.dev.kargo.com/api/v1/kraken-exporter?token=97hYCnj1UcQRjGaoznHC


***
* Campaign with Metrics
  * 📌 - https://altice.dev.kargo.com/campaigns/516
***

* Good for automation:
  * https://kargo1.atlassian.net/browse/ALT-573
  * ALT-625



***
* Default Buffer for Altice Line-items
  * ```typescript 
    public addBufferGoal(goal: number): number {
      const buffer = 1.03;
      return Math.floor(goal * buffer);
    }
  * https://github.com/KargoGlobal/kam/blob/7845cebdedc42376e6b670f21bc74fc8c62c958b/src/service/kraken-service/LineItemPayload.ts#L98

*** 
* S3 link for file uploads
  * https://s3.console.aws.amazon.com/s3/buckets/storage.kargo.com/kam/altice/?region=us-east-1&tab=overview#