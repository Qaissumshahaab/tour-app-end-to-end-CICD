# Shimaal Tours & Treks

> A responsive travel website for exploring Northern Pakistan, with an automated CI/CD path from a GitHub commit to a Kubernetes deployment.

This repository brings together the React app, GitHub Actions checks, a container build, Kubernetes manifests, and Argo CD configuration. The pipeline checks changes before they are released; a successful push to `main` publishes the container image to GitHub Container Registry (GHCR), and Argo CD keeps the cluster aligned with the manifests in this repository.

## At a glance

- **Website:** Home, destinations, tour packages, gallery, and booking inquiry pages.
- **Frontend:** React, Vite, React Router, Tailwind CSS, and Framer Motion.
- **CI:** GitHub Actions runs code-quality checks, tests, builds, and security scans.
- **Container:** Multi-stage Docker build; Nginx serves the static site as a non-root user on port `8080`.
- **Deployment:** Kubernetes on a three-node Kind cluster, managed from Git with Argo CD.
- **Image publishing:** Successful pushes to `main` publish commit-SHA and `latest` tags to GHCR.

## How the CI/CD automation works

The workflow is split into **validation**, **image publishing**, and **deployment reconciliation**. Pull requests and branch pushes validate the app; only a push to `main` publishes an image. Argo CD then watches the `main` branch's Kubernetes manifests and applies changes to the cluster.

### Branch and pull request behavior

| Event                         | What happens                                                                                                  |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Pull request targeting `main` | Runs the validation and scan jobs. It does not publish an image.                                              |
| Push to `test`                | Runs validation. If it succeeds, the auto-PR workflow opens (or reuses) a pull request from `test` to `main`. |
| Push to `main`                | Runs validation, builds and scans the image, then publishes it to GHCR as both the commit SHA and `latest`.   |
| Argo CD sync                  | Watches `main` at `k8s/manifests`; automated sync applies the desired state and self-heals drift.             |

The auto-PR workflow runs after a successful **push** CI run on `test`; it does not merge the pull request. Review and merge remain a human decision. GitHub requires a `workflow_run` workflow to exist on the repository's default branch for that trigger to run.

### Checks and scans

The `Application CI` workflow performs these checks before publishing:

| Check                                                 | Why it runs                                                                                                                                        |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Gitleaks                                              | Detects secrets committed to the repository.                                                                                                       |
| Trivy filesystem scan (`vuln`, `secret`, `misconfig`) | Checks repository files for vulnerabilities, secrets, and configuration issues. High and critical findings with available fixes fail the workflow. |
| `npm audit --audit-level=high`                        | Fails on high-severity or higher npm dependency advisories.                                                                                        |
| Oxlint                                                | Checks the application code and React rules.                                                                                                       |
| Vitest                                                | Runs the project's automated tests.                                                                                                                |
| Vite production build                                 | Confirms the frontend can be built for release.                                                                                                    |
| SonarQube Cloud                                       | Adds static analysis of `src` using `sonar-project.properties`.                                                                                    |
| Trivy image scan (`vuln`, `secret`)                   | Scans the built container before it is published; high and critical findings with available fixes fail the workflow.                               |

The workflow also uses npm caching and cancels older runs for the same branch or pull request when a newer commit arrives.

### Image release and update path

On a successful push to `main`, CI logs in to GHCR with the workflow token and publishes:

```text
ghcr.io/qaissumshahaab/tour-app-end-to-end-cicd:<commit-sha>
ghcr.io/qaissumshahaab/tour-app-end-to-end-cicd:latest
```

The repository name is lowercased for the image reference. CI also captures and reports the registry digest, which identifies the exact image content.

`ArgoCD/image-updater.yaml` configures Argo CD Image Updater to watch the `my-app` application and the GHCR image, using the `digest` update strategy. Its `argocd` write-back method updates the Argo CD application rather than committing a change to Git. The comments in that file explain the choice: because application source and deployment manifests share this repository, a bot-generated Git commit could trigger CI again. This file configures the updater resource; it does **not** install the Image Updater controller or its CRD. Those must be installed in the cluster first, and the controller must be able to read the image from GHCR.

