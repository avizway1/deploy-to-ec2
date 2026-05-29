<img width="969" height="353" alt="1" src="https://github.com/user-attachments/assets/3fe83ec2-ea7b-42fd-815e-4855bc727530" />## API Gateway Settings

<img width="1247" height="485" alt="1" src="https://github.com/user-attachments/assets/e31956ec-215d-4b64-867c-1c36ddf452ea" />

## Authorizer Settings

<img width="1255" height="429" alt="2" src="https://github.com/user-attachments/assets/7b24956c-7b52-48c6-a1d7-4d68c86c6ce3" />

# COGNITO SETTINGS

1.

<img width="969" height="353" alt="1" src="https://github.com/user-attachments/assets/9596e3a5-18f6-4b7e-a46f-310863288089" />

2 
<img width="1219" height="354" alt="2" src="https://github.com/user-attachments/assets/cf01b157-5554-4d87-a414-fc66b2f7db57" />

3
<img width="1231" height="558" alt="3" src="https://github.com/user-attachments/assets/ebad8180-f842-41ca-aed0-5cda9e9e4316" />

4
<img width="1203" height="555" alt="4" src="https://github.com/user-attachments/assets/9380b3c2-8f8b-484a-989c-28582f96364b" />

5
<img width="1232" height="501" alt="5" src="https://github.com/user-attachments/assets/11229341-7c19-4550-875f-9e61d7e849f8" />

6
<img width="1127" height="480" alt="6" src="https://github.com/user-attachments/assets/fe7ad29e-1faf-49bd-b4f3-7e30f5488dee" />

7
<img width="1223" height="541" alt="7" src="https://github.com/user-attachments/assets/fc7cd157-ec32-45ba-8cbf-b2360daf2b43" />


```json
callback URLs
Allowed callback URLs: 
http://localhost:5500/index.html
http://localhost:8080/index.html
https://photo-sharing-host-aviz8-bucket.s3.ap-south-1.amazonaws.com/
https://photo-sharing-host-aviz8-bucket.s3.ap-south-1.amazonaws.com/index.html
```

## S3 CORS Settings

```json
[
    {
        "AllowedHeaders": [
            "*"
        ],
        "AllowedMethods": [
            "GET",
            "PUT",
            "POST"
        ],
        "AllowedOrigins": [
            "*"
        ],
        "ExposeHeaders": [
            "ETag"
        ],
        "MaxAgeSeconds": 3000
    }
]
```

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "Statement1",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::photo-sharing-host-bucket/*"
        }
    ]
}
```

### lambda Code

## **Update Timeout, Env Varibale with data bucket**

## listPhotos

```python
import json
import boto3

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('PhotoGallery')

def lambda_handler(event, context):
    try:
        response = table.scan()
        return {
            'statusCode': 200,
            'headers': {
                'Access-Control-Allow-Origin': '*',
                'Content-Type': 'application/json'
            },
            'body': json.dumps(response['Items'])
        }
    except Exception as e:
        return {
            'statusCode': 500,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({'error': str(e)})
        }
```
## uploadPhoto

```python
import json
import boto3
import uuid
import os
from datetime import datetime

# Read environment variable
BUCKET_NAME = os.environ['PHOTO_BUCKET_NAME']

# Configure S3 client
s3 = boto3.client(
    's3',
    region_name='ap-southeast-1',
    config=boto3.session.Config(
        s3={'addressing_style': 'virtual'}
    )
)

dynamodb = boto3.resource('dynamodb', region_name='ap-south-1')
table = dynamodb.Table('PhotoGallery')

def lambda_handler(event, context):
    try:
        body = json.loads(event['body'])
        photo_id = str(uuid.uuid4())
        filename = body['filename']
        content_type = body.get('contentType', 'application/octet-stream')

        # Generate pre-signed URL (Sign the Content-Type)
        presigned_url = s3.generate_presigned_url(
            'put_object',
            Params={
                'Bucket': BUCKET_NAME,
                'Key': photo_id,
                'ContentType': content_type
            },
            ExpiresIn=300
        )

        # Store metadata in DynamoDB
        table.put_item(
            Item={
                'photoId': photo_id,
                'filename': filename,
                'uploadDate': datetime.utcnow().isoformat(),
                's3Key': photo_id
            }
        )

        return {
            'statusCode': 200,
            'headers': {
                'Access-Control-Allow-Origin': '*',
                'Access-Control-Allow-Headers': 'Content-Type'
            },
            'body': json.dumps({
                'photoId': photo_id,
                'uploadUrl': presigned_url
            })
        }

    except KeyError as e:
        return {
            'statusCode': 500,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({'error': f'Missing environment variable: {str(e)}'})
        }

    except Exception as e:
        return {
            'statusCode': 500,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({'error': str(e)})
        }
```




