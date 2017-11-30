# Java 9 Http 2 bevindingen

## What does this new feature do?
- Add new and fancy builder api
- Support multiplexing -- multiple connections at once
- Async API
- Support Http/2 Server Push

![](https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/cbf9347f-24a2-4634-8a14-36ff95725dd6/normal-server-response.png)
![](https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/1bade7c5-f0b3-489f-b92d-82cac3067acc/server-push-response.png)

## What are the benefits/disadvantages?
Benefits:
- Easier in use
- fluent API

example:
## Nieuwe API
Vroeger:
```java
URL url = new URL("https://www.google.com/"); //Specify the URL
URLConnection urlConnection = url.openConnection(); //Create the connection
BufferedReader reader = new BufferedReader(new InputStreamReader(urlConnection.getInputStream())); //Create input stream and load into reader
String inputLine;
while ((inputLine = reader.readLine()) != null) { //Loop through and output each line in stream.
    System.out.println(inputLine);
}
reader.close(); //Close Reader
```
Nu:
```java
HttpClient httpClient = HttpClient.newHttpClient(); //Create a HttpClient
HttpRequest httpRequest = HttpRequest.newBuilder().uri(new URI("https://www.google.com/")).GET().build(); //Create a GET request for the given URI
HttpResponse<String> httpResponse = httpClient.send(httpRequest, HttpResponse.BodyHandler.asString()); //Send the request that will decode the body as a String
System.out.println(httpResponse.body()); //Output the body of the response
```

##

## Do you like the feature?
Yes, it looks promising.
Using the HTTP client library directly is not really used a lot. Usually we write servers exposing HTTP endpoints.
Server to server communication is usually handled using a library like Spring.

## Will you use it on your project?
Yes when/if we upgrade to java 9. And need to get resources via HTTP from a server that serves over HTTP2.

## What are the reasons you won’t be using it?
If it is packaged in another library, we will probably only use it indirectly.

## Resources
- https://blog.idrsolutions.com/2017/05/why-http2-client-in-java-9-is-important/
- https://labs.consol.de/development/2017/03/14/getting-started-with-java9-httpclient.html