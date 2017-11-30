# Java 9 Http 2 bevindingen

## What does this new feature do?
- Add new and fancy builder api
- Support multiplexing -- multiple connections at once
- Push requests
- Async API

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
## Will you use it on your project?
## What are the reasons you won’t be using it?




