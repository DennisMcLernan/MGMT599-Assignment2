#### **Pipeline Overview**



**Purpose**: Load sales data and store metadata from Cloud Storage into BigQuery.

**Pipeline**: Two custom Apache Beam pipeline scripts—one for sales data and one for store metadata.

**Data Source**: Two files, train.csv and stores.csv, originally from the Kaggle Store Sales dataset, have been uploaded to Cloud Storage in the kaggle\_store\_sales folder.

**Transformations**: Clean the family column in train.csv by stripping double quotes from all string values.

**Destination**: The cleaned data is loaded into the BigQuery dataset store\_sales\_team\_6, with train.csv going to the sales\_data table and stores.csv to the store\_info table.

**Dataflow Execution**: The two pipelines are executed using Python scripts, each of which submits a Dataflow job.







#### **Pipeline Configuration**



###### **Python script:**

Two scripts are created using custom Apache Beam pipelines:

* sales\_data\_pipeline.py - handles the pipeline for sales\_data
* store\_info\_pipeline.py - handles the pipeline for store\_info



###### **Job name**:

Two Dataflows jobs are defined in the Python scripts:

* assignment2-train-pipeline – source: sales\_data\_pipeline.py; functions: loads and process sales\_data
* assignment2-store-pipeline – source: store\_info\_pipeline.py; functions: loads and process store\_info



###### **Both jobs have the same configuration as below:**

* **Runner**: DataflowRunner
* **Project**: mgmt590-joon-lab1
* **Staging Location**: gs://mgmt590-joon-data-lake/staging
* **Temp Location**:  gs://mgmt590-joon-data-lake/temp
* **Region**: us-central1
* **Machine** **type**: n1-standard-1
* **Max workers**: 1 worker







#### **Dataflow**



###### **Read from**:

Data is read from two Cloud Storage files:

* sales\_data - gs://mgmt590-joon-data-lake/kaggle-store-sales/train.csv
* store\_info - gs://mgmt590-joon-data-lake/kaggle-store-sales/stores.csv



###### **Transform**:

* **stripping double quotes**: remove double quotes from the family column in train.csv



###### **Write to**:

Data is written to two BigQuery tables:

* sales\_data - mgmt590-joon-lab1.store\_sales\_team\_6.sales\_data
* store\_info - mgmt590-joon-lab1.store\_sales\_team\_6.store\_info







#### **Lessons Learned**



###### **Lesson 1:**

* **What I Learned**: Pipeline settings like machine type and worker count impact performance and cost, especially with large datasets. However, GCP’s autoscaling often handles resource allocation efficiently. In this project, manually setting the worker count didn’t improve execution time.
* **What I would do differently**: Run initial tests to evaluate configuration impact. For smaller jobs, I’d rely on autoscaling; for larger ones, I’d fine-tune settings for better performance and cost efficiency.



###### **Lesson 2:**

* **What I Learned**: Understanding source data types is essential to avoid type mismatches when defining BigQuery schemas.
* **What I would do differently**: Carefully review the dataset documentation and inspect sample records to ensure schema alignment before loading.



###### **Lesson 3:**

* **What I Learned**: Source files may contain inconsistent formats or invalid characters. For example, the family column in train.csv contains extra double quotes in Cloud Storage.
* **What I would do differently**: Review and validate the data before loading it into BigQuery to save time and prevent transformation or loading errors.

 

###### **Lesson 4:**

* **What I Learned**: Some fields may already be in the correct format and don’t require transformation. For example, the date column in train.csv was already compatible with BigQuery.
* **What I would do differently**: Review the source data before designing transformation steps to avoid unnecessary work and reduce the risk of introducing errors.

###### 

###### 

