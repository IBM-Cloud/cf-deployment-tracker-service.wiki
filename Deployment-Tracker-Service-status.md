***

**November 20, 2017**: The Deployment Tracker Service is deprecated. If you are currently utilizing this service to track deployments of your sample application to the IBM Cloud you will need to migrate by the end of the year. Contact us in the `advo-metrics` Slack channel in [IBM Watson Cloud Platform](https://ibm-cloudplatform.slack.com) or [IBM Watson Data Platform](https://watsondataplatform.slack.com/). Thank you.
* The server now responds to tracking requests with [HTTP status code `410`](https://tools.ietf.org/html/rfc7231#section-6.5.9).
***

Upcoming changes:
 * December 2017: Service will be switched over to read-only mode. Tracking requests will be no longer recorded but deployment statistics are still returned.
