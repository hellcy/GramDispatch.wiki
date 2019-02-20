## This page will introduce the way I am using to connect to a SQL database from the Android App using Web service

[Back Home](https://github.com/hellcy/GramDispatch/wiki)

* The most common way is by using a webservice, simply write a webservice method in PHP or any other language . And From your android app by using http client request and response , you can hit the web service method which will return whatever you want.

* I wrote a API controller and let it returns a JSON file. Then I use retrofit to do all the GET or POST requests.

* When you access to the certain URL, the api controller will be called and returns a JSON file with the requested data. Then on the Android side, Retrofit is a third party library that can help me to serialize data. I use it to grab and post data with the database.

[Back Home](https://github.com/hellcy/GramDispatch/wiki)