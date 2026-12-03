# AI Image & Video Recognition on AWS (Amazon Rekognition)

A serverless, event-driven application that analyzes images and videos with **Amazon Rekognition** and shows the detected labels in a web interface. The whole infrastructure is created with **Terraform**.

> Built while following a hands-on AWS course. I deployed it, tested it with my own files, fixed the problems I ran into, and documented what I learned (see [Problems and solutions](#problems-and-solutions)).

---

## Features

- **Image analysis:** label detection (objects, people, scenes) with a confidence score and bounding boxes drawn over the image.
- **Video analysis:** asynchronous label detection with a timestamp for each label.
- **Event-driven:** uploading a file triggers the processing automatically, with no server to manage.
- **Infrastructure as code:** 30 AWS resources created and destroyed with Terraform.
- **Web interface:** responsive UI, drag and drop upload, results table and PDF report.

---

## Architecture

```mermaid
flowchart LR
    U[User] --> F[Frontend]
    F -->|POST /upload| API[API Gateway]
    API --> LU[Lambda Upload]
    LU -->|input/| S3[(Amazon S3)]
    S3 -->|event on input/| LP[Lambda Process]
    LP <-->|image: detect_labels| R[Amazon Rekognition]
    LP -->|output/| S3
    LP -.->|video: start_label_detection| R
    R -.->|job finished| SNS[Amazon SNS]
    SNS --> LR[Lambda Result]
    LR -->|output-video/| S3
    F -.->|polls the JSON result| S3
```

| Service | Role in the project |
|---|---|
| **API Gateway (HTTP API)** | Public entry point. Exposes `POST /upload` and invokes Lambda Upload. |
| **Lambda Upload** | Decodes the file, gives it a unique name and stores it in `input/`. |
| **Amazon S3** | One bucket. Prefixes `input/`, `output/` and `output-video/` act as folders. |
| **Lambda Process** | Triggered by S3 when a file lands in `input/`. Decides if it is an image or a video. |
| **Amazon Rekognition** | Detects labels. Synchronous for images, asynchronous for videos. |
| **Amazon SNS** | Rekognition publishes a message here when a video analysis finishes. |
| **Lambda Result** | Invoked by SNS. Fetches the video results from Rekognition and stores them in `output-video/`. |
| **IAM** | Execution role for the Lambdas and a role that lets Rekognition publish to SNS. |
| **Terraform** | Creates all of the above. |

### How a file moves through the system

**Image (synchronous)**

1. The browser sends the file to `POST /upload`.
2. Lambda Upload saves it as `input/upload-<uuid>.<ext>`.
3. S3 invokes Lambda Process, which calls `detect_labels` and waits for the answer.
4. Lambda Process saves `output/upload-<uuid>.json`.
5. The frontend polls that URL until the JSON exists and renders the table and bounding boxes.

**Video (asynchronous)**

1. Same upload step as above.
2. Lambda Process calls `start_label_detection`. It does not wait. It receives a `JobId` and stores it as `output-video/upload-<uuid>.jobid`.
3. When Rekognition finishes, it publishes a message to the SNS topic.
4. SNS invokes Lambda Result, which calls `get_label_detection` with that `JobId`.
5. Lambda Result saves `output-video/upload-<uuid>.json`, and the frontend picks it up.

### Design decisions

- **Three Lambdas instead of one.** Each has one responsibility and a different trigger: API Gateway invokes Upload, S3 invokes Process, SNS invokes Result. Each one also gets its own CloudWatch log group and can be changed independently.
- **SNS for videos.** Video analysis takes long, so Process does not wait for it. Rekognition notifies SNS when it is done, which avoids paying for a Lambda that sits idle.
- **Separate output prefixes.** The S3 trigger only listens to `input/`. Results are written to `output/` and `output-video/`, so a result never triggers Lambda Process again (which would create an infinite loop). Lambda Process also ignores any key that does not start with `input/`.
- **Rekognition publishes to SNS, not the Lambda.** That is why a dedicated IAM role exists for Rekognition, and why Lambda Process needs `iam:PassRole` to hand that role over.
- **JSON results.** Rekognition already returns structured data (labels, confidence, bounding boxes), and the browser can read JSON natively.

> The original course diagram draws an arrow from Lambda Process to SNS. In reality, Lambda Process only starts the job and Rekognition is the one that publishes to SNS. The diagram above reflects that.

---

## Project structure

```
.
├── infraestructura/          # Terraform
│   ├── main.tf               # Lambdas, triggers, permissions, module wiring
│   ├── variables.tf
│   ├── outputs.tf            # api_upload_endpoint, s3_url
│   ├── lambda/               # index_upload.py, index_process.py, index_video_result.py
│   ├── api_gateway/          # HTTP API, route, CORS
│   ├── iam/                  # Lambda execution role and policies
│   ├── s3/                   # Bucket, CORS, public-read policy for results
│   └── sns/                  # Topic and the role Rekognition uses to publish
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   ├── config.js             # generated by deploy.sh
│   └── images/logo.png
└── deploy.sh                 # one-command deployment
```

---

## Requirements

- [Terraform](https://developer.hashicorp.com/terraform/install)
- [AWS CLI v2](https://aws.amazon.com/cli/), configured with `aws configure` (region `us-east-1`)
- An IAM user with enough permissions to create S3, Lambda, SNS, IAM and API Gateway resources
- Node.js **or** Python 3, only to serve the frontend locally

Check that you are connected to the right account before deploying:

```bash
aws sts get-caller-identity
```

---

## Deployment

### Full deployment

```bash
./deploy.sh
```

The script:

1. Checks that Terraform and the AWS CLI are installed and configured.
2. Runs `terraform init` and `terraform apply -auto-approve` (30 resources).
3. Reads the Terraform outputs and rewrites `frontend/config.js` with the real API and bucket URLs.
4. Starts a local web server.

> **Note:** `-auto-approve` means Terraform will not ask for confirmation.

### Windows (Git Bash) adjustments

The original script needed two changes to run on my machine (details in [Problems and solutions](#problems-and-solutions)):

- Git Bash has no `zip` command, so I replaced the `package_lambda_functions` call in the main flow with `mkdir -p infraestructura/build`. Terraform already zips the Lambdas with `archive_file`.
- If Python is not installed, serve the frontend with Node instead:

```bash
cd frontend
npx http-server -p 8000
```

### Infrastructure only

```bash
cd infraestructura
terraform init
terraform apply
```

### Frontend only (infrastructure already deployed)

```bash
cd frontend
npx http-server -p 8000        # or: python3 -m http.server 8000
```

---

## Usage

1. Open `http://localhost:8000`.
2. Select or drag an image or an MP4 video.
3. Click **Analyze** once. Reload the page (`F5`) before analyzing another file.
4. Images show results in a few seconds. Videos can take **several minutes**; keep the tab open.

### Supported formats

| Type | Accepted by the backend |
|---|---|
| Image | `jpg`, `jpeg`, `png` |
| Video | `mp4` (H.264) |

The UI recommends files under **2 MB**. Anything else (for example `webp`, `avif`, `gif`) is stored as `.bin` and is **not analyzed**.

---

## Test results

**Processing times (my runs)**

| Input | Time to result |
|---|---|
| Image | about 2 to 3 seconds (Lambda Process ran in under 1 second) |
| 6-second MP4 video | about 12 to 13 minutes (Rekognition job queue plus SNS notification) |

**Examples**

| File | Labels detected (confidence) |
|---|---|
| Photo of a eucalyptus park | Outdoors 100%, Woodland 100%, Tree Trunk 99.6%, Garden 98.6%, Jungle 96.5% |
| Illustrated educational poster | Book, Comics, Publication (100%), Ball (99%), Person, Soccer Ball |
| 6-second video of a rainy street | Rain 99.5%, Car 62.7%, Person 61.2%, Outdoors 53.9% (96 label entries in total) |

Rekognition is trained mainly on real photographs. On the cartoon poster it correctly recognized the type of document, but also returned a wrong label (*Baboon*) for the drawn characters.

On the video, the labels that are really there (*Rain*) came back with very high confidence, while doubtful ones such as *Weapon* or *Knife* appeared with only 50 to 63%. The reason is in the code: `detect_labels` (images) uses `MinConfidence=75`, but `start_label_detection` (videos) sets no minimum, so Rekognition applies its default of 50%. Also, the 96 entries are not 96 different objects: the same label is repeated at different timestamps.

## Evidence (screenshots)

All taken from my own deployment in `us-east-1`.

### 1. Deployment

**`terraform init`**

![terraform init](docs/screenshots/terraform-init.JPG)

**`terraform apply`: 30 resources created, with the outputs**

![terraform apply](docs/screenshots/terraform-apply.JPG)

### 2. Resources in the AWS console

**S3 bucket with its prefixes**

![S3 bucket](docs/screenshots/s3-bucket.JPG)

**`input/`: uploaded files (the `.bin` is the unsupported AVIF image)**

![S3 input](docs/screenshots/s3-input.JPG)

**`output/`: one JSON per analyzed image**

![S3 output](docs/screenshots/s3-output.JPG)

**`output-video/`: `.jobid` and `.json` for each video**

![S3 output-video](docs/screenshots/output-video-json.JPG)

**The three Lambda functions (Python 3.12)**

![Lambda functions](docs/screenshots/lambda-functions.JPG)

**API Gateway: HTTP API and the `POST /upload` route**

![API Gateway list](docs/screenshots/upload-api.JPG)

![API Gateway routes](docs/screenshots/api-gateway-routes.JPG)

**SNS topic used by Rekognition**

![SNS topic](docs/screenshots/sns-topic.JPG)

### 3. Logs (CloudWatch)

**Lambda Process: image analysis saved to `output/`**

![CloudWatch process](docs/screenshots/cloudwatch-process.JPG)

**Lambda Result: video job `SUCCEEDED`, result saved to `output-video/`**

![CloudWatch video result](docs/screenshots/cloudwatch-video-result.JPG)

### 4. Frontend

**Home page**

![Frontend home](docs/screenshots/localhost.8000.JPG)

**Image analysis with bounding boxes and labels**

![Frontend image result](docs/screenshots/frontend-image-result.JPG)

**Video analysis with labels, confidence and timestamps**

![Frontend video result](docs/screenshots/frontend-video-result.JPG)

### 5. Cleanup

**`terraform destroy`: 30 resources destroyed**

![terraform destroy](docs/screenshots/terraform-destroy.JPG)

---

## Problems and solutions

### 1. `deploy.sh` stopped silently while packaging the Lambdas

- **Symptom:** the script ended right after "Packaging Lambda functions", with no error message.
- **Cause:** the script uses `zip`, which Git Bash on Windows does not include. `set -e` stops the script on any error, and the error output was hidden by `> /dev/null`.
- **Solution:** replaced that step with `mkdir -p infraestructura/build`. Terraform already packages the Lambdas with `archive_file`.

### 2. `ERR_CONNECTION_REFUSED` on `localhost:8000`

- **Symptom:** the browser could not open the frontend.
- **Cause:** the script could not start its Python web server, because Python was not really installed (only the Windows Store shortcut).
- **Solution:** served the frontend with Node: `npx http-server -p 8000`.

### 3. An image stayed on "Processing" forever

- **Symptom:** the page never showed results, and `input/` contained a `.bin` file with no matching JSON in `output/`.
- **Cause:** the image was **AVIF**. Lambda Upload only accepts jpg, jpeg, png and mp4, so it saved the file as `.bin` and Lambda Process ignored it.
- **Solution:** converted the image to JPG/PNG.

### 4. A 42 MB video could not be uploaded

- **Symptom:** the frontend offered to compress the video automatically.
- **Cause:** that compression produces WebM, which the backend does not accept.
- **Solution:** re-encoded it to a 1 MB MP4 with ffmpeg (6 seconds, 480 px wide, no audio) before uploading.

### 5. "Results file was not available in time" for videos

- **Symptom:** the frontend showed an error, but the JSON appeared in S3 minutes later.
- **Cause:** the frontend polled 150 times every 2 seconds (5 minutes), and Rekognition took about 13 minutes.
- **Solution:** increased the attempts in `app.js` to 600 (about 20 minutes).

### 6. The Analyze button stayed disabled

- **Symptom:** after one analysis the button could not be clicked again.
- **Cause:** `app.js` disables the button on submit and never re-enables it.
- **Workaround:** reload the page (`F5`) before each new analysis. A proper fix is listed under future improvements.

---

## Known limitations and future improvements

**Security**

- Replace `AmazonS3FullAccess` and `AmazonRekognitionFullAccess` with **least-privilege** policies (only `GetObject`/`PutObject` on this bucket and the Rekognition actions that are used).
- The result prefixes are publicly readable and the policy rules overlap. Restrict them (for example pre-signed URLs or CloudFront).
- CORS allows `*` on the bucket and on the API. Restrict it to the frontend domain.

**Functionality**

- Large videos: API Gateway and Lambda have payload limits (Lambda synchronous payload is 6 MB). Use **pre-signed S3 URLs** so the browser uploads directly to S3.
- The frontend polls every 2 seconds. A push mechanism (WebSockets) or an email/SNS notification would be better for long video jobs.
- Video analysis does not set `MinConfidence`, so Rekognition uses its default (50%), unlike images (75%).
- Show a clear message when a file format is not supported instead of waiting forever.
- Re-enable the Analyze button after each analysis, and add the `analyzeNewBtn` / `uploadArea` elements that `app.js` expects but `index.html` does not have.
- Store the Terraform state in a remote backend (S3 + locking) instead of locally.

---

## Cleanup

Always destroy the resources when you finish, and take your screenshots first (the bucket contents and the URLs are deleted too).

```bash
cd infraestructura
terraform destroy
```

Expected result: `Destroy complete! Resources: 30 destroyed.`

---

## Security notes

- Never commit `.terraform/`, `terraform.tfstate*`, `terraform.tfvars` with secrets, or AWS access keys. Add them to `.gitignore`.
- Cover your AWS account ID (it appears in ARNs and in the console) before publishing screenshots.

---

## Troubleshooting

| Symptom | What to check |
|---|---|
| Nothing appears after uploading | Open CloudWatch and read `/aws/lambda/lambda-process`. Look for `[ERROR]` or `[WARN] Unsupported file type`. |
| A file in `input/` ends with `.bin` | The format is not supported. Use jpg, jpeg, png or mp4. |
| Video results never arrive | Check for a `.jobid` in `output-video/`, then read `/aws/lambda/lambda-video-result`. Confirm the job status with `aws rekognition get-label-detection --job-id <id> --max-results 1 --query "{Status:JobStatus,Msg:StatusMessage}"`. |
| `Failed to fetch` | Reload with `F5` and select the file again (the browser loses it if it was moved or renamed). Open the browser console (`F12`) for the exact error. |
| AWS CLI errors | Run `aws configure` and verify with `aws sts get-caller-identity`. |
| Terraform errors | Run `terraform init` inside `infraestructura/`. An `AccessDenied` error means the IAM user lacks permissions. |
| Port 8000 busy | Use another port: `npx http-server -p 8001`. |

---

## Credits

Original course project developed by BlockStellart. Deployed, tested, documented and improved by me as part of my AWS learning path.