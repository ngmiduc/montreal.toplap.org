# TOPLAP Montreal

**Code as performance. Sound as experiment.**

The landing page for TOPLAP Montreal, a community exploring live coding, music,
and creative technology.

[Visit the site](https://montreal.toplap.org) · [TOPLAP](https://toplap.org)

## The stack

Built with Vue, Vite, Tailwind CSS, and p5.js. Firebase Hosting serves the
production site.

## Get started

You'll need npm and Node.js `^20.19.0` or `>=22.12.0` (Node 22 is used in CI).

```sh
npm install
npm run dev
```

Open the local URL printed by Vite. Changes reload as you work.

### Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build the production site into `dist/` |
| `npm run preview` | Preview the production build locally |

To preview the production build:

```sh
npm run build
npm run preview
```

## Deployment

GitHub Actions builds pull requests targeting `master` and deploys pushes to
`master` to Firebase Hosting. The workflow uses GitHub OIDC and Google Cloud
Workload Identity Federation (WIF), so it doesn't need a Firebase token or
service-account key in GitHub.

Hosting is already configured to serve `dist/`; there is no need to run
`firebase init hosting`. The workflow also avoids `firebase init hosting:github`,
which provisions a long-lived service-account key.

### First-time CI setup

Run these commands as an administrator of the `toplapmontreal` Google Cloud
project with the Google Cloud CLI installed and authenticated. They create a
dedicated deployer service account and restrict federation to pushes to this
repository's `master` branch. If the resources already exist, use or update them
instead of creating duplicates.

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

The workflow uses the provider resource path and service-account email directly;
these are identifiers, not credentials, so no GitHub secret or variable is
needed for authentication.

Firebase Hosting must be enabled for the project. Pull requests build the site
but do not deploy it.

If authentication fails, check the **Authenticate to Google Cloud** step in
the Actions log for the underlying error. Confirm the WIF provider, its
repository and branch condition, and the service account's
`roles/iam.workloadIdentityUser` binding match the setup above. Newly created
providers and IAM grants can take a few minutes to propagate.
