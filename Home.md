Welcome to the GramDispatch wiki!

* This Android app is used to track the products collected for each job order.
* Development IDE: Android Studio
* API development IDE: Visual Studio
* Testing tool: Postman

* Normally, when a order is finished, products will be transferred to the warehouse waiting to be collected. Once the customer is here to pick up the products, we need to let someone to go to the warehouse with a product checklist and pickup the correct products. We used to print the order out and now we want to make an Android app so we can check the order details using the app.

* Some of the features include:
1. Get job order details
2. Picking stage: User can tick products they have been collected so far, and save it in a temporary file in the device. If they stopped picking, they can access to the file and get the data and resume their work at a later time.
3. Packing stage: User will move the products into many boxes and specify which products are in which boxes. Then measure the weight of each box, and print out a label for each packing box which is used as an ID.
4. Loading stage: Customer will come to here to load the box. We need to keep track of what we have loaded.
5. At each stage: user can save the progress to the file saved locally and upload the saved products tracking file to the database where there is internet connection.

* [Connect Android App to Database](https://github.com/hellcy/GramDispatch/wiki/Connect-Android-App-to-Database)

 