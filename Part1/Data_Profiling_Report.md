# HDB Resale Prices - Data Profiling

## Data Access and Retrieval

### Rate Limits
My first instinct was to use the datastore search and retrieve records in a paginated manner. However, each call pulls in only 100 records (default page size). Considering the fact that there are almost 1 million records across datasets, I would need to make about 10k API calls to pull in all the data. Assuming I get a developer key, which allows 8 calls every 10 seconds, it will still take about 3.5 hours to pull all the data in using this method.

Thus, I decided to use the API to download the datasets directly into my Python notebook instead, a process that takes only a few minutes in comparison.

### Error Handling During CSV Downloads

Although downloading the CSV files directly requires significantly fewer API calls, there is still a possibility of hitting the rate limit or encountering temporary server errors. Thus, a retry mechanism was included to handle such scenarios.

Since the CSV file may not be available immediately after initiating the download, I also included a polling mechanism that checks for the availability of the file every 10 seconds, with a maximum of 30 polling attempts to avoid polling indefinitely.

### Master Dataset
I created the master dataset by combining the records needed for the period January 2012 to December 2017. I had to remove records that were in the dataset but fell before Jan 2012 and after Dec 2017.

The 2015–2017 data included an extra remaining_lease column, so I removed it to match the authoritative schema. The resulting master dataset contains 113,053 records and 10 columns.

## Data Profiling
### Choice of Profiling Method

Rather than spending time building functionality that already exists, I chose to use ydata-profiling and focus instead on investigating the issues identified during profiling. The report gives me a starting point for checking things like missing values, duplicate rows, distinct values and the distribution of each column. 

I created two profiles - one for the master dataset and another for the authoritative January 2012 dataset.
The profiling report helped me identify areas that needed a closer look, but I did not rely on it alone to decide whether records were valid. For example, a duplicate row may not necessarily be an error. I used additional checks in the notebook to investigate these differences.

### Master Dataset Observations
The master dataset contains 113,053 records across 10 columns, with no missing values reported. The profile also identified 451 duplicate rows, which warranted further investigation.

### Jan 2012 Authoritative Set Observations
The January 2012 dataset contains 1,559 records across 10 columns, with no missing values or duplicate rows reported. This means that the duplicate rows found in the master set veers away from the standard set by the authoritative set. 

## Data Validation
### Town and Flat Type:
I did not find any validation issues with town or flat type: all the categories in the authoritative January 2012 dataset were also present in the master dataset.

### Flat Model and Storey Range:
However, I found differences in flat model and storey range. The authoritative January 2012 dataset has 13 distinct flat models and 12 storey ranges, while the master dataset has 20 flat models and 25 storey ranges. I investigated these mismatches further and quarantined 7,828 records with flat-model or storey-range values that were not present in the reference set.

Of these, 778 records had a flat-model mismatch only, 6,958 had a storey-range mismatch only, and 92 had both. For records with both issues, I combined the reasons into a single quarantine_reason value, flat_model_storey_range. I then kept one copy of each record in the quarantine dataset.

### Duplicate Records 
The authoritative January 2012 profile did not report any duplicate rows. However, the master dataset profile identified 451 duplicate rows, so I took a closer look at them.

After handling the flat model and storey range mismatches, 442 duplicate copies remained in the cleaned dataset. I quarantined these copies while keeping one instance of each row.

One limitation is that the dataset does not include unit numbers. This means that two rows matching across all available columns could still represent separate flats sold in the same month for the same price. In a real-world scenario, I would investigate this further before treating them as confirmed duplicates.

## Remaining Lease
I calculated the remaining lease for each record in the cleaned dataset as of 1 January 2027, given a 99-year lease.

The dataset only provides the lease commencement year, so I assumed that each lease started on 1 January of that year. As a result, the remaining lease is an estimate; the actual number of months may differ if the lease started later in the year.

## Anomalous Resale Prices
To identify potentially anomalous resale prices, I calculated the **price per square metre** for each transaction. Since prices can vary by location, I compared each transaction against other transactions in the same town using the interquartile range (IQR).

This flagged **1,957 records** in the cleaned dataset as potential anomalies. I also used a boxplot to visualise the price distributions by town. These prices are worth looking into, but they are not necessarily errors—they could reflect factors such as global disruptions (pandemics, wars), financial recessions, sudden influx of foreign buyers into the market, etc.

## Data Transformation Requirements
For the transformation requirements, I created a Resale Identifier using information from the block number, average resale price, transaction month and town. Where the same identifier appeared more than once, I added a sequence number to make each one unique.

I then used HMAC-SHA256 with a private key to create a hashed version of each identifier. For the final de-identified dataset, I removed the original Resale Identifier and kept the HMAC value.

The key is generated once per runtime, so the HMAC values will change if the notebook is run again with a new key. To produce consistent values across runs, the same key would need to be stored securely and reused.
