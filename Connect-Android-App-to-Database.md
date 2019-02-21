## This page will introduce the way I am using to connect to a SQL database from the Android App using Web service

[Back Home](https://github.com/hellcy/GramDispatch/wiki)

* The most common way is by using a webservice, simply write a webservice method in PHP or any other language . And From your android app by using http client request and response , you can hit the web service method which will return whatever you want.

* I wrote a API controller and let it returns a JSON file. Then I use Retrofit to do all the GET or POST requests. Retrofit is an open source java library which can be used as web service client API. It can help you construct web service access url,  send the request to web service by numerous HTTP method such as GET, POST, DELETE etc.It can send parameters such as url query string or html form fields value to web server also.

* When web service return data to client, it can use data converter to parse out the response data by the data format ( json, xml etc) and return related java object list.

* GET request: When you access to the certain URL, the api controller will be called and returns a JSON file with the requested data. Then on the Android side, Retrofit is a third party library that can help me to serialize data. I use it to grab and post data with the database.

* POST request: similar to GET, on Android side, Retrofit will send JSON data to a certain URL, the JSON data will be included in the URL's body in raw JSON format. Then, the controller should have a POST api to receive the JSON data, taking a JObject as a parameter. Deserilize it using JSONSerilizer.

[Back Home](https://github.com/hellcy/GramDispatch/wiki)