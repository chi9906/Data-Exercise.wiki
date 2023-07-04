Please provide a diagram for an ETL pipeline (e.g., Section 2) using serverless AWS services. Describe each component and its function within the **pipeline. **
![Slide3](https://github.com/chi9906/Data-Exercise/assets/70475422/98672f02-5a5e-4a08-a3d6-f0be351fa97d)

1. The end user uploads a CSV file into the Amazon S3 bucket
2. There is then a S3 notification event that initiate a AWS Lamda function that starts up a Step Function state machine.
3. The Lambda function will then validate the schema and data type of the raw CSV data file it has received .
4. The validation results either succeeds and the file moves on, however if it fails the file moves to the error folder and Amazon SNS sends an error notification .
5. An AWS Glue crawler creates the schema of the raw file from the stage folder in AWS S3
6. The AWS Glue job then transforms , compresses , and partitions the raw files into Parquet format 
7. Then the Glue job moves the file to the transform folder in Amazon S3 bucket 
8. The Glue crawler creates a new schema from the transformed file , and the new schema can be used for analytic jobs and ad-hoc queries
9. If the pipeline complete without errors the schema is archived , if error occurred its stored in a error folder . 
10. Amazon SNS sends a failure or success notification