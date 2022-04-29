# Configuring Indexes in Graylog

* In Graylog, we would want to configure an index as a place to store messages for a certain stream. We configure an index by navigating
to the indices tab in Graylog. From here, we create an index set that represents the type of logs we want to be directed here, such as authentication logs.
We need to now link this index set to a stream in order for it to be working. 

# Configuring Streams in Graylog

* Once we have an index set to be associated to our stream, we navigate to the stream tab and create a new stream. Link the index set
to the stream in this creation, and name the stream appropriately. Now, we want to direct traffic to this stream & index set. We do this by configuring 
stream rules. In stream rules, we can choose parts of the log that we want want to match, and if it matches our rules then it will appear in the stream. This is how we can direct traffic to specific streams differing on metadata of the log, and we can organize logs into different streams. 