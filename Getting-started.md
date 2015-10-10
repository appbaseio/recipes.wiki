
# Write for Appbase.io

Appbase.io is building a data streams API for database queries - it combines the what was traditionally done with a database API with realtime capabilities so all results are always returned via a continuous streams interface. We're just scratching the surface of what's possible with the API and are looking for long-form tutorial content showing how appbase.io can be used with other libraries to build reactive apps.

## What do we have for you?

For every successful project, we are giving away:

- $100 in cash
- $100 appbase.io credits
- An appbase.io t-shirt
- Publish under an open-source license
- Greater visibility for your article through our 1000+ developer syndicate network


## Ongoing Contributions
For the developers who impress us, there will be an opportunity to be involved in some of our more involved bleeding edge open-source projects.

---

# Some Curated Ideas:

You can pick something from the list below or you can suggest your idea as well.

1. Build a reactive app using React.JS ``**Up for grabs**``  
   **Description:** This is a flexible idea where we would like to see an app built on React.JS with the appbase.io data streams API. The core principles should involve making queries with both *historic* and *new* data, which is directly binded to the view through JSON APIs.  
   **Example:** Build a jobsite notifier with angel.co APIs (https://angel.co/api/spec/jobs). This would involve a backend worker for inserting data into appbase.io through the Angel API at specific intervals and then using continuous queries from the React app to compose the view and allow filtering of job opportunity by city / country; whether remote ok; tags;  
   **Bonus Project:** Bonus points for building an email notifier interface using Sendgrid / Mailgun to then send emails whenever a job matches  
   **Tags:** ``React.JS``, ``appbase.io``, ``emails``, ``NodeJS``, [``appbase-js``](https://github.com/appbaseio/appbase-js)  


2. Bitcoin Price alert through sendgrid - ``Puneet Agrawal``  
   **Description:** We would like to see an app where one can set at alert for a condition on the bitcoin price and get notified whenever that satisfies. The condition could be, a fixed price or a range. This would involve a backend worker for inserting data into appbase.io by polling any Bitcoin price API at specific intervals and then using continuous queries from the Node.js app which will listen for every condition mentioned by the user.  
   **Bonus Project:** Bonus points for building an email notifier interface using Sendgrid / Mailgun to then send emails whenever a job matches    
   **Tags:** ``appbase.io``, ``emails``, ``NodeJS``, [``appbase-js``](https://github.com/appbaseio/appbase-js)

3. Making typeracer kind of multiplayer game - ``**Up for grabs**``  
   **Description:** We would like to see an app similar to type racer. The idea is that you will be making multi-player typing game where you will be streaming live score of all the players as soon as it changes. You will be required to track the position of the user in the content.  
   **Bonus Project:** Bonus points for getting the content from the Hacker news/Reddit titles and making people write them. It would be great to read the news by typing them.  
   **Tags:** ``appbase.io``, ``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js)

4. Turn Ola cabs Ride tracking API into streaming API - ``**Up for grabs**``  
   **Description:**  Recently launched Ola cabs API needs does not provide you continous update of the ride - you need to poll everytime you need an update. We can turn their API to streaming API. The idea is similar to building a real-time continuous API like [Twitter streaming API](https://dev.twitter.com/streaming/overview). This would involve a backend worker for inserting data into appbase.io by polling Ola cabs API at specific intervals and then anybody can subscribe to Appbase API. For your reference, [Here](https://blog.pusher.com/pusher-realtime-reddit-api/) is how Pusher transformed Reddit API into realtime API.  
   **Tags:** ``appbase.io``, ``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js)  
5. Building real time newsfeed like Twitter or Facebook - ``**Up for grabs**``  
Since feeds are quite common in realtime web, show how you can build it with appbase. You will run a worker which will poll or get a streaming data source ( Like Twitter or Instagram) and index the data into Appbase, and then use Appbase API in the frontend to stream it realtime.
You can look at reference article [here](http://www.codinginboulder.com/2013/08/17/building-a-newsfeed-with-pusher-websocket-rails-and-angularjs/) and [here](http://www.pubnub.com/blog/the-easiest-way-to-create-a-realtime-rss-feed-using-python-and-javascript/).
Preferred frontend framework: React.js, Angular.js 

1. Building live collaborative editor - ``**Up for grabs**``  
Building very basic version of Google docs - something along the line of Firepad/coderpad.io. In the frontend, You can use [Quilljs](http://quilljs.com/) or any rich editor library. You will be using appbase to store and stream the document changes to all the subscribers realtime.
Preferred frontend framework: React.js, Angular.js 

1. Third Party APIs: Implementing Appbase role based authentication using Passport js - ``**Up for grabs**``  