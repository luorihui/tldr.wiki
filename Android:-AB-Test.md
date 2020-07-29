# Background
You want to run test on a small group of user before rolling out to the entire user population. The goal of these tests is to verify your theory so you don't invest all the engineering efforts without the expected return. 
# How it works
There are two parts. One is to have variants for each user segment. The variants can be supplied by an A/B test platform. The variants can be defined based on different criteria. For instance, it could be time based, randomly chosen or geo-location. 
The second part is the analytics part. You should be able to what you want to measure for each segment. 
# Providers
Firebase A/B test + Firebase Remote Config + User Attribute in Google Analytics  
* Firebase A/B allows you create experiments, set percentile of users vs control group. 
* User Attribute allows you set an attribute value for each app instance. And you can use user attribute as filter in Google Analytics. 