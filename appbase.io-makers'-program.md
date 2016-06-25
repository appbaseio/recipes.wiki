
# Get paid to write and build cool stuff with Appbase.io
[Join us on #slack - slack.appbase.io](http://slack.appbase.io)  
[Login link for #slack - appbase-stream.slack.com](http://appbase-stream.slack.com)

[Appbase.io](https://appbase.io) offers a data streams API for building reactive interfaces. It allows to query realtime streams with the same convenience as querying a historical database. We have only scratched the surface of what's possible with the API.

We are looking for creative showcases and tutorials on how reactive apps can be built with frontend libraries using appbase.io.

![Appbase.io reach today](http://i.imgur.com/Nu6D4h5.png)  

## The Program  

### You 

* Build something awesome leveraging appbase.io's datastream APIs.
* Write a long form article explaining the awesome.

### We

* Editorialize and publish the article and codebase to our syndicated network of 1000+ developers.
* Pay between $100 - $200 per article (via Google Wallet / Bitcoin / Paypal) depending on content length and quality, including code samples and lot of images.
* Provide $100 in appbase.io credits that can be used anytime over the next year.
* An appbase.io t-shirt (availability depends on our stock).

![](http://i.imgur.com/AIFciVs.png)

***


## Getting Started

### Step 1
Signup on [Appbase](http://appbase.io).   

### Step 2
We hang out on Slack. Come see us at [slack.appbase.io](http://slack.appbase.io) for any feedback, ideas or just some good ol' chat.   

### Step 3
Go though our [Docs](http://docs.appbase.io). Make your first API call on Appbase.

### Step 4
After you have made your first API call on Appbase, go through the curated list of the ideas below and discuss with us on [Slack](http://appbase-stream.slack.com) what interests you the most. You can also suggest your own ideas.

### Step 5
After we confirm the project on slack, add your name to the project and you're locked!

Typically, it takes between a week or two to complete these projects, keeping in mind the busy schedules. However - if we don't hear from you in this timeframe, the project will be reassigned to someone else.

You can also check out some of our **completed projects**:  
- Build A Web Application with Backbone by Listening for Events - [Blog](https://scotch.io/tutorials/build-a-web-application-with-backbone-by-listening-for-events) | [Demo](https://pubsub-with-backbone-events.herokuapp.com/) | [Code](https://github.com/igorlima/pubsub-with-backbone-events)  
- Real-Time Graph Database as a Service with Appbase - [Blog](https://scotch.io/tutorials/real-time-graph-database-as-a-service-with-appbase) | [Demo](https://sample-appbase-with-d3.herokuapp.com/) | [Code](https://github.com/igorlima/sample_appbase_with_d3)  
- How to create a twitter clone in 300 lines of AngularJS using Appbase - [Blog](http://news.appbase.io/twitter-appbase/) | [Demo](http://twitter.appbase.io/) | [Code](http://twitter.appbase.io/docs/ng-code.html)  
- Realtime Colloboration tool to make meetings useful - [Demo](http://hooli.io/)  
- Building a realtime NodeJS app with Appbase - [Blog](http://news.appbase.io/appbase-on-nodejs/) | [Demo](http://appbaseio.github.io/jam-with-friends/) | [Code](https://github.com/sagarchandarana123/Auth-Example/) 
-  Building meetupblast: An app for the most happening meetups - [Blog](http://news.appbase.io/meetupblast/) | [Demo](http://appbaseio.github.io/meetupblast/) | [Code](https://github.com/appbaseio/meetupblast) 
- Foursquare realtime checkins - [Demo](http://appbaseio.github.io/Now/) | [Code](https://github.com/appbaseio/Now)  
- Realtime users view on WebGl Globe - [Demo](http://yask123.github.io/RealtimeUsersWebgl-Globe/) | [Code](https://github.com/yask123/RealtimeUsersWebgl-Globe)
-  Bitcoin Price alert through sendgrid: [Demo](http://puneet24.github.io/bitcoin_price_alert_frontend/) | [Code](https://github.com/puneet24/bitcoin_price_alert_backend)
-  Ecommerce Price drop alert through sendgrid: [Code](https://github.com/puneet24/flipkart_extension_backend)

---

# Curated Ideas

You can pick something from the list below or you can suggest your idea as well.

1. Build a reactive app using React.JS - **``Cloves Junior``**    
   **Description:** This is a flexible idea where we would like to see an app built on React.JS with the appbase.io data streams API. The core principles should involve making queries with both *historic* and *new* data, which is directly binded to the view through JSON data.  
   **Example:** Build a jobsite notifier with angel.co APIs (https://angel.co/api/spec/jobs). This would involve a backend worker for inserting data into appbase.io through the Angel API at specific intervals and then using continuous queries from the React app to compose the view and allow filtering of job opportunity by city / country; whether remote ok; tags;  
   **Bonus Project:** Bonus points for building an email notifier interface using Sendgrid / Mailgun to then send emails whenever a job matches  
   **Tags:** ``React.JS``, ``appbase.io``, ``emails``, ``NodeJS``, [``appbase-js``](https://github.com/appbaseio/appbase-js)  

3. Making typeracer kind of multiplayer game - **``Khyrul Bashar``**    
   **Description:** The idea is to showcase how you can build realtime leaderboard for any game. We would like to see an app similar to type racer. The idea is that you will be making multi-player typing game where you will be streaming live score of all the players as soon as it changes. You will be required to track the position of the user in the content.  
   **Bonus Project:** Bonus points for getting the content from the Hacker news/Reddit titles and making people write them. It would be great to read the news by typing them.  
   **Tags:** ``appbase.io``, ``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js)

4. Turn Ola cabs Ride tracking API into streaming API - ``Up for grabs``  
   **Description:**  Recently launched Ola cabs API needs does not provide you continous update of the ride - you need to poll everytime you need an update. We can turn their API to streaming API. The idea is similar to building a real-time continuous API like [Twitter streaming API](https://dev.twitter.com/streaming/overview). This would involve a backend worker for inserting data into appbase.io by polling Ola cabs API at specific intervals and then anybody can subscribe to Appbase API. For your reference, [Here](https://blog.pusher.com/pusher-realtime-reddit-api/) is how Pusher transformed Reddit API into realtime API.  
   **Tags:** ``appbase.io``, ``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js) 
 
5. Building real time newsfeed like Twitter or Facebook - **``Up for grabs``**  
   **Description:** We would like to show developers how they can build realtime personalized newsfeed. You can populate the data for the feed by running a backend worker for inserting data into appbase.io which will poll any data API at specific intervals or streaming data source ( Like Twitter or Instagram ). In the frontend, you still run the streaming query of appbase which will serve the purpose of showing the historical data along with the real time update with just one query. You can look at reference article [here](http://www.codinginboulder.com/2013/08/17/building-a-newsfeed-with-pusher-websocket-rails-and-angularjs/) and [here](http://www.pubnub.com/blog/the-easiest-way-to-create-a-realtime-rss-feed-using-python-and-javascript/).  
   **Bonus Project:** Bonus points for implement the follower mechanism like twitter and showing the newsfeed only to the followers/subscribers.  
   **Tags:** ``appbase.io``, ``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js)

6. Implementing Appbase role based Authorization using Passport.js - **``Up for grabs``**  
   **Description:** In many scenarios, we need to authorize the role of the person for allowing him to have write access on the data. To control who will have write access for Appbase in Node.js, We would use Passport.js to authenticate and then authorize the conditions based on the roles.  
   **Example:** Based on the pricing plan, restrict the API.  
   **Tags:** ``Node.js``, ``appbase.io``, ``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js)  

7. Implementing surge pricing using Appbase - **``Aaditya Thakkar``**  
   **Description:** We would like to build Uber like surge pricing using Appbase. This is the perfect solution to match supply and demand. It’s classic economics, supposedly: “Prices go up to encourage more drivers to go online. The increase in price is proportionate to demand". In this project, we would like to see the simulation of number of cars and number of passenger - based on which price surge should be shown.  
   **Tags:** ``appbase.io``, ``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js)  

8. Twitter like streaming search using Appbase - **``Up for grabs``**  
   **Description:** Twitter has really awesome search which is not only fast but beyond realtime. Whenever I search for any hashtags, it does not only show old results but also pushes the tweets which were created after you searched and matches your search query. The idea is to showcase how one can built streaming search like Twitter using Appbase. This project is highly conceptual and would require you to completely explain the difference from the alternatives. [Here](http://www.confluent.io/blog/real-time-full-text-search-with-luwak-and-samza/) is the reference blog post that we want to write.  
   **Tags:** ``appbase.io``, ``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js)
  
9. Build a live blogging platform using React.JS and Appbase - **``Up for grabs``**  
    **Description:** Blogging platform allows user to create their own blog with live feeds on it. The idea is to have live discussion on your blog. So people can come and comment on your blog posts. It will be open source tool like [Tinypress](https://tinypress.co/) which will allow users to build and deploy easily and can have their own blog ready in few minutes. Blog posts will gets update by the push mechanism of appbase, i.e. it gives live data on blog page.    
   **Bonus Project:** Bonus points for building the discussion/comments on the blog. It will be updated real-time with Appbase continuous query.  
   **Tags:** ``appbase.io``, ``React.js``

10. Multi-threaded realtime chat like euphoria.io - ``Up for grabs``   
    **Description:** A multi-threaded chat where each top level topic is considered a discussion, and discussions can have any level of nested replies. This is also how Hacker News comments / reddit threads work. A straightforward data model mapping here is tying every room to an appbase.io **type** - making each type capable of full-text search and top-level chats within a type modeled as documents. Each reply can be embedded as nested JSON within a high-level document.  
![](https://i.imgur.com/83yr5sd.png)
    **Tags:** ``appbase.io``, ``websockets``  

11. Reactive app with Meteor.JS - **``Up for grabs``**  
    **Description:** - Meteor is a modern Javascript framework for building Javascript apps. With this app, you will be combining Meteor's featureset with Appbase's realtime queries API. An example app would be a product hunt clone built with Meteor, where search and realtime feeds are powered by appbase.io.
    **Reference:** - [Telescope](https://github.com/TelescopeJS/Telescope) is a meteor framework for quickly spinning up Hacker News / Product Hunt clones, but it uses Mongo for it's underlying data store.  
    **Note:** - You will either replace the default Mongo reliance in Telescope or build the UI from scratch (shouldn't be too hard given Meteor's high-level nature), and the article should explain the process.
    **Tags:** ``appbase.io``, ``Meteor``, ``Javascript``

12. Reactive app with Ionic framework - **``Up for grabs``**  
    **Description:** - Ionic (like React, Angular) is a Javascript framework for building hybrid mobile apps. It's similar to Angular in many respects, and we can build a realtime app using appbase.io with Ionic.  
    **Example app:** - Building a newsfeed / messaging app with Ionic.  
    **Blog Post:** - The blog should explain how Ionic works, why appbase.io makes sense for a realtime data store, and should include codesnippets / images to describe the app from start to deployment on iOS / Android.  
    **Tags:** ``appbase.io``, ``Ionic``, ``Javascript``

13. Kinesis Streams importer for Appbase.io - **``Rishi Shah``**  
    **Description:** - Build a consumer for Kinesis streams that imports data into an appbase.io app. AWS Kinesis is nifty for using as an event source for realtime data. A kinesis consumer would take all the data from the Kinesis stream and store into an appbase.io app for a realtime queriable consumption. This should be a standalone software with a CLI interface.
    **Blog Post:** - Blog post should touch on the use-cases of Kinesis and why importing data into appbase.io is useful (for realtime queries), should have a step-by-step tutorial on how to use it.  
    **Reference:** - [1] http://docs.aws.amazon.com/kinesis/latest/dev/amazon-kinesis-consumers.html  
                     [2] https://github.com/sendgridlabs/go-kinesis  
    **Tags:** ``appbase.io``, ``Kinesis``, ``Go``, ``Java``

14. Socket.io + appbase.io - **``Azizul Hakim``**  
    **Description:** - Combine socket.io interface with appbase.io to provide richer functionality like number of live listeners on a given query / document stream. This will involve a backend worker where appbase.io connects with socket.io using security rules and a frontend UI which reactively fetches data from socket.io channels.  
    **Blog Post:** - Explains when socket.io is useful with appbase - 1.) security middleware, 2.) knowing live users on a query.  
    **Tags:** ``appbase.io``, ``socket.io``, ``Javascript``

15. Live stat notification using Appbase - ``Up for grabs``    
   **Description:** The idea is to build a realtime stat notification to showcase how many users are viewing the page currently. For example, Expedia (and other hotel sites) have alerts that come and go that say things such as, "17 people have booked this hotel this week.". Basically, people are more inclined to buy something or perform actions if they believe that other people have done the same. It gives them confidence and a belief that their actions are 'approved' by other people. [Here](http://ux.stackexchange.com/questions/33515/are-live-stats-effective-e-g-5-people-are-viewing-this-hotel-right-now) is the reference to the problem statement.  
   **References:** This uses the socket.io + appbase.io idea, and needs that for showing live user statistics.  
   **Tags:** ``appbase.io``, ``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js)   

16. ElasticSearch data importer / exporter for Appbase - **``Up for grabs``**  
    **Description:** Import data from your ElasticSearch index into appbase.io or export data from an appbase.io app to an ElasticSearch index. Must use bulk indexing APIs for saving network bandwidths.  
    **Reference:** [1] https://www.npmjs.com/package/elasticsearch-reindex, this already reindexes at a type level. The idea with this plugin is to work at an index level with an appbase.io friendly interface.  
    **Tags:** ``appbase.io``, ``ElasticSearch``  

18. Real-time Notifications with Appbase - ``Up for grabs``  
   **Description:** Notifications are vital part of product these days. We would like to see an app where you have realtime notifications like Facebook. Notifications will be send based on the condition mentioned. You can simulate it by showing three different instances which are listening to notifications based on certain condition and then there will be a module which sends the notification with given condition. For example, you've following details of users - App version no, location, age, profession etc. Now one can send the notification to someone who is older than 21 years using version below 2.0 and is from India. The blog post should clearly showcase how one can implement realtime notifications for their products.  
   **Tags:** ``appbase.io``,``React.js``, [``appbase-js``](https://github.com/appbaseio/appbase-js)  


18. Workout spot tracking with Ionic - **``Up for grabs``**  
   **Description:** We want to build an app in Ionic which will show which are the most interesting places to workout in the city. The app should show realtime location of people, allow users to see the popular tracks and follow the track people who are walking/running right now. You will be using Appbase to streaming the live location of the users and outlining the path.  
   **Tags:** ``appbase.io``, ``Ionic``, [``appbase-js``](https://github.com/appbaseio/appbase-js), ``Javascript``     

19. Product hunt chrome extension with live filters - **``Up for grabs``**  
   **Description:** We want to create Product hunt chrome extension where you can view personalized products in every new tab. There is already an official chrome extension but it just displays you the top product. There are many developers who just want to view the products in their field of interest ( Music, Productivity tools, AI, etc ). Many startups just want to know what's happening in the market of their relevant industry. Idea is to create a filtered view of product hunt where you can select topics that are of your interested and when a new product is submitted, you're notified in realtime about it.  
   **Tags:** ``appbase.io``, ``Chrome Extension``, [``appbase-js``](https://github.com/appbaseio/appbase-js), ``Javascript``  

19. Realtime Chat Application as you Type- **``Up for grabs``**  
   **Description:** We want to see a real-time chatting app where user can chat even faster, you see your friend’s messages as they are writing it and can answer before they are done. We would like to see an app which is build and run on Mac, Windows, and Linux. [here](https://www.pitput.eu) is the reference project.    
   **Bonus Project:** Bonus points for building the search functionality on the chats.   
   **Tags:** ``appbase.io``, ``electron``, [``appbase-js``](https://github.com/appbaseio/appbase-js), ``AngularJS`` 

20. Appbase-backed CCTV for the IOT - **``Ander Juaristi``**

   **Description:** We'll take a webcam supporting UVC (almost all of them do, actually) and plug it into a Raspberry Pi, or anything running Linux. We take snapshots from that camera periodically and push them to Appbase. We use the V4L2 API for that, already embedded into the kernel, and libcurl to talk to Appbase via REST. Then, from another client, we pull them from Appbase, and display them (using SDL, for example). SDL is cross-platform so this should also work on Windows. Snapshots could be taken periodically as specified by the user, say, every 5 seconds, or we could also stream live video (ie. take snapshots as fast as we can using `mmap()`-ed V4L2). The end user would set this capture rate at his own discretion. This would be written in C/C++.

   **Bonus project:** The original project was thought to have only one camera and client. If I have time, it'd be nice to have more than one camera streaming pictures to Appbase, and more than one clients pulling them down, as well.

   **Tags:** ``appbase.io``, ``cURL``, ``V4L2``, ``UVC``, ``SDL``

21. Streaming Analytics with Apache Spark - **``Up for grabs``**

    **Description:** Apache Spark is a very popular engine for large-scale data processing. Spark streaming is a good complement to Appbase for big data and machine learning / graph / stream processing. There is an existing [``elasticsearch-hadoop``](https://github.com/elastic/elasticsearch-hadoop) project that provides a [spark library for querying Elasticsearch](https://github.com/elastic/elasticsearch-hadoop). We would like to extend this library to implement a streaming queries interface using appbase.io that can keep up-to-date RDDs with Elasticsearch queries.

    **Example Interface of the Library**

    ```scala
import org.elasticsearch.spark._

..
val conf = ...
val sc = new SparkContext(conf)
sc.esRDD("radio/artists", "?q=me*")
sc.appbaseRDD("radio/artists", "?q=me*&stream=true")  /* keeps the spark context in sync with the query */
```  

    **Tags:** ``Scala``, ``Java``, ``Spark``, ``appbase.io``

## Ongoing Contributions
For the developers who impress us, there will be an opportunity to be involved in some of our more involved bleeding edge open-source projects.