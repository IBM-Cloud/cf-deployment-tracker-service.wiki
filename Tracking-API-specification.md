###Deployment tracking request
To record an application deployment:
* **POST** ` /api/v1/track`
* Parameters:

   Parameter    |Value | Parameter Type |Description  | Data Type
   ------------ |------| ---------------|-------------|-------------
  `Content-Type`| `application/json` | header | Must be `application/json` | string
  `Body`| JSON, see details below | body |  Tracking payload | string  

  _Body_ Model (Example tracking request is listed at the bottom of this page):
  ```
  {
    application_name (string), 
    application_uris ([string], optional),
    application_version (string), 
    bound_vcap_services ([vcap_service_object],optional),
    code_version (string),        
    date_sent: (dateTime),         
    repository_url: (string),
    runtime: (string),
    space_id: (string)
  }
  ```

    * **application_name**: Cloud Foundry Environment variable [VCAP_APPLICATION attribute `application_name`](http://docs.cloudfoundry.org/devguide/deploy-apps/environment-variable.html#VCAP-APPLICATION) 
    * **application_uris** (_Optional_): Cloud Foundry Environment variable [VCAP_APPLICATION attribute `application_uris`](http://docs.cloudfoundry.org/devguide/deploy-apps/environment-variable.html#VCAP-APPLICATION)
    * **application_version**: Cloud Foundry Environment variable [VCAP_APPLICATION attribute `application_version`](http://docs.cloudfoundry.org/devguide/deploy-apps/environment-variable.html#VCAP-APPLICATION)
    * **bound_vcap_services** (_Optional_): Derived from Cloud Foundry Environment variable [`VCAP_SERVICES`](http://docs.cloudfoundry.org/devguide/deploy-apps/environment-variable.html#VCAP-SERVICES). 

     ```
        [
         {
           "<vcap_service_label>": {
                                   "count": <vcap_service_label_instance_count>,
                                   "plans": [
                                              "<vcap_service_label_instance_plan>"   
                                            ]
                                 }
         }
        ]
     ```

    * **code_version**: Sample application code version
    * **date_sent**: [ISO 8601 formatted date/time](http://xml2rfc.ietf.org/public/rfc/html/rfc3339.html#anchor14) (e.g. `1985-04-12T23:20:50.52Z`)
    * **repository_url**: [GitHub] repository URL of the sample application (e.g. `https://github.com/ibm-cds-labs/simple-data-pipe.git`)
    * **runtime**: one of [`nodejs`](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-node), [`java`](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-java), [`python`](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-python),[`go`](https://github.com/IBM-Bluemix/cf_deployment_tracker_client_go), [`swift`](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-swift)
    * **space_id**: Cloud Foundry Environment variable [VCAP_APPLICATION attribute `space_id`](http://docs.cloudfoundry.org/devguide/deploy-apps/environment-variable.html)

* Responses:

   Response codes:

   HTTP status code   | Reason | Response body
   ------------ |------| ---------------
   201 | success | `{"ok":true}`
   400 | body of tracking request is empty | 
   500 | server-side error  | 

   Response headers:
   ```
    {
     "Content-Type": "application/json"
    }
   ```

Example:

```
POST https://deployment-tracker.mybluemix.net/api/v1/track

  {
    "application_name": "my-simple-data-pipe", 
    "application_uris": ["my-simple-data-pipe.mybluemix.net"],
    "application_version": "5bbcb651-0ca4-4b67-b710-c327cd040257", 
    "bound_vcap_services": [
                            {
                             "cloudantNoSQLDB": {
                                                 "count": 1,
                                                 "plans": ["Shared"]
                                                }
                            }
                           ],
    "code_version": "0.1.0",        
    "date_sent": "2016-08-02T20:59:00.153Z",         
    "repository_url": "https://github.com/ibm-cds-labs/simple-data-pipe.git",
    "runtime": "nodejs",
    "space_id": "9b275cb0-9249-4c36-437a-3ef8682d3523"
  }

```