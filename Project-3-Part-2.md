                                        ## Final Problem Statement



## Problem 4 :
There was no efficient rollout policy for the application. Any small change in the application required a full pipeline to be run and a complete replacement of existing service with the new service. The problem with this approach was that it was risky. If some error occurs in the production environment then it could lead to catastrophe. Hence we needed a mechanism where we can gradually rollout our application to a small percentage of users initially and then depending on the response and monitoring the requests we can increase our target audience for the new service.

Enhancement in the problem statement: 
While exploring canary deployments in Istio we got to know that there are also some advanced techniques for canary deployment (Dark Release). These techniques allow us to deploy a new version using Istio and making it available to the audience who fits certain criteria or fulfills certain conditions.
UseCase of this enhancement: In the real world normally organizations have staging and production environments. The staging environment is used for all the testing before deploying the application on the production environment. But there is always some catch or some differences in the environments which cause the application to fail in the production environment. This technique helps us to deploy a new release on the production environment and making it available only for special users ( eg. Developers and Testers). Once the developers are sure that the basic functionalities are working then they can go ahead with rolling out to a percentage of audience and gradually increasing the number.

### Methodology: 
We explored different techniques for this strategy which looked similar but have a different impact. Canary releases suit the best for our needs. We explored the implementation of canary deployment in Kubernetes and Istio.
The problem with Kubernetes canary releases is that there is no efficient mechanism to choose what percentage of traffic you want for the new canary deployment. It depends on the number of pods. If you want 10% traffic for version2 and 90% for version one then you'll have to create 10 replicas for the service and Kubernetes will automatically divide the traffic. But this is unnecessary scaling and utilization of resources. Istio provides a very flexible mechanism for weighted traffic hence we chose to go with Istio implementation.

### Implementation  

Standard Canary Deployment 
- The first step is to create a different version of the service and upload it to the docker hub. We changed the UI service for demo purposes. The change is in the login page where the email id place holder is replaced with login id. 
(Frontend/src/user/Signin.js)
- In the standard Kubernetes file we changed the uiDeployment.yaml. We added one more deployment with the new version and attached it to the same UI service.(Frontend/uiDeployment.yaml)
- We added an Istio specific YAML where we created a new virtual service with destination rules. ( IstioFiles/istio_rules_canary.yaml)
- We also explored advanced techniques for canary deployment with the imposition of certain conditions.

Dark Release:
- The implementation was basically header-based routing. If the request has a particular header then Istio will route the request to the new release.
- We decided to use our backend service "DataAnalysis" to implement dark release. But after failing several attempts we found that Istio does not support "header-propagation". This meant that we have to make changes in our code so that we can save and forward headers through different microservices.
- We are currently implementing this feature.

Github Commit Links:  86, 87, 88, 90
https://github.com/airavata-courses/devengers/commit/26db69181dc0af486bd7cb33241e3e90a417d509
https://github.com/airavata-courses/devengers/commit/cc693009a173048b254e86f73aa39a2c36a491ef
https://github.com/airavata-courses/devengers/commit/7f2b210a023ac52df39677f7c36da773fa8f0aec
https://github.com/airavata-courses/devengers/commit/41d53d0bae726d7c41c3553110e337fe4ca80072
https://github.com/airavata-courses/devengers/commit/25b49ee035cbf51bf90d9a768747e2f5b99f9879
https://github.com/airavata-courses/devengers/commit/523bd76ab7e57fbcc290ad7abf39e56bf8dedadd
https://github.com/airavata-courses/devengers/commit/691f1c4912754934359f2c979efd635d1fcbe969

Evaluation: For evaluation, you can go to the homepage and refresh the page multiple times to see the change. 
the URL: http://129.114.104.27:32177/
If you want to change the settings then just change the percentage of weights in IstioFiles/istio_rules_canary.yaml
and commit.
Note: As per Istio implementation 50:50 ratio does not mean that alternate request will be transmitted to different versions. The implementation is not round-robin but random instead. So it is not guaranteed that ever 2nd request will be split but overall at random, the request is split as per the given ratio.

Conclusion: Istio is reliable and more flexible in the implementation of application rollouts and provides many additional features than the standard Kubernetes. Although Istio does not support header propagation

