
# Get paid to write and build cool stuff with Appbase.io

Appbase.io is building a data streams API for database queries - it combines the what was traditionally done with a database API with realtime capabilities so all results are always returned via a continuous streams interface. 

Instead of polling the database for changes, you can now tell Appbase to continuously push updated query results to applications in realtime. This is the start of an exciting new database access model that should make building modern, realtime apps dramatically easier. We're just scratching the surface of what's possible with the API and are looking for long-form tutorial content showing how appbase.io can be used with other libraries to build reactive apps.

![](http://i.imgur.com/Nu6D4h5.png)  

[Why we built Appbase?](https://github.com/appbaseio/recipes/wiki/Why-we-built-Appbase%3F)  

## The Program  

![](http://i.imgur.com/YZyoYAz.png)

## How it works?

You create an open-source project that uses appbase.io with a reactive frontend (or a different system) and write about it. We editorialize the content and publish it to our syndicate of 1000+ developers. Generally it takes 3-7 days to complete one project. Depending on the quality and descriptives of writing (code snippets, images), we pay between $100 - $200 for each article.

## What do we have for you?

For every successful project, we are giving away:

- ($100 - $200) in cash
- $100 in appbase.io credits
- An appbase.io t-shirt (availability depends on our stock)

## Getting started
- You can find our docs [here](docs.appbase.io).  
- We use slack for our communication, so if you've any doubts or ideas, you can ping us at [slack.appbase.io](http://slack.appbase.io).

## Completed Projects:  
- Build A Web Application with Backbone by Listening for Events - [Blog](https://scotch.io/tutorials/build-a-web-application-with-backbone-by-listening-for-events) | [Demo](https://pubsub-with-backbone-events.herokuapp.com/) | [Code](https://github.com/igorlima/pubsub-with-backbone-events)  
- Real-Time Graph Database as a Service with Appbase - [Blog](https://scotch.io/tutorials/real-time-graph-database-as-a-service-with-appbase) | [Demo](https://sample-appbase-with-d3.herokuapp.com/) | [Code](https://github.com/igorlima/sample_appbase_with_d3)  
- How to create a twitter clone in 300 lines of AngularJS using Appbase - [Blog](http://news.appbase.io/twitter-appbase/) | [Demo](http://twitter.appbase.io/) | [Code](http://twitter.appbase.io/docs/ng-code.html)  
- Realtime Colloboration tool to make meetings useful - [Demo](http://hooli.io/)  
- Building a realtime NodeJS app with Appbase - [Blog](http://news.appbase.io/appbase-on-nodejs/) | [Demo](http://appbaseio.github.io/jam-with-friends/) | [Code](https://github.com/sagarchandarana123/Auth-Example/) 
-  Building meetupblast: An app for the most happening meetups - [Blog](http://news.appbase.io/meetupblast/) | [Demo](http://appbaseio.github.io/meetupblast/) | [Code](https://github.com/appbaseio/meetupblast) 
- Foursquare realtime checkins - [Code](https://github.com/rishiloyola/CheckedIn)  
- Realtime users view on WebGl Globe - [Demo](http://yask123.github.io/RealtimeUsersWebgl-Globe/) | [Code](https://github.com/yask123/RealtimeUsersWebgl-Globe)

---

# Some Curated Ideas:

You can pick something from the list below or you can suggest your idea as well.

1. Build a reactive app using React.JS **``Up for grabs``**  
   **Description:** This is a flexible idea where we would like to see an app built on React.JS with the appbase.io data streams API. The core principles should involve making queries with both *historic* and *new* data, which is directly binded to the view through JSON APIs.  
   **Example:** Build a jobsite notifier with angel.co APIs (https://angel.co/api/spec/jobs). This would involve a backend worker for inserting data into appbase.io through the Angel API at specific intervals and then using continuous queries from the React app to compose the view and allow filtering of job opportunity by city / country; whether remote ok; tags;  
   **Bonus Project:** Bonus points for building an email notifier interface using Sendgrid / Mailgun to then send emails whenever a job matches  
   **Tags:** ``React.JS``, ``appbase.io``, ``emails``, ``NodeJS``, [``appbase-js``](https://github.com/appbaseio/appbase-js)  


2. Bitcoin Price alert through sendgrid - ``Puneet Agrawal``  
   **Description:** We would like to see an app where one can set at alert for a condition on the bitcoin price and get notified whenever that satisfies. The condition could be, a fixed price or a range. This would involve a backend worker for inserting data into appbase.io by polling any Bitcoin price API at specific intervals and then using continuous queries from the Node.js app which will listen for every condition mentioned by the user.  
   **Bonus Project:** Bonus points for building an email notifier interface using Sendgrid / Mailgun to then send emails whenever a job matches    
   **Tags:** ``appbase.io``, ``emails``, ``NodeJS``, [``appbase-js``](https://github.com/appbaseio/appbase-js)

3. Making typeracer kind of multiplayer game - ``Anudit Verma``  
   **Description:** The idea is to showcase how you can build realtime leaderboard for any game. We would like to see an app similar to type racer. The idea is that you will be making multi-player typing game where you will be streaming live score of all the players as soon as it changes. You will be required to track the position of the user in the content.  
   **Bonus Project:** Bonus points for getting the content from the Hacker news/Reddit titles and making people write them. It would be great to read the news by typing them.  
   **Tags:** ``appbase.io``, ``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js)

4. Turn Ola cabs Ride tracking API into streaming API - ``Yask Srivastava``  
   **Description:**  Recently launched Ola cabs API needs does not provide you continous update of the ride - you need to poll everytime you need an update. We can turn their API to streaming API. The idea is similar to building a real-time continuous API like [Twitter streaming API](https://dev.twitter.com/streaming/overview). This would involve a backend worker for inserting data into appbase.io by polling Ola cabs API at specific intervals and then anybody can subscribe to Appbase API. For your reference, [Here](https://blog.pusher.com/pusher-realtime-reddit-api/) is how Pusher transformed Reddit API into realtime API.  
   **Tags:** ``appbase.io``, ``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js) 
 
5. Building real time newsfeed like Twitter or Facebook - **``Up for grabs``**  
   **Description:** We would like to show developers how they can build realtime personalized newsfee. You can populate the data for the feed by running a backend worker for inserting data into appbase.io which will poll any data API at specific intervals or streaming data source ( Like Twitter or Instagram ). In the frontend, you still run the streaming query of appbase which will serve the purpose of showing the historical data along with the real time update with just one query. You can look at reference article [here](http://www.codinginboulder.com/2013/08/17/building-a-newsfeed-with-pusher-websocket-rails-and-angularjs/) and [here](http://www.pubnub.com/blog/the-easiest-way-to-create-a-realtime-rss-feed-using-python-and-javascript/).  
   **Bonus Project:** Bonus points for implement the follower mechanism like twitter and showing the newsfeed only to the followers/subscribers.  
   **Tags:** ``appbase.io``, ``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js)

6. Implementing Appbase role based Authorization using Passport.js - **``Up for grabs``**  
   **Description:** In many scenarios, we need to authorize the role of the person for allowing him to have write access on the data. To control who will have write access for Appbase in Node.js, We would use Passport.js to authenticate and then authorize the conditions based on the roles.  
   **Example:** Based on the pricing plan, restrict the API.  
   **Tags:** ``Node.js``, ``appbase.io``, ``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js)  

7. Implementing surge pricing using Appbase - **``Up for grabs``**  
   **Description:** We would like to build Uber like surge pricing using Appbase. This is the perfect solution to match supply and demand. It’s classic economics, supposedly: “Prices go up to encourage more drivers to go online. The increase in price is proportionate to demand".  
   **Tags:** ``appbase.io``, ``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js)  

8. Live stat notification using Appbase - **``Up for grabs``**  
   **Description:** The idea is to build a realtime stat notification to showcase how many users are viewing the page currently. For example, Expedia (and other hotel sites) have alerts that come and go that say things such as, "17 people have booked this hotel this week.". Basically, people are more inclined to buy something or perform actions if they believe that other people have done the same. It gives them confidence and a belief that their actions are 'approved' by other people. [Here](http://ux.stackexchange.com/questions/33515/are-live-stats-effective-e-g-5-people-are-viewing-this-hotel-right-now) is the reference to the problem statement.  
   **Tags:** ``appbase.io``, ``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js)  

9. Twitter like streaming search using Appbase - **``Up for grabs``**  
   **Description:** Twitter has really awesome search which is not only fast but beyond realtime. Whenever I search for any hashtags, it does not only show old results but also pushes the tweets which were created after you searched and matches your search query. The idea is to showcase how one can built streaming search like Twitter using Appbase. This project is highly conceptual and would require you to completely explain the difference from the alternatives. [Here](http://www.confluent.io/blog/real-time-full-text-search-with-luwak-and-samza/) is the reference blog post that we want to write.  
   **Tags:** ``appbase.io``, ``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js)
  
10. Build a live blogging platform using React.JS and Appbase- ``Lakhan Samani``    
    **Description:** Blogging platform allows user to create their own blog with live feeds on it. The idea is to have live discussion on your blog. So people can come and comment on your blog posts. It will be tool like [Tinypress](https://tinypress.co/) which will allow user to create their blog on github.  
   **Tags:** ``appbase.io``, ``React.js``

## Ongoing Contributions
For the developers who impress us, there will be an opportunity to be involved in some of our more involved bleeding edge open-source projects.