Welcome to the spot wiki!

#### Table of Contents  
[Request](#request) 

[Response](#response) 

[Route](#route)  

[Middleware](#middleware) 

[Public folder/Static files](#public) 

<a name="request"/>

## Request

The Request object is a parsed http request. 
It has: 
* url: String which is the url of the requested resource 

<a name="response"/>

## Response

<a name="route"/>

## Route

Routes in Spot are defined using the app.route() or app.route_file() functions which take in a path and a function. The function takes inn a request and a premade response. The function then modifies the response and returns it. When the response is returned it is written to the client.  

<a name="middleware"/>

## Middleware

<a name="public"/>

## Public folder/Static files
