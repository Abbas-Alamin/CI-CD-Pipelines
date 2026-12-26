# ⚙️ Jenkins Declarative CI Pipeline

Declarative Jenkins pipeline (`jenkins/Jenkinsfile`) that checks out the Flask repository (`app.py`, `Dockerfile`), validates required build artifacts, builds a Docker image tagged with an immutable commit-aware identifier, pushes to Docker Hub (`abbasalamin/myimages`) on `main`, and cleans up sessions and workspace state.

# 🗺️ Module Layout

### jenkins/

* **Jenkinsfile:** Declarative pipeline defining execution guardrails, metadata generation, image build, credential-scoped Docker Hub push, and `post` cleanup.
* **README.md:** Detailed technical reference for stages, tags, credentials, and troubleshooting.

# 🛠️ Pipeline Architecture & Mechanics

* **Execution Guardrails (`options`):**
  * `timestamps()`: Adds timestamps to console logs to spot slow pulls or stuck stages.
  * `disableConcurrentBuilds()`: Prevents overlapping builds from racing on the workspace or tags.
  * `timeout(time: 20, unit: 'MINUTES')`: Aborts hung builds or stalled registry transfers automatically.
  * `buildDiscarder(logRotator(numToKeepStr: '20'))`: Retains the last 20 builds and logs to control disk usage.
* **Metadata & Validation (`Compute Metadata & Validate`):**
  * `git rev-parse --short=7 HEAD`: Captures the 7-character commit SHA (`SHORT_SHA`).
  * `IMAGE_TAG = "${BUILD_NUMBER}-${SHORT_SHA}"`: Ties each image directly to both build number and source commit for traceable rollbacks and GitOps diffs.
  * `test -f Dockerfile && test -f app.py`: Fails fast before spending time pulling or building if required files are missing.
* **Image Build (`Build Image`):**
  * `docker build --pull -t ${IMAGE_REPO}:${IMAGE_TAG} -t ${IMAGE_REPO}:latest .`: Pulls the latest base image layers and tags both the immutable release tag and `latest`.
* **Registry Authentication & Push (`Push to Docker Hub`):**
  * `when { branch 'main' }`: Restricts registry pushes to the `main` branch.
  * `withCredentials([usernamePassword(...)])`: Injects `DH_USER` and `DH_PASS` from `dockerhub-cred` (**Username with password**).
  * `echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin`: Passes credentials over `stdin` rather than CLI arguments, paired with `set +x` / `set -x` to avoid leaking secrets in logs.
* **Cleanup & Observability (`post`):**
  * `success` / `failure`: Prints concise build outcomes with job/build metadata.
  * `always`: Logs out of Docker Hub (`docker logout || true`), removes the local build tag safely without Groovy GString `${...:-...}` collision, and runs `cleanWs()`.

# 📂 Required Configuration & Troubleshooting

## 1️⃣ Credentials
* **Credentials ID:** `dockerhub-cred`
* **Type:** **Username with password** (Docker Hub username + Access Token).
* **Job UI Note:** Keep UI toggles like *Discard old builds* and *Do not allow concurrent builds* off if already governed in `Jenkinsfile` to avoid duplicate rules.

## 2️⃣ Common Issues Encountered
* **Groovy vs. Shell Tag Fallback:** Avoid `${env.IMAGE_TAG:-latest}` inside double-quoted Groovy `sh """..."""` blocks; resolve the fallback in single-quoted shell (`'''...'''`) or inside a `script` block.
* **Slow First Build on `python:latest`:** Large base image layers can make initial pulls take several minutes; prefer a slimmer pinned base image (such as `python:3.12-slim`) for faster CI cycles.
* **Docker Daemon Access:** Ensure the Jenkins execution user/agent has Docker CLI access and socket permissions before running `docker build`.

![Jenkins Sync Status](/docs/jenkins-build-success.png)

# 🚀 Quick Verification

```text
1. Trigger a build on branch: main
2. Confirm "Compute Metadata & Validate" prints <BUILD_NUMBER>-<SHORT_SHA>
3. Confirm "Push to Docker Hub" logs in via stdin and pushes both tags
4. Confirm "post.always" logs out and cleans the workspace
