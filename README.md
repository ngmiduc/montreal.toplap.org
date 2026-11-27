# TOPLAP Montreal

Live-coding website for TOPLAP Montreal.

## Requirements

- Node.js `20.19+` or `22.12+`
- npm

## Development

Install dependencies with `npm install`, then start the Vite development server:

```sh
npm run dev
```

## Build and deploy

Create a production build with `npm run build`. Vite writes the deployable site
to `dist/`, which is the Firebase Hosting directory configured for this project.

## GitHub Actions deployment

The workflow in `.github/workflows/firebase-hosting.yml` builds pull requests
targeting `master` and deploys pushes to `master`. Production deployments use
GitHub OIDC with Google Cloud Workload Identity Federation; no Firebase token or
service-account key is stored in GitHub.

Hosting is already configured as a static Vite build in `firebase.json`, so
there is no need to rerun `firebase init hosting`. The workflow builds `dist/`
and deploys it directly; `firebase init hosting:github` is also intentionally
not used because it provisions a long-lived service-account key.

### One-time Google Cloud setup

Run these commands as an administrator of the `toplapmontreal` Google Cloud
project. They create a dedicated deployer service account and restrict identity
federation to pushes to this repository's `master` branch:

```sh
gcloud services enable iam.googleapis.com iamcredentials.googleapis.com sts.googleapis.com firebasehosting.googleapis.com \
  --project=toplapmontreal

gcloud iam service-accounts create github-hosting-deploy \
  --project=toplapmontreal \
  --display-name="GitHub Actions Firebase Hosting deployer"

gcloud projects add-iam-policy-binding toplapmontreal \
  --member="serviceAccount:github-hosting-deploy@toplapmontreal.iam.gserviceaccount.com" \
  --role="roles/firebasehosting.admin"

gcloud iam workload-identity-pools create github-actions \
  --project=toplapmontreal \
  --location=global \
  --display-name="GitHub Actions"

gcloud iam workload-identity-pools providers create-oidc github \
  --project=toplapmontreal \
  --location=global \
  --workload-identity-pool=github-actions \
  --display-name="GitHub repository" \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository" \
  --attribute-condition="assertion.repository == 'ngmiduc/montreal.toplap.org' && assertion.ref == 'refs/heads/master' && assertion.event_name == 'push'"

gcloud iam service-accounts add-iam-policy-binding \
  github-hosting-deploy@toplapmontreal.iam.gserviceaccount.com \
  --project=toplapmontreal \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/49097917902/locations/global/workloadIdentityPools/github-actions/attribute.repository/ngmiduc/montreal.toplap.org"
```

In the GitHub repository, add these Actions **variables** under **Settings >
Secrets and variables > Actions > Variables**:

- `GCP_WORKLOAD_IDENTITY_PROVIDER`:
  `projects/49097917902/locations/global/workloadIdentityPools/github-actions/providers/github`
- `GCP_SERVICE_ACCOUNT`:
  `github-hosting-deploy@toplapmontreal.iam.gserviceaccount.com`

The Firebase project must have Hosting enabled. The deploy workflow intentionally
runs only on pushes to `master`; pull requests build the site but do not deploy.
