
To support both `pro.com` and `spend.com` using **AWS Systems Manager (SSM) Parameter Store**, store the allowed origins as a **StringList** parameter. Because browsers strictly reject multiple domains in a single `Access-Control-Allow-Origin` header, your server or CloudFront function must dynamically check the incoming `Origin` header against your SSM list and echo back the matching domain.

1. Create the SSM Parameter

Store your allowed origins in AWS SSM Parameter Store using the `StringList` type so you can easily add or remove domains without redeploying your code.

- **Parameter Name:** `/pdf-viewer/cors/allowed-origins`
- **Type:** `StringList`
- **Value:** `https://pro.com,https://pro.com,https://spend.com,https://spend.com`

_(Optional CLI command to create it)_:

bash

```
aws ssm put-parameter \
  --name "/pdf-viewer/cors/allowed-origins" \
  --type "StringList" \
  --value "https://pro.com,https://pro.com,https://spend.com,https://spend.com"
```

---

2. Apply the SSM Parameter to Your Server

Choose the approach below that matches where your PDFs are hosted:

Option A: Node.js / Express Backend (Serving or Proxying PDFs)

Fetch the `StringList` from SSM on server startup, split it into an array, and dynamically set the CORS headers for matching origins.

javascript

```
const express = require('express');
const { SSMClient, GetParameterCommand } = require('@aws-sdk/client-ssm');

const app = express();
const ssm = new SSMClient({ region: 'us-east-1' });

async function startServer() {
  // 1. Fetch allowed origins from SSM
  const command = new GetParameterCommand({ Name: '/pdf-viewer/cors/allowed-origins' });
  const response = await ssm.send(command);
  const allowedOrigins = response.Parameter.Value.split(',');

  // 2. Dynamic CORS Middleware for PDF.js
  app.use((req, res, next) => {
    const requestOrigin = req.headers.origin;

    if (allowedOrigins.includes(requestOrigin)) {
      res.setHeader('Access-Control-Allow-Origin', requestOrigin);
      res.setHeader('Vary', 'Origin'); // Prevents CDN caching issues between the two domains
    }

    // Required headers for PDF.js range streaming
    res.setHeader('Access-Control-Allow-Methods', 'GET, HEAD, OPTIONS');
    res.setHeader('Access-Control-Allow-Headers', 'Range, Content-Type, Authorization');
    res.setHeader('Access-Control-Expose-Headers', 'Accept-Ranges, Content-Encoding, Content-Length, Content-Range');

    if (req.method === 'OPTIONS') {
      return res.sendStatus(204);
    }
    next();
  });

  app.listen(3000, () => console.log('Server running on port 3000'));
}

startServer();
```

Option B: S3 Bucket + CloudFormation / Terraform (If Hosting Directly on S3)

If your PDFs sit directly in an AWS S3 bucket, you cannot dynamically read SSM inside the S3 bucket policy at runtime. Instead, inject the SSM parameter into your S3 CORS configuration during deployment (e.g., via CloudFormation):

yaml

```
Parameters:
  AllowedOriginsParam:
    Type: AWS::SSM::Parameter::Value<List<String>>
    Default: /pdf-viewer/cors/allowed-origins

Resources:
  PdfStorageBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: your-pdf-bucket-name
      CorsConfiguration:
        CorsRules:
          - AllowedOrigins: !Ref AllowedOriginsParam
            AllowedMethods:
              - GET
              - HEAD
            AllowedHeaders:
              - Range
              - "*"
            ExposedHeaders:
              - Accept-Ranges
              - Content-Encoding
              - Content-Length
              - Content-Range
            MaxAge: 3600
```

Use code with caution.

Key Pitfalls to Avoid

- **Do not return comma-separated origins in the header:** Returning `Access-Control-Allow-Origin: https://pro.com, https://spend.com` will cause the browser to throw a CORS error. Only return the single origin that made the current request.
- **Always include `Vary: Origin`:** If you use CloudFront or a browser cache in front of your PDFs, omitting `Vary: Origin` will cause the cache to save the `pro.com` header and serve it to `spend.com` users, breaking their viewer.
- **Include both `www` and non-`www`:** Browsers treat `https://pro.com` and `https://pro.com` as different origins, so include every exact subdomain variation in your SSM list.

If you'd like help tailoring this to your exact infrastructure, let me know:

- **Where the PDFs are served from** (S3 + CloudFront, API Gateway + Lambda, or an EC2/ECS backend?)
- **Your backend language or IaC tool** (Python, Node.js, Terraform, AWS CDK?)