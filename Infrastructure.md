## Kafka Event Topics

### announcements topic

The announcements holds all the events produced by the announcement extractor. Each message in a Kafka topic consist of a key and value.

The key type of this topic is String. It is a hash on the state abbreviation, the register id and the announcement date.

The value of the message contains more information like event_name, event_date, and more. Therefore, the value type is complex and needs a schema definition.

### Institutions topic

The lobby-events holds all the institutions produced registered by the Bundestag as extracted by the lobby register crawler. Each message in a Kafka topic consist of a key and value.

The key type of this topic is String. It is a hash of the register number and the internal register id.

The value of the message contains more information like activitiesDescription, annualInterestExpenditure, and more. Therefore, the value type is complex and needs a schema definition.

### Kafka Connect

[Kafka Connect](https://docs.confluent.io/platform/current/connect/index.html) is a tool to move large data sets into ( source) and out (sink) of Kafka. Here we only use the Sink connector, which consumes data from a Kafka topic into a secondary index such as Elasticsearch.

We use the [Elasticsearch Sink Connector](https://docs.confluent.io/kafka-connect-elasticsearch/current/overview.html) to move the data from the coporate-events topic into the Elasticsearch.

## Kowl

[Kowl](https://github.com/redpanda-data/kowl) is a web application that helps you manage and debug your Kafka workloads effortlessly. You can create, update, and delete Kafka resources like Topics and Kafka Connect configs. You can see Kowl's dashboard in your browser under http://localhost:8080/.

## Crawling

### Trade Register Crawler

The Registerbekanntmachung crawler sends a get request to the register parameters (rb_id and land_abk) passed to it and extracts the information from the response.

We use [Protocol buffers](https://developers.google.com/protocol-buffers) to define our [schema](https://github.com/LucPrestin/hpi-ii-project-2022/blob/103f8cb4d125d96ae4c47a37957aeee8176b43f9/proto/bakdata/corporate/v1).

The crawler uses the generated model class (i.e., Corporate class) from the protobuf schema.

### Lobby Register Crawler
The Lobbyregister crawler first requests the current list of lobby organizations. Then it iterates over that list to query detailed information on all of them, using the register number and id.

We use [Protocol buffers](https://developers.google.com/protocol-buffers) to define our [schema](https://github.com/LucPrestin/hpi-ii-project-2022/blob/103f8cb4d125d96ae4c47a37957aeee8176b43f9/proto/bakdata/corporate/v1).