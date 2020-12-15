# **Shopping With Beacons**

## **API Design**

The API for this project allows a user to fetch products by specified region and if no region is provided, all products will be returned. The API uses MongoDB Atlas cloud database and Digital Ocean Ubuntu droplet for hosting our API.

The end points are as follows:
1. GET: 206.81.0.65:3000/api/v1/items
2. GET: 206.81.0.65:3000/api/v1/images/<image_name>

Before any or some of this functionality is provided, this API will execute some custom middleware as discussed below:

### `Middleware`
**1. Connecting to Database:**

Before hitting endpoint 1,  our API needs to connect to our MongoDB Atlas database to retrieve data. This middleware will establish this connection with the database using a database URL before processing any request. If the connection is established, the request will forward to the intended endpoint, otherwise an error response will be returned the users specifying that the database connection cannot be established. End point 2 does not need this middleware as these resources are not saved on the database but on the server itself, which does not need any database connection to be made for information retrieval. 

### `API Endpoints`

**1. GET: 206.81.0.65:3000/api/v1/items**

This endpoint fetches all discounted items from the database. Along with other item details, this endpoint also computes the discounted price of the items and returns it for every item in the result. This endpoint also fetches a query parameter called **region**. Region can have one of the following values: produce, lifestyle and grocery. This query parameter when specifies a value among these 3 specified values, the endpoint returns discounted products belonging only to that specific region (along with discount price). If the query parameter has any value other than the mentioned 3, an appropriate error is returned to the user. 

**2. GET: 206.81.0.65:3000/api/v1/images/<image_name>**

This endpoint will allow the user to fetch an image associated with any item available to be shopped. The image files are served as static files from the server, hence the endpoint will look for the image file with <image_name> on the server and will render it to the user.

### `Database Schema`

We have used MongoDB database for our application. The database resides on an Atlas cloud cluster. 

**1. The database has an items collection which will store the following fields for an item.**

<img src="https://github.com/rojatkaraditi/ShoppingWithBeacons/blob/master/Images/DB.png" width="1000" height="500"><br>
[Database schema](https://github.com/rojatkaraditi/ShoppingWithBeacons/blob/master/Images/DB.png)

- _id : unique id of the item
- price : price of the item
- discount : discount available on the item
- name : name of the item
- photo : name of the image associated with the item. 
- region : region to which the product belongs to

### `Server Data`

The images associated with each item are also stored and retrieved from the server (these are served as static server files). 