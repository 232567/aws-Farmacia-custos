```mermaid
flowchart LR
    S3[Amazon S3] --> Lambda[AWS Lambda]
    Lambda --> DynamoDB[Amazon DynamoDB]
    DynamoDB --> QuickSight[Amazon QuickSight]
    Lambda --> SNS[Amazon SNS]
