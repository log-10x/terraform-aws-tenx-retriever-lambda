# terraform-aws-tenx-retriever-lambda

Deploys the Log10x Retriever to AWS Lambda: keep logs in your own S3 and query them on demand. To run it on EKS, use [`terraform-aws-tenx-retriever`](https://registry.terraform.io/modules/log-10x/tenx-retriever/aws).

## Before you start

- Create the S3 buckets.
- Mirror the published image into your private ECR, as shown under [Image](#image).

## Usage

```hcl
module "retriever" {
  source  = "log-10x/tenx-retriever-lambda/aws"
  version = "~> 3.0"

  name_prefix = "my-retriever"
  # A private ECR URI in the same AWS account as the functions.
  image_uri          = "${data.aws_caller_identity.current.account_id}.dkr.ecr.${var.region}.amazonaws.com/lambda-10x:1.1.38-native"
  source_bucket_name = "my-raw-log-bucket"
  index_bucket_name  = "my-raw-log-bucket" # one bucket for source and index
  index_bucket_path  = "indexing-results/" # required with one bucket; see Recursion guard
  tenx_api_key       = var.tenx_api_key

  source_prefix = "raw/"
  source_suffix = ".log"
}
```

## What it creates

- Four Lambda functions from one image: `indexer`, `query`, `subquery` and `stream`
- Three SQS queues (`index`, `subquery`, `stream`), each with a dead-letter queue that retains messages for 14 days
- An event source mapping from each queue to its function
- An S3 event notification from the source bucket to the index queue, scoped by `source_prefix` and `source_suffix`
- An IAM role shared by all four Lambdas. Narrow policy: read+write+tag to the two S3 buckets, send to the three queues, plus CloudWatch logs.
- A Function URL for `query`, on by default with `AWS_IAM` auth

## Image

AWS Lambda pulls container images only from a private ECR repository in the same AWS account as the function. Copy the published image from Docker Hub or GHCR (`ghcr.io/log-10x/lambda-10x`):

```bash
REGION=us-east-1
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
TAG=1.1.38-native

aws ecr create-repository --repository-name lambda-10x --region $REGION

# The native image is linux/amd64.
docker pull --platform linux/amd64 docker.io/log10x/lambda-10x:${TAG}
docker tag  docker.io/log10x/lambda-10x:${TAG} \
            ${ACCOUNT}.dkr.ecr.${REGION}.amazonaws.com/lambda-10x:${TAG}

aws ecr get-login-password --region $REGION | docker login --username AWS \
  --password-stdin ${ACCOUNT}.dkr.ecr.${REGION}.amazonaws.com

docker push ${ACCOUNT}.dkr.ecr.${REGION}.amazonaws.com/lambda-10x:${TAG}
```

Then pass the private ECR URI to `image_uri`. Pin a version tag; do not use `:latest`.

### Native or JVM

| | `<version>-native` (default) | `<version>` |
|---|---|---|
| `lambda_packaging` | `native` | `jvm` |
| Architectures | x86_64 | x86_64, arm64 |
| Cold start | sub-second | seconds |

To run on arm64, use the JVM image:

```hcl
lambda_packaging = "jvm"
architectures    = ["arm64"]
image_uri        = "<acct>.dkr.ecr.us-east-1.amazonaws.com/lambda-10x:1.1.38"
```

`terraform plan` checks that `lambda_packaging` matches the tag suffix of `image_uri`. For a digest or a custom tag, set `allow_packaging_tag_mismatch = true`.

To build the image from source, build `pipeline/run-lambda/` in the engine repo and push it to your own ECR. For a native arm64 build of your own, set `allow_arm64_native = true`.

## Recursion guard

With one bucket for source and index, set `index_bucket_path` to a path outside `source_prefix`. Index files written inside it would start the indexer again in a loop. The default, `indexing-results/`, is safe beside a prefix such as `raw/`.

Set `source_prefix` as well; when it is empty, the notification covers the whole bucket.

`terraform plan` refuses one bucket with an empty `index_bucket_path`. You can also use two buckets, or set `manage_s3_notification = false` and wire the notification yourself with the queue ARN from the module output.

## Tunables

| Variable | Default | Effect |
|---|---|---|
| `memory_size` | 6144 | Memory in MB. CPU scales linearly with it. 6144 is the measured optimum. |
| `pipeline_shutdown_grace_ms` | 250 | Longest wait for queues to drain on close. Raise it if events are dropped on long, high-throughput runs. |
| `indexer_batch_size` | 1 | SQS batch size for the indexer. 1 is safest. Increase it to trade latency for throughput under backlog. |
| `enable_query_url` | true | Function URL for `POST /retriever/query`. Set false if you front it with API Gateway. |
| `lambda_packaging` | `"native"` | `native` or `jvm`. Also sets the `tenx-retriever-packaging` tag on every resource. |
| `allow_packaging_tag_mismatch` | false | Skips the tag check, for a digest or a custom tag. |
| `architectures` | `["x86_64"]` | One of `["x86_64"]` or `["arm64"]`. |
| `allow_arm64_native` | false | Allows arm64 with a native image you compiled yourself. |
| `ephemeral_storage_mb` | null | Size of `/tmp`, where the stream role stages blobs. Null keeps Lambda's 512 MB. |
| `image_entry_point` / `image_command` | `[]` | Override the image's ENTRYPOINT and CMD. Leave empty for the published images. |

For steady low latency, add [Provisioned Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html) outside this module on the query and stream functions, 3 to 5 instances each.

Leave `JAVA_TOOL_OPTIONS` as the module sets it on both images. The `subquery` function needs it.

## Upgrading

- From v1: rename `runtime_flavor` to `lambda_packaging`, and `allow_flavor_tag_mismatch` to `allow_packaging_tag_mismatch`.
- From v2 or earlier with a JVM image: set `lambda_packaging = "jvm"`, or point `image_uri` at a `-native` tag.

## License

This repository is licensed under the [MIT License](LICENSE).

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. See [pricing](https://www.log10x.com/pricing).
