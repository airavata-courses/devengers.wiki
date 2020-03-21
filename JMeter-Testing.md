## Script for referral.

We have uploaded the Jmeter script for reference. You can find it in jmeterfiles folder in master branch.

#Steps:
1. You first have to login. You can login using postman or jmeter.

The JSON pakcet required
{
	"email": "suyash@gmail.com",
	"password": "qwerty123456"
}

Headers: 
Content-Type : application/json

2. Use the token recieved in response as header for load testing.

Refer the apigateway.jmx in jmeterfiles folder for URL details.

