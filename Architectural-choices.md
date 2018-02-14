## Single Page App (SPA) in Vue.js for the client side
SPAs are a popular choice for web app GUIs these days, as are responsive for the user, and put all of the GUI logic into a single place. Vue.js is a well-respected framework for SPAs with a similar reactivity system to React.js, which is another common choice on the street. It is easy to integrate Vue.js with other plain javascript code, and arguably all of the syntax is just standard JS with some HTML templating, so it is likely that somebody off the street would be able to work with it quickly.

## REST API on the back-end
This almost goes without saying, but in keeping with the [guiding principles](https://github.com/byronrthomas/free-helpie-main/wiki/outline-of-site) we should stick to standard meanings of the HTTP verbs and ensure that single endpoints represent well defined data items that are decoupled from each other to ensure the simplicity of the site.

<https://blog.mwaysolutions.com/2014/06/05/10-best-practices-for-better-restful-api> is also a useful reference for advice on REST style.

## HTTP JSON everywhere
Again this is standard these days. Should be practised for inter-service communication on the back-end as well, to ensure consistency, and to make debugging and understanding communication easy.

## Serverless functions on the back-end
This fits in well with the self-scaling guiding principle. An alternative would be microservices that start up and stay running to serve multiple requests. These are possible to auto-scale with cloud providers, but from my investigation you always start with some dedicated number of hosts and then the cloud provider can manage what runs on them for you, they can also potentially scale it up to more hosts in some case. However, since you have dedicated hosts, you have a compute spend even when nobody uses the site, so this wouldn't fit with the guiding principle of keeping the hosting cost as low as possible. It also might need more manual management to scale beyond a point where functions would just keep getting more instances run in parallel.

## One API = one function
Keeps the functions as simple and as decoupled as possible

## Self-branded login
User trust is a key part of user engagement for the site - people want to trust that their actions are private and don't expect to have any negative implications occur from using the site. Some people either might not use social networks or might feel uncomfortable using their social media account to login, so this means that we should present them with the ability to sign up to FreeHelpie itself with an email & password, rather than rely on some other identity provider (like "Login with facebook / github / whatever"). 

## Cloud provider handles login security
In order to maintain trust we don't want to have a breach. The last thing we want is to manage login / auth systems ourselves. Microsoft / Amazon / Google are going to be way better at this than us.

## No self-hosted infra (DBs etc)
We should not spin up our own DB instances (e.g. deploy our own container containing MongoDb) or other infra for anything that could be hosted by the cloud provider. Fits with using as much of the cloud as naturally as possible. This would mean e.g. that we use AWS RDS directly.

## Relational DB for storing most data
Realistically we are not Google scale and don't require some super-duper data-store in the first instance. However, we do have quite complicated search requirements. This fits most naturally with a relational DB. NoSQL stores would be possible but we'd have to supplement their indexing capabilities or use them in a somewhat complicated way - this goes against the principle of choosing the most natural solutions. 
* This is the most natural choice for representing this data - it is necessarily relational and most of the code complexity required is around querying
* By choosing the RDMS approach we can have more complexity handled by code we don't own
* Hosted RDBMS should be expected to scale up to a reasonably successful site - might need caching / denormalisation at some point down the road
* The vast majority of devs who've worked server-side will be comfortable with a SQL database, they should see this as something that they can instantly recognise and understand
* Advantages of RDBMS are having a strong data model which takes less of the impetus away from the app back-end to ensure consistency etc, and powerful querying
* Disadvantages are inflexibility of data model and difficulty of changing - however using tools to manage this like knex can arguably work around this, although it does rely on discipline of devs somewhat