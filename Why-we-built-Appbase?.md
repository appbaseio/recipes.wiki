SQL Databases were desiged during the refresh page generation and when real time was becoming a requirement, they started to lose out. It was designed for pull instead of push, and that’s where the classic data architecture was failing us. 

The query-response database access model works well on the web because it maps directly to HTTP’s request-response. However, modern marketplaces, streaming analytics apps, multiplayer games, and collaborative web and mobile apps require sending data directly to the client in realtime. For example, when a user changes the position of a button in a collaborative design app, the server has to notify other users that are simultaneously working on the same project. Web browsers support these use cases via WebSockets and long-lived HTTP connections, but adapting database systems to realtime needs still presents a huge engineering challenge.

A naive way to support live updates is to periodically poll the database for changes, but this solution is unworkable because it entails a tradeoff between the number of concurrent users and the polling interval. Even a small number of users polling the database will place a tremendous load on the database servers, requiring the administrator to increase the polling interval. In turn, high polling intervals very quickly result in an untenable user experience.

So we were hunting for a modern infrastructure setup, that could cut development time for the browser and mobile applications we build today, and we had a few goals in mind:

- It should feel like an API. Having CRUD operations on key-value objects that we can group and filter is routine for web projects. Little to no schema should be required.  

- But, as a twist, you should be able to subscribe to data objects, instead of just getting a snapshot of them. We need something that sits on top of publish-subscribe systems, which handle the push of data really well, and allow you to query in streaming fashion.

- Something that updates in-memory objects on many devices in real time would be great basically.  

- Something that does not just retrieve the data but also computes complex aggregations to machine learning MapReduce in real-time.

- Actually, it should just be a smart glue layer in-between existing components, and try to own as little functionality as possible. No new package manager needed.  

- And since it’s thin, it should be unopinionated about the front-end. There are many excellent Javascript front-end frameworks available, and things are changing fast, so we don’t want any lock-in.

- Oh, and it should scale. Data changes fast, especially if you have a successful app, so this system should be able to handle data updates from a large number of clients, while keeping objects in sync on every device and not dropping any information on the way.


Essentially, we were looking to upgrade the database to the real time age, where it needs to manage not only data, persistence and realibility but also collaboration and real time transport of data, amongst others. To do that in a scalable way, you need to rethink the architecture and separate some things, but there are a lot of great components and services out there that fill in most of the gaps, so all that’s required is an orchestrating layer in between, that handles streaming. So We built Appbase.