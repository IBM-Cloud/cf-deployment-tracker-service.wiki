***

**November 20, 2017**: The Deployment Tracker Service is deprecated. If you are currently utilizing this service to track deployments of your sample application to the IBM Cloud you will need to migrate by the end of the year. Contact us in the `advo-metrics` Slack channel in [IBM Watson Cloud Platform](https://ibm-cloudplatform.slack.com) or [IBM Watson Data Platform](https://watsondataplatform.slack.com/). Thank you.
* The server now responds to tracking requests with [HTTP status code `410`](https://tools.ietf.org/html/rfc7231#section-6.5.9).

**December 5, 2017**: 
 * The Deployment Tracker Service no longer captures tracking requests. 
 * **Applications that are using one of the Deployment Tracker Client libraries are advised to migrate to the [Metrics Collector Service](https://github.com/IBM/metrics-collector-service).**
 * The latest (and final) version of the [Deployment Tracker client for Node.js](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-node) on [NPMJS](https://www.npmjs.com/package/cf-deployment-tracker-client) no longer submits tracking requests. The new metrics client for Node.js can be found [here](https://github.com/IBM/metrics-collector-client-node). ([Migration_instructions](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-node/wiki/migrating-to-the-new-metrics-tracker-client))
 * The latest (and final) version of the [Deployment Tracker client for Python](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-python) on [PyPi](https://pypi.python.org/pypi/cf-deployment-tracker) no longer submits tracking requests. The new metrics client for Python can be found [here](https://github.com/IBM/metrics-collector-client-python). ([Migration instructions](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-python/wiki/migrating-to-the-new-metrics-tracker-client))

**December 6, 2017**: 
 * The latest (and final) version of the [Deployment Tracker client for Java](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-java) on the [Central Repository](https://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.ibm.bluemix.deploymenttracker%22) no longer submits tracking requests. The new metrics client for Java can be found [here](https://github.com/IBM/metrics-collector-client-java). ([Migration instructions](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-java/wiki/migrating-to-the-new-metrics-tracker-client))
 * The latest (and final) version of the [Deployment Tracker client for Swift](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-swift) no longer submits tracking requests. The new metrics client for Swift can be found [here](https://github.com/IBM/metrics-collector-client-swift). ([Migration instructions](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-swift/wiki/migrating-to-the-new-metrics-tracker-client))
 * The latest (and final) version of the [Deployment Tracker client for Electron](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-electron) no longer submits tracking requests. 
 * The latest (and final) version of the [Deployment Tracker client for Go](https://github.com/IBM-Bluemix/cf_deployment_tracker_client_go) no longer submits tracking requests. 

***

Upcoming changes:
 * January 2018: The Deployment Tracker Service will switched over to idle mode. All API requests are denied and statistics pages are disabled.
