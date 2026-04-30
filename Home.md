Welcome to _**Cardano on BigQuery**_

## Since January 1st, 2025, the dataset is now private. Please get in contact with us (info@blockchain-applied.com) if you would like access.

We provide commercial support for this dataset; see [BCA Blockchain Applied](https://www.blockchain-applied.com/)

Access the project on Google's BigQuery: [blockchain-analytics-392322.cardano_mainnet](https://console.cloud.google.com/bigquery?project=iog-data-analytics&supportedpurview=project&ws=!1m4!1m3!3m2!1sblockchain-analytics-392322!2scardano_mainnet)

This project has been arising from the needs to analyse on-chain data from [[Cardano]]'s blockchain.
We run [[Db-sync]] to map the blockchain data to a relational model in PostgreSQL. Every _n_ hours (currently: two hours) we export and update these data on [[BigQuery]] via a defined [[Update process]].

The state of the data can be inspected through its [dashboard](https://lookerstudio.google.com/reporting/97178b23-25f9-41d6-a292-262297e49269/page/p_k6x0dk1b8c)🔗.

After every epoch, [[Data validation]] is run on the completed epoch and the data compared between BigQuery and PostgreSQL. The results of these comparisons are kept in a table and can be inspected through this [dashboard](https://lookerstudio.google.com/reporting/70d14c4f-b602-4238-9cf5-9658008cefa9/page/tEnnC)🔗.
