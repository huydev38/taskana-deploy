# Taskana Argo CD ApplicationSet

This directory defines an Argo CD `ApplicationSet` that generates one
`Application` per service. All generated applications use the same OCI Helm
chart, `app-chart` version `0.1.0`, and load service-specific values from this
Git repository.

Before applying the ApplicationSet:

1. Replace `https://github.com/OWNER/REPOSITORY.git` in
   `applicationset.yaml` with the Git URL Argo CD can access.
2. Update the image repositories, tags, and ingress hosts in the respective
   files under `values/`.
3. Ensure Argo CD has access to the OCI chart at
   `registry-1.docker.io/huydev38/app-chart:0.1.0` and to the Git repository.
   The OCI `repoURL` is written without the `oci://` prefix as required by
   Argo CD's Helm source configuration.
4. Apply the manifests to the cluster where Argo CD is installed:

   ```sh
   kubectl apply -f argocd/applicationset.yaml
   ```

Argo CD creates the destination namespaces and automatically syncs, prunes
removed resources, and self-heals drift.

## Adding a service

Add an entry under `spec.generators[0].list.elements` in
`applicationset.yaml`, then create a matching `values/<name>.yaml` file. The
entry's `name` determines the generated Argo CD Application name and values
file; its `namespace` determines the destination namespace.

The current services are:

| Application | Container/service port | Values file |
| --- | ---: | --- |
| `taskana-backend` | 8080 | `values/taskana-backend.yaml` |
| `taskana-web` | 80 | `values/taskana-web.yaml` |