## Deploying with Kind and Argo CD

### Prerequisites

- Docker, `kind`, and `kubectl`
- A successful `main` CI run that has published the app image to GHCR
- Argo CD installed in the cluster
- Argo CD Image Updater and its CRD installed if you want the image-updater resource to be active
- GHCR credentials configured in the cluster if the package is private

### Create the local cluster

From the repository root:

```sh
kind create cluster --name northern-tours --config k8s/kind-config.yaml
kubectl cluster-info --context kind-northern-tours
```

The Kind config creates one control-plane node and two worker nodes. Argo CD itself is an installation prerequisite, not installed by the files in this repository.

### Register the application with Argo CD

Once Argo CD is installed and `kubectl` is pointed at the Kind cluster, apply the project and application:

```sh
kubectl apply -f ArgoCD/app-project.yaml
kubectl apply -f ArgoCD/application.yaml
```

Apply the image updater resource after its CRD/controller has been installed:

```sh
kubectl apply -f ArgoCD/image-updater.yaml
```

The `cicd-tour-app-argocd` AppProject limits the source repository and destination namespace. The `my-app` Application reads `k8s/manifests` from the `main` branch and deploys to the cluster's `default` namespace. Automated sync is enabled with pruning and self-healing, so Argo CD removes resources deleted from Git and corrects live drift.

The Kustomize entry point at `k8s/manifests/kustomization.yaml` includes the Deployment, Service, and Ingress. The Deployment requests two replicas and applies container hardening: non-root execution, a read-only root filesystem, dropped Linux capabilities, no privilege escalation, and temporary writable volumes for Nginx.

### Open the app with port forwarding

The app listens on port `8080` in each pod. Its ClusterIP Service exposes port `3002` and forwards traffic to the pod's `8080`. To reach that Service from your computer:

```sh
kubectl -n default port-forward svc/tour-app-service 3002:3002
```

