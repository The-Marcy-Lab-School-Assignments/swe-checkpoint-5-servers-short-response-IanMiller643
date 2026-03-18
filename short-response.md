# Short Response Questions

Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 6 points for each response (3 points for writing quality, 3 points for technical content).

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: Servers and HTTP

What is a server? Describe the HTTP request-response cycle including the key components of a request (method, endpoint, headers, body) and a response (status code, headers, body). Use an analogy to support your explanation.

**Your Answer:**

A **server** is a computer or a program that listens for incoming **HTTP requests** made by a **client**, and then sends back a **response**. This **request-response** cycle is similar to the dynamic between a student asking their instructors questions. A student can ask one of their instructors a question, and that instructor will give back a response based on the question ask. In this case, the student would be the client. Each question that they ask would be the request, and they can change the **endpoint** by going to a different instructor, who can then send back a response.


The client makes requests using:

- HTTP method: the action that's being requested which can be **GET**, **PATCH**, **POST** or **DELETE**.
- Url endpoint: the specific address of the resource.
- Headers: the metadata that's tied to the request.
- Body: data that's usually sent with a POST or PATCH request.

The server sends out a response that includes: 
- Status code: a three digit number indicating the result of a request.
- Headers: the metadata tied to teh response.
- Body: the data that's being sent back.


## Question 2: Middleware

What is middleware in Express? How does it differ from a regular controller? Explain the role of `next()` and provide an example of when middleware is useful.

**Your Answer:**

In Express, **middleware** is a function that gets a hold of HTTP requests made to the server and processes them in different ways. It is different from a regular controller in that it doesn't normally send back a response to a client, but instead passes the request to the next middleware or controller. This is done with  `next()` at the end of the function. An example of where middleware is useful is when you want the server to log information about a request each time one is made. 
```js
const logRoutes = (req, res, next) => {
  const time = new Date().toLocaleString();
  console.log(`${req.method}: ${req.originalUrl} - ${time}`);
  next(); 
};

app.use(logRoutes);
```
In the example above, the `logRoutes` middleware is logging the the request's HTTP method, url, and the time it was made. Then `app.use(logRoutes)` is being invoked to register this middleware whenever any type of request is made. Without this middleware, we would have to rewrite this functionality for every single one of our controllers, making our code redundant. 
## Question 3: API Key Security

Why is it dangerous to use API keys in client-side (frontend) code? Explain how a backend server solves this problem (the "proxy" pattern). Include what role environment variables (`.env`) play in this approach.

**Your Answer:**

Since **API keys** are sensitive information that allow you to use an API's limited resources as a developer, it's something you don't want anyone to have access to. Using this key in client-side code will expose it as users will be served your code, and the key will be found in the url of a fetch. We can solve this problem by using the API key to fetch the data in our backend server instead, as the client can't see what the server is doing. The server can then make an API **endpoint** for the client to access this data. The only problem is that if you were to upload this code publicly to github, the API key would still be visible. To prevent this we would create a `.env` file that will hold our sensitive variables in `key="value"` pairs. This file would then be listed in the `.gitignore` file so that the variables can only be accessed by our computer.

## Question 4: Debugging a Server

A fellow student is building an Express server. They send a `PATCH` request to `/api/bookmarks/1` using Postman, but they receive a `404` status code. List at least three things you would check to debug this issue and explain why each one could be the cause of the problem.

**Your Answer:**

In order to debug this issue, the student could check:

1. Whether or not they have the route parameter properly set up for that endpoint. If they're not using the right variable to access what the user inputted into the route parameter, then the specific bookmark won't be able to be updated.

2. If the name of endpoint is correct. A `404` status code will be received if there is a mistake in the spelling of the endpoint. For example, if the `PATCH` request being made is at `/api/bookmark/1` instead of `/api/bookmarks/1`.

3. If they have a fallback endpoint with the status code `404` being called before the rest of their endpoints. Since only one response can be sent out per request, this response being sent first prevents the other resources from being accessed. 