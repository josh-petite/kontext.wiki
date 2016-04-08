##  Listener - Event - Runner ## is a design pattern that is similar to listener - subscriber pattern. A listener can invoke a runner on finding a specific event.

Functionalities like **crawling, parsing, reducing** that can run as a background job are ideal for this pattern. 

When a search term or request is received, i.e. the event, an open search request is created, which when found out by a listener, shall scheduler a crawl runner - this shall procure data from various sources and hydrate the data source.

The same applies to parsing, in which case, when a specific search job reaches a certain state, a listener monitoring the search request, shall schedule a runner that does the parsing. The parse output, likewise shall be hydrated into the data source.

On completion of parsing, the parsed output shall be hydrated into the data source, which shall be indexed for searchability.