Keep that command running and open [http://localhost:3002](http://localhost:3002). `kubectl port-forward` creates a temporary local tunnel to the Kubernetes Service; it does not change the Service to a public or host port. Stop the tunnel with **Ctrl+C**.

### Open the Argo CD UI

Forward the Argo CD server's HTTPS service port to a local port:

```sh
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Keep the command running and visit [https://localhost:8080](https://localhost:8080). With the standard initial Argo CD installation, sign in as `admin` and retrieve the initial password from the `argocd-initial-admin-secret` Secret in the `argocd` namespace. Replace the initial password according to your cluster's security policy.

### Ingress and Kind networking

The Ingress manifest declares the NGINX ingress class and the host `3.106.182.152.nip.io`(fake). The checked-in Kind config does not define `extraPortMappings`, and the repository does not install an ingress controller. Therefore, those files alone do not make that Ingress reachable from your machine on ports 80 or 443. To use Ingress locally, install a compatible ingress controller and configure Kind host-port mappings and a hostname that resolves to your local ingress endpoint. For a simple local check, use the Service port-forward above.

## Run the app locally

Use Node.js 22 (the version used in CI) and npm:

```sh
npm ci
npm run dev
```

Vite prints the local development URL. To run the same checks used by CI:

```sh
npm run lint
npm test
npm run build
```

## Project layout

| Path                               | Purpose                                                                                                   |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `src/pages/`                       | Route pages: home, destinations, packages, gallery, and contact.                                          |
| `src/components/`                  | Shared navigation, footer, cards, logo, and motion/presentation components.                               |
| `src/components/interactive/`      | Interactive road, route planner, cable car, and draggable gallery experiences.                            |
| `src/data/content.js`              | Local destination, package, gallery, and testimonial content.                                             |
| `src/hooks/usePerfMode.js`         | Reduces visual effects for reduced-motion preferences, lower-powered devices, or constrained connections. |
| `src/test/` and `src/App.test.jsx` | Vitest setup and the app render smoke test.                                                               |
| `.github/workflows/`               | CI checks, image publishing, and test-to-main pull request automation.                                    |
| `ArgoCD/`                          | AppProject, Application, and Image Updater configuration.                                                 |
| `k8s/`                             | Kind cluster shape and Kubernetes Deployment, Service, Ingress, and Kustomize files.                      |
| `Dockerfile`                       | Multi-stage Vite build and unprivileged Nginx runtime image.                                              |
| `vite.config.js`, `.oxlintrc.json` | Frontend build, test, and lint configuration.                                                             |
| `sonar-project.properties`         | SonarQube Cloud project and source configuration.                                                         |
| `vercel.json`                      | Static-site build settings, SPA fallback, and asset caching headers for Vercel.                           |
| `public/`                          | Static public assets, including the favicon.                                                              |

## Architecture decision: single-repo vs. two-repo GitOps

This project deliberately keeps the application, CI workflows, Kubernetes manifests, and Argo CD configuration in one repository. That makes the project easier to clone, understand, and run as a solo project, but it is not the same as keeping every deployed image version in Git. The release handoff here is a conscious compromise between low setup friction and a fully Git-recorded deployment history.

### How releases move through this repository

1. A push to `main` runs validation, builds and scans the container, then publishes it to GHCR with both the full commit SHA and the `latest` tag. The commit-SHA tag connects the build to its source commit.
2. Argo CD Image Updater watches `ghcr.io/qaissumshahaab/tour-app-end-to-end-cicd:latest` using the `digest` strategy. `latest` is a stable tag name for the updater to inspect; its digest changes as new images are published.
3. Image Updater uses the `argocd` write-back method. It records the selected image override on the live `my-app` Argo CD Application instead of committing an image change to this repository.
4. Argo CD continues to read the Kubernetes manifests from `k8s/manifests` on `main`, while the live Application override selects the image digest to deploy.

This setup requires Argo CD Image Updater (including its CRD) to be installed in the cluster and able to read the GHCR package. The checked-in `ArgoCD/image-updater.yaml` defines the updater resource; it does not install the controller.

**Rollback implication:** `git revert` changes repository history; it does not clear or roll back the image override already stored on the live Argo CD Application. Reverting an application commit may cause CI to build and publish another image, which Image Updater could select later, but that is a new image update—not a guaranteed return to the exact digest that was running before. To restore that exact version, the Application's selected digest must be set back explicitly (or the deployment must be managed through Git-tracked image versions).

### Why use `argocd` write-back in a single repository?

If Image Updater used Git write-back here, an image update would create a commit in the same repository that contains the application and its CI workflows. Depending on the workflow triggers and path filters, that bot commit could start CI again, even though no application source changed. Preventing that loop would require carefully designed path filters, commit-skip rules, or equivalent workflow safeguards.

Using `argocd` write-back avoids putting automated image updates into the application repository and therefore avoids that CI feedback loop without adding a second repository. The cost is that the selected image digest is live cluster state on the Argo CD Application, rather than a commit in Git. The repository's Kubernetes manifests still describe the application structure and its default `latest` image reference, but Git alone does not capture every image rollout.

### What a two-repository setup would look like

In a two-repository design, the application repository would hold the source code and CI, while a separate GitOps repository would hold the Kubernetes manifests and Argo CD configuration. After building and scanning an image, application CI could update the GitOps repository's image tag—either by committing directly or by opening a pull request. Argo CD would then deploy the tag from Git. With this approach, a unique immutable tag such as `sha-<short-sha>` is preferable to a moving `latest` tag: the GitOps commit explicitly identifies the image version.

This design separates application changes from deployment changes. It also lets a team give the GitOps repository its own reviewers, branch protections, and promotion process. For example, CI could update a development environment automatically, while promoting the same image to production requires a reviewed pull request. The trade-off is the extra repository, access configuration, automation, and coordination between the two repositories.

Also `git revert` can be used to rollback in two-repo setup as image tags are directly commited to git if used git write-back in argocd.

### Comparison

| Concern                  | This repository: single repo                                                                                                                                                                              | Two-repository setup (`app` + `gitops`)                                                                                         |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Repository boundary      | App source, CI, `k8s/`, and `ArgoCD/` share one history.                                                                                                                                                  | App source and CI live in `app`; manifests and Argo CD configuration live in `gitops`.                                          |
| Release handoff          | Image Updater watches GHCR for a digest change and writes the override to the live Argo CD Application.                                                                                                   | App CI updates the image tag in `gitops`, usually by commit or pull request.                                                    |
| Image reference          | CI publishes `<commit-sha>` and `latest`; the updater tracks the digest behind `latest`.                                                                                                                  | A unique immutable tag such as `sha-<short-sha>` can be recorded directly in Git.                                               |
| Moving parts             | Requires the Image Updater controller, its CRD, and registry access from the cluster.                                                                                                                     | Requires cross-repository credentials and an update workflow; a CI-driven handoff does not need Image Updater for polling.      |
| Source of truth          | Manifests are in Git, but the selected digest override is on the live Argo CD Application.                                                                                                                | Git records both the manifests and the selected image tag.                                                                      |
| Rollback and audit trail | Git history does not show every image rollout. A `git revert` of app or manifest changes does not itself roll back the live image override; the override must also be changed or reset.                   | Reverting the GitOps commit restores the previous manifest and image tag together, with the change visible in Git history.      |
| Cluster rebuild          | Reapplying this repository's manifests restores the declared `latest` reference, not necessarily the exact digest that was running. The updater may select the digest currently published under `latest`. | Reapplying the GitOps repository restores the image tag recorded in Git, assuming that image remains available in the registry. |
| CI loop prevention       | Image updates stay out of this repository, avoiding a bot commit that could trigger app CI.                                                                                                               | GitOps commits do not trigger app CI when the repositories and workflow triggers are separated.                                 |
| Access control           | One repository and its branch rules cover both app and deployment changes.                                                                                                                                | The GitOps repository can have separate reviewers, permissions, and branch-protection rules.                                    |
| Environment promotion    | Deployment edits share the app repository, so release and environment changes need deliberate review practices.                                                                                           | Separate environment paths or branches can support promotion by pull request, such as `dev` to `prod`.                          |
| Onboarding               | One checkout contains the app, pipeline, manifests, and Argo CD configuration.                                                                                                                            | Contributors need access to and familiarity with both repositories.                                                             |

### Trade-offs accepted for this project

- **Traceability, but not a Git-only deployment record:** Argo CD and the running workload can be inspected to identify the selected image and its digest, and the published commit-SHA tag links an image to source. However, `git log` in this repository does not record every automatic digest rollout.
- **A mutable tag used deliberately:** `latest` is present as a stable name for digest tracking, not as a recommendation to deploy mutable tags in every environment. The digest is what identifies the image content selected by the updater.
- **A cluster-side dependency:** Automatic image updates depend on Image Updater being installed, configured, and able to read GHCR. Without it, Argo CD still reconciles the manifests in Git, but it does not perform this automatic digest update.
- **A Git revert is not an image rollback:** Reverting an app or manifest commit does not itself change the digest override stored on the live Application. For an exact rollback, explicitly restore the prior digest; a source revert that triggers a new build is a new release, not restoration of the previous image.
- **Rebuilds do not guarantee the previous image:** Since the live override is not committed to Git, recreating the cluster from this repository alone may deploy whichever digest `latest` points to at that time, rather than the exact image that was previously running.
- **Simpler onboarding and operations for this project's scale:** Keeping everything together avoids coordinating two repositories and is a practical choice for a solo project. The split-repository model becomes more attractive when independent deployment approvals, reliable Git-based rollbacks, exact environment promotion, or a team-wide audit trail are more important than minimizing setup.

The two-repository design is a valid alternative, not a universally better one. This project chooses the single-repository model to keep the end-to-end example approachable, while documenting that its live image override is not fully represented by Git. If deployment history, promotion controls, or exact rebuild reproducibility become requirements, moving manifests and Argo CD configuration to a dedicated GitOps repository would make the release handoff and deployed version explicit in Git.
