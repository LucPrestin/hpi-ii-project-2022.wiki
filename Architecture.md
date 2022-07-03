Here is the rough overview of our architecture:

![](https://github.com/LucPrestin/hpi-ii-project-2022/blob/main/architecture.png)

We build two crawlers, one for each of our [datasets](https://github.com/LucPrestin/hpi-ii-project-2022/wiki/Datasets) respectively. These then create messages for the information we can get. The link between the two datasets being the people mentioned in them. Each message gets then standardized, meaning, if the entry already exists, we don't save a new one but link to the already existing one. These cleaned datasets then are transmitted to elasticsearch via a kafka-connector.