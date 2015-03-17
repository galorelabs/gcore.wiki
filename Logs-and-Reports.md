GCore uses Loggly to store logging information. These information in the future may be queried and extracted in much friendlier forms, such as CSV spreadsheets.

Here are some Loggly queries that can be used to retrieve information:

``json.task.name:"sync:quantity" json.task.store:"sofab" json.tag:"retail_pro_values"``

Gets the Retail Pro values as uploaded from Retail Pro to Amazon S3.
