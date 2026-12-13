# Chapter 1: Trade-Offs in Data Systems Architecture
- An application is _data-intensive_ if data management is a primary challenge. 
  - Different from _compute-intensive_ where the challenge is parallelizing large computation.
- Challenges include, for large amounts of data, storing and processing, managing changes, consistency during failures, concurrency, and availability.
- Many ways to do things, each with trade-offs.
- A key challenge is different people at the same organization need to do different things with the _same_ data. Different requirements from the data -> different approaches to handling/storing data.
- Some contrasting approaches (each with trade offs): Operational vs Analytical systems, Cloud vs On-Prem, Distributed vs Single-Node, Business Needs (Law, ethics, society, etc.)

## Operational vs Analytical Systems
- Engineers usually think in Operational Systems: reading and updating data for application purposes (users of the system).
- Business Analysists and Data Scientists just read (large amounts of) data for machine learning or business intelligence purposes.
- Thus _operational systems_ are the backend services and data infrastructure **where data is created**, and small operations of reading and writing occur (usually).
- _Analytical systems_ are read-only copies of data from the operational systems, and are optimized for data processing/reading.
- _Data engineers_ integrate operational and analytical systems, and have general organizational responsibility.
- _Analytics engineers_ model and transform data to make better use of them.

### Characterizing Transaction Processing and Analytics
- An operation in an operational system usually looks up a small number of records by some key (called a _point query_).
- Interactive applications are an access pattern known as _online transaction processing (OLTP)_.
- Analytics queries are called _Online analytical processing (OLAP)_
- OLTP systems mostly run a fixed set of queries baked into the application code (users can't just run random queries).
- However, analytical databases give users freedom to write arbitrary SQL queries by hand.

### Data Warehousing
- Reasons it's not great to query OLTP systems:
  - "data siloing", data spread out across non-joining systems.
  - Schemas good for OLTP are less good for Analytics.
  - Analytical queries are **expensive**
  - Security/compliance reasons
- Thus, port data over to a data warehouse, which stores data in a different way as to optimize analytics queries.
- Process of getting data into the data warehouse is known as _extract-transform-load (ETL)_, sometimes swapping "transform" and "load" steps (ELT).
- Especially useful when the OLTP system is an external SaaS product that cannot be queried in analytical ways.
- Some databases (_Hybrid Transactional/Analytical Processing (HTAP)_) offer both analytical and transactional processing, which is usually just two separate systems hidden behind a common interface.
- HTAP systems aren't an option when each microservice has its own database.... They only work well for certain cases that require large amounts of reading + updadting indivual records with low latency.

#### From data warehouse to data lake
- Data warehouse uses a relational model so data can be queried throguh SQL. A data lake is data in the form suitable for an ML model, e.g. vectorized.
- _features_ are a vector or matrix of numerical values that represent data.
- Transforming relational data into vectorized data is called _feature engineering_, and the goal is to maximize the performance of the trained model.
- A _data lake_ is a centralized data repository that holds a copy of any data useful for analytics. A data lake **simply contains files, without imposing format, model, or schema**. It's more flexible, and stored on regular, commoditized file storage like object stores.
- The datalake can be an intermediate stop from an operational system to a data warehouse through a generalized ETL process called a _data pipeline_. Thus a data contains the "raw" data.

#### Beyond the data lake
- Management has become more important, e.g. for governance, privacy, and compliance reasons (e.g. GDPR).
- Streams of events is important for analysis as well, e.g. time sensitive analytics (like fraud, abuse).
- Results of analytical systems can filter back into operational systems too, e.g. recommendation systems. Called _reverse ETL_.

### Systems of Record and Derived Data
- _System of record_ is aka the _source of truth_. Facts are represented exactly once, and often normalized.
- _Derived data_ is data transformed or processed from the source of truth, and **can be re-created from the original source**. Caches, denormalized values, indexes, materialized views, transformed data representations, and models all are derived data.
- Analytical systems are derived, operational systems usually have a mix of both (derived data here speeds up processing).
- Databases inherently are not defined as one category, it's about how it's used.

## Cloud vs Self-Hosting
- Things that are unique, or make your business/product **competitive** should be done in-house, non-core, routine, or commonplace items should be left to a vendor.
- Most control: in-house software/operations (e.g. application code).
- Medium control: Off-the-shelf software like self-hosted databases, frameworks.
- Least control: cloud services, SaaS.

### Pros and Cons of Cloud Hosting
- Cloud claims to be cheaper, but it can be cheaper to run things on-prem if you already know what you're doing and if your **load is predictable**.
- Outsourcing operations can be good because the vendor will have much more experience and it can be cheaper than hiring your own.
- Doing in house can allow for greater flexibility and tuning.
- Cloud services are excellent when load fluxuates a lot.
- Cloud services negative is loss of control in:  features, outages, debugging, performance and metrics, pricing, security, and politics even.

### Cloud Native System Architecture
- _Cloud native_ means an architecture designed to take advantage of cloud services, usually built from the ground up.

#### Layering of cloud services
- Most things need the same hardward: IP network, CPUs, RAM, a filesystem; thus most can run on a VM (or _instance_).
- Build upon low-level cloud services to create high-level services: e.g. a data warehouse (Snowflake) relies on S3 for data storage, and then other services rely on Snowflake
- If an existing higher-level solution exists, it's probably easier to just use that.

#### Separation of storage and compute
- Used to just use RAID disks; in the cloud, attached filesystems are ephemeral and disappear if the instance restarts, scales, drops, etc.
- Cloud providers do have "virtual disk storage" that can be detached from one instance and attached to a different one, which allows the running of traditional disk-based software (Amazon EBS, Azure managed disks, persistent disks in GCP). Can be hard to manage, and sensitive to network glitches.
- Usually just build on dedicated storage services (S3, GCS). 
- **This also means any processing on data requires transfering the data over network.**
- **This also means multiple processes could be reading/writing from the same data instance.**

### Operations in the Cloud Era
- Operations used to be managing individual machines, provisioning new machines, etc. Now operations uses APIs with the cloud to manage infrastructure.
- DevOps/SRE Philosophy places greater emphasis on:
  - Automating
  - Using ephemeral VMs and services
  - Enabling frequent application updates/deployments
  - Learning from incidents
  - Preserving organization's system knowledge
  - Choosing the correct resources to balance performance and cost and potential quotas.
  - Successfully integrating services.

## Distributed vs Single-Node Systems
- Any system that has several machines communicating over a network is distributed. Such as: two or more interacting users, different cloud services (cloud native / microservices).
- Benefits of distributed systems: fault tolerance, high availability, scalability, latency (deployed close to users), elasticity (scaling flexibility), specialized hardware, legal (country rules), sustainability (taking advantage of cheap power)

### Problems with Distributed Systems
- Any network call could fail, be dropped, or hang, and we don't know why (or if the receiver ever received it.)
- Network calls are inherently slower than anything in-process.
- Troubleshooting can be hard.
- Transactions are not atomic when spanning multiple microservices/databases
- Single machines are often much simpler and cheaper than a distributed system.

### Microservices and Serverless
- Software being divided into microservices has advantages: less coordination/conflicting when updating, abstracting (hiding implementation behind interfaces), and smaller software can be easier to handle individually.
- Complexity comes from microservices, like integration testing, and each service needs its own management/monitoring/on-call.
- Defining and changing contracts adds friction and difficulty, especially between teams
- _Serverless_ or _function as a service (FaaS)_ is code-execution charged on-demand.
  - Serverless infra providers usually impose a time limit and limit runtime environments, and "warming up" can be slow too.

### Cloud Computing vs Supercomputing
- Supercomputing is different from cloud computing:
  - Meant for computationally intense processes, like weather, rather than systems that service users with high availability
  - Supercomputing usually is a large batch job
  - Supercomputing maximizes speed wtih shared memory (less secure).
  - Supercomputing uses special network topoligies, not common IP and ethernet
  - Supercomputing isn't usually geographically distributed

## Data Systems, Law, and Society
- GDPR grants individuals the right to have data **erased** upon request, which needs to be considered in systems and presents new challenges.
- Cost-benefit needs to be considered when storing massive amounts of data, as well as risks of liability if hacked.
- Need to consider if the government demands data.
- All leads to sometimes considering _data minimization_ to simply not store some data to simplify things. But sometimes data needs to be stored for compliance/auditing reasons.

# Chapter 2: Defining Nonfunctional Requirements
- _Functional requirements_ are given, explicitly written down requirements. It is the functionality of the software, and what the software must do.
- _Nonfunctional requirements_ are not explicitly written down, or may "seem obvious". They are just as important as the app's actual functionality and not considering them can paralyze or break the app.

## Case Study; Social Network Home Timelines
- Simple case: social network.
  - 500 million posts per day (5800 posts per second)
    - Rate can spike to 150k posts per second
  - Average user follows 200 people
  - Average user has 200 followers (wide range though)

### Representing Users, Posts, and Follows
- If 10 million users are online at the same time, each "home" timeline query has to get, on average, 200 users info + latest 1000 posts. 
- If a timeline has to update every 5 seconds, that's 2 million queries per second. 
- This query gets 1200 rows (200 users + 1000 posts) so that's 2.4 billion lookups per second.

### Materializing and Updating Timelines
- Precompute timelines in a process called _materialization_: pre-computing and updating results. The timeline itself is called a _materialized view_.
- Materialization puts more work on writes.
- Balance is necessary to handle extreme cases (accounts with large number of followers, accounts following many people).

## Describing Performance
- _Response time_ is the elapsed time from the making of a request to the receiving of an answer (so + any latency).
- _Throughput_ is the number of requests per second the system is processing.
- When queueing is involved, response time can increase due to low throughput. As throughput approaches the max, queueing delays can sharply increase.
- Clients care about response time, engineers care about throughput (determines required computing resources / cost).
- A system is _scalable_ if maximum throughput can be significantly increased by adding computing resources.

#### Tools for handling an overloaded system
- A _retry storm_ can make the problem worse if long queue waits -> timeouts -> retries. 
- Tools to prevent overloading:
  - Exponential backoff.
  - A _circuit breaker_ on the client can tell the client to stop sending requests if known errors are being returned (closed: sends requests, open: not sending requests)
  - A _token bucket_ algorithm uses a bucket that has tokens added it to it at a regular interval, then tokens are removed upon processing/sending requests. If the bucket is empty, queue requests or reject them (until more tokens come in).
  - A server can start _load shedding_, i.e. proactively rejecting requests.
  - A server can request clients slow down (_backpressure_).

### Latency and Response Time
- The _response time_ is what the client sees.
- The _service time_ is the duration for which a service is actively processing a request.
- _Queueing delays_ can occur many places: in the process (e.g. waiting on IO or upstream), or networking queueing
- _Latency_ is the catchall term for all the time where a request is not being actively processed.
- Response time can be inconsistent due to many external (and sometimes random) factors: networks, garbage collection, cache miss, etc.
- A few slow requests can cause large queueing delays for many fast requests behind it, known as _head-of-line blocking_.
- It's important to measure response time from the client side.

### Average, Median, and Percentiles
- Best to describe response time in percentiles instead of mean/average.
- Median is the 50th percentile, better for describing "average" time. Often look at the _tail latencies_ like the 95th, 99th, or 99.9th percentiles (abbreviated _p95_, _p99_, and _p999_ respectively).

### Use of Response Time Metrics
- If a BFF calls multiple backend services, the response time of the BFF is the response time of the slowest backend service.
- A _Serice level objective (SLO)_ describes expected performance and availability of a service (e.g. 99th percentile under 1 second, and 99.9% of valid requests have a non-error response).
- A _Service level agreement (SLA)_ is a contract to describe what happens if the SLO isn't met (e.g. refund).

## Reliability and Fault Tolerance
- "Reliability" roughly means "continuing to work correctly when things go wrong".
- A _fault_ is when a certain _part_ of the system stops working correctly, like a single machine crashing or a single service having an outage.
- A _failure_ is when the system as a **whole** stops providing required service to the user. A failure is a breach of SLO.

### Fault Tolerance
- A system is _fault tolerant_ if it can provide service to users despite certain faults. Any part of a system where a fault causes a failure is a _single point of failure (SPOF)_.
- Fault tolerance has a limit, and it gets more expensive to be more fault tolerant.
- By introducing faults via _fault injection_ (like killing random processes without warning), you can continually test and exercise fault-handling parts of systems. This discipline is also known as _chaos engineering_.
- Sometimes need to prevent faults rather than tolerate them, like security, where unauthorized access cannot be tolerated ever.

### Hardwaree and Software Faults
- Expect your hardware to fail! Basically all hardware (CPUs, RAM, disks, network cables, electricity) can fail and will eventually. Natural causes can make other stuff fail too.

#### Tolerating hardware faults through redundancy
- First method to reduce failure rate of a system: have redundant individual hardware components.
- Best when component faults are independent (one fault doesn't trigger another fault).
- Cloud systems focus less on reliability of individual machines, and instead tolerate faulty nodes at the software level ("distributed" software).
- Even more effective when software is geographically separated / redundant.
- Systems that can tolerate the loss of entire machines can also handle planned downtime without any downtime, e.g. via a rolling upgrade.

#### Software faults
- All nodes will have the same bugs: high correlation.
- Software faults are harder to anticipate and can cause many more system failures.
- Types of software faults:
  - General bug in every node.
  - Runaway process that eats up a shared, limited resource.
  - Service becomes slow or unresponsive affects downstream services.
  - Integration bugs between services.
  - Cascading failures like overloading which brings down other components.
- No quick easy solution: best to: 
  - Carefully think about all assumptions and interactions.
  - Thoroughly test.
  - Ensure process isolation.
  - Allow processes to crash and restart (and assume they will).
  - Avoid feedback loops like retry storms.
  - Monitor and analyze behavior and metrics in production.

### Humans and Reliability
- Inevitable, and blaming doesn't solve anything.
- Best to try to just minimize the **impact**:
  - Rollback mechanisms.
  - Gradual rollouts of new code.
  - Detailed and clear monitoring and alerts.

## Scalability
- A new product with a small number of users will prioritize on system simplicity and flexibility rather than scalability.
- If an application becomes popular and load grows, **then** learn where the bottlenecks are and which dimensions you need to scale.

### Understanding Load
- Often measure a throughput: requests per second, GB of new data per day, etc. some _amount per time-unit_.
- Other statistics are important too, like:
  - Ratio of reads to writes in a db.
  - Hit rate on a cache.
  - Amount of data / items per user.
- Sometimes we care about the average load / case, sometimes peak/outlier/extreme/edge cases.
- When considering load increase, consider:
  - If load increases and system resources stay the same, how is the performance affected?
  - If load increases, how much resource increases is needed to keep performance the same?
- Need to balance these two: keep within SLAs while minimizing costs.
- _Linear scalability_ means adding x times of resources leads to x times higher throughput. Considered a good thing.
  - More likely, costs grow faster than linearly.

### Shared-Memory, Shared-Disk, and Shared-Nothing Architectures
- Can _vertical scale_ get a faster machine with more CPU cores, more RAM, and more disk space.
- Increasing parallelism on a single machine is called a _shared-memory architecture_ since it uses the same RAM.
  - The cost here grows faster than linearly!
- _Shared-disk architecture_ is several machines (each with their own RAM) that share disks, connected via some fast network.
  - Contention adn overhead of locking limit scalability
- _Shared-nothing architecture_ aka _horizontal scaling_ aka _scaling out_ where each machine has its own CPU, RAM, and disks. Coordination is done at the software level. Pros are:
  - It can scale linearly.
  - It can use any hardware, (cheaper price perhaps).
  - It can easier scale up and down (just increase number of machines).
  - Better fault tolerance by distributing geographically.
- Downsides of shared-nothing architectures are complexity and requiring explicit sharding

### Principles for Scalability
- Scaling architecture is very dependent on the specific application, no one-size-fits-all.
- Likely necessary to rethink architecture ever order of magnitude, usually best to not plan one order of magnitude in advance.
- Good idea generally to break a system into smaller components (microservices, sharding, stream processing, etc), with the challenge being knowing where to draw the line
- Also, keep it simple when possible.

## Maintainability
- The majority of cost in software is in its ongoing maintenance: bugs, operations, investigations, adapting to platforms, new features, tech debt.
- Maintenance can be complex: outdated tech, knowledge loss with people leaving, fixing others' mistakes.
- Try to design software with maintenance in mind, and it'll lower costs in the long run.

### Operability: Making Life Easy for Operations
- Good software cannot run reliably with bad operations.
- Manual operations will always be necessary, automation will never cover every case.
- Can have too much automation: can be harder to troubleshoot if it goes wrong.
- Can help operations by:
  - Having monitoring tools
  - Avoid dependency on individual machines
  - Documentation
  - Good default behavior, and allowing overrides
  - Self-healing (when appropriate)
  - Predictable behavior

### Simplicity: Managing Complexity
- Rather subjective.
- _Essential complexity_ is inherent to the domain/problem, _accidental complexity_ arises because of limitations of the tooling.
- Abstraction is the best tool we have against complexity.

### Evolvability: Making Change Easy
- Adaptibility is closely linked to simplicity and abstractions. Loosely coupled systems are easier to modify.
- Irreversibility is difficult (e.g. migrating from one database to another). Minimizing irreversibility improves flexibility.

# Chapter 3: Data Models and Query Languages
1. Real world is modeled in terms of objects or data structures adn APIs to manipulate them.
2. These objects are expressed in a general-purpose data model, like JSON/SML, DB tables, graph edges/verticies.
3. DB engineers decided on a way to represent document/relational/graph data as bytes/memory/disk/network.
4. Hardware engineers represent bytes as electrical currents, etc.
- A _declarative_ query language allows description of the pattern of the data (source, transformation, grouping, sorting, etc.) but **not how** this is achieved. This is different than most programming languages which describe how something should be done.

## Relational vs Document Models
- SQL is the most popular: data is organized into _relations_ aka _tables_ with each relation an unordered collection of _tuples_ aka _rows_.
- SQL became tool of choice in the mid-80s.
- SQL reigns supreme with many coup attempts. NoSQL in the 2010s popularlized the _document model_ which represents data as JSON.

### The Object-Relational Mismatch
- The translation layer between objects in an OOP and the database objects is called an _impedance mismatch_.

#### Object-relational mapping
- An _Object-relational mapping (ORM)_ is a framework that reduce the boilerplate code for this translation layer. E.g. Hibernate and ActiveRecord.
- Drawbacks of ORMs:
  - Complex, and can't completely hide differences, leaving a lot of work still for devs.
  - Generally used only for OLTP app development.
  - ORMs usually only work with relational OLTP dbs, lacking support for search engines, graph databases, and NoSQL systems.
  - Customizing the ORM's schema and query generation can be complex and negative.
  - ORMs make it easy to accidentally write inefficient queries, like a N+1 query problem.
- Benefits:
  - Reduces boilerplate code, even if complicated queries need to be handled outside the ORM
  - Caching features
  - Help with managing schema migrations

#### The document data model for one-to-many relationships
- JSON representation has better _locality_, i.e. fewer queries/joins needed.
- Best for actual _one-to-few_ relationships, where there is not massive branching.

### Normalization, Denormalization, and Joins
- _Normalization_ is storing data as an ID which links to some other centralized data: ID will be used everywhere while the data stays just in one location / one copy.
- Benefits of normalization: consistent style/spelling, unambiguity, ease of updating, localization support, search functionality.
- Downside to normalization: extra lookup(s) required, less human readable.

#### Trade-offs of normalization
- Normalized data is faster to write but slower to query. Denormalized data is faster to query but much more expensive to write (usually).
- Not all databases offer atomicity across multiple documents
- Normalization usually better for OLTP systems, denormalization better for analytical systems (since read queries is the main concern).
- Normalization also better for small to moderate systems, but for very large systems joins become problematic.
- Denormalization is also difficult if the data changes often (like likes/comments on a post that has been denormalized into a timeline)

### Many-to-One and Manny-to-Many Relationships
- Usually represented with an _associative table_ or _join table_, which has a record for each connection.
- Many-to-one and many-to-many relationships don't work well in the Document model.

### Stars and Snowflakes: Schemas for Analytics
- A _star schema_ has a "center" _fact table_ where each "fact" represents an event. Each fact then has foreign keys to other _dimension tables_. Values in the fact record should only be values unique to that event.
- A _snowflake schema_ is still a star schema, but broken down even further (a dimension table is normalized). Star schemas are easier to work with usually but larger (less normalized).
- These schemas consist of mostly many-to-one relationships.
- The schema can be further denormalized and have no dimension tables (i.e. precomputing joins), known as _one big table (OBT)_. More space required, but sometimes faster queries.
- Denormalization is easier in analytics because the data is a log and not going to be overwritten.

### When to Use Which Model
- In favor of document model: schema flexibility, locality performance increases, more close to the application's object model (sometimes).
- In favor of relationship model: better support for joins, many-to-one, and many-to-many relationships.
- Easier to reference "nested" items in a relationship model.
- If a record has an ordered list of nested items, sometimes document model is easier for that (possible in relationship model, but a little more complicated).

#### Schema flexibility in the document model
- Document model can be thought of as _schema on read_ where schema has to be enforced upon reading a record.
- Relationship model can be thought of as _schema on write_ where schema is enforced upon writing to the db.
- When modifying a schema, its easier for document model, but the application code will have to support previous versions. For the relationship model, a migration is needed, which is normally easy but can be slow on large tables, sometimes requiring a lot of copying.
  - E.g. splitting a column, instead of having a migration do it (and update every record at migration time), could have a write-on-read in code.
- Schemaless is best if documents don't have the same structure

#### Data locality for reads and writes
- If typically need to load an entire document (with nested items), locality can make a big difference.
- Locality is a burden if writing is common **and** documents are large.
- SOme relational dbs offer the same, like Google's Spanner, allowing the schema to declare that a table's rows should be interleaved (nested) within a parent table. Oracle has the same with "multi-table index cluster tables". "wide-column" data model in Google's Bigtable. "column families" in HBase and Accumulo.

#### Convergence of document and relational databases
- They've converged over time: relational dbs adding JSON types and query operators and the ability to index properties inside documents. Document dbs add support for joins, secondary indexes, and declarative query languages.

## Graph-Like Data Models
- Can be better if data has many many-to-many relationships.
- A _node_, _entity_, or _vertice_ is a record like we'd think of in a relational/document db.
- An _edge_, _relationship_, or _arc_ is a connection between nodes/entities/vertices.

### Property Graphs
- A vertex contains: 
  - an ID
  - a label (to describe the type of object)
  - a **set of outgoing edges**
  - a **set of incoming edges**
  - Some collection of properties
- An edge contains:
  - an ID
  - starting vertex (_tail vertex_)
  - ending vertex (_head vertex_)
  - label to describe the kind of relationship
  - Some collection of properties
- Aspects of this model:
  - Any vertex can have an edge with any other vertex, no restrictions
  - Easy to find both incoming and outgoing edges and thus traverse the graph both forward and backward
  - Using labels we can store different kinds of vertices and different kinds of relationships in a single graph and maintain a clean model.
- This allows for quite a lot of flexibility in data modeling, and unlimited extensibility (add more facts/relationships).

### The Cypher Query Language
- Supported by Memgraph, KùzuDB, Amazon Neptune, Apache AGE (with storeage in PostgreSQL).
- Each vertex has a symbolic name (id), e.g. `usa` or `idaho`,.
- Vertices look like `(idaho :Location {name:'Idaho', type:'state'})` (label is Idaho, has 2-field property set).
- Edges use arrow notation like `(idaho) -[:WITHIN] -> (usa)` (edge has label of WITHIN).
- E.g. how to find people who emigrated from the US to Europe:
```
MATCH
  (person) -[:BORN_IN]->  () -[:WITHIN*0..]-> (:Location {name:'United States'}),
  (person) -[:LIVES_IN]-> () -[:WITHIN*0..]-> (:Location {name:'Europe'})
RETURN person.name
```
  - `MATCH` says "find all vertices that meet all of the below requirements"
  - Person that is BORN_IN any vertex `()` that connects via any number of `WITHIN` edges (zero to infinity) to some vertex labeled "Location" with property `name:'United States'` (and lives in "Europe").
  - For all matching vertices, return the `person.name`.

### Graph Queries in SQL
- In theory could query the same way with SQL in a relational database, but usually relational DB queries know which joins are needed (and how many), whereas graph querying excels when the number of edges/joins is not fixed/known in advance.
- Can be done in SQL with the `WITH RECURSIVE` syntax, e.g.
```SQL
WITH RECURSIVE
  in_usa(vertex_id) AS (
      SELECT vertex_id FROM vertices
        WHERE label = 'Location' AND properties->>'name' = 'United States'
    UNION
      SELECT edges.tail_vertex FROM edges
        JOIN in_usa ON edges.head_vertex = in_usa.vertex_id
        WHERE edges.label = 'within'
  ),

  in_europe(vertex_id) AS (
      SELECT vertex_id FROM vertices
        WHERE label = 'location' AND properties->>'name' = 'Europe'
    UNION
      SELECT edges.tail_vertex FROM edges
        JOIN in_europe ON edges.head_vertex = in_europe.vertex_id
        WHERE edges.label = 'within'
  ),

  born_in_usa(vertex_id) AS (
    SELECT edges.tail_vertex FROM edges
      JOIN in_usa ON edges.head_vertex = in_usa.vertex_id
      WHERE edges.label = 'born_in'
  ),

  lives_in_europe(vertex_id) AS (
    SELECT edges.tail_vertex FROM edges
      JOIN in_europe ON edges.head_vertex = in_europe.vertex_id
      WHERE edges.label = 'lives_in'
  )
SELECT vertices.properties->>'name'
FROM vertices
JOIN born_in_usa     ON vertices.vertex_id = born_in_usa.vertex.id
JOIN lives_in_europe ON vertices.vertex_id = lives_in_europe.vertex_id;
```
- The `in_usa` first finds the `vertex_id` of the record that has property `'name' = 'United States'`, then selects/unions recursively on outgoing edges (places in the US) to come up with a list of **all** the locations within the US.
- Does the same for Europe.
- The `born_in_usa` then gets the set of `vertex_id`s for all people `born_in` the set of vertices from `in_usa`.
- Does the same for Europe, but with `lives_in`.
- Then finally, with all people `born_in_usa` and all people `lives_in_europe`, select the name of vertices that inner join on both.
- So... way more complicated with SQL.
- The Graph Query Language (GQL) ISO standard, based on Cypher is not yet widely adopted but hopefully will bring greater uniformity in coming years.

### Triple Stores and SPARQL
- A record has 3 pieces of information, very similar to the property graph model: `subject`, `predicate`, `object` (i.e. `tail_vertex_id`, `relationship_label`, `head_vertex_id`).
- The `subject` is always a vertex in a graph, the `object` can be another vertex, or a primitive datatype.
  - If a primitive datatype, basically then like the property set in a vertex in the property graph model.
- Can be expressed in the _Turtle_ language (a subset of _Notation3 (N3)_). (Not covered here).
- The Turtle language encodes data in a model called the _Resource Description Framework_. (Not covered here).

#### The SPARQL query language
- Pronounced "sparkle".
- Same example as above looks like:
```SPARQL
PREFIX : <urn:example:>

SELECT ?personName WHERE {
  ?person :name ? personName.
  ?person :bornIn / :within* / :name "United States".
  ?person :livesIn / :within* / :name "Europe".
}
```
- SPARQL is supported by Amazon Neptune, AllegroGraph, Blazegraph, OpenLink Virtuoso, Apache Jena, and other triple stores.

### Datalog: Recursive Relational Queries
- Each _fact_ corresponds to a row in a relational table: `table(val1, val2, ...)`, e.g `location(1, "North America", "continent")` which says North America is a location and it's a continent.
- Edges are basically 2-column join tables that would link ids, e.g. `within(2, 1)` which would say location 2 is within location 1.
- It's graph representation in a relational database.
- Not going into syntax of the Datalog language here: build virtual tables (views) that can be then queried.

### GraphQL
- Not the same as other graph languages
- It's intended for OLTP queries.
- Best when queries change rapidly: you don't need to change server-side APIs.
- Tooling needed to convert GraphQL queries to requests to internal services come at a cost.
- Authorization and rate limiting can also be challenging (again breaking up a query to several upstream resources).
- Recursion is not allowed in the language.
- Arbitrary search conditions not allowed.
- Advantages are the server doesn't need to know what the UI needs, it just offers various attributes. UI can select whatever.

## Event Sourcing and CQRS
- _Event sourcing_ is using events as the source of truth, and every state change is an "event".
- As events come in and are stored as a log, different materialized views can be updated from them, to be used for different purposes.
- Separating read-optimized representations that are derived from write-optimized representations is called _command query responsibility segregation (CQRS)_.
- If modeling in this senes, use past tense words/verbs.
- Advantages of CQRS:
  - Easier to debug why something happened (read the log, derive the view updates).
  - Materialized views can be recomputed.
  - Materialized views can be super flexible and built exactly for the read queries.
  - High write throughput.
- "Undoing" an event is done by writing a "deletion" event.
- Downsides of CQRS:
  - Be careful if external information that changes often  can change a value, e.g. a currency exchange rate.
  - GDPR / proper deletion becomes difficult and requires extra work.
  - Visible side effects from processing are unwanted upon re-processing for whatever reason (e.g. confirmation emails).
- Can be implemented on top of any databases, but EventStoreDB, MartenDB, and Axon Framework are built for this. Also message brokers like Kafka.
- Event storage systems must guarantee order, which can be difficult.

## DataFrames, Matrices, and Arrays
- A _DataFrame_ supports relational-like operators that perform **bulk** operations, like applying a function to all rows, filtering all rows, etc.
- DataFrame differs from SQL in that it manipulates data through commands; i.e. it describes **how** data should be found/manipulated (not declarative). Manipulations take place usually on local copies of data.
- Commonly used to transform data into matrices (e.g. counting things), which can then be fed into ML algorithms.

# Chapter 4: Storage and Retrieval
- A database fundamentally is something that enables reads and writes of data.
- Main two OLTP storage engines are log-structured and B-trees.

## Storage and Indexing for OLTP
- A simple log has pretty good performance for simple cases, and a great `write` performance, but a `get` function has poor performance `O(n)`.
- An index is needed for efficient lookups
- An index is a derived data structure, aka an _additional_ structure.
- Indexes induce overhead on write (they may need to update the index).

### Log Structured Storage
- Start by assuming there's an in-memory hash map of [key, byte_offset], where the offset is where in the file on disk the record starts.
- Problems with this right away is that nothing ever overwrites (i.e. will run out of disk space), an in-memory hash map takes a while to rebuild on restart, and range queries are difficult/impossible.

#### The SSTable file format
- Better to have data sorted.
- For an _Sorted Strings Table (SSTable)_, a tree of sorted key-offset blocks allow quick lookup. A few high-level blocks of a few kilobytes are in memory and point to other blocks.
- Blocks can also be compressed to save disk space and I/O bandwidth at the cost of a it more CPU time.

#### Constructing and merging SSTables
- Writing is harder than just a log. Use a _log-structured_ approach:
  1. Write comes in, add to an in-memory ordered map structure, called a _memtable_. Reads and writes are quick.
  2. When the memtable gets bigger than a certain threshold (usualy a few megabytes), write out to disk in a sorted order as an SSTable file, called a _segment_. Each segment has its own index.
  3. When reading a value, first try to find in memtable, then most recent segment, then next oldest, etc.
  4. A background merging/compaction process happens to combine segments and overwrite values.
- Merging usually works like the mergesort algorithm (to combine blocks in `O(n)` time).
- Storage engine also keeps a separate log on disk to which every write is immediately applied, thus ensuring durability (can rebuild database from log). Once the memtable is written to memory, the log piece can be discarded.
- To delete a key and its associated value, append a _tombstone_ record, which will actually delete upon merging.
- This above algorithm is used in RocksDB, Cassandra, ScyllaDB, and HBase, all inspired by Google's Bigtable, and is called _Log-Structured Merge-tree (LSM-tree)_.
- Sorage engines working like this are called _LSM storage engines_.
- Segment files don't have to be on a local disk, it works well for object storage.

#### Bloom filters
- LSM storage can have slow reads on old keys and nonexistent keys (reads the whole db!)
- Use a bloom filter:
  - Hash a key -> an "index of bits" (e.g. 1024 bits).
  - The bloom filter is an in-memory "index of bits" of the same length. For each added key, OR its hash onto the bloom filter.
  - When querying to see if a key exists, hash that value, and if any of the bits in its "index of bits" are 0 on the bloom filter, the key definitely does not exist.
  - Never has false negatives (says a key doesn't exist when it does), will have false positives (says a key exists when it doesn't).
- Have a bloom filter for each segment: scan can skip the segment if it definitely doesn't exist.

#### Compaction strategies
- Size-tiered compaction: newer and smaller segments merge into older and larger segments. Better for handling high write throughput since data is rewritten only a few times in larger sequential merges.
- Leveled compaction: Keep segment sizes fixed and group them into increasing "levels" (L0, L1, etc.). All segments in levels beyond L0 are range-partitioned. More efficient for reads because fewer segments are needed to be checked.
- Writing to a small number of keys frequently also works better with leveled compaction.

### B-Trees
- Most widely used structure for reading and writing database records.
- B-trees break the database into fixed-size _blocks_ or _pages_ and may **overwrite a page in place**.
- Pages can refer to each other, creating a tree of "pointers".
- Similar to SSTables in that B-trees keep key-value pairs sorted by key (for quick lookups and range queries).
- _Branching factor_ is the number of references to child pages in one page of the B tree, usually several hundred.
- To overwrite, find the value (normal search) and write in place. 
- To add a new key, find the page whose range encompasses that key and add it to that page.
  - If not enough room on the page, the page is split into two half-full pages, and the parent page is updated.
- Deleting keys is complex....
- Most databases can fit into a B-tree of 3 or 4 levels deep (a 4-level tree of 4 kilobytes pages with a branching factor of 500 can store 250 terabytes.)

#### Making B-trees reliable
- Overwriting several pages at once (e.g. page split) is a dangerous operation, since it's a multi-step process.
- Common to include a _write-ahead log (WAL)_ which all writes are appended to before applying writes to pages themselves. This can help restore after a crash.
- Implementations of the B-tree usually write to pages in memory for a while first, then it is flushed to disk with an `fsync` call.

#### Using B-tree variants
- Can write a modified page to a new location, and a new version of the parent pages are created too, pointing to the new location. Good for concurrency control.
- Higher-level pages can abbreviate keys -> more keys per page -> higher branching factor -> fewer levels.
- Using additional pointers, like leaf pages pointing to previous and subsequent leaf pages.

### Comparing B-Trees and LSM-Trees
- In general: LSM-trees are better for write-heavy applications, B-trees are faster for reads.
- Some storage engines pull ideas from both (like merging B-trees LSM-style).

#### Read performance
- B-trees are fast; LSM does have to check several SSTables, but bloom filters help.
- Range queries on B-trees are simple and fast, using the sorted structure. For LSM storage, SSTables are sorted but all segments need to be scanned in parallel, and bloom filters don't help.
- High write throughput can cause latency spikes on LSM if memtable fills up (writes occuring faster than data can be written to disk). Backpressure is often applied, suspending **all reads and writes** until memtable is written out.
- Modern SSDs can perform many indepenent read requests in parallel. LSM-trees and B-trees can provide high read throughput if they take advantage of this parallelism.

#### Sequential versus random writes
- Many small scattered writes -> randomly scattered disk operations on many pages for B-trees. This will have a lower throughput than LSM-trees because LSM-trees always write to the same place (memtable), and compaction is localized too.
  - This is a smaller difference on SSDs, but there's still a difference (not going into it here).

#### Write amplification
- Total bytes written to disk (during log writes, memtable writes, or page writes, page updates, etc.) / actual number of bytes writing just to a log = _write amplification_.
- Write amplification becomes a bottleneck in write-heavy applications because the database can only write to disk so fast.
- It's a problem in both LSM-trees and B-trees. **For typical workloads, LSM-trees tend to have lower write amplifications.**
  - Lower write amplification also wears SSDs slower.

#### Disk space usage
- B-trees can become fragmented over time, and storage engines need a background process that moves pages aroun to place them better.
- Fragmentation is less of a problem in LSM-trees.
- Multiple copies of data on disk is harder to delete (e.g. GDPR)
- LSM tables are good for taking snapshots of databases at a point in time: write out memtable and record which segment files existed at that time. If files that are part of the snapshot are not deleted, don't even need to copy them.
  - Snapshots are harder on B-trees.

### Multicolumn and Secondary Indexes
- Indexed values are not necessarily unique on a secondary index, unlike a primary index. Can solve doing either:
  - Making each index key a list of matching rows.
  - Making them unique by appending some row identifier to it.

### Storing Values Within the Index
- If actual data is stored directly within the index structure, called a _clustered index_.
- Value can be just a reference to the row in the primary index or a direct reference to disk location.
- Also a middle ground called a _covering idnex_ or _index with included columns_ which store only some of the columns within the index. Some queries are faster, but duplication of data slows writes and uses more disk space.
- Data not stored in an index is in a _heap file_ and is stored in no particular order.
- Updating a value without changing a key is easy with a heap file if the new value isn't larger than the old value. If larger, it probably needs to move to a new location where there's enough space -> updating all indexes OR leaving behind a forwarding pointer.

### Keeping Everything in Memory
- Some in-memory key-value stores like Memcached are intended for caching only, and data loss is acceptable on restart.
- Durability is possible with special hardware, or more commonly, writing log of changes to disk, or periodic snapshots to disk, or replicating in-memory state to other machines.
- Lose some operational advantages of keeping everything in memory: easy backups, inspections, analyzing by external utilities.
- VoltDB, SingleStore, and Oracle TimesTen are in-memory with a relational model.
- RAMCloud is an in-memory key-value store with durability (log-structured approach both for data in memory and on disk.)
- Redis and Couchbase provide weak durability by writing to disk asynchronously.
- In-memory databases are faster becuase they avoid overheads of encoding in-memory data structures to a form that can be written to disk. Nothing to do with memory vs disk reading.
- In-memory databases can provide data models hard to implement with disk-based indexes, like Redis offering priority queues and sets.

## Data Storage for Analytics
- Often relational. Looks similar to OLTP databases because they have SQL query interface.
- Most database vendors support either OLTP or OLAP but not both. Even the hybrid ones (Microsoft SQL Server, SAP HANA, SingleStore) have two separate storage and query engines that are just accessible through a common SQL interface.

### Cloud Data Warehouses
- Established vendors offering on-premise deployments and cloud-based solutions: Teradata, Vertica, SAP HANA.
- Cloud-only warehouses: GCP BigQuery, Amazon Redshift, Snowflake
- Cloud-only warehouses can better utilize scalable cloud infrastructure (e.g. object storage, serverless).
- Cloud-only warehouses can have better integration with other cloud services, and can be more elastic since computation is fully decoupled from the storage layer.
- Open source data warehouses have evolved with the cloud too (Apache Hive, Trino, Apache Spark), in the sense that they are "breaking apart" and implemented as separate components.
- Separate components of a Data Warehouse:
  - **Query engine**: E.g. Trino, Apache DataFusion, Presto. Queries -> execution plans -> executing distributed tasks in parallel. Some provide built-in task execution, but some use third party frameworks like Spark or Flink.
  - **Storage format**: how data is encoded and stored in object storage or a dsitributed file system. Data can be accessed by the query engine as well as other applications. E.g. Parquet, ORC, Lance, Nimble.
  - **Table format**: files written normally are immutable; to spuport inserts and deletes, a table format like Apache Iceberg or Databrick's Delta is needed. Specify a file format which constitute a table and its schema. Can provide advanced features like querying the table at a certain point in time, garbage collection, and transactions.
  - **Data catalog**: Specifies which tables are in a database. Can be queried by a REST interface, or used by query engines. Decoupling the catalog from the query engine enables data discover and governance. Apache Iceberg, Snowflake's Polaris, Databrick's Unity Catalog.

### Column-Oriented Storage
- Dimension tables are usually much smaller (millions of rows) than fact tables (trillions of rows).
- Fact tables can be hundreds of columns wide, but a query usually accesses only 4-5 of them at once.
- Storing columns together in files instead of rows, means a query only needs to scan 5 out of hundreds of files.
- In practice, don't actually store entire columns in one file, but broken into blocks, usually by date range (since most queries are date range.)

#### Column compression
- Column storage leads well to compression, if there's a lot of repetition.
- Create bitmap rows for the possible values, then can do run-length encoding to compress even further.
- Works well for cases like `WHERE product_sk IN (31, 68, 69)`: do a bitwise OR on the three bitmaps of `product_sk`.
  - Can do this on bitmaps between columns too, like `WHERE product_sk = 30 AND store_sk = 3`, bitmap OR of the two.

#### Sort order in column storage
- Sort order doesn't necessarily matter, easiest to just store them in order they were inserted (appending).
- Admin needs to specify which columns to sort by, all columns will be sorted.
- An advantage of sorted is better compression if like-values are sorted together (really just best on first key and second sorted columns).

#### Writing to column-oriented storage
- Writes are usually from bulk imports, often via an ETL process.
- Writing individual rows is very inefficient (due to the compression).
- Use a log-structured approach: write to a row-oriented, sorted, in-memory store, then merge with column-encoded files and write new files in bulk. Old files remain immutable.
- Queries that need both old data (column) and new data (in memory) combine results of two queries, one on column files and the other on the memory store. This implementation is nicely hidden from the user. Done by Snowflake, Vertica, Apache Pinot, Apache Druid, and many others.

### Query Execution: Compilation and Vectorization
- Analytical queries are broken down into a _query plan_ usually of multiple stages (_operators_), then ran distributed and in parallel on multiple machines.
- Approaches for efficient query execution:
  - **Query compilation**: code is generated for executing the query. Iterate over rows one by one, analyze values and perform calculations, and push data to an output buffer (for some rows). Generated code -> machine code, which is run on column-encoded data loaded into memory of the machine.
  - **Vectorized processing**: Query is interpreted (not compiled). Made fast by processing many values from a column in a batch. Database will have predefined operators, which we can pass arguments to and get back a batch of results. E.g., getting back bitmaps of values in columns, then doing our own operation on them (like bitwise AND).
- These two are different but both used in practice.
- Good performance can be achieved due to:
  - Preferring sequential memory over random access.
  - Most work done in tight inner loops.
  - Making use of parallelism.
  - Operating directly on compressed data without decoding it.

### Materialized Views and Data Cubes
- A materialized view is an actual copy of the query results written to disk.
- A virtual view is a shortcut for writing queries (SQL engine will expand the query and then process it).
- Materialized views need to be updated when data changes. Means more work on writes in order to improve reads.
- _Materialized aggregates_ are a materialized view that basically cache some counts/sums queries use most often.
- A _data cube_ or _OLAP cube_ is a grid of aggregates grouped by different dimensions. This grid can also then have additional aggregates pre-computed.
- Some queries can become very fast with this precomputation.
- Disadvantage is less flexibility than querying raw data. Data cubes are only used as a performance boost for certain queries.

## Multidimensional and Full-Text Indexes
- Most common multicolumn index is a _concatenated index_ which simply appends several fields into one key. Good only if sorting / range searching on the first item in the key.
- _Multidimensional indexes_ allow querying several columns at once. Particularly good for geospatial data. Use R-trees or Bkd-trees which divide up space so nearby data points are grouped in the same subtree.
  - Can be used for more than just geospatial data.

### Full-Text Search
- Use an _inverted index_ which is a key-value structure where the key is the term and the value is the list of IDs of all documents that contain the term, called the _postings list_.
- If the document IDs are sequential numbers, the postings list can be a sparse bitmap. 
- Used by Lucene (in Elasticsearch and Solr). Also GIN index type in PostgreSQL can support full-text search and indexing inside JSON documents.
- The terms in the index can be substrings of length `n`, called _n-grams_, e.g. a trigram of string "hello" are "hel", "ell", and "llo". Enables regex expressions in search queries, but indexes are quite large.
- Lucene can search for text with a certain edit distance.

### Vector Embeddings
- _Semantic search_ tries to understand document concepts adn user intentions, to search on the semantics (meaning) of something.
- Semantic search indexes use _vector embedding_ which translates a text document into a vector of floating-point values, a point in some multi-dimensional space. If inputs are similar, they should generate vector embeddings near each other in space.
- Embedding models use large vectors (often over 1000).
- Models are usually implemented as neural networks.
- Early models are Word2Vec, BERT, and GPT.
- A semantic search engine generates a vector of a query + related context (like location), then finds documents with similar vector embeddings.
- We find similar vector embeddings with a vector index:
  - **Flat indexes**: vectors are stored as they are. Accurate, but slow.
  - **Inverted file (IVF) indexes**: Vector space is partioned (into _centroids_) to reduce the number of vectors to be compared to. Faster, but some close documents can be missed if the query falls into a different partition. A query first defines _probes_, the number of partitions to check. More probles -> more accurate but slower.
  - **Hierarchical Navigable Small World (HNSW) indexes**: multiple layers of the vector space. Find nearest vector in the top space (few vectors), then goes to the same node in the next layer down and finds the best nearby vector (reducing the number of vectors searched to just nearbby), and repeat. Again, are only approximate
  - Facebook's Faiss and PostgreSQL's pgvector support both IVF and HNSW.

# Chapter 5: Encoding and Evolution
- Data and schemas need to change over time.
- Corresponding application code needs to change with the data.
- New and old versions of code and data formats may need to coexist at the same time (during a rolling upgrade).
- _Backward compatability_: Newer code can read data written by older code.
- _Forward compatability_: Older code can read data written by newer code. (Often harder)
- When older code updates data previously written by newer code, fields can be lost (e.g. during ORM mapping).

## Formats for Encoding Data
- Data structures in memory have pointers, unlike data written to disk, and are optimized for efficient access and manipulation.
- There will need to be a translation, called _encoding_, _serialization_, or _marshaling_, with the reverse being _decoding_, _parsing_, _deserialization_, or _unmarshaling_.

### Language-Specific Formats
- Many programming languages have built-in support for encoding. But they have problems:
  - Encoded data is tied to that programming language.
  - Decoding means instantiating arbitrary classes. Security problem if an application decodes an arbitrary (injected) byte sequence.
  - Versioning is often neglected/an afterthought.
  - Poor performance or resulting encoding.
- Best to **not** use built-in encoding except for very transient purposes.

### JSON, XML, and Binary Variants
- JSON, XML, and CSV are human-readable, and have various problems:
  - Verbosity
  - Ambiguity around numbers (integers vs floats, digits vs strings)
  - Do not support binary strings, often done in base64
  - CSV has no schema and escaping rules (commas, new line characters) not always implemented correctly
- They are good for many purposes, often for data interchange between orgs.

#### Json Schema
- JSON Schema has standard primitive types (string, number, integer, object, array, boolean) and also separate validation specification for additional constraints, like a minimum and maximum value.
- JSON Schemas can have open content models (any field not defined can exist with any datatype), or closed content models (only explicitly defined fields are allowed). Open is more common, so usually JSON Schemas define what **isn't** permitted.
- JSON Schema is powerful but complexity can make for unwieldly definitions, making it difficult to resolve remote schemas, reason about conditional rules, or evolve schemas in a forward- or backward-compatible way.

#### Binary encodings
- There are binary encodings of JSON and XML to save space, but not widely adopted

### Protocol Buffers
- No field names like JSON, only _field tags_ which are simple numbers. If encoder and decoder have the same schema, field names can be derived easily from the field tag.

#### Field tags and schema evolution
- Protobuf has unchangeable field tags: a field tag cannot be changed, it can only be added or deprecated, not reused.
- Can sometimes change field datatypes if truncation is carefully considered (e.g. 32-bit int to a 64-bit int).

### Avro
- No field tags like protocol buffers, (and no field names), just the values present, concatenated together. This means encoding and decoding must be done with the **exact same schema**.

#### The writer's schema and the reader's schema
- Writer can write with it's latest schema. Reader has to read with it's latest schema **and** the writer's schema. Reader can translate differences (drop nonexistent fields, add defaults to nonexistent fields).

#### Schema evolution rules
- Fields can only be added or removed if they have a default value.
- Values can only be null if explicitly stated in the union type (e.g. `{null, string}`).
- Changing a field datatype is possible if Avro can convert the type.
- Changing a field's name is backward compatible but not forward compatible (reader's schema can contain aliases for field names).
- Adding a branch to a union type is backward compatible but not forward compatible.

#### But what is the writer's schema?
- Must be sent to reader, so best done once to decode multiple records like:
  - at the beginning of a large file,
  - as a version number in database records (Confluent's schema registry for Apache Kafka and LinkedIn's Espresso)
  - at the beginning of a bidirectional network connection.

#### Dynamically generated schemas
- Can just generate a schema when dumping a database table, which means any column changes get added upon the next dump.
- Far more difficult with protocol buffers.

## The Merits of Schemas
- Binary encodings based on schemas have nice properties:
  - Much more compact than "binary JSON".
  - Schema is a valuable form of documentation that has to stay up to date.
  - A database of schemas allows checking forward and backward compatability.
  - Generating code from a schema is very useful and allows type checking at compile time.
- Keep the number of concurrent schema formats to a minimum to keep operations simple.

## Modes of Dataflow
- How data flows, and who encodes and decodes data, means different approaches.

### Dataflow Through Databases
- Can think of storing something in a database as **sending a message to your future self**. Thus, **backwards compatibility is essential**.
- Multiple processes may be writing and reading to a database at the same time that have different schema versions (e.g. during rolling deployment). Forward compatibility is often required.

#### Different values written at different times
- Data outlives code.
- Can migrate all data to a new schema, but it's expensive. Usually only done for complex schema changes.
- Simple schema changes can just have the database fill in default values for any missing values (e.g. `null`).

#### Archival storage
- Data dumps to a data warehouse will usually be encoded with the latest schema.
- Avro is usually a good fit since data is written in one go and is immutable.

### Dataflow Through Services: REST and RPC
- Services are similar to databases: clients submit and query data. Main difference is services expose a much more limited API than just arbitrary queries.
- Old and new versions of servers and clients may be running at the same time, so effort is needed to keep APIs compatible, especially in cross-domain connections.

#### Web services
- Service developers use an IDL (OpenAPI/Swagger, Protocol Buffers) to define and document API endpoints of a service and datamodels, and to evolve them over time.
- Many server frameworks couple definitions and server code toegher, e.g. generating the IDL automatically from the code.
  - Or vice versa like with gRPC, proto is written first, then service scaffolding is generated.

#### The problems with remote procedure calls
- A local function call is predictable and succeeds/fails obviously. It's hard to know if an RPC fails or if it's the network's fault. Related: timeouts.
- A retry after a timeout could result in duplication if not idempotent.
- Network delays.
- Pointers are not passed as small values, but as fully encoded objects (which can be problematic if the objects are big).
- Datatype translation between languages of server and client could result in weird bugs.
- Point is, RPCs and local functions are **fundamentally different things** and should not be viewed as equal.

#### Load balancers, service discovery, and service meshes
- When communicating over a network, client must know the address of the service. Multiple parallel services + availability + scalability demands lead to more complex *service discovery* solutions.
- **Hardware load balancers**: literal equipment in datacenters detect network failures and shift traffic when needed.
- **Software load balancers (e.g. NGINX, HAProxy)**: similar to hardware load balancers
- **The Domain Name Service (DNS)**: allows multiple IP addresses to be associated with a single domain. Propogation of changes is slower, so clients can see stale IP addresses.
- **Service discovery systems**: Using a centralized registry like etcd or ZooKeeper. A new service instance registers itself with the service discovery system. The service discovery system maintains its registry with heartbeats to instances. The service discovery system gives endpoints directly to clients (not a proxy) + additional metadata to allow clients to make smarter load-balancing decisions.
- **Service meshes**: Combination of load balancers and service discovery. Deployed as an in-process library (sidecar) on both client and server. These sidecars handle SSL certificates and TLS, and observability into the network.
- Dynamic service environments are best with an orchestrator (e.g. K8) + service mesh. Specialized infrastructure like a database/messaging system can use their own purpose-built load balancers. Simple deployments are best with software load balancers.

#### Data encoding and evolution for RPC
- Can assume services will update before clients -> backward compatibility on requests, forward compatibility on responses.
- Compatiblity may need to be maintained forever for cross-organization connections (cannot force someone else to upgrade).
- For RESTful APIs, common to use a version number in the URL or `Accept` header, or within an API key.

### Durable Execution and Workflows
- A sequence of steps is a _workflow_, each step a _task_. Usually a graph.
- Workflows are run by a _workflow engine_, which determines when and which machines to run on, what to do on failure, parallelism, etc.
- Workflow engines have an _orchestrator_ which schedules tasks, and an _executor_ which executes the tasks.
- _Durable execution frameworks_ provide **exactly-once semantics** for workflows.
  - If a task fails, it will be re-executed but will skip RPC calls or state changes that were done successfully before failure, simply pretending to make the call while returning the previous result. Done by writing all external work requests and responses to a write-ahead log.
  - Nondeterministic code is problematic here; frameworks often provide deterministic implementations of such library functions and have static analysis tools to detect nondeterminism.

### Event-Driven Architectures
- Sender doesn't wait for recipient to process events.
- Messages go into a intermediary _message broker_ (or queue) which stores the message to be picked up by the recipient.
- Advantages to RPC:
  - Improves overloading and reliability by having buffers.
  - Redelivery of messages (e.g. if crash) preventing message loss.
  - Avoid service discovery by sender (done by broker system).
  - Can fan out (send same message to several recipients).
  - Decouples sender from recipient.
- Naturally asynchronous, but can be made synchronous by having the sender wait for a response on a separate channel.

#### Message brokers
- Generally one of two message distribution patterns that a broker will follow:
  - Add message to a queue, and only one consumer receives the message.
  - Add message to a topic, broker delivers message to all subscribers (multiple subscribers receive the same message).
- Brokers don't enforce a data model.
- Brokers commit messages to disk if they haven't been read yet, but delete them after being consumed. Some brokers can be configured to store messages indefinitely (e.g. useful for event sourcing).

#### Distributed actor frameworks
- _Actor model_ is a programming model for concurrency in a single process. Logic is encapulsted in _actors_, with each actor representing one client or entity.
- An actor maintains its own local state and can communicate with other actors by sending and receiving asynchronous messages.
- Message delivery is not guaranteed, and actors need to be ready for that.
- Actors process one message at a time, and don't worry about thread. Actors are scheduled independently by the framework.
- _Distributed actor frameworks_ take this programming model and scale it across multiple nodes, using a message broker as the communication means.
- When doing rolling upgrades, forward and backward compatibility must be considered.

# Chapter 6: Replication
- Main reasons for replication: geographically close to users, increasing availability, parallel reads -> higher read throughput
- Difficulty with replication lies in the difficulty of handling changes to replicated data.

#### Backups and Replication
- Backups are useful in their own way because they have snapshots: can be used if accidental changes are made. Accidental changes propogate to replicas, probably quickly.
- Backups are cheaper to keep in an object store since they should be used infrequently.

## Single-Leader Replication
- A _replica_ has a copy of the database.
- Most common solution is _leader-based_/_primary-backup_/_active/passive_ replication:
  - One replica is the _leader_ (or _primary_ or _source_), which handles all writes, written to local storage first
  - All other replicas are _followers_ (or _read replicas_, _secondaries_, or _hot standbys_), which receives messages from the leader upon data changes. These messages come as part of the _replication log_ or _change stream_ and must be applied in the same order
  - Clients can read from any replica, but can only write to the leader.
- Sharded databases have one leader per shard
- Used widely, like in PostgreSQL, MySQL, Oracle, SQL Server, MongoDB, DynamoDB, Kafka, and in concensus algorithms like Raft (Used in CockroachDB, TiDB, etc, RabbitMQ Quorum queues)

### Synchronous Versus Asychronous Replication
- A synchronous replication could be bad not only because of lag, but if the follower doesn't respond, client and leader can't tell.
- In practice, if a database offers synchronous replication, it's just to **one** follower, and the rest are asynchronous. If the synchronous follower becomes slow or unavailable, one of the other asynchronous followers becomes synchronous in its place. Also called _semisynchronous_.
- Can also have a majority of replicas updated synchronously
- If all followers are asynchronous, if a leader fails and cannot recover, writes not yet written to followers are lost. The only benefit here is that a leader can continue to process writes even if all followers have fallen behind.

### Setting Up New Followers
- Hard when clients are constantly writing to the database.
- Best to take a snapshot of leader, copy it to new follower, then follower requests all changes since the snapshot.
- Follower too can grab the latest backup if periodic snapshots are stored.

#### Databases backed by Object Storage
- Less expensive, high durability.
- Object stores also have a _conditional write_, i.e. a built in compare-and-set operation.
- Much slower, and reads/writes have to be batched to reduce read/write costs.
- Immutable objects make random writes in a large object very expensive.
- Can sometimes use a tiered approach where less access data is on object storage.
- A _Zero-disk architecture (ZDA)_ persist all data to object storage and use disks and memory just for caching. Used by WarpStream, Confluent Freight, Buf's Bufstream, and Redpanda Serverless
  - Used by nearly every modern cloud data warehouse
  - Used by Turbopuffer (vector search engine) and SlateDB (cloud-native LSM storage engine).

### Handling Node Outages
- When a node goes down but is able to reboot eventually

#### Follower failure: Catch-up recovery
- Simple in concept: once it reconnects, just catch up based on last processed transaction from the log.
- If many writes + long time offline, it can be a high load on both recovering follower and the leader.
- If a leader deletes logs when all followers get them, it may have to hold on to logs for a long time if a follower is down for a long time.

#### Leader failure: Failover
- _Failover_ process means: a follower must be promoted to leader, clients need to send writes to the new leader, and followers start consuming changes from new leader.
- Could be manual, but if automatic usually consists of steps:
  - Determine the leader has failed, usually by a timeout sensed by multiple followers
  - Choosing a new leader via election, or appointed by a previously established _controller node_. Best candidate is usually the most up-to-date one
  - Then reconfigure the system to use the new leader, re-routing writes, and making sure if the old leader comes back up that it knows to step down to follower
- Lots can go wrong:
  - Writes can be lost in an async system, and there can be conflicting writes when the former leader joins back. Most common solution is to ditch old leader's unreplicated writes.
  - Discarding writes can be dangerous if unexpected, e.g. an autoincrementing counter.
  - _Split brain_ is when two nodes both think they are leaders and accept writes, and there's no process to resolve conflicts. Hard to detect and remediate.
  - Determining the correct timeout for a dead leader. High leader turnover increases load on the system.

### Implementations of Replication Logs

#### Statement-based replication
- Leader logs every write request (_statement_), then sends statment log to its followers (e.g. INSERT, UPDATE, or DELETE). Can be problematic:
  - Nondeterministic statements being re-executed.
  - Autoincrementing or dependency on existing data must be replicated in the exact same order, challenging when multiple concurrently executing transactions.
  - Statements that have side effects (e.g. triggers/stored procedures) unless side effects are absolutely deterministic.
- Can work around the nondeterministic problems by replacing with the calculation result.
- VoltDB uses this and requires transactions to be deterministic. Not used by many others.

#### Write-ahead log shipping
- WAL contains all info needed to restore state after a crash, thus works well for building a follower the same as the leader.
- Used in PostgreSQL and Oracle.
- WAL contains details of which bytes were changed in which disk blocks, so tightly coupled to the storage engine. Can't make a zero-downtime upgrade to a newer software version than leader.

#### Logical (row-based) log replication
- A _logical log_ is a sequence of records describing writes to the database table at the granularlity of a row:
  - For insert: values of all columns
  - For deletion: just enough data to identify the row
  - For update: enough to uniquely identify the updated row
- Multiple-row transactions include several logs, ending with a transaction-commited log.
- MySQL keeps a separate replication log called the _binlog_ in addition to the WAL. PostgreSQL decodes the physical WAL into logical events.

### Problems with Replication Lag
- _Read-scaling_ architecture encourages many followers to distribute high read load. 
  - Realistically only works with asynchronous replication.
- _Eventual consistency_ means if writes stop, followers will eventually catch up (but who knows how long).

#### Reading your own writes
- Writes sent to the leader might not make it to a follower that is then immediately read. Note this guarantee is only for the client that wrote, not everyone.
- Can be implemented by:
  - Anything the user can modify should be read from the leader/synchronous follower. Only effective if a small portion of data read is modifiable by user.
  - Could just say "read from leader for a minute after an update made" or change the time based on the realtime lag if known.
  - Client can hold onto the timestamp of its most recent write and use that to compare.
- Even more difficulty if a user is accessing from multiple devices, and want to provide _cross-device_ read-after-write consistency:
  - If using last-update timestamp, this metadata needs to be centralized.
  - The same user across multiple regions may be routed to multiple regions.

#### Regions and availability zones
- A region contains multiple availability zones connected by some very high-speed network. Latency is very low.

#### Monotonic reads
- If reading a record from replica A, then reading the same record from replica B, the second read could be older.
- _Monotonic reads_ guarantee this doesn't happen. Not necessarily that the read will be the latest version.
- Can be achieved by:
  - Making sure users always make reads from the same replica. (Hard if a replica fails and reads are re-routed.)

#### Consistent prefix reads
- If record A has a causal dependency on record B, we expect A to be read before B. But that could be violated if A and B are read from different replicas.
- _Consistent prefix reads_ guarantees writes happening in a certain order will be seen in the same order.
- Particularly hard for sharded databases, which have no global ordering of writes.

### Solutions for Replication Lag
- Systems must be designed to handle the worst case of a replication lag becoming minutes or hours long.
- Application code can provide stronger guarantees but it gets complex and easy to get wrong.
- Could choose a database that provides strong consistency guarantee for replicas and supports ACID transactions.
- NoSQL movement promoted eventual consistency had to be accepted for large-scale systems.
- A new trend _NewSQL_ is a number of databases providing strong consistency with fault tolerance, high availability, and scalability.
- Sometimes weaker consistency is better though since it usually means better resilience in network interruptions and lower overheads.

## Multi-Leader Replication
- Primary downside to single-leader is if the leader goes down, no writes are accepted.
- _Multi-leader_ is aka _active/active_ or _bidirectional_ replication and each leader simultaneously is a follower to the other leaders.
- Synchronous multi-leader replication is basically just single-leader replication.

### Geographically Distributed Operation
- Multi-leader is good for geographically distributed systems to minimize writes across distance.
- Should be geographically distributed. Also increases tolerance of regional outages.
- Networks are less reliant between regions than availability zones, so inter-region problems are better hidden.
- Consistency is much weaker for multi-leader systems. Especially when there's a constraint on another write on another leader.
- Less common than single-leader replication, but still suported by MySQL, Oracle, SQL Server.
- Retrofitted into many databases
- **Multi-leader replicatoin is dangerous territory that should be avoided when possible.**

#### Multi-leader replication topologies
- Most general is all-to-all topology, where every leader sends writes to every other leader.
- Circular topology forwards writes (of its own and others) in a circle to the next.
- Star topology is like a tree, also may pass others' writes.

#### Problems with different topologies
- Circular and star topologies can interrupt the flow of replication messages if just one node fails. Hard to re-configure automatically.
- All-to-all topologies has a harder time enforcing causal order of events. Needs version vectors (see below).
- Many multi-leader replication systems don't use good techniques for ordering updates. Developers need to know the pitfalls.

### Sync Engines and Local-First Software
- Multi-leader works well is appropriate when an app needs to work while disconnected from the internet. One leader is in the cloud and the other is on the device.

#### Real-time collaboration, offline-first, and local-first apps
- Like Google Docs, each browser is like a leader
- Uses a _sync engine_ software library. 
- An _offline-first_ application allows a user to continue editing something offline.
- _local-first software_ is not only offline-first but also meant to continue working even if online services permanently shut down. E.g. git.

#### Pros and cons of sync engines
- Sync engines rely on persistent state from the client with server communication moved to a background process
- Advantages of a sync engine:
  - Local data -> UI can respond much faster
  - Allowing to work offline
  - Programming model for frontend apps is simpler: all service calls require error handling, but with local data operations almost never fail.
  - To get edits from other users, notifications need to be received. Sync engine + reactive programming.
- Cons:
  - Since the client needs all data downloaded in advance, not good if amount is excessively large.
- _netcode_ is game-development equivalent.

### Dealing with Conflicting Writes
- Biggest problem with multi-leader replication.
- "Concurrent" just means writes weren't aware of the other when made, not necessarily that it happened at the same time.

#### Conflict avoidance
- E.g. all writes for a particular record go through the same leader.
- Still a problem if a designated leader for a record is offline and a write has to process through another leader; breaks down if leader can change.
- Another example: autoincrementing counter by `n` ensures always-unique IDs

#### Last write wins (discarding concurrent writes)
- Simplest.
- Misleading, as if two writes are concurrent the timestamp order is essentially random.
- Really means just one is randomly chosen to be the winner.
- Consistency will be achieved at the cost of data loss.
- Sometimes lost updates are not a problem, but if they are, another approach is needed.
- Real-time clock can be used, but then very sensitive to clock synchronization. Solve using logical clocks.

#### Manual conflict resolution
- Conflict is stored as _sibling_ values, then correct one is picked and stored upon next read.
- Used in CouchDB.
- Suffers from problems:
  - Asking users to manually merge is a lot of work for the developer and user. Often better to merge automatically than bother the user.
  - Can have unexpected behavior / needs to be handled carefully.
  - Multiple nodes concurrently resolving a conflict is a new conflict and add complexity.

#### Automatic conflict resolution
- Replicas _converge_ to the same state where they have processed the same set of writes.
- Eventual consistency + convergence = _strong eventual consistency_
- Different algorithms for different types of data:
  - Text data: We know which characters were inserted or deleted from one version to the next, thus the merged result preserves insertions and deletions made in any siblings. Text edited at the same position can be ordered deterministically so all nodes get the same merged outcome.
  - Collection (ordered or unordered): Again track only insertions and deletions.
  - Counter (incrementing or decrementing): algorithm can tell how many increments and decrements happened on each sibling and add them together correctly.
  - Map: Updates to the same key by applying one of the other conflict resolution algos depending on the value type.
- Limits to what's possible, but still better and usually sufficient for applications.

#### Conflict-free replicated datatypes (CRDT) and operational transformation (OT)
- For OT: if a node gets a concurrent operation on an operation of its own, it should be applied as if its own operation hadn't gone yet (previous version).
- For CRDT: Each element (e.g. character in a string) has a unique, immutable ID which is used for determining positions of inerstions/deletions, instead of indices.
- OT is most often used for real-time collaborative editing like Google Docs, whereas CRDTs are in distributed databases like Redis Enterprise, Riak, Azure Cosmos.

#### Types of conflict
- Conflicts can be unclear, like two database records that violate an application constraint (e.g. two bookings on the same room at the same time).

## Leaderless Replication
- AWS Dynamo, Riak, Cassandra, and ScyllaDB are leaderless.
- Any replica can accept writes, either through a coordinator or from the client directly.

### Writing to the Database When a Node Is Down
- Reads **and** writes are sent to multiple nodes.
- When reading from multiple nodes, records need to have a version so client can pick the most up-to-date one.

#### Catching up on missed writes
- _Read Repair_: If a client sees a stale value, it can send an update to the behind replica.
- _Hinted Handoff_: Another replica stores writes on behalf of the down replica in the form of _hints_, which is handed off when back online.
- _Anti-entropy_: A background process periodically looks for differences between replicas. It's periodic and guarantees no order, so could be significant delay. Best used in addition to read-repair.

#### Using quorums for reading and writing
- If there are `n` replicas, every write must be confirmed by `w` nodes and read by `r` replicas so that `w + r > n`.
- Values are usually configurable, e.g. to make reads faster set `r` to 1 (forcing writes to go to everyone).
- If there are fewer available nodes than `w`, cannot process writes but can process reads.
- If there are fewer available nodes than `r`, cannot process reads but can process writes.
- Reads and writes are sent to multiple nodes in parallel.

#### Understanding the limitations of quorum consistency
- Can have `w + r ≤ n` which doesn't guarantee quorum but gives better availability and performance.
- Still some edge cases to `w + r > n`:
  - A node carrying a new values fails and is restored from a replica with an old value.
  - During rebalancing when data is moved from one node to another, could be inconsistent views of which nodes hold a particular value.
  - Reads that are concurrent with a write operation.
  - If a write succeeded on one replica but not others, it technically fails but the one successful one isn't rolled back.
  - Cassandra and ScyllaDB use real-time clocks to determine which value wins via last-write-wins.
  - Two concurrent writes are still problematic.

#### Monitoring staleness
- In single-leader replication, can just monitor the replication lag.
- For leaderless, monitoring is more difficult. Could do number of "hints" that a replica stores.

### Single-Leader Versus Leaderless Replication Performance
- Single leader replication has stronger consistency guarantees impossible to promise with leaderless but the trade off is either:
  - Read performance of the leader
  - Potentially reading stale results
- One replica becoming slow or unavailable has little impact on read or write response times with leaderless.
- This works well with _gray failures_ when performance is degraded but not completely down.
- Potential performance issues with leaderless:
  - Hinted handoff causes additional load.
  - Many replicas -> large quorums -> larger chance of hitting slow replicas.
  - Large network outage disconnects a client from many replicas making it impossible to form a quorum.
- Multi-leader can have better resilience than leaderless, at the cost of arbitrarily out-of-date reads.
- In sum: quorum reads and writes provide a compromise of good fault tolerance and a high likelihood of reading up-to-date data.

### Multi-Region Operation
- Leaderless replication is suitable for multi-region operations since it can handle concurrent writes, network interruptions, and latency spikes.
- In Cassandra and ScyllaDB, a client performs a multi-region write by choosing a node in the local region, which becomes the coordinator node, and that node forwards the write to all replicas in the local region + one replica in every other region (and those replicas forward the write to all their other local replicas).
- Various consistency levels can be picked: a quorum across all regions, a separate quorum in each region, or a quorum in just the local region.
- Riak keeps communication between clients and nodes local to one region, so `n` si the number of replicas in one region. Cross-region replication is async in the background (similar to multi-leader replication).

### Detecting Concurrent Writes
- Concurrent writes need detecting and fixing in leaderless as well. Conflicting writes can arrive in different orders on different nodes
- Timestamps can be sent with the writes and then apply LWW, but still unknown if the last write took the earlier write into account or not.

#### The happens-before relation and concurrency
- An operation is _casually dependent_ if it builds on another operation, e.g. a incremented value.
- Operations that are not casually dependent are technically concurrent!
- The problem arises when there are **conflicting and concurrent** operations.

#### Capturing the happens-before relationship
- Algorithm for determining concurrent operations:
  - Every key/record has a version number which increments upon every write to it.
  - When a client reads a key, the server returns all siblings + last version number. **Clients must read a key before writing**.
  - Clients must include last read version number when writing + merging together values received in the prior read.
  - The response of a write request also returns all siblings, allowing to chain several writes.
  - A write to a server can overwrite all values of that version number or less but must keep all higher version numbers.
- A write with a version number says we can overwrite anything at or under that version.
- A write with no version number cannot overwrite anything and will have to be merged upon a following read.

#### Version vectors
- When multiple replicas accept writes, need a version number per replica (as well as per key).
- Each replica increments its own version number when processing a write, and keeps track of version numbers seen from other replicas.
- The collection of version numbers from all replicas is a _version vector_.
- Like single-leader, version vectors are sent to the clients on reads and should be sent back on subsequent writes.
- Version vectors ensure data read from one replica and written to another replica is safe. Siblings might be created instead of overwrites, but no data is lost if merged correctory.

# Chapter 7: Sharding
- If there's too much data or writing for a single node to handle, data is split into _shards_ or _partitions_ and stored on different nodes.
- Each record/row/document belongs to exactly one shard.
- One node can contain copies of different shards for fault tolerance.
- Shards are called _partition_ in Kafka, _range_ in CockroachDB, _region_ in HBase and TiDB, _vBucket_ in Couchbase, _vnode_ in Riak, _token-range_ in Cassandra, _tablet_ in Bigtable, YugabyteDB, and ScyllaDB.
- In PostgreSQL, partitioning is splitting a large table into several files, while sharding splits a dataset across multiple machines.
- Choice of sharding scheme is mostly independent from choice of replication scheme.

## Pros and Cons of Sharding
- Pro: higher scalability via horizontal scaling.
- Con: complicated, avoid sharding if a single node can handle workload.
- A _partition key_ decides which shard a record goes to.
- Partition key must be chose carefully. If predictable, looking up a shard from a record can scans across all shards.
- Con: Sharding scheme is difficult to change.
- Pro: works well for key-value data.
- Con: Hard for relational data and data with secondary indexes.
- Con: A write that needs to update multiple records on different shards requires a distributed transaction.
- Sharding can be done on a single machine to make use of CPU parallelism.

## Sharding for Multitenancy
- Cloud services may have multiple _tenants_ (i.e. customers), with each tenant having multiple users.
- Sharding works well for multitenant:
  - If one tenant does something computationally expensive, less likely to affect other tenants' performances.
  - Better access control if datasets are physically separate.
  - _Cell-based architecture_: services and storage for a set of tenants is grouped into a _cell_, and cells can run independently from each other, proving fault isolation.
  - Per-tenant backup and restore allows restoring without affecting other tenants.
  - Easier to comply with GDPR and other laws (like region-based residency laws for where data can be stored.)
  - Gradual schema rollouts, one tenant at a time.
- We're assuming that each tenant can fit on a single node... else we're back to sharding again for scalability.
- Possible to have too much overhead for very small tenants where a whole separate shard is overkill.
- Any features that connect data across multiple tenants are harder to implement.

## Sharding of Key-Value Data
- The goal is to spread data **and** query load evenly aacross nodes.
- Must be able to _rebalance_ load when a node is added or removed.
- Unfair data or query load is called _skew_.
- A shard with a disproportionately hig load is a _hot shard_ or _hot spot_.
- A single key with a particularly high load is a _hot key_.
- There must be an algorithm that takes input of the partition key of the record and tells us which shard contains that record.

### Sharding by Key Range
- A contiguous range of partition keys can be assigned to each shard. E.g. an encyclopedia.
- Range of keys might not be evenly spaced, thus shard boundaries need to adapt to data.
- Boundaries can be chosen manually or automatically.
  - MySQL (using Vitess) is manual.
  - BigTable, HBase, MongoDB, CockroachDB, RethinkDB, and FoundationDB use automatic.
  - YugabyteDB offers both.
- Keys are stored sorted in each shard, making range scans easy.
- A hot shard can develop if there are lots of writes to nearby keys. E.g. if the partition key is a timestamp, sharded by month, most writes would go to the current month's shard.

#### Rebalancing key-range sharded data
- When a database first starts, there are no key ranges to split into shards.
- Can configure an initial set of shards (called _pre-splitting_) if you have an idea of what the key distribution will look like.
- As data and write throughput increase, shards can split into two or more smaller shards.
- Similarly, if large amounts of data are deleted, adjacent shards can be merged.
- A hot shard can also be split even if data size is small.
- Splitting a shard is expensive: requires rewriting new files. This risks overload since it's likely already under high load from clients.

### Sharding by Hash of Key
- Best if you never care that partition keys are close to each other.
- Hash function does not need to be cryptographically strong.

#### Hash module number of nodes
- `key % n = shard` where `n` is the current number of shards is fine until the number of shards needs to change. 
- A rebalancing means many or most keys have to move around and is very inefficient.

#### Fixed number of shards
- Start with a high number of shards like 1000 and assign many shards to one node (e.g. 100).
- Then during rebalancing, can just copy a few small shards from each node to the new node (or vice versa for a merge).
- Choose a number of shards that is divisible by many factors.
- Used by Citus (layer of PostgreSQL), Riak, Elasticsearch, Couchbase, and more.
- Works well if can estimate number of shards needed. Can be hard if total size of the dataset is highly variable.
- Resharding can be done but is expensive. Sometimes stops writing to reshard (i.e. required downtime.)
- Very large shard sizes can result in expensive rebalancing and recovery from failure.
- Very small shard sizes can incur too much overhead.

#### Sharding by hash range
- Combination of key-range and hash sharding so that each shard contains a range of hash-values rather than a range of keys.
- As long as records in the range query have the same partition key, range queries can still be efficient in a hash-sharded database.
- Used by YugabyteDB and DynamoDB, and it's an option in MongoDB. Cassandra and ScyllaDB use a variant:
  - Number of nodes `n`
  - The space of hash values is split into `x` number of ranges, where `x` is divisible by `n`. Boundaries between ranges is arbitrary (not necessarily equal).
  - `x/n = y` ranges (at random) are assigned to a node. Imbalances between ranges' sizes tends to balance out.
  - When a node is added, largest `y` ranges are split (at arbitrary points), with one half of the range remaining on its node and the other half moving to the new node.

#### Consistent hashing
- A _consistent hashing_ algorithm is a hash function that maps keys to a specified number of shards such that:
  - Number of keys mapped to each shard is roughly equal.
  - When number of shards changes, as few keys as possible are moved from one shard to another.
- The idea is that instead of a small number of existing shards being split, a new node is instead assigned keys that were previously scattered across all other nodes. All the other keys in the other nodes should stay put.
- Cassandra and ScyllaDB?

### Skewed Workloads and Relieving Hot Spots
- Data can be even, but certain data could be requested far more often than other data.
- Defining shards on ranges of keys/hashes can put an individual hot key in a shard by itself.
- Application level: add a random number to the end of the hot key to distribute to different shards. However, this adds a lot of overhead to not-hot-keys and reads have to combine results.
- Can be hard if load changes over time, e.g. a viral social media post (getting hot then calming again).
- Some complex systems/infrastructure have automated approaches. E.g. at Amazon there's is _heat management_ or _adaptive capacity_.

### Operations: Automatic Versus Manual Rebalancing
- Both manual and automatic rebalancing, and sometimes hybrid (automatic suggest, requires admin commit, done in Couchbase and Riak).
- DynamoDB can automatically add/remove shards to big increases/decreases in load in minutes.
- Automatic shard management can be unpredictable and is expensive.
- Shard splitting + high regular load + automatic failure detection could lead to a system thinking a node is dead when it really isn't, and could cause a cascading failure.
- Safer to have a human in the loop. Also can preemptively balance if a surge in traffic is expected.

## Request Routing
- _Request routing_ is similar to service discovery, and finds the correct node that has the data being written to or read from.
- A few approaches at a high level:
  - Clients can contact any node. The node being contacted can handle the request (if it contains the shard) or forwards the request to the appropriate node.
  - Have a routing tier that's just a shard-aware load balancer.
  - Clients must be aware of sharding.
- Some key problems:
  - Who decides on the sharding: simplest to have a single coordinator node, but that's hard to make fault tolerant (and also split brain problem).
  - Whoever's doing the routing (node, routing tier, or client) needs to learn about changes in shard assignment.
  - There's always some cutover period during a rebalance, and requests to the old node may be in flight.
- Many distributed data systems rely on a coordation service like ZooKeeper or etcd for shard assignments. The coordination service maintains authoritative mapping of shards to nodes.
  - Other actors like the routing tier can subscribe to zookeeper for information, to be updated upon changes.
  - HBase and SolrCloud use Zookeeper.
  - Kubernetes uses etcd.
  - MongoDB has its own config server implementation (similar architecture.)
  - Kafka, YugabyteDB, TiDB, and ScyllaDB have built-in Raft implementations for coordination.
- Riak uses a _gossip protocol_ to disseminate changes in cluster state, but it is a weaker concensus protocol (and split brain is possible.)
  - Leaderless databases tolerate it because consistency guarantees are weaker anyways.
- When using a routing tier or sending requests to a random node, DNS is usually sufficient since it changes less frequently than shards.
- Analytical databases use sharding, but queries usually need to aggregate and join data across many shards.

## Sharding and Secondary Indexes
- Secondary indexes don't map nearly to shards.
- Two main approaches: local and global.

### Local Secondary Indexes
- Each shard maintains its own secondary index, covering only records in that shard.
- Also known as a _document-partitioned index_.
- If the partition key is not known and a search is done on a secondary index (or searching for all results,) the query must be sent to all shards and results combined.
- Read queries then become expensive and prone to tail latency amplification.
- Widely used in MongoDB, Riak, Cassandra, Elasticsearch, SolrCloud, and VoltDB.

### Global Secondary Indexes
- A global index must be sharded too, but can be sharded differently than the primary key.
- Also called a _term-partitioned_ like how a term is indexed in a full-text search.
- If fetching whole records and not just IDs, all shards that are responsible for the records must be read.
- Logical ANDs (or INs) combine results from a few shards and finding the intersection can become slow if results are large.
- Writes are also complicated because writing a record can affect multiple shards of the index (e.g. in a full text index).
- Used by CockroachDB, TiDB, and YugabyteDB.
- DynamoDB supports both local and global secondary indexes.

# Chapter 8: Transactions
- A _transaction_ is a way for an application to group several reads and writes together into a logical unit.
- A transaction ends in a _commit_ (success) or _rollback_ or _abort_.
- Transactions eliminate partial failures.
- Transactions greatly simplify the programming model.
- Not every application needs transactions, and the tradeoff for transactions is better performance and higher availability. An application just needs to know which safety precautions it needs.

## What Exactly Is a Transaction?
- The NoSQL movement included replication and sharding by default, but transactions were the casualty.
- Believed that transactions were fundamentally unscalable and had to be abandoned by any large-scale system.

### The Meaning of ACID
- Every system has its own exact definition of ACID.

#### Atomicity
- Something that cannot be broken into smaller parts.
- In the context of ACID, atomicity has nothing to do with concurrency (that would be covered by isolation).
- The idea is writes are grouped together in an atomic operation.
- Atomicity makes retrying possible.

#### Consistency
- In the sense of ACID, it just means an application-specific notion of the database being in a "good state".
- ACID consistency means data invariants are always true.
  - If the invariants are true before starting a transaction, they should remain true whether the transaction commits or aborts.
- Because some invariants are only enforceable by the code, consistency depends really on how the application uses the database.

#### Isolation
- Isolation in the context of ACID means concurrently executing transactions are isolated from each other.
- _Serializability_ means each transaction can pretend that it is the only transaction running on the entire database. As if transactions all run _serially_ (one after another).
- Serializability has a performance cost, so weaker isolation levels are often used.

#### Durability
- Promises data written will not be forgotten on hardware faults or database crashes.
- Single-node databases implemented with a nonvolatile storage, and use an `fsync` call. Most have a write-ahead log or similar.
- Data is often stored with a checksum too to detect corrupted data.
- For a replicated database, durability can also mean data has been copied to a certain number of nodes.

### Single-Object and Multi-Object Operations
- Atomicity and isolation describe what the database should do if a client makes several writes within the same transaction.
- Multi-object transactions (multi-row) are often needed if several pieces of data need to be kept in sync.
- Relational databases often use a `BEGIN TRANSACTION` and a `COMMIT` to denote a transaction.
- **Many nonrelational databases don't have a way to group operations together.**

#### Single-object Writes
- Storage engines almost universally aim to provide atomicity and isolation at the level of a single object (e.g. key-value pair).
  - Atomicity is implemented using a log for crash recovery.
  - Isolation is implemented using a lock on each object.
- Complex atomic operations like increments and conditional-writes are single-object operations, but not transactions in the usual sense.

#### The need for multi-object transactions
- Yes, often in the relational data model.
- Secondary indexes are separate database objects.
- Even in the document data model, denormalized data needs to be updated.
- If not implemented in the database, it can be implemented in application code but error handling gets much more complicated.

#### Handling errors and aborts
- A database should rather abandon the transaction entirely then allow it to remain half-finished.
- Leaderless replication is more of a "best effort" and relies on the application to rocover from errors.
- Transactions should mean retryable, so developers should really try again instead of just bubbling the error up to the user.
- Can be some problems though:
  - The transaction could have actually succeeded but the ack was interrupted -> erronous retry.
  - Retrying can make a problem worse if the error was due to overload or high contention between concurrent transactions.
  - Worth only retrying on transient errors.
  - Side effects outside the database may still happen even if aborted.
  - If a client crashes while retrying, data can be lost at the client level.

## Weak Isolation Levels
- Concurrency is only an issue if one transaction reads/writes data that is concurrently modified by another transaction.
- Serialiability has a performance cost, so many systems offer weaker levels of isolation.
- An attacker could use concurrency flaws by deliberately sending many concurrent requests.

### Read Committed
- Two guarantees: you only see data that has been committed and overwrite data that has been committed.

#### No dirty reads
- A dirty read is when a transaction reads uncommitted data.
- Useful because: seeing a database in a partially updated state can cause problems, and if a writing transaction rolls back, then any transaction that dirty read a value needs to roll back, potentially causing _cascading aborts_.

#### No dirty writes
- A dirty write is overwriting an uncommitted value.
- Transactions running at the read-committed isolation level must prevent dirty writes.

#### Implementing read-committed
- Read-committed is the default setting for Oracle, PostgreSQL, SQL Server, and many other databases.
- No-dirty-writes is implemented by using row-level locks, which are held on rows being updated in a transaction for the entire duration of the transaction.
- For no-dirty-reads, using the same write-lock doesn't work well because one long-running write can hold up many read-only transactions.
  - This is still implemented as such in IBM Db2 and Microsoft SQL Server.
- Better: for every row written, the db remembers both the old committed value and the new mid-transaction value. While the new value isn't committed yet, other transactions simply get the old value.
- There's another isolation level called _read uncommitted_ which prevents dirty writes but not dirty reads. Better performance and reduce the probability of lost updates.

### Snapshot Isolation and Repeatable Read
- _Read skew_ can still happen under read-committed: if two values are being updated and both values are being read by another transaction, the second transaction may read one value before it was committed (thus getting the old value) and the other value after it was committed (the new value).
- Read skew is an example of a _nonrepeatable read_, since the stale read would be correct upon retry.
- This is a problem for operations that do large reads, such as backups or analytical queries and integrity checks, since there could be a weird mix of stale/old data and newly-updated data.
- _Snapshot isolation_ is the idea that a transaction reads from a _consistent snapshot_ of the database, i.e. all data that was committed to the database at the start of the transaction.
- Variants are supported by PostgreSQL, MySQL (with InnoDB engine), Oracle, SQL Server, BigQuery, and others.
- Oracle, TiDB, and Aurora DSQL have snapshot isolation as their highest isolation level.

#### Multiversion concurrency control
- To implement, the database must keep several committed versions of a row for various in-progress reading transactions.
- Because the keeping of several versions of a row side by side, called _multiversion concurrency control (MVCC)_.
- How writes works in PostgreSQL:
  - Every transaction gets an always increasing transaction id (TID).
  - Any writes are tagged with the TID of the writer.
  - All rows have an `inserted_by` field for the TID, and a `deleted_by` field for marking future deletions (since data needs to stick around for a bit).
  - (A garbage collection process will remove any rows marked for deletion later.)
  - An update is translated into an insert and delete.

#### Visibility rules for obserbing a consistent snapshot
- Continuing the algorithm for reading:
  - The TID of the read determines which row versions are visible.
  - At the start of each transaction, the database makes a list of all other TIDs in progress (which would be less than the current TID). All writes with those TIDs are ignored, even if that other transaction commits in the middle of this transaction.
  - Any writes made after this TID are also ignored (TID of the write is higher.)
  - Any writes made by aborted TIDs are ignored (this transaction could see them due to the garbage collector not yet getting to it.)
  - All other writes are visible.
- In sum, a transaction's data is visible to another transaction only if it committed before the subsequent transaction started, and the data is not marked for deletion.

#### Indexes and snapshot isolation
- Most common approach: each index entry will point to a version of a row that matches (either oldest or newest). Then, a query can iterate over the row's versions to find the latest visible one. If the GC removes an old row version no longer visible to any transaction, the corresponding index entry can also be removed.
- CouchDB, Datomic, and LMDB use immutable B-trees.
  - New copies of each page are created on write/update, with parent pages (up to the root) being copied and updated to point to the new versions of child pages.
  - Pages not affected by the write are not copied and are shared with the new tree.
  - Therefore write transaction creates a new B-tree root, and a particular root is a consistent snapshot of the database at the point in time it was created.
  - Background GC and compaction processes are essential here.

#### Snapshot isolation, repeatable read, and naming confusion
- Many databases confuse the terms, have their own terms, or have different definitions of the same terms, because snapshot isolation isn't a concept in the SQL standard.
- Nobody really knows what repeatable read isolation means.

### Preventing Lost Updates
- _lost update_ occurs if two clients concurrently read a value, modify it, then update it, because then each transaction will not include the other's update thus one update will be lost.
- Many different solutions:

#### Atomic write operations
- The database itself implements the read-modify-write cycle (instead of in application code).
- MongoDB provides atomic operations for local modifications to a JSON document.
- Redis provides atomic operations to data structures like priority queues.
- Usually implemented by exclusively locking the object so that no other transaction can read until the update is applied.
- Can also implement by forcing atomic operations to be executed on a single thread.

#### Explicit locking
- An application can explicitly lock an object, forcing other transactions that try to update/lock the same object to wait.
- Leaving to application code means needing to think carefully about application logic so as not to introduce a race condition.
- Also introduces the risk of deadlock.

#### Automatically detecting lost updates
- Could allow updates to execute in parallel then allow the transaction manager to determine if an abort is necessary (due to lost update).
- Good because this approach works efficiently alongside snapshot isolation.
- PostgreSQL's repeatable read, Oracle's serializable, and SQL Server's snapshot isolation all detect when lost updates occur and abort the offending transaction.
- MySQL/InnoDB's repeatable read isolation does not detect lost updates.
- Good because application code doesn't need to use any special database features, it just needs to retry aborted transactions.

#### Conditional writes (compare-and-set)
- At write time, check if the value being updated is what is currently expected (hasn't changed out).
- Can compare on the value being updated (content), or version number of the record (sometimes called _optimistic locking_).
- Application is responsible then for making sure the update actually went through and didn't just run fine with 0 affected rows.
- This doesn't technically work under MVCC visibility rules, so many implementations of MVCC have an exception to visibility rules for this scenario: values written by other transactions are visible to the evaluation of `WHERE` clauses on `UPDATE` and `DELETE` queries.

#### Conflict resolution and replication
- Common approach is to let concurrent writes create several conflicting versions (siblings) and then rely on application code or special data structures to resolve later.
- This works if the conflicting updates are commutative (can be applied in any order)

### Write Skew and Phantoms
- These are other types of race conditions that can occur between two writes.

#### Characterizing write skew
- A generalization of the lost-update problem. It can occur if two transactions read the same objects then update some of those objects (but potentially different ones). 
- Only when updating the same object is it a dirty write / lost update.
- Atomic single-operations can't solve this since multiple objects are involved.
- Automatic detection of lost updates also cannot help. Automatically preventing write skew requires true serializable isolation.
- Can try to solve via database constraints, but depending on how complicated the logic is it may not be posssible.
- If serializable isolation isn't possible, next best option is to explicitly lock the rows that the transaction depends on.

#### More examples of write skew
- The common "meeting room booking system" problem.
- Claiming a username (though solvable with a uniqueness constraint).
- Two concurrent withdrawals on the same account that lead to an overdraw, even with balance checks.

#### Phantoms causing write skew
- They all follow a similar pattern:
  1. A `SELECT` query gets rows to check a requirement.
  2. Depending on the above result, code decides how to continue (i.e. continue or abort).
  3. If continue, makes a write to the database and commits the transaction. **The effect of this write changes the precondition of the decision in step 2.**
  - These don't necessarily have to occur in this order.
- The effect where one transaction changes the result of a search query in another transaction is called a _phantom_.
- SQL generated by ORMs is prone to write skew.
- Snapshot isolation avoids phantoms only in read-only queries, but not in read/write transactions.


#### Materializing conflicts
- Can artificially introduce a lock object into the database, like 15 minute slots for a particular room at a particular time in the meeting room booking case.
- Called _materializing conflicts_ because it takes a phantom and turns it into a concrete lock conflict.
- It's ugly though to let concurrency control leak into the application data model.
- It's hard to figure out and can be error prone.
- Materializing conflicts should be considered a last resort, and serializable isolation is preferable in most cases.

## Serializability
- It can be hard to tell by looking at the application code whether it is safe to run at a particular isolation level, especially in a large application.
- Isolation levels are hard to understand and inconsistently implemented.
- Testing for concurrency is hard.
- Serializable isolation is the strongest isolation level and prevents **all** possible race conditions.

### Actual Serial Execution
- Literally executing in serial order on a single thread.
- This is a feasible solution in some cases since RAM is cheap enough to keep the entire active dataset in memory (thus speeding up transactions).
- Also feasible for just OLTP transactions which are usually short and make few reads/writes, as opposed to OLAP queries which just need a consistent snapshot.
- Implemented in VoltDB/H-Store, Redis, and Datomic.
- Sometimes a single-threaded system can perform better than a system for concurrency due to not needing coordination overhead of locking.

#### Encapsulating transactions in stored procedures
- Transaction cannot encompass an entire flow of user activity if human input is needed mid-transaction.
- Single-threaded serial transaction processing systems don't allow interactive multistatement transactions (i.e. application makes query, waits for result, makes a decision, makes another query, etc.).
- Applications can either limit transactions to single statements, or submit transaction code to the database in a stored procedure.

#### Pros and cons of stored procedures
- Cons:
  - Languages are archaic, ugly, lack libraries, and vary by vendor.
  - Code is hard to manage and debug, control versions and deploy, test, monitor.
  - Much more performance sensitive than an application server and poorly written procedures can crash or slow down a database substantially.
  - Security risk in executing "untrusted" code in the same process as the database kernel.
- Pros (fixes):
  - Modern implementations of stored procedures now use existing general-purposes languages: VoltDB uses Java/Groovy, Datomic uses Java/Clojure, Redis uses Lua, MongoDB uses JavaScript.
  - A GraphQL service can just be a proxy that exposes the database. The small application logic (like validation) can be in stored procedures then.
  - Single-threaded transaction processing becomes feasible and can have good throughput.

#### Sharding
- Not a problem for single-threaded systems if transactions are limited to max one shard (in fact, great throughput then.)
- Any transactions that need access to multiple shards need coordination which is a lot more overhead (orders of magnitude slower).

### Two-Phase Locking (2PL)
- Several transactions can concurrently read the same object as long as no one is writing to it.
- As soon as anyone wants to write an object, exclusive access is required:
  - If A is reading from `x` and B wants to write to `x`, B must wait for A to commit/abort.
  - If A is writing to / has written to `x` and B wants to read from `x`, B must wait for A to commit/abort.
- Key difference between snapshot isolation and 2PL is that **writers can block readers, and readers can block writers**
- 2PL provides serializability and protects against all race conditions, including lost updates and write skew.

#### Implementation of 2PL
- Every object in the database has a lock, either in state _shared mode_ or _exclusive mode_ (aka _multi-reader single-writer_ lock);
  - If a tx wants to read `x`, it must acquire `x`'s lock in shared mode. Several transactions can simultaneously hold the lock in shared mode. If `x` is already exclusively locked, the tx must wait.
  - If a tx wants to write `x`, it must acquire `x`'s lock in exclusive mode and must wait for any previous transactions holding the lock in **either** shared or exclusive mode to release the lock.
  - A tx can upgrade its lock from shared to exclusive if it goes from reading to writing `x`. It "upgrades" in the same way as just obtaining the exclusive lock directly.
  - A tx **must** hold locks until it commits or aborts.
  - "2PL" comes from phase 1 of obtaining locks (growing), then phase 2 releasing locks. Once releasing locks has started, no new locks can be obtained for the tx.
- Deadlock can happen if two transactions are racing to obtain locks. The database automatically detects them and aborts one. The aborted transaction will need to be retried by the application.

#### Performance of 2PL
- Performance is significanly worse than under weak isolation.
  - Partially due to overhead of acquiring locks, but more so due to reduced concurrency.
- Any big analytical queries that read many records will take a long time to start (waiting for other writing transactions) and will prevent any other writes on those records once started. Could also be aborted in a deadlock.
- One slow transaction can grind the system to a halt.
- Frequent deadlocks -> more retries -> more queries/load, and potentially then more deadlocks.

#### Predicate locks
- A database with serializable isolation must also prevent phantoms. What's needed is a _predicate lock_ which is a lock on all objects matching a search condition.
  - If tx A wants to read objects matching a condition, it must acquire a shared-mode predicate lock on the condition. If tx B has an exclusive lock on any object matching the condition, A must wait for B.
  - If tx A wants to insert/update any object `x`, it must first check (and wait) if any existing predicate locks match on `x`
- **Predicate locks apply to objects that don't yet exist but could be added (phantoms)**.

#### Index-range locks
- Predicate locks do not perform well, so many databases implement _index-range locking_ (or _next-key locking_) which is simplified:
  - The predicate is **more general** so would cover more objects; done so that the predicate can be more easily expressed
- At the risk of potentially more transactions waiting for one another, index-range locks have much less overheads so can be faster.
- Can fall back to a shared lock on an entire table, but it's bad for performance (but safe).

### Serializable Snapshot Isolation (SSI)
- Provides full serializability with a small performance penalty compared to snapshot isolation.
- SSI and similar algorithms are used in single-node databases PostgreSQL, SQL Server's In-Memory OLTP/Hekaton, and HyPer; in distributed databases CockroachDB and FoundationDB, and in membedded storage engines BadgerDB.
- It's basically snapshot isolation with an algorithm to detect serialization conflicts and determine which transactions to abort.

#### Pessimistic versus optimistic concurrency control
- 2PL is _pessimistic_, assuming if something can go wrong then best to just wait until it's safe again.
- SSI is _optimistic_, letting potentially dangerous operations happen, then checking at the time of commit if anything bad did actually happen.
- Optimistic concurrency control performs bad if there is high contention due to many aborts happening.
- If there's spare operating capacity and contention is not too high, optimistic concurrency controls tend to perform better than pessimistic concurrency controls.
  - Can also reduce contention with commutative atomic operations (e.g. incrementing)

#### Decisions based on an outdated presise
- Generally, a transaction takes action on a _premise_ that was true at the beginning of the transaction, and if this premise or the underlying data has changed during the transaction, it could be invalid.

#### Detection of stale MVCC reads
- If an object `x` read in transaction B has an uncommitted change, wait to abort.
  - We only have to abort if B actually writes... at the time of reading during that transaction, we may not know yet.
  - Don't block just because B sees there's an uncommitted change to `x`, check during the committing part because that uncommitted change may have been aborted.

#### Detection of writes that affect prior reads
- Similar to the above stale MVCC case, except if transaction B reads `x` before a previous transaction A has updated `x`.
- When A and/or B write to `x`, they will notify each other by looking up what active transactions have read `x`. If A commits before B, it can still commit even though it has been notified of a write to `x` by B. B would abort upon trying to commit.

#### Performance of serializable snapshot isolation
- More granular tracking is more overhead (slower) but leads to fewer unnecessary aborts. Less granular tracking is less overhead (faster) but more unnecessary aborts.
- In some cases it's ok for a transaction to read data that was concurrently overwritten and it's unnecessary to abort. PostgreSQL tries to do this to reduce unnecessary aborts.
- Optimistic concurrency control has much more predictable and less variable latency.
- SSI can be multi-threaded -> faster. FoundationDB distributes conflict-detection across multiple machines, allowing high scalability.
- However, checking for conflicts introduces new performance overheads. The size of these overheads is still debated.
- Rate of aborts significantly affects overeal performance of SSI. Any transaction that reads/writes a lot is likely to come across conflicts and thus abort, so SSI requires read/write transactions to be fairly short.

## Distributed Transactions
- Algorithms for concurrency control translate to multi-node transactions easily, i.e. achieving **isolation**
- **Atomicity** is much harder for distributed transactions.
- On a single node, the key moment for whether a tx commits or not is when the disk finishes writing the commit record.
- Determining if a tx is committed or not is harder on a multinode tx: different nodes can disagree on concurrency conflicts, commit requests being lost over network (thus aborting after timeout), mid-commit crashes.
- **Once a transaction is committed on one node, it is permanent because it's now viewable to reads.**
- The _atomic commitment problem_ is the challenging of ensuring all nodes involved in a transaction either all commit or all abort.

### Two-Phase Commit (2PC)
- This algorithm achieves atomic transaction commit across multiple nodes.
- Used internally in some databases and available to applications as XA transactions or WS-AtomicTransaction.
- 2PC uses a _coordinator_ or _transaction manager_ which is a library in the application side (could also be some separate process/service).
- The algorithm:
  - Coordinator writes to the _participants_ (nodes needed in the tx), gets acks back
  - Coordinator sends a _prepare_ request to each node in **phase 1**, asking if each are ready to commit. Nodes respond yes; if any respond `no`, then the transaction will be aborted.
  - Coordinator sends the commit/abort in **phase 2**, gets acks back.

#### A system of promises
- A few more details:
  - An application begins a distributed transaction by requesting a globally unique transaction id (tid) from the coordinator.
  - Application begins single-node transactions on each participant. If anything goes wrong, coordinator or any participant can abort.
  - When single-transactions are ready, coordinator sends the prepare request with the TID.
  - When a participant replies `yes` to a prepare, it is promising to commit the transaction without error (including a crash, power failure, etc.) and **gives up the right to abort the transaction**, but does **not commit yet**.
  - When the coordinator gets all the prepare replies, its abort/commit decision is written to a transaction log on disk in case of crashes (called the _commit point_).
  - After the commit point, coordinator communicates to all participants. On failure, this request **must retry forever until it succeeds**.
- Two crucial **points of no return**: when a participant votes yes (surrendering right to abort), and when the coordinator decides abort/commit.

#### Coordinator failure
- If failure before prepare requests, participants can safely abort. But after prepare requests, it must wait to hear back from the coordinator **and can do nothing else** (in this state the tx is _in doubt_ or _uncertain_).
- Timeouts do not help here. Coordinator must recover, hence why written to a transaction log. If a coordinator cannot recover, an administrator must manually intervene.
- In theory, participants could communicate among themselves to determine how each participant voted, but it's not technically part of the 2PC protocol.

#### Three-phase commit
- _Three-phase commit (3PC)_ attempts to make an atomic commit nonblocking, thus not getting stuck if a node fails.
- 3PC assumes a network with bounded delay and bounded response times, else it cannot guarantee atomicity.
- Better to replace a single-node coordinator with a fault-tolerant consensus protocol (see Chapter 10).

### Distributed Transactions Across Different Systems
- Distributed transactions and 2PC provide important safety guarantees at the cost of operational problems, performance, and promising more than they can deliver.
  - Often not implemented by cloud services due to potential operational problems.
- Much of the performance cost in 2PC is due to the additional `fsync` operations and additional network round trip.
- Before dismissing distributed transactions, there are two types:
  - Database-internal distributed transactions: for dbs that use replication and sharding. Internal distributed transactions are supported by YugabyteDB, TiDB, FoundationDB, Spanner, VoltDB, Cassandra, and MySQL Cluster's NDB.
  - Heterogeneous distributed transactions, for dbs from more than one vendor / database type (e.g. message broker).
- Database-internal distributed transactions often work well, heterogeneous is more challenging.

#### Exactly-once message processing
- E.g. a message from a message queue is only acked if the database transaction was successfully committed.
- Same idea on atomicity: we want to commit the ack and database write together, or abort them all.
  - This ensures a message is effectively processed exactly once.
- Only possible if all systems affected by the transaction are able to use the same atomic commit protocol.

#### XA transactions
- _X/Open XA (eXtended Architecture)_ is a standard for implementing 2PC across heterogeneous technologies. Supported in many traditional databases like PostgreSQL, MySQL, Db2, SQL Server, and Oracle, and message brokers including ActiveMQ, HornetQ, MSMQ, and IBM MQ.
- It is a C API for interfacing with a transaction coordinator. Java EE implements this with the Java Transaction API (JTA) and supported by JDBC and JMS.
- An application must use a network driver / client library when communicating with participant databases / messaging services.
- The application driver will call the XA API to determine if an operation is part of a distributed transaction, then sends necessary information to the database.
- The driver also exposes callbacks for the coordinator for preparing, committing, or aborting.
- The transaction coordinator implements the XA API. Often a library in the same process as the application.
- Still run into the same issues if a coordinator dies.
  - The service with the coordinator must restart so it can commit/abort each transaction.
  - Only the coordinator can use the database driver's XA callbacks; the database cannot contact the coordinator directly (communication goes through the client library/driver).

#### Holding locks while in doubt
- Transactions acquire exclusive locks on rows they modify, which means no other transaction can modify those rows (or potentially even read those rows).
- In-doubt transactions can block large parts of an application if stuck for a while.

#### Recovering from coordinator failure
- Some transactions still end up _orphaned_, when a recovered coordinator cannot decide the outcome for whatever reason. It requires admin decisions and potentially a lot of manual effort.
- Many XA implementations have an emergency _heuristic decision_ which allows a participant to unilaterally decide to abort or commit an in-doubt transaction without a definitive decision from teh coordinator.
  - They're only intended for getting out of catastrophic situations since they will probably break atomicity.

#### Problems with XA transactions
- A single-node coordinator is a single point of failure for the entire system.
- A single-node coordinator is fully dependent on local disk.
- The coordinator could be highly available and replicated, but there's still the problem that there's no way for the coordinator and participants to communicate with each other directly (they must go through the database drivers in the application code.)
  - So therefore even if the coordinator were replicated, the application code then becomes the single point of failure.
- Since XA needs to be compatible with many data systems, it's a "lowest common denominator".
  - It cannot detect deadlocks across systems.
  - It does not work with SSI since it cannot identify conflicts across systems.

### Database-Internal Distributed Transactions
- Supported by CockroachDB, TiDB, Spanner, FoundationDB, YgabyteDB, and Kafka (and others).
- Many use 2PC and avoid the problems of XA since they don't suffer from lowest-common-denominator.
- Biggest problems in XA can be solved with:
  - Replicating the coordinator, with automatic failover to another coordinator.
  - Direct communication between coordinator and data shards (sans intermediary application code).
  - Replicating participating shards to reduce the risk of aborting a transaction due to a fault in one shard.
  - Coupling atomic commitment protocol with a distributed concurrency control that supports deadlock detection and consistent reads across shards.
- Consensus algorithms are used to replicate coordinator and shards.
- Snapshot isolation and serializable sapshot isolation are possible across shards (depends on system).

### Exactly-Once Message Processing Revisited
- Distributed transactions aren't necessary for exactly-once semantics. 
- Assuming every message has a unique ID (MID) and the database has a table of processed MIDs:
  - When beginning to process a message, check the database for the MID and don't process the message if present (ack and drop).
  - Else, start a transaction on the database, add the message id to the table, do whatever other writes, then commit.
  - After committing to the database, ack to the broker.
  - After acking is successful, we can delete the MID from the database (no worries anymore of retry).
- Can crash at many points and still work:
  - Crash before database transaction commit? Tx is aborted and message broker will retry.
  - Crash after commit but before ack? Message broker may try again but application will drop and ack.
  - Crash after ack but before MID table deletion? Just left with an old record that does no harm.
  - If a message retry before db tx is aborted, a uniqueness constraint on the table of MIDs should prevent double insertion/processing.

## Summary

| **Isolation level** | **Dirty reads** | **Read skew** | **Phantom reads** | **Lost updates** | **Write skew** |
| ---                 | ---             | ---           | ---               | ---              | ---            |
| Read uncommitted    | ❌ Possible      | ❌ Possible   | ❌ Possible       | ❌ Possible       | ❌ Possible    |
| Read committed      | ✅ Prevented     | ❌ Possible   | ❌ Possible       | ❌ Possible       | ❌ Possible    |
| Snapshot isolation  | ✅ Prevented     | ✅ Prevented  | ✅ Prevented      | ❓ Depends        | ❌ Possible    |
| Serializable        | ✅ Prevented     | ✅ Prevented  | ✅ Prevented      | ✅ Prevented      | ✅ Prevented   |


# Chapter 9: The Trouble with Distributed Systems
- So many ways things can go wrong in a distributed system.

## Faults and Partial Failures
- If there's a hardware problem, the consequence is usually a total sytem failure (e.g. kernel panic).
- Crashes are by design because it's preferable to trying to debug a fuzzy result.
- Faults occur much more frequently in distributed systems and cannot be ignored.
- A _partial failure_ is when some parts of the system are broken in an unpredictable way while others are working just fine.
- Partial failures are nondeterministic, unpredictable, and sometimes silent.
- If a system can handle partial failures, lots of things are possible (e.g. rolling upgrades).

## Unreliable Networks
- Our distributed systems are shared-nothing systems: many machines connected by a network. Replication across machines makes the system reliable.
  - Each machine has its own disk and memory, private to that machine.
  - Machines only communicate over the network (with other machines or storages).
- Over a network, except when an ack is received, a sender doesn't know if the recipient got the packet or processed it correctly.

### The Limitations of TCP
- TCP does detect packet corruption, ensure order, retrasmit lost packets, and handle congestion control.
- But if an ack was not received by sender, TCP cannot guarantee anything.
- TCP's deduplication and retransmission apply to only a single connection, and loses all state if an application reconnects.
- Though it cannot promise much, TCP does still handle so much of the necessary work for operating over a network, and handles many faults by itself.

### Network Faults in Practice
- They are surprisingly common, even in controlled environments.
- Even in a single datacenter, packet delays can be over a minute, so we have to assume messages might be delayed arbitrarily.
- A fault may occur in just one direction (A can send to B, but not in reverse).
- Weird things can happen if network faults are not defined and tested.
- Note that handling network faults doesn't necessarily mean tolerating them, but rather knowing how software will react to network problems.

### Fault Detection
- Need to know if a node is faulty for load balancing, replication, etc.
- Sometimes we know explicitly a node is dead like if the process fails on the machine but the machine is still connected, it wouldn't be listening on the port, or even the machine can send a message out to the other nodes preemptively (e.g. HBase).
- Sometimes can look at the network switches if you control the network.
- A router may reply with an ICMP Destination Unreachable packet (though routers have same limitations as other network participants).
- In general though, you assume you will get no reponse and other participants will have to declare the node dead.
  - Setting this configuration is finding a balance between too many false positives and waiting too long.

### Timeouts and Unbounded Delays
- Prematurely delaring a node dead not only incurs a performance impact (transferring responsibilities, spinning up a new node all affect the other nodes) but can also result in an action being performed twice or causing consistency problems.
- Asychronous networks have _unbounded delays_: trying to deliver packets as fast as possible but no upper limit on time for a packet to arrive.
  - Also most server implementations cannot guarantee requests will be handled within a maximum time.
- A single transient spike in round-trip times can result in false-positive failure detection.

#### Network congestion and queueing
- Network switches have queues which can slow down and also drop packets if the queue fills up.
- Destination machines have queues as well to wait until the CPU can process the packet.
- Virtual environments have more variable since multiple virtual machines (VMs) take turns on the CPU.
- Sending TCP socket can also hold packets while exponentially backing off.
- Applications don't see the underlying TCP retries, so a lost packet might get through but much slower.

#### Variability of network delays
- In multitenant environments (datacenters, the cloud, the internet) the sharing of resources means a noisy neighbor can saturate a network and slow you down.
- Often timeouts are chosen experimentally after some measuring.
- A system can also continually measure reponse times and their variability (_jitter_) and automatically adjust timeouts. Done in Phi Accrual failure detector used in Akka and Cassandra.

### Synchronous Versus Aysnchronous Networks
- A synchronous network establishes a _circuit_, a fixed, guaranteed amount of bandwidth between two callers for a duration. They have a bounded delay since there's no queueing and end-to-end latency is fixed.

#### Can we not simply make network delays predictable?
- Packet switching is optimized for bursty traffic, i.e. most requests, and for when the amount of data is variable. E.g. guessing too low of a bandwidth for sending a large file would take forever.
- Packet switching better utilizes hardware: cheaper, and data moves faster overall.
- Circuits are good only for audio or video, which transfers a fairly constant amount of data for a set duration.

#### Combining circuit switching and packet switching
- Hybrid models exist, not really used in practice.

## Unreliable Clocks
- Clocks measure duration and points in time.
- Every machine has its own clock.

### Monotonic Versus Time-of-Day Clocks
- Both measure time but serve different purposes.

#### Time-of-day clocks
- Current date and time according to a calendar. Aka _wall-clock time_.
- Synchronized with the _Network Time Protocol (NTP)_, a group of servers that get their time from an accurate source like a GPS receiver.
- Because of synchronizing, time-of-day clocks can, in theory, jump back in time if the local clock is found to be too far ahead of the NTP server.

#### Monotonic clocks
- Better for measuring duration, since it's always guaranteed to move forward.
- Monotonic clock values between two machines mean nothing. Separate CPUs in the same machine may not be synchronized and have their own monotonic clocks, so guarantee of monotonicity should be taken with a grain of salt
- NTP can adjust the rate of the monotonic clock up to 0.05%, called _slewing_, if the computer's clock is moving too fast or slow.

### Clock Synchronization and Accuracy
- Drift can be substantial, but several milliseconds or more.
- Being forcibly reset from an NTP server means time suddenly jumps backwards or forwards to the applications.
- Accidental disconnection (e.g. firewall) from NTP servers means drift can become large.
- NTP synchronization is only as good as the network delay.
- NTP servers can be wrong (clients can mitigate by querying several servers).
- Leap seconds.
- In VMs, the hardware clock is virtualized, and applications see the clock suddenly jump forward after a VM is paused.
- Phones and other devices can have users manually set clocks, so they can't be trusted.
- High accuracy clock synchronization is possible if resources are sufficient, down to 100 microseconds.

### Relying on Synchronized Clocks
- Like networks, we can assume clocks usually behave but need to handle faults.
- Can be easily unnoticed since it takes time to drift where it's noticeable.

#### Timestamps for ordering events
- Timestamps from local machines (including nodes in a distributed database) should not be relied upon for ordering writes/events. Using last-write-wins here can result in node inconsistencies.
- Cassandra and ScyllaDB use client clock's timestamp + LWW policy. Problematic:
  - A node with a slow clock is unable to overwrite values previously written by a node with a faster clock.
  - Unable to distinguish between quick sequential writes and actual concurrent writes.
  - Two writes can be recorded on two nodes with the exact same timestamp.
- Logical clocks (as opposed to time-of-day and monotonic _physical_ clocks) are safer for ordering events, as they only order events relatively.

#### Clock readings with a confidence interval
- Precision of a clock does not mean it has the same accuracy (it probably doesn't).
- Makes more sense to think of a point of time as a range of times within a confidence interval.
- E.g. 95% confident the time is between `a` and `b`
- Can be calculated based on expected drift since the last sync + NTP server's uncertainty + network round trip.
- Often confidence ranges aren't exposed. Google Spanner's TrueTime API and Amazon's ClockBound report confidence interval. They return two values, and earliest and a latest.

#### Synchronized clocks for global snapshots
- Snapshot isolation across a distributed/sharded system needs some point in time.
- Spanner uses a confidence interval: if two events each have a timestamp interval, they are only definitely sequential if there's no overlap in the intervals.
  - Also waits for the length of the confidence interaval before committing a read/write transaction, ensuring no overlapping events are still processing.
  - All this means clocks should be a synchronized as possible.
- YugabyteDB can leverage ClockBound when running on AWS.

### Process Pauses
- Creates problems when code relies on something to **execute** within a certain time. 
- E.g. if a statement should execute if a duration is under 10 seconds, it could enter into that if block (was under 10 seconds), process pause, then execute the statement (now after 10 seconds).
- Many reasons a process could pause for a long time: CPU core contention, garbage colection, VM suspension, closing the lid on a laptop, waiting on I/O, memory page swapping, `SIGSTOP`.
- Similar to writing multithreaded code, but those tools (mutexes, semaphores, atomic counters, etc.) don't work on distributed systems because there's no shared memory.
- A node in a distributed system must assume it can be stopped at any time for any length of time.

#### Providing response time guarantees
- _Real-time_ systems must respond quickly and predictably to inputs, like controls of vehicles, etc.
- Real-time systems must respond by a certain deadline.
- A real-time system needs a real-time operaitng system (RTOS), and limits languages and libraries available.
- Simply not appropriate or economical for most systems.

#### Limiting the impact of garbage collection
- GC pauses can be avoided by using a language without a GC.
- Languages with GC can minimize its impact by using pools to store and reuse objects.
- Can also treat GC like planned outages and notify other nodes.
- Could also just use the GC for short-lived objects, and to just restart processes periodically before they accumulate too many long-lived objects.

## Knowledge, Truth, and Lies
- Algorithms are all we can rely on in distributed systems to prove certain behavior is happening.

### The Majority Rules
- A node cannot trust its own judgement of a situation (e.g. process paused, other nodes declare it dead).
- Many distributed algorithms rely on a quorum for decisions, like declaring another node dead.
- Often a quorum is just the absolute majority (more than half the nodes).

### Distributed Locks and Leases
- Used when a system requires there to be only one of some thing, like a database shard leader, lock on a record being updated, which node should process an input file, etc.
- It's possible that a process pause can result in two nodes believing they hold the lease.
- It's possible too that one node gets the lease and writes to something, but the write takes so long in the network that another node had gotten the lease and written before that first write actually arrives.

#### Fencing off zombies and delayed requests
- A _zombie_ is a former leaseholder that still thinks its the leaseholder.
- Zombies cannot be fully avoided, so we ensure damage control via _fencing off_ the zombie.
  - Can be done via _shoot the other node in the head (STONITH)_, where the zombie is disconnected or shut down, but doesn't work if the issue is large network delays (could result in all nodes shutting each other down).
  - Better to use a _fencing token_, a monotonically increasing number on each lock granted. This requires the storage engine to reject any writes with expired/old tokens. 
  - In ZooKeeper this can be the transaction ID or node version. In etcd, the revision number. FencedLock API in Hazelcast has an explicit fencing token.
  - The receiving storage engine can also only accept writes from node `a` if no other node has written to the object since `a` last read. AWS S3 calls it _conditional writes_, Azure Blob Storage calls it _conditional headers_, and GCS calls it _request preconditions_.

#### Fencing off multiple replicas
- A lock service is overkill if only writing to one storage service that supports conditional writes (lease assignment can be implemented directly on that storage service.)
- Fencing token is useful too for multiple services/replicas to ensure a zombie is fenced off on all of them.
  - Consistency, with the help of read repair or anti-entropy, can be ensured by writing to a quorum of nodes with a fencing token.

### Byzantine Faults
- A node could lie and send a fake fencing token. This makes the situation much harder.

#### Uses of Byzantine fault tolerance
- A _Byzantine fault-tolerant system_ operates correctly even if some nodes are malfunctioning, or if malicious attackers are interfering.
- Really only relevant in areas with high radiation (e.g. space), or systems where participants may try to cheat/defraud others (e.g. blockchain), or peer-to-peer networks.
- Protocols for making systems Byzantine fault-tolerant are expensive, so usually we can assume safety/security through general datacenter practices.
- Not the same as validating/santizing inputs from the internet, since the server we control has ultimate authority.
- A bug in the software cannot be saved/prevented/isolated with a Byzantine fault-tolerant algorithm.
- The algorithms cannot protect from security compromises or attacks either, since if an attacker can compromise one node, they can probably compromise all nodes.

#### Weak forms of lying
- Could still be invalid messages due to bugs, hardware issues, or misconfiguration resulting in "weak lying", and it's worth trying to protect against them.

### System Model and Reality
- A _system model_ is an abstraction to describe an algorithm's assumptions on the system.
- System models for timing assumptions:
  - _Synchronous model_ is when we can assume bounded network delay, bounded process pauses, and bounded clock error. Almost never realistic.
  - _Partially synchronous model_ behaves ilke a synchronous msystem most of the time, but not always. Realistic for many systems.
  - _Asynchronous model_ no timing assumptions can be made, and there's no clock even.
- System models for node failures:
  - _Crash-stop faults_ or _fail-stop_ an algorithm can assume a node fails only crashing, and it's then gone forever.
  - _Crash-recovery faults_ assumes a node can crash any time, and maybe will start responding again. Thus assuming nodes have some stable storage preserved across crashes.
  - _Degraded performance and partial functionality_ builds on crash-recovery with including cases of simply slowing down so no real work can get done (health checks may work fine). These cases are also caled _limping node_, _gray failure_, or _fail-slow_. Related is when a process stops doing everything it's supposed while still doing some things it's supposed to.
  - _Byzantine (arbitrary) faults_ where a node can do anything, including try to deceive/trick other nodes.
- Usually a system is **partially synchronous with crash-recovery faults**.

#### Defining the correctness of an algorithm
- Describe correctness in properties we want:
  - Uniqueness: no two requests for a fencing token return the same value.
  - Monotonic: A token requested **and** completed before another will be less than the later one.
  - Availability: A node that requests a fencing token and doesn't crash eventually receives a response.

#### Distinguishing between safety and liveness
- A _safety_ property is that nothing bad happens. If violated, we can find the point in time it was broken. A violation cannot be undone. Safety properties should **always** hold.
- A _liveness_ property is that something good eventually happens. It may not hold at a certain point in time, but we hope it may be satisfied in the future.
- Uniqueness and monotonic sequences are safety properties, while availability is a liveness property.

#### Mapping system models to the real world
- We can reason about an algorithm by assuming a system model is partial synchronous with crash-recovery faults, but in reality some promises may not hold, like never having data corrupted upon a crash, or never misconfiguring, or no bugs.
- We can reason on more problems happening, but the reasoning becomes more complex.
- Sometimes just need to let a human operator clean up the mess if something we thought was impossible happens.

### Formal Methods and Randomized Testing
- Best to combine formal, theoretical analysis with empirical testing to verify implementations.

#### Model checking and specification languages
- An algorithm specification is written in a purpose-built language which focus on behavior rather than code implementation details.
- Model checkers then verify invariants hold across all of an algorithm's states by systematically trying all the things that could happen.
- They can't cover all possible states (since there are infinite), but they encourage reducing an algorithm's model to an approximation that can be fully verified, and can find nonobvious bugs.

#### Fault injection
- _Fault injection_ verifies an implementation by injecting faults into a running system's environment, like network failures, machine crashes, disk corruption, and paused processes.
- Often referred to as _chaos engineering_ when done in production.
- To do this: deploy system with fault injection coordinators and scripts. Coordinators decide what faults to execute and when to execute, whiel local/remote scripts iject faults into individual nodes/processes.
- Easier to adopt a fault injection framework like Jepsen to simplify the process.

#### Deterministic simulation testing (DST)
- A simulation that runs a large number of randomized executions.
- Network communication, I/O, and clock timing are replaced with mocks controlled by the simulator to incite certain timings and failure scenarios.
- This is great too because failed tests are easily reproducable.
- One of three strageties is adoped to make code deterministic:
  - Application-level: system that is built from the ground up to make it easy to execute code deterministically.
  - Runtime-level: and introduce determinism by forcing all asynchronous code to run sequentially (on a single thread).
  - Machine-level: Makes a machine respond to all normally nondeterministic calls with deterministic responses.
- Benefits: can run faster than wall-clock time by simulating netowkr latency/timeouts without actually having to wait that long.
- There can still be nondeterministic elements due to programming language implementations (like iterating over a hash collection). Resource limits (e.g. memory) are also nondeterministic.

# Chapter 10: Consistency and Consensus
- Replication is one of the best tools for fault tolerance, but can lead to inconsistencies. At a high level, a replicated system can achieve:
  - Eventual consistency: the application developer must expect inconsistencies. Better performance and availability.
  - Strong consistency: at a performance and availability cost, the application developer can expect consistency.

## Linearizability
- A replicated (multi-node) database that behaves like a consistent single-node database would be considered to have achieved _linearizability_.
- A linearizable system makes it look like all operations are atomic.
- As soon as one client successfully completes a write, all reading clients must be able to see the value just written.
- Linearizability can also be seen as a _recency guarantee_.

### What Makes a System Linearizable
- Think of it as operations being over the course of an interval, when the operation starts and when it ends:
- If a read operation by some client on `x` finishes before a write operation by another client on `x` starts, it should read the old value. (No overlap)
- If a read operation by some client on `x` starts after a write operation by another client on `x` finishes, it should read the new value. (No overlap)
- If a read operation by some client on `x` starts during the write operation by another client on `x`, it can read either the old value or new value, regardless of when the read operation ends (it may end before or after the writing client finishes). The read and write operations are concurrent.
  - Furthermore, we expect `x` at some point in time to atomically flip to the new value, thus all reads by any clients must get the new value after the flip.
- Weaker consistency models for linearizability are read-after-write consistency, monotonic reads, and consistent prefix reads.

#### Linearizability Versus Serializability
- Serializability is an isolation level of transaction, regarding transactions that read and write multiple rows. Guarantees that transactions behave as if they executed in some serial order. Stale reads are allowed by serializability alone.
- Linearizability is a guarantee on reads and writes of an individual object/record. Has nothing to do with write skew or phantoms. It's a recency guarantee: if one operation finishes before another starts, the later operation must observe the state at least as new as the earlier operation.
- _Strict serializability_ or _strong one-copy serializability (strong-1SR)_ is the combination of both serializability and linearizability.
- Spanner and FoundationDB offer strict serializability. CockroachDB provides serializability and some recency guarantees shy of linearlizability.
- Consistency level (up to linearizability) and isolation level (up to serializability) can be chosen largely independently of one another.

### Relying on Linearizability

#### Locking and leader election
- Any system that uses single-leader replication needs one and only one leader, using a lease.
- Coordination services like ZooKeeper and etcd are usually used. Libraries like Apache Curator can provide correct implementation of leases and leader election on top of ZooKeeper.
- Distributed locking can also be used for distributed databases, locking a disk page.

#### Constraints and uniqueness guarantees
- Linearizability is required for uniqueness constraints.
- Similarity for other data constraints like requiring a balance never goes negative.

#### Cross-channel timing dependencies
- Linearizable can be important if a piece of data is needed in the storage system so another service can use it. A race condition can occur if the other service needs that data but it's not there yet.
- E.g. a notification happens on a phone for a post that's missing when queried on a lagging replica.

### Implementing Linearizable Systems
- A single-leader replication system is potentially linearizable if reads and writes go through the leader. With asynchronous replication, failover can result in data loss though, violating durability and linearizability.
- Consensus algorithms don't guarantee all operations are linearizable, e.g. if it allows reads on a node without checking that it is still the leader.
- Multi-leader replication is not linearizable since they process concurrent writes on multiple nodes. They require conflict resolution.
- Leaderless replication (quorums) is probably not linearizable, due to race conditions that can arise with network delays.
  - Client A updates `x=0` to `x=1` to replicas 1, 2, and 3. Ack returned quickly on 1, but network delays the updates to 2 and 3.
  - Client B reads `x` from replicas 1 and 3. Seeing `0` and `1`, B chooses `1`.
  - Client C reads `x` from replicas 2 and 3. It sees `0` for both. If Client C occurred after B, we break linearizability.
  - Client A's updates finally get to 2 and 3.
  - Synchronous read-repair + writer fetching the latest timestamp of the prior write via reading a quorum of nodes can make this linearizable.
    - Riak doesn't perform synchronous read repair (due to performance penalty).
    - Cassandra does wait for read repair to complete, but loses linearizability because it uses time-of-day clocks.
  - Safe to assume leaderless systems with Dynamo-style replication do not provide linearizability even with quorum reads and writes.

### The Cost of Linearizability
- If two or more regions, and there is a network partition between regions but local clients can still access their local region:
  - For single-leader systems, since the leader can only be in one region, the other region's clients cannot contact the leader.
  - For multi-leader replication, each region can continue to operate normally but will miss writes to the other region's leader.

#### The CAP theorem
- Every linearizable database will have this problem, regardless of multi/single-leader or multi/single-region replication.
- If an application requires linearizability, some nodes may become unavailable since they cannot connect to the rest of the nodes (_consistent under network partitions_).
- If an application doesn't require linearizability, each replica can continue to process requests and remain available, but the behavior isn't linearizable (_available under network partitions_).
- While CAP theorem is useful, it's formal definition only is considering just linearizability under just network partitions. It doesn't consider delays, dead nodes, or other trade-offs.

#### The unhelpful CAP theorem
- Best way to put CAP theorem is **either consistent or available when partitioned**.
- Also, "Consistency" is linearizability (doesn't say anything about other weaker consistency models), and "availability" is a hvery high level of availability.

#### Linearizability and network delays
- Not even RAM on a modern multi-core CPU is linearizable (due to CPU core caches).
- The real reason to drop linearizability is for performance, not fault tolerance / availability.
- It seems there's no way to provide linearizability efficiently and without high latency. Response time of read and write requests is at least proportional to the uncertainty of delays in a network.

## ID Generators and Logical Clocks
- ID generators must be linearizable, but usually don't have to guarantee certain ordering on concurrent operations (just must be unique).
- In-memory single-node ID generators are easy, but have the same problems: not fault tolerant, slow (lacks locality), potential bottleneck of high throughput.
- Some possible solutions:
  - Each shard could generate its own IDs: some bits can be reserved for the shard number. No ordering guarantees.
  - Similar, preallocate blocks of IDs (e.g. 1-1000) which can be handed out to nodes. Also no ordering guarantees.
  - Random UUID. Even less ordering guarantees.
  - Wall-clock timestamp + uniqueness salt (like shard id or random value). Done in version 7 UUIDs, Snowflake, ULIDs, MongoDB ObjectIDs.
- All of these don't fully guarantee order.

### Logical Clocks
- Monotonic and time-of-day clocks are physical clocks, but _logical clocks_ just count events that have occurred and therefore are used just for ordering.
- Ordering of logical clock timestamps must be consistent with causality: if event A happens before B, A's timestamp must be less than B's timestamp.

#### Lamport timestamps
- They provide total ordering but do not provide linearizability: they don't ensure a value is up-to-date.
- A Lamport timestamp is a pair of (counter, nodeID), where the counter is the number of operations it has processed. Nodes can have the same counter value, but the nodeID ensures timestamps are unique.
- A node generates a timestamp, increments its counter value and uses that new value, then sends its value to the other nodes.
- When a node receives a timestamp with a greater counter value from another node, the node updates its own local counter value to match that timestamp.
- To order, compare counter value in the timestamps. If timestamps have the same counter value, compare on something arbitrary, but compare consistently (e.g. lexicographical string comparison or node id).

#### Hybrid logical clocks
- Actual physical time has to be stored separately.
- Potential limitation is if two nodes never communicate, they never read each other's counters, and can have wildly different counter values for events that occurred around the same time.
- A _hybrid logical clock_ counts seconds/microseconds like a physical clock, but like a Lamport clock, a node will update its own local clock if it sees another's timestamp is ahead.
- Since hybrid logical clocks are monotonic, and physical clocks can job backwards (NTP adjustments), a hybrid logical clock may be ahead of the underlying physical clock. But it's pretty close.
- Used by CockroachDB.

#### Lamport/hybrid logical clocks versus vector clocks
- Lamport clocks don't tell us if two records were created concurrently.
- A vector clock can tell us, but they take up much more space.

### Linearizable ID Generators
- If looking up data in two database that have some sort of causal relationship (e.g. result from database A impacts how an application uses data from database B), there can be problems when timestamps/lamport/vector clocks don't line up.
- Can be resolved with careful application code, or a linearizable ID generator.

#### Implementing a linearizable ID generator
- Easiest way is to actually use a single, dedicated node that only atomically increments a counter, persists it, and returns its value. It should be replicated too for fault tolerance.
- It can write a batch of IDs to disk and replicate ahead of time: if the node fails, the new counter will start higher and not contiguous, but at least will avoid duplicate or out-of-order IDs. 
- Still cannot shard or geographically distribute a single-node ID generator.
- Spanner uses timestamp intervals, but clocks need to be tightly synchronized.

#### Enforcing constraints using logical clocks
- Logical clocks and linearizable ID generators are still not good enough to implement leases/locks in a fault tolerant way.

## Consensus
- _Consensus_ just means getting multiple nodes to agree on a single value.
- Best known consensus algorithms are Viewstamped Replication, Paxos, Raft, and Zab. They all work in a non-Byzantine system model.
- There are some additional algorithms for blockchains that can achieve consensus even with some Byzantine nodes (usually fewer than 1/3).

### The Many Faces of Consensus
- Append-only log requires consensus, formalized as _total order broadcast_, used for replication, leader-based replication, and event sourcing.
- Atomic increment (aka _fetch-and-add_) is equivalent to consensus.
- _Atomic commitment_ that requires all database participants to agree on a transaction.

#### Single-value consensus
- _Single-value consensus_ can be used to implement locks, leases, and uniqueness constraints.
- One or more nodes propose values, and the consensus algorithm decides on one of those values.
- The consensus algorithm must have the properties:
  - Uniform agreement: all nodes.
  - Integrity: no going back / rewriting.
  - Validity: the decided value was proposed by someone (i.e. not generated by the algorithm, or trivial values like always `null`).
  - Termination: Every node that does not crash eventually decides a value.
- Fault tolerance is achieved through termination. There's a limit to the number of simultaneous failures. A majority of nodes have to be online.
- Most consensus algorithms ensure the safety properties (agreement, integrity, validity) are always met even if the system is offline due to too many nodes being down.

#### Compare-and-set (CAS) consensus
- If the system has a fault-tolerant, linearizable CAS operation, consensus is easy.
- Inverse too: if there's a solution for consensus, CAS can be implemented on that.
- CAS and consensus are equivalent.
- Both are straight-forward on a single node, but hard to make fault-tolerant.

#### Shared logs as consensus
- A shared log supports two operations: read, append
- A shared log satisfies:
  - Eventual append: if a node requests a value to be appended and the node doesn't crash, then that node must eventually read that value from the log.
  - Reliable delivery: no log entries are lost.
  - Append-only: aka entries and order are immutable.
  - Agreement: If two nodes read entry `x`, then prior to `x` they must have read exactly the same sequence of entries in the same order.
  - Validity: any value in the log was requested by some node.
- The agreed ordering of values means consensus.
- Conversely, to get a shared log from consensus:
  - There exists a slot in the log for every future entry, and the consensus algorithm is run for every slot.
- Consensus is equivalent to total order broadcast and shared logs.

#### Fetch-and-add as consensus
- _fetch-and-add_ operation atomically increments a counter and returns the old counter value.
- Easy if CAS is alredy implemented: just add one if the value is `n`. Can lack efficiency if many failures.
- A problem if a node wins a number but crashes before sending the value to other nodes. Other nodes don't know who won that number.
- Only works if there are **two nodes**, and each node sends its proposed value to the other before performing the fetch-and-add operation.

#### Atomic commitment as consensus
- Consensus generally can decide any value that was proposed, but attomic commitment must abort if any participant votes to abort.
- Atomic commitment has the following properties:
  - Uniform agreement: cannot have one node commit and another abort.
  - Integrity: cannot change mind once a node decides to commit/abort.
  - Validity: If a node actually commits, all nodes must have previously voted to commit.
  - Nontriviality: All nodes must commit if all nodes vote to commit and there are no communication timeouts/issues.
  - Termination: every node that hasn't/doesn't crash either commits or aborts eventually.
- Easy to see that atomic commitment is consensus, but need further changes to basic consensus to achieve atomic commitment.
- To do atomic commit with consensus: if a node wants to commit, and has only received commits from itself and others, it can vote commit. If a node receives a vote to abort though, it will instead propose abort (as will all the other nodes).

### Consensus in Practice
- Most consensus systems provide shared logs: Raft, Viewstamped Replication, Zab. Paxos is single-value consensus but most use Multi-Paxos, which is a shared log.

#### Using shared logs
- Good for database replication and event sourcing (and streaming).
- Shared log can implement serializable transactions
- Shared log can be easily adapted for:
  - single-value consensus: value that appears first in the log.
  - multiple single-value consensus: include some index with the value and again the first value to have that index (e.g. seat number for a movie theater)
  - atomic fetch-and-add: incrementing number is the value in the log entry, and current counter value is the sum of all log entries so far.

#### From single-leader replication to consensus
- Consensus allows a database to choose a new leader in single-leader replication automatically.
- Consensus algorithms promise that during some term/epoch, the leader is unique.
- If a leader is believed to be dead, a node starts a vote for a new epoch with a number higher than the current. Winning a majority of yes votes, it becomes leader.
- Others will vote yes only if it is not aware of another leader with a higher epoch.
- An old leader that receives a vote message with a higher epoch number will relinquish control and vote for that node with the higher epoch number.
- General idea is: a quorum of nodes to elect a leader, and another quorum for every entry the leader wants to append.

#### Subtleties of consensus
- Different algorithms differently handle old leaders coming back online.
- Some systems offer weaker leader election in order to recover more quickly, e.g. unclean leader election in Kafka.
- Databases that use consensus for replication need quorums for both linearizable reads and writes.
- Most consensus algorithms assume a fixed set of nodes and changes need to be manually configured.

#### Pros and cons of consensus
- It's the only way to make single-leader replication correct and safe.
- Not used everywhere because benefits come at a cost: strict majority to operate, slower throughput with more nodes.
- Highly variable network delays can look like partitions and trigger many elections, though there are some solutions.

### Coordination Services
- _Coordination services_ coordinate nodes in a distributed system, holding small amounts of data that fit entirely in memory (still written to disk for durability), and are not designed for high writes or general-purposes data storage.
- They usually have consensus algorithms: Kubernetes relies on etcd, Spark and Flink rely on ZooKeeper.
- They enable some features that are particularly useful in distributed systems:
  - Locks and leases.
  - Support for fencing, they can generate fencing tokens.
  - Failure detection: releasing locks and leases after timeouts (lack of heartbeats).
  - Change notifications: allowing nodes to learn when a new node joins the cluster, or a node has failed. They allow nodes to not need to frequently poll.
- Failure detection and change notifications don't require consensus.
- Coordination services often hold configuration parameters.
- Configuration management in general doesn't need consensus, but it's convenient to just use a coordination service anyways.

#### Allocating work to nodes
- Often want single leaders in processes or services.
- Good too for when shards need to be reassigned when nodes join or leave the cluster.
- The consensus algorithm also can run over a subset of the nodes, e.g. 3-5, even in a system with hundreds of nodes.
- Coordination services are not intended for storing data that may change quickly (thousands of times per second). Apache BookKeeper can replicate fast-changing internal state of a service, if needed.

#### Service discovery
- Coordination services are also good for service discovery, i.e. whic IP address to connect to.
- Consensus for service discovery is often overkill, since it usually doesn't require linearizability. Availability and speed are more important.
- ZooKeeper has _observers_ which are replicas that do not participate in voting. Reading from observers increases availability and throughput at the cost of linearizability.

# Chapter 11: Batch Processing
- A batch process is an _offline system_, as opposed to things that handle queries and requests which are _online systems_.
- A batch process takes read-only input data and produces output data (derived data), generated from scratch every time.
- Treating data as immutable and avoiding side effects, batch processing achieves good performance and:
  - If a bug is introduced, it can be fixed and simply re-run the job. The wrong output the first time is removed or versioned lower.
  - Without the worry of irreversible damage, feature development can move faster.
  - Same input data can be used for multiple jobs.
  - Efficient use of computing resources.
- Downside is inefficiency of rerunning it all due to any small change in data.
- Performance is usually measured by throughput.
- Originally MapReduce, but now shifting towards usability. 
- Job and workflow orchestration has moved to generalized solutions like Airflow, Dagster, and Prefect.
- Storage layers used to be distributed filesystems (DFSs) but have moved towards object storage systems like S3, GCS.
- Scalable cloud data warehouses like BigQuery and Snowflake blur the line between data warehouses and batch processing.

## Batch Processing with Unix Tools
- Log parsing is critical to operations and was a driving force behind MapReduce and "big data" movement.

### Simple Log Analysis
- Tools can be chained together in creative ways.
- Output of one tool becomes the input of the next tool.

### Chain of Commands Versus Custom Program
- Chain of commands can be written as a script, but how it will work under the hood will likely change.

### Sorting Versus In-Memory Aggregation
- Unix pipelines often rely on sorting prior to aggregating.
- A difference between chain of commands and a program is that a program idiomatically keeps things (intermidiary states) in memory, whereas a chain of commands will write out to disk/segment files efficiently.
- The `sort` utility in GNU automatically handles larger-than-memroy datasets by spilling to disk and automatically parallelizing sorting across multiple CPU cores. The bottleneck is the rate that an input can be read from disk.
- Unfortunately, Unix tools can only run on a single machine and we want to do this in a distributed way.

## Batch Processing in Distributed Systems
- To run the unix tool chain, there needs to be: storage devices, a scheduler (operating system), the unix programs with standard inputs and outputs (jobs).
- These can all exist in a distributed setting.

### Distributed Filesystems
- Data on the drives themselves are written as blocks.
- In distributed file systems, blocks are much larger than 4kb (anywhere from 4mb to 128mb) so that there are fewer blocks to search through and less metadata for massive datasets.
- Local storage don't write partial blocks, but DFS don't have this requirement (since it's written on top of local operating system filesystems, which can break it up).
- A DFS has _data nodes_ which connect to the disks and expose an API for remote reading and writing.
- Data nodes have in-memory page caches too.
- DFS's need a way to track file locations spread across machines, permissions, etc. so they run a service that maintains metadata for the cluster.
- Some DFS's implement POSIX-compliatn filesystems, or NFS-compatible implementations.
- Many DFS's are built on commodity hardware which is less expensive but has higher failure rate. File blocks are replicated on multiple machines, allowing resiliance, availability, and evening of workloads.

### Object Stores
- S3, GCS, Azure Blob Storage, and OpenStack Swift are popular alternatives to a distributed filesystem.
- Objects have a URL that is the host (bucket) + key. URLs must be globally unique, and buckets must be globally unique.
- Objects are read with a `get` call and written with a `put` call. A put call fully rewrites an object.
- No file handles like `fopen` nor `fseek`, only Azure Blob Storage and S3 Express One have `append`.
- Objects aren't actually stored in directories, but prefixing allows something similar to directory listing.
  - Empty directories are not possible in object storage.
  - Searching on prefixes looks like searching recursively and returns all objects at that level and below.
- Object doesn't support DFS or filesystem features like hard links, symbolic links, file locking, and atomic renames
- Renames are nonatomic: they copy the object to the new key then delete the old object. 
- Renaming a directory requires renaming every object in it.
- Object storage is optimized for large objects (MBs to GBs) and less frequent, larger reads.
- DFS's (and Hadoop file system) allow computing tasks to be run on the machine that itself stores a copy of a particular file, so the file doesn't have to travel over a network.
  - Object stores keep storage and computation separate, so they'll use more bandwidth, which is often acceptable in modern datacenter networks.
  - Keeping objects and computing separate allow for better independent scaling.

### Distributed Job Orchestration
- On a single machine, the kernel is responsible for actually running unix tools, transferring output to another's input, memory allocation, etc.
- Batch processing frameworks send a request to an orchestrator's scheduler to run a job, with metadata:
  - number of tasks to execute
  - Amount of memory/CPU/disk needed
  - a job identifier
  - access credentials
  - parameters (input and output data)
  - required hardware details
  - location of executable code
- Orchestrators combine request info with cluster metadata to execute the job with the following components:
  - Task executor: a daemon runs on each node in the cluster, responsible for running jobs, sending heartbeats, and tracking status and resources. An executor retrieves the job's code upon request and starts it, then monitors it.
  - Resource manager: global view: stores info on each node, including available hardware, task statuses, network locations, node status, etc. Can use a consensus algorithm to run this on multiple nodes and keep it available.
  - Scheduler: A centralized subsystem handling start/stop/check requests regarding a job. A scheduler uses the request info and resource manager to determine which tasks to run on which nodes.

#### Resource allocation
- Difficult for schedulers to optimally allocate cluster's limited resources among jobs with competing needs to balance fairness and efficiency.
- Hard to schedule jobs at a certain point in time when we don't know what's coming down the pipeline.
- If a job needs 100 cores in a 150 core system, do we hold all incoming jobs until 100 are available, run partial, or allow newer requests to go if they request fewer cores?
- The problem is NP-hard: way too slow to calculate an optimial solution.
- Schedulers use heuristics to make nonoptimal but reasonable decisions.

#### Scheduling workflows
- Each job may have inputs that were outputs of other jobs, creating a _workflow_ or _directed acyclic graph (DAG)_.
- If an output is used by multiple other jobs as input, it should be written to a location that all jobs can read. This is best practice.
- Some data pipelines internally require multiple processing stages.
- Workflow schedulers had to be individually developed to handle dependencies between jobs, like Airflow, Dagster, and Prefect.

#### Handling faults
- Batch jobs often are long-running, thus prone to at least one failure.
- Low-priority tasks may be killed so high-priority tasks can run, called _preemption_.
- Low priority tasks can run whenever on cheaper, low-priority virtual machines called _spot instances_ in AWS EC2, _spot virtual machines_ on Azure, and _preemptive instances_ on GCP.
- Since output is generated from scratch every time, task failures are easier to handle than in online systems.
- To reduce wastefulness, MapReduce and successors keep the execution of parallel tasks independent of each other so retry is at the granularity of an individual task.
- MapReduce alaways writes intermediate data back to the DFS and holding any jobs that read it until writing is done. It's a lot of writes to DFS if a task is killed several times.
- Spark keeps intermediate data in memory and only writes the final result to DFS once complete.
- Flink periodically checkpoints a snapshot of tasks.

## Batch Processing Models
- Dataflow engines have largely replaced MapReduce in practice.

### MapReduce
- The algorithm is:
  1. Read input files and break it into records. Not always just log records.
  2. Call the mapper function to extract some key and value from each input record.
  3. Sort key-value pairs by key.
  4. Call the reducer to iterate over the sorted key-pair values. Values with the same key may be combined in some way (and they're adjacent now due to sorting).
- Steps 2 and 4 (map and reduce) contain the custom data processing code.
- Mapper: called once for every input record. It can generate 0-many key-value pairs. Records are handled independently (can be parallelized).
- Reducer: reducing code gets the collection of values that belong to the same key. Reducers for different keys can run in parallel.
- Mapping and reducing have roots in functional programming
- MapReduce is laborious to work with, and is slow compared to modern batch processors.

### Dataflow Engines
- Spark and Flink are the most well-known execution engines for distributed batch computations.
- An entire workflow is handled as one job, rather than independent subjobs.
- They support low-level API that calls a user-defined function to process one input record at a time, and also offer higher-level operators like `join` and `group by`.
- They shard inputs to parallelize work.
- Also, operators don't strictly alternate between map and reduce and can be arranged in more flexible ways.
- Dataflow Engines have several advantages to MapReduce:
  - Sorting is expensive, so it's only performed when required, rather than by default.
  - Multiple operators that don't change the sharding of a dataset (like map or filter), they can be combined into a single task, reducing data copying.
  - Joins and data dependencies are explicitly declared, so the scheduler can make better locality optimizations.
  - Intermediate state between operators can be kept in memory.
  - Operators can execute as soon as input is ready, not waiting for the entire preceding stage to finish.
  - Existing processes can be resued for new operators, reducing JVM startup overheads.

### Shuffling Data
- A _shuffle_ algorithm is a distributed sorting algorithm with sharded input and outputs.
- Shuffling is not random.
- A mapper will create a separate output file on its local disk for every reducer
- Sorting happens within the reducer files at the same time.
- Reducers then just need to connect and copy the appropriate file to their local disk.
- Once the reduce has all files, they're merged together mergesort-style.
- The reducer writes all outputs to one file, which is then written back to the DFS/object store.
- Modern dataflow engines have sophisticated shuffle algorithms to increase efficiency and resilience.

### Joins and Grouping
- The shuffle in MapReduce brings together all key-value pairs with the same key, so that key can be the joining element / foreign key.
- Another mapper can then group together the joined record, put at the top above events that join with that record. This puts the data in good place for reducers to operate efficiently on it.

### Query Languages
- The problem of physically operating batch processes at massive scale is more or less solved.
- SQL is the main language for batch processing.
- Writing SQL is an efficient and natural way for non-engineers to explore data in a batch processing environment.
- Query engines convert SQL queries into batch jobs to be executed in a cluster: query -> syntax tree -> physical operators.
- Query engines are Hive, Trino, Spark, and Flink.
- Apache Pig is a language that allow pipelines to be specified step by step. Similar are Morel and DataFrames.
- Many graph processing frameworks also support batch computation through query languages.
- Batch processing and cloud data warehouses are converging.
- AI data processing can be difficult to express in SQL.

### DataFrames
- A _DataFrame_ is similar to a table in a relational database, it's a collection of rows, and all values in the same column have the same type.
- Data scientists liked using the DataFrame APIs they were used to, since SQL and MapReduce didn't suit needs well.
- It's been adopted by Spark, Flink, and Daft, though distributed DataFrames are not indexed and ordered like local DataFrames.

## Batch Use Cases
- Good for processing large datasets in bulk; bad for low-latency use cases.
- Don't expect freshness of data with batching.

### Extract-Transform-Load
- Parallelism in batch jobs is great for data transformation.
- Scheduling also fits well for ETL jobs, and will try to mitigate transient issues.
- Batch jobs are easy to troubleshoot and fix when things go awry, and failed files can be inspected.
- Improvesments to batch processing makes it easier for engineers across an organization to contribute to and manage their own data pipelines.
- Many batch ETL jobs run on the same systems as analytical queries.

### Analytics
- Batch frameworks can handle analytics queries well, which come in tow main styles:
  - Pre-aggregation queries: pre-aggregated data is queried or pushed to a purpose-built real-time OLAP system. They are scheduled/orchestrated.
  - Ad hock queries: for specific business/investigation/debugging questions. Response times are important here.
- SQL support can enable integration between batch processing frameworks with spreadsheets and data visualization tools.

### Machine Learning
- Batch processing can be used to filter/transform data that can be then used for AI/ML models.
- Model training itself is a batch process, with the weights of the model as the output.
- Predictions can be made in bulk then using the model in batch processing.
- Graph processing is used in recommendation engines, where graph algorithms traverse edges, repeating until some condition is met.
- _Bulk synchronous parallel (BSP)_ model of computation is popular for batch processing graphs, implemented by Apache Giraph, Spark's GraphX, and Flink's Gelly. Based on the Pregel model.
- LLM data prep and training is batch processing.

### Serving Derived Data
- Data created from batch processing eventually needs to make its way back into a database.
- Not a good idea to write output records one-by-one:
  - Individual network requests -> poor performance.
  - Can overwhelm a database by so many parallel outputs occurring.
  - Violates all-or-nothing guarantee for job outputs, and can become a mess if it fails part way.
- Better to have batch jobs push precomputed datasets to streams:
  - Already optimized for sequential writes.
  - Buffer batch job outputs and production databases.
  - Multiple consumers can consume the output later.
  - Also a security boundary between batch processing environments and production networks.
  - **Streams do not solve the all-or-nothing problem alone**. For this, batch jobs on completion must send a notification to downstream systems saying they can now read the data.
    - Also, consumers of the stream must keep data they receive invisible/inaccessible until job is complete, like read-committed isolation.
- Can also build a new version of the database inside the batch job then directly bulk-load database files.
  - Very fast and atomic, but it can be hard to incrementally update datasets from batch jobs. Hybrid approaches (bulk and incremental loads) are possible.

# Chapter 12: Stream Processing
- Batch process assume input is bounded (known and finite size).
- Much data is continuous, and batch processes can artificially divide data, e.g. daily.
- Can run batches more frequently if day-old derived data is too stale, or just do it continuously with stream processing
- A _stream_ is data that is incrementally made available over time.

## Transmitting Event Streams
- A record is an _event_: a small, self-contained, immutable object.
- An event happened at some point in time, thus usually contains a time-of-day timestamp.
- An event is generated once by a _producer_ (or _publisher_ or _sender_) and processed by one or more _consumers_ (or _subscribers_ or _recipients_).
- Events are grouped together in a _topic_ or _stream_.
- With continual processing, polling becomes expensive (fewer percentage of polls return new events), thus better for consumers to be notified when new events occur.
- Databases traditionally don't support notifying others. Database triggers are limited and are an afterthought in database design.

### Messaging Systems
- Messaging systems expand the basic Unix pipe or TCP connection: they allow multiple producers to send to the same topic and multiple consumers to receive messages on the same topic.
- Many approaches to messaging systems, so helpful to ask:
  - What happens if producers publish faster than consumers read?
    - Systems can drop messages, buffer in a queue, or apply backpressure. If queue, what happens when it grows: crash, write to disk?
  - Does data loss occur if nodes crash?
    - Durability and replication incur a cost.

#### Direct messaging from producers to consumers
- UDP or similar
- Or, a producer can make an HTTP/RPC request to push messages directly to consumers, like webhooks.
- Limited fault tolerance, and application code needs to handle message loss.

#### Message brokers
- A _message broker_ or _message queue_ is a kind of database optimized for handling message streams.
- Durability is the broker's responsibility, and it can better handle large unbounded queueing, and producers/consumers that come and go.
- Consumers become aysynchronous.

#### Message brokers compared to databases
- Some message brokers can participate in two-phase commit with XA or JTA.
- Differences between databases and message brokers:
  - Message brokers sometimes delete messages upon successful delivery, and do not hold data forever.
  - Message brokers usually assume queues stay short, and large buffering can impact performance.
  - Minimal query functionality on message brokers.
  - Databases offer point-in-time snapshot of data.
- Databases can be used as queues, but it's hard to tune them to get good performance.

#### Multiple consumers
- If messages are delivered to only one consumer, load can be balanced among multiple consumers, called _load balancing_.
- Messages can be delivered to all consumers in _fan out_.
- Fan out and load balancing can be combined, e.g. Kafka's _consumer groups_, where a message is sent to all groups, but then only one consumer in the group gets the message.

#### Acknowledgments and redelivery
- Message brokers use _acknowledgements_ to know if a consumer finished processing a message, where then it's removed from the queue.
- An ack could be lost thus resulting in a message being delivered again to another consumer. To fix this, atomic commit protocol is required, or make it idempotent.
- Redelivery behavior means messages may not be received in order. To avoid, must use a separate queue per consumer (i.e. not load balancing).
- A poisoned message + redelivery can cause many crashes/problems.
- Dead letter queues handle messages that retry too many times. One message in the DLQ should be considered an error.

### Log-Based Message Brokers
- AMQP/JMS-style message brokers adopt the same idea of transient messaging like a packet over a network.
- Receiving a message is destructive. Cannot re-run messages.
- A new consumer added only starts receiving messages from after it was registered.
- Log-based message brokers are a hybrid that offers durability with low-latency message notifications.

#### Using logs for message storage
- A log structure can be used to implement a message broker.
  - Producers append.
  - Consumers read the log sequentially, reading until it hits the end.
  - Consumers get notifications when a new message is appended.
- The log can be sharded (Kafka _partitioned_) for better throughput. Shards are read from and written to independently. A topic can define a group of shards that all carry messages of the same type.
  - Shards are replicated for fault-tolerance.
- Every message gets a monotonically increasing sequence number.
- No ordering guarantees across partitions.
- Kafka and AWS Kinesis Streams are log-based message brokers. GCP Pub/Sub is similar but exposes a JMS-style API.

#### Logs compared to traditional messaging
- Fan-out messaging is obviously supported in log-based.
- To achieve load-balancing with shards and/or consumer groups, a shard is assigned to an individual consumer (per consumer group)
- This can cause problems: need as many shards as consumers, one slow message can cause delays in the shard.
- Ordering is only preserved in the shard, so messages that need to be ordered must be routed to the same shard (carefully choose partition key).

#### Consumer offsets
- If consumers track their own offsets, broker only needs to periodically record consumer offsets, reducing bookkeeping overhead. 
- However a consumer failure can result in some messages being processed twice.

#### Disk space usage
- Log eventually has to be divided into segments and pieces moved to archive storage (or deleted).
- The buffer for a queue is on disk and therefore can be very large.
- In practice, a buffer can keep several days or even weeks' worth of messages.
- Log-based message brokers can store messages in object storage too to increase capacity.

#### When consumers cannot kep up with producers
- Monitors can be set for if a consumer falls too far behind the head of the log.

#### Replaying old messages
- Easy to manipulate a consumer's offset if need to replay old messages.
- Good for experimentation, error recovery, and debugging.

## Databases and Streams
- Message brokers take ideas from databases, but databases can take ideas from message brokers.
- E.g. event sourcing: an event for every state change, written to an append-only log.

### Keeping Systems in Sync
- Derived systems are often created via batch processes, thus delayed a bit.
- An application can write the same data to 2+ places, but this is ripe for race conditions and inconsistency.
- Best to write to one place and make any derived data sources (e.g. search index) a "follower".

### Change Data Capture (CDC)
- Replication logs have long been internal only, but now are becoming more visible.

#### Implementing CDC
- Log-based message broker: the database is the producer and anything can be consumers.
- Challenges like schema changes and properly modeling updates.
- Debezium project contains source connectors for MySQL, PostgreSQL, Oracle, SQL Server, Db2, Cassandra, and more, and surface changes in a standard event schema.
- Kafka Connect also offers CDC connectors. Maxwell for MySQL, GoldenGate for Oracle, pgcapture for PostgreSQL.
- Need to monitor replication lag since it's async.

#### Initial snapshot
- If the entire log history of the database doesn't exist, need to start with a consistent snapshot that corresponds to a known offset in the change log.

#### Log compaction
- Principle is the storage engine periodically looks for log records with the same key and throws away any duplicates, keeping only the most recent update.
- Unless there's a tombstone record, a key will stay in the log forever.
- Log compaction is supported by Kafka, which enables its durable storage capability.

#### API support for change streams
- Most databases now expose CDC streams as a first-class interface, not an afterthought.
- Eventually consistent, quorum databases like Cassandra support CDC too, though it exposes raw log segments for each node instead of a single stream, requiring consumers to decide how to merge it.
- Kafka Connect integrates CDC for many databases.

#### CDC versus event sourcing
- Differences between CDC and event sourcing:
  - CDC, application uses database in a mutable way, database then makes the log from changes.
  - Event sourcing, application is explicitly built on the idea of immutable events written to an event log.
- Log compaction is different too:
  - A CDC record contains the entire new version of the record, so it's easy to discard previous events of the same key.
  - Event sourcing, the event expresses intent of a user action and not the mechanics of a state update, thus later events may not override prior events, making log compaction not possible (or more difficult).
- Applications using event sourcing have a snapshot method fo current state derived from logs, so reprocessing of the full log isn't necessary.

#### Change Data Capture and Database Schemas
- CDCs make an internal thing (database schemas) publicly visible, thus schema changes can break downstream consumers.
- Can have a decoupled "outbox" table that is independent from internal tables/schemas. A dual write is required to write to both, but then the outbox is exposed to CDC. Called the _outbox pattern_.
  - Outboxes perhaps can avoid outages, but requires internal transformation between internal and outbox schemas, and increases the amount of data and required writes.

### State, Streams, and Immutability
- Changelog -> current database state. Done basically via log compaction.

#### Advantages of immutable events
- A ledger is an immutable log.
- Helpful outside of finance: recovery, fixing data after buggy code, diagnosing.
- Helpful for a history of what's happening, especially if events cancel each other out.

#### Deriving several views from the same event log
- Can build a separate read-optimized view, or a new system (that eventually would replace an old system).
- Materialized views can be built from CDC events (not just event sourcing).
- Read-optimized views can be denormalized too.

#### Concurrency control
- Major downside is reading stale data, synchronicity is impractical.
- Writing to just one place though makes concurrency control easier.
- Easy if a single event only touches one shard, harder if more than one shard.

#### Limitations of immutability
- Workloads with many updates an deletes make immutable history prohibitively large and makes compaction crucial.
- Privacy laws (GDPR) may require deletion to be done on demand.
- Can do _crypto-shredding_, which encrypts data one key per chunk of data, and when we want to get rid of that id, just delete the encryption key. Key storage must be mutable then, and removing a key may remove more data than desired.
- Deletion is usually just "making it harder to retrieve the data" than "making it impossible to retrieve the data".

## Processing Streams
- Broadly three options for what to do with a stream once we have it:
  - Write data to another database/cache/index/etc.
  - Push events to users in some way (human is the final consumer).
  - One or more input streams can be combined/split to produce one or more output streams.
- A piece of code that process streams to produce other derived streams is known as an _operator_ or _job_.
- Because a stream never ends, sorting doesn't make sense with unbounded datasets, and fault-tolerance must change.

### Uses of Stream Processing
- Fraud detection, monitoring are the most common.

#### Complex event processing (CEP)
- CEP allows to specify rules to search for certain patterns of events in a stream.
- CEP systems are often written in a declarative language like SQL or a GUI.
- When a CEP system matches a pattern on some events, a _complex event_ with details is emitted.
- Opposite a database: queries are stored, and data is transient.
- Implementations are Esper, Apama, and TIBCO StreamBase. Flink and Spark have SQL support for declarative queries on streams.

#### Stream analytics
- Stream analytics is less focused on specific events (CEP), and more for aggregations and statistical metrics.
- Metrics would be the rate of a certain event, rolling average, trend detection.
- Stats are computed over fixed time intervals (_windows_). Averaging can smooth out irrelevant fluctuations.
- Many distributed stream processing frameworks can do analytics: Apache Storm, Spark Streaming, Flink, Samza, Apache Beam, Kafka Streams, GCP Dataflow, Azure Stream Analytics.

#### Maintaining materialized views
- In effect, the window stretches all the back to the beginning of time.

#### Search on streams
- Similarly to CEP, a query is stored, and documents are evaluated against them as they come in. Just more general.

#### Event-driven architectures and RPC
- Not the same as stream processors, as communication between actors is often ephemeral and one-to-one.
- Actors can also communicate in arbitrary ways whereas stream processors are usually some acyclic pipeline.

### Reasoning About Time
- Many stream processing frameworks use the local system clock of the operator to determine windowing, not the event timestamps. This only works if delay between event creation and processing is relatively short.

#### Event time versus processing time
- Processing can easily be delayed for queueing, network problems, performance, etc.
- Message delays can also have unpredictable ordering of messages, and thus processing timeline can give a confusing narrative.

#### Handling straggler events
- An operator can never be sure if all events for a particular window have passed yet, since there could be stragglers in the network.
- Broadly two options for handling stragglers:
  - Ignore it, with the mindset that a small percentage of events will often be dropped.
  - Publish a correction.
- If ordering is guaranteed, a producer can publish a special message to indicate no more messages before a certain timestamp. But it becomes coupled and complicated if there are multiple producers.

#### Whose clock are you using, anyway?
- Clocks can be wrong, especially on users' devices. Can log three timestamps to adjust for incorrectness:
  1. Time of the event (user's device's clock).
  2. Time the event was sent to the server, (user's device's clock).
  3. Time the server received the message (server's clock).
- Assuming minimal network lag, subtracting 2 from 3 gives an offset estimation of 1.
- Batch processing suffers the same issues, but it's less noticable since streaming is often doing window analysis.

#### Types of windows
- _Tumbling windows_ have a fixed length, every event belong to exactly one window. Windows do not overlap.
- _Hopping windows_ have a fixed length, every event belongs to a finite `n` number of windows. Windows overlap some (with `2(n-1)` other windows). This provides some smoothing in data.
- _Sliding windows_ have a fixed length, every event belonging to infinite windows. Windows overlap infinitely. Better to think about them as all events that occur within a certain interval of each other. Implemented by a buffer (queue), removing old events when they expire.
- _Session windows_ do not have a fixed length and are defined by all events for some user that occur closely together in time, or for some action or other defined session.
- Windows keep temporary state, either fixed size regardless of window size, or proportional to the window size. Must consider the capacity of the machines running the stream processing tasks.

### Stream Joins
- The same need as in batch jobs.

#### Stream-stream join (window join)
- Connecting two or more events from the same stream, likely in some window.
- Don't know if more events will be coming in later. Likely needs to be a timeout for when the processor stops watching for joining events.

#### Stream-table join (stream enrichment)
- Could lookup on the database for every event, but could be slow and risk overloading the database.
- Can also load a copy of the database (or part) into the stream processor to be queried in memory.
- The local copy will get stale quick (since databases change). It can be subscribed to a CDC stream to get updates.

#### Table-table join (materialized view maintenance)
- If there's some materialized view (like a user's timeline) that needs updating upon every event (like a follow or new post), the stream processor maintains the materialized view by subscribing to streams of any event that could alter it.

#### Time dependence of joins
- If events on different streams happen around a similar time, which order are they processed? Aka if state changes over time, and you join with a state, what point in time is used for the join?
- If ordering of events is undetermined/random, joins become nondeterministic.
- Can add a unique identifier for a particular version of the joined record, which makes it deterministic, but makes log compaction not possible (since all versions must be maintained).
- Can also denormalize data sometimes.

### Fault Tolerance
- Goal is to maintain exactly-once semantics like batch processing, if some processor fails.

#### Microbatching and checkpointing
- Used in Spark Streaming.
- Batch size is around one second. Small batches -> more scheduling and overhead, large batches -> longer delay for results.
- Apache Flink generates rolling checkpoints of state that is written to durable storage. Upon recovery, a processor starts from the most recent checkpoint and discards any output between the last checkpoint and the crash.
- However, unable to discard output of a failed microbatch once the outputs are sent out, and cannot restart anything that completed "successfully".

#### Atomic commit revisited
- Must ensure all outputs and side effects persist if and only if processing is successful, i.e. actions must all happen atomically.
- Atomic commit can be implemented efficiently in these restricted environments, e.g. in GCP Dataflow, VoltDB, and Kafka. Transaction guarantees are not provided across heterogeneous technologies.
  - Several input messages can be processed within a single transaction, amortizing the overhead.

#### Idempotence
- Operations can usually be made idempotent with some extra metadata, such as providing the message offset or ID when doing any side effects (like writing to a database).
- Relying on idempotence assumes a failed task must replay messages in the same order, deterministically, and no other node can concurrently update the same value.

#### Rebuilding state after a failure
- State in a stream processor needs to be recovered upon failure.
- Can keep state local in the stream processor and replicate it periodically.
- Flink capures snapshots of state and writes them to durable storage (e.g. a DFS).
- Kafka Streams replicates state changes by sending them to a dedicated Kafka topic with log compaction.
- VoltDB replicates state by processing each message (redundantly) on several nodes.
- Replicating state may not be necessary if it can be easily rebuilt from input streams.
- The decision of how to rebuild state depends very much on the system properties (disk availability, network bandwidth, latency, etc.)

# Chapter 13: A Philosophy of Streaming Systems

## Data Integration
- Very unlikely one piece of software (e.g. database technology) will be suitable for all use cases of an application, thus multiple pieces will have to be put together.

### Combining Specialized Tools by Deriving Data
- As the number of representations of data increase, integration gets harder.

#### Reasoning about dataflows
- Need to be clear about inputs and outputs:
  1. Where is data written first?
  2. What representations are derived from what sources?
  3. How does data get into the right places (in the right formats)?
- It's much easier to funnel all user input into a single system, then derive other representations, rather than update more than one place at the same time.

#### Derived data versus distributed transactions
- The biggest reason a distributed transaction is needed is to immediately read an up-to-date value.
- Distributed transactions have many performance, operational, and fault-tolerance issues.
- There are ways to implement stronger guarantees on top of asynchronously derived systems.

#### The limits of total ordering
- Usually requires all logs to pass through a single leader, thus limited scalability. Order of events between two shards or two leaders is ambiguous.
- Similarly, if using a microservice architecture, cannot compare events between two microservices.
- Most consensus algorithms are designed for when throughput of one node is sufficient. They provide reliability/availability promises, not speed promises.

#### Ordering events to capture causality
- Ordering is only needed if events are causal.
- There could be critical causal dependencies between different domains (thus different systems) in the same org.
- No good solution right now.

### Batch and Stream Processing
- The two mechanisms of creating derived datasets.

#### Maintaining derived state
- Batch processing in general promotes deterministic functions and fault-tolerance.
- Asynchrony makes systems more robust: a fault in one system doesn't bring down other systems.

#### Reprocessing data for application evolution
- Very nice to have in a system, and makes feature development easier when data can be reprocessed for new/changed requirements.
- Without reprocessing, can only do backward compatible schema changes. With reprocessing, can do any type of model change.
- Derived views also allows gradual evolution, where a small portion of users can be switched to use a new system, and can slowly move everyone eventually.

#### Unifying batch and stream processing
- Systems that allow batch re-computations for historical data and stream computation for incoming data in the same system is known as the _kappa architecture_.
- A system that does this must have the following features:
  - The ability to replay events through the same processing engine that handles the stream of recent events.
  - Exactly-once semantics for stream processors.
  - Windowing is by even time, not processing time (since that is useless when reprocessing).

## Unbundling Databases
- Databases and the filesystem are both information management systems for handling saving and retrieving data.
- Filesystems were built for programmers and only somewhat abstract from the hardware-level, while databases are much more abstracted, providing SQL and transactions.

### Composing Data Storage Technologies
- There are parallels bewteen database features and the derived systems built from batch and stream processors.

#### Creating and index
- Very similar to setting up a new follower: scan over all the current records, then process new updates that have come in since starting. Then keep up-to-date.

#### The meta-database of everything
- Batch/stream/ETL processes that build derived data systems are like triggers in a database or index algorithms in a database. With this view, a whole organization's data looks like one large, distributed database.
- A _federated database_ provides a unified query interface to a wide variety of underlying storage engines, allowing combining data from disparate places.
- _Unbundling databases_ is the philosophy of using CDC and event logs to decouple to allow data/writes to propogate across technologies.
- Both federation and unbundling try to build a good system out of diverse components (one for reading, one for writing).

#### Making unbundling work
- A robust and practical way to synchronize distributed transactions is with an async event log with idempotent writes.
- Log based integration has loose coupling:
  - Individual components going out doesn't affect the whole system (usually).
  - Easier to work on systems in an organization when they can be developed and maintained more independently of one another.

#### Unbundled versus integrated systems
- Some reasons to not unbundle: multiple moving parts is complex (is the complexity necessary?); single, integrated software can be more predictable.
- Best to keep things simple: if a single technology does everything you need, just do that. Unbundling is necessary when no one piece of software does all.

### Designing Applications Around Dataflow
- Like a spreadsheet, we want data in some places (cells) to change upon a change somewhere else. But do this in a fault-tolerant, scalable, distributed way.

#### Application code as a derivation function
- When a dataset is derived from another dataset, it goes ghrough some kind of transformation (e.g. inverted index for a search engine). This is a _derivation function_.
- When no standard out-of-the-box function exists for a needed data transformation, custom code is required. Databases struggle with running custom code.

#### Separation of application code and state
- Not good to run custom code in a database, though theoretically possible. Better to run it in a cluster management environment like K8, Docker, etc.
- Web applications are usually stateless, and better to keep stateless services separate from stateful services (databases).
- Typically, programming languages nor databases have offered the ability to subscribe to when a piece of data changes. Polling was necessary. Subscribing is relatively new in both databases and programming languages.

#### Dataflow: Interplay between state changes and application code
- Stable message ordering and fault-tolerant message processing are less expensive and more robust than distributed transactions, so better to rely on this approach for building derived data systems.

#### Stream processors and services
- Stream processors are similarly decoupled like microservices, but their dataflow is one-directional and asynchronous.
- Can be faster to pipe upstream data into a local copy on a request server so that synchronous upstream calls aren't necessary.

### Observing Derived State
#### Materialized views and caching
#### Stateful, offline-capable clients
#### Pushing state changes to clients
#### End-to-end event streams
#### Reads are events too
#### Multishard data processing

## Aiming for Correctness
### The End-to-End Argument for Databases
#### Exactly-once execution of an operation
#### Duplicate suppression
#### Uniquely identifying requests
#### The end-to-end argument
#### Applying end-to-end thinking in data systems
### Enforcing Constraints
#### Uniqueness constraints require consensus
#### Uniqueness in log-based messaging
#### Multishard request processing
### Timeliness and Integrity
#### Correctness of dataflow systems
#### Lossely interpreted constraints
#### Coordination-avoiding data systems
### Trust, but Verify
#### Maintaining integrity in the face of software bugs
#### Don't just blindly trust what they promise
#### Designing for auditability
#### The end-to-end argument again
#### Tools for auditable data systems

# Chapter 14: Doing the Right Thing