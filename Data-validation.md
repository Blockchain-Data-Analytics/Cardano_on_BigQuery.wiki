The data of the past full epoch between ‘db-sync’ and BigQuery is validated on every epoch boundary. For this, we compute the data hashes in canonical order in both databases and compare them.

We record the results of this comparison. They can be inspected through this [dashboard](https://lookerstudio.google.com/reporting/70d14c4f-b602-4238-9cf5-9658008cefa9/page/tEnnC)🔗.

