# New Service in 5 Minutes

A developer fills in a short form. A few minutes later their app is running on Kubernetes,
with the safe settings already built in. They never write any Kubernetes YAML.

```
fill in the form -> pull request -> someone merges it -> Argo CD deploys it
```

## What every service gets

I didn't pick these settings from a list. I broke an app on purpose in
[break-my-platform](https://github.com/Aishwaryasaid/break-my-platform) and kept what stopped users from noticing.

| Setting | What it protects against |
|---|---|
| At least 2 pods | One pod dying |
| Pods spread across nodes, where possible | One node going away |
| PodDisruptionBudget | A node being emptied |
| Readiness probe | Traffic reaching an app that is still starting |
| 5 second shutdown delay | Errors during a release |
| Fixed image version, never `latest` | Not knowing what is running |

One pod, or an image without a fixed version, is refused before it reaches the cluster.

## How it works

- `services/` has one small file per app.
- `chart/` turns that file into a Deployment, a Service and a PodDisruptionBudget.
- `argocd/platform.yaml` watches `services/` and creates one Argo CD app per file.

Git is the only way in. If someone changes the cluster by hand, Argo CD changes it back.
If a file is deleted from Git, the app is removed.

## Set it up

You need Docker, [kind](https://kind.sigs.k8s.io) and kubectl. If you fork this repo, change the
repo address in `argocd/platform.yaml` to yours.

```bash
kind create cluster --name platform
kubectl create namespace services
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait -n argocd --for=condition=Available deployment --all --timeout=300s
kubectl apply -f argocd/platform.yaml
```

To let the form open pull requests: Settings -> Actions -> General ->
"Allow GitHub Actions to create and approve pull requests".

## Add a service

Actions -> New service -> Run workflow. Fill in the form, then merge the pull request it opens.

## Limits

- This is a lab project that runs on one laptop.
- Services are only reachable from inside the cluster.
- There are no secrets or databases yet.

## Next

- A web address for each service
- A dashboard for each service
- Running the drills from break-my-platform on every new service
