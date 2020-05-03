                                        ## Final Problem Statement



## Problem 4 :
There was no efficient rollout policy for the application. Any small change in the application required a full pipeline to be run and a complete replacement of existing service with the new service. The problem with this approach was that it was risky. If some error occurs in the production environment then it could lead to catastrophe. Hence we needed a mechanism where we can gradually rollout our application to a small percentage of users initially and then depending on the response and monitoring the requests we can increase our target audience for the new service. 

### Methodology: 
We explored different techniques for this strategy which were looked similar but have a different impact. Canary releases suit the best for our needs. We explored the implementation of canary deployment in Kubernetes and Istio.
The problem with Kubernetes canary releases is that there is no efficient mechanism to choose what percentage of traffic you want for the new canary deployment. It depends on the number of pods. If you want 10% traffic for version2 and 90% for version one then you'll have to create 10 replicas for the service and Kubernetes will automatically divide the traffic. But this is unnecessary scaling and utilization of resources. Istio provides a very flexible mechanism for weighted traffic hence we chose to go with Istio implementation.

### Implementation 👍 

- The first step is to create a different version of the service and upload it to the docker hub. We changed the UI service for demo purposes. The change is in the login page where the email id place holder is replaced with login id. 
(Frontend/src/user/Signin.js)
- In the standard Kubernetes file we changed the uiDeployment.yaml. We added one more deployment with the new version and attached it to the same UI service.(Frontend/uiDeployment.yaml)
- We added an Istio specific YAML where we created a new virtual service with destination rules. ( IstioFiles/istio_rules_canary.yaml)

Github Links:
https://github.com/airavata-courses/devengers/commit/26db69181dc0af486bd7cb33241e3e90a417d509
https://github.com/airavata-courses/devengers/commit/cc693009a173048b254e86f73aa39a2c36a491ef
https://github.com/airavata-courses/devengers/commit/7f2b210a023ac52df39677f7c36da773fa8f0aec
https://github.com/airavata-courses/devengers/commit/41d53d0bae726d7c41c3553110e337fe4ca80072

GitHub Issues related to this problem: 86, 87, 88.

Evaluation: For evaluation, you can go to the homepage and refresh the page multiple times to see the change. 
the URL: http://129.114.104.27:32177/
If you want to change the settings then just change the percentage of weights in IstioFiles/istio_rules_canary.yaml
and commit.
Note: As per Istio implementation 50:50 ratio does not mean that alternate request will be transmitted to different versions. The implementation is not round-robin but random instead. So it is not guaranteed that ever 2nd request will be splitted but overall at random the request are splitted as per the given ratio.

