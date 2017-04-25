### 1. Enable Deployment Tracker client 

Choose the appropriate Deployment Tracker client implementation for your project and follow the setup instructions
- [Node.js](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-node)
- [Python](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-python)
- [Java](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-java)
- [Go](https://github.com/IBM-Bluemix/cf_deployment_tracker_client_go)
- [Swift](https://github.com/IBM-Bluemix/cf-deployment-tracker-client-swift)

### 2. Perform test deployment

Deploy your sample application to Bluemix.

### 3. Verify that deployments are tracked as expected

To validate that your tracking configuration was correct:
 - Open https://deployment-tracker.mybluemix.net/stats in a web browser and log in using your IBM ID (not intranet id!)
 - Search for your sample application's repository URL, e.g. `https://github.com/IBM-Bluemix/todo-apps.git`
 - If an entry is found your tracking configuration is okay. Otherwise verify your configuration.
 ![embed](../wiki/images/found.png)

### 4. (Optional) Embed deployment badge or button

 - Click on the magnifying glass next to the repository URL
 ![embed](../wiki/images/detail_link.png)
 - Embed your deployment badge or _Deploy to Bluemix_ button in your readme, blog post or other asset.

 ![embed](../wiki/images/embed.png)

