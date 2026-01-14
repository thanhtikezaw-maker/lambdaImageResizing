# AWS CDK Lambda S3 Image Resizer

Serverless image resizing solution using AWS Lambda, S3, and CDK with TypeScript.

## Architecture

1. **image-upload-bucket-790633374137** - Upload original images here
2. **Lambda Function** - Automatically triggered on new image uploads
3. **image-resized-bucket-790633374137** - Resized images stored in `resized/` prefix
4. **Image Resizing** - Images resized to 300x300px with 80% JPEG quality

## Project Structure

```
├── lib/cdk-stack.ts          # CDK stack definition
├── lambda/
│   ├── index.ts              # Lambda function for image resizing
│   ├── Dockerfile            # Docker build for Lambda
│   ├── package.json          # Lambda dependencies
│   └── tsconfig.json         # TypeScript config
└── cdk.json                  # CDK configuration
```

## Setup

1. Install dependencies:
   ```bash
   npm install
   cd lambda && npm install
   ```

2. Build Lambda function:
   ```bash
   cd lambda && npm run build
   ```

3. Deploy CDK stack:
   ```bash
   npm run build
   cdk deploy --require-approval never
   ```

## Usage

Upload an image to the upload bucket:
```bash
aws s3 cp your-image.jpg s3://image-upload-bucket-790633374137/test.jpg
```

Check resized images:
```bash
aws s3 ls s3://image-resized-bucket-790633374137/resized/
```

Download resized image:
```bash
aws s3 cp s3://image-resized-bucket-790633374137/resized/test.jpg resized.jpg
```

## Configuration

Modify these values:
- Resize dimensions: edit `resize(300, 300, ...)` in `lambda/index.ts`
- Lambda timeout/memory: adjust in `lib/cdk-stack.ts`
- JPEG quality: edit `jpeg({ quality: 80 })` in `lambda/index.ts`

## Cleanup

```bash
cdk destroy
```
# lambdaImageResizing
