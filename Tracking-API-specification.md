###Deployment tracking request
To record an application deployment:
* **POST** ` /api/v1/track`
* Parameters:

   Parameter    |Value | Parameter Type |Description  | Data Type
   ------------ |------| ---------------|-------------|-------------
  `Content-Type`| `application/json` | header | Must be `application/json` | string
  `Body`| JSON, see details below | body |  Tracking payload | string  

  _Body_ Model:
  ```
  {
    application_name: string, 
    application_uris: string,
    application_version: string, 
    bound_vcap_services: string,
    code_version: string,        
    date_sent: dateTime,         
    repository_url: string,
    runtime: string,
    space_id: string
  }
  ```

    * application_name: Cloud Foundry Environment variable [VCAP_APPLICATION attribute `application_name`](http://docs.cloudfoundry.org/devguide/deploy-apps/environment-variable.html#VCAP-APPLICATION)
    * application_uris: Cloud Foundry Environment variable [VCAP_APPLICATION attribute `application_uris`](http://docs.cloudfoundry.org/devguide/deploy-apps/environment-variable.html#VCAP-APPLICATION)
    * application_version: Cloud Foundry Environment variable [VCAP_APPLICATION attribute `application_version`](http://docs.cloudfoundry.org/devguide/deploy-apps/environment-variable.html#VCAP-APPLICATION)
    * bound_vcap_services:
    * code_version: Sample application code version
    * date_sent: [ISO 8601 formatted date/time](http://xml2rfc.ietf.org/public/rfc/html/rfc3339.html#anchor14) `1985-04-12T23:20:50.52Z` (preferred)
    * repository_url: [GitHub] repository URL of the sample application (e.g. `https://github.com/ibm-cds-labs/simple-data-pipe.git`)
    * runtime: one of `nodejs`, `java`, `python`,`go`, `swift`
    * space_id: Cloud Foundry Environment variable [VCAP_APPLICATION attribute `space_id`](http://docs.cloudfoundry.org/devguide/deploy-apps/environment-variable.html)



* Responses:

   Response codes:

   HTTP status code   | Reason | Response body
   ------------ |------| ---------------
   `201` | success | {"ok":true}
   `400` | body of tracking request is empty | 
   `500` | server-side error  | 

   Response headers:
   ```
    {
     "Content-Type": "application/json"
    }
   ```

Example:

```
POST https://deployment-tracker.mybluemix.net/api/v1/track

```