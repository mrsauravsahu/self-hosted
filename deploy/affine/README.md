# AFFiNE chart

- Source: Saurav's kube-homelab, branch `feat/affine-install`. Runs at home on k3s.
- Ported for Colima or microk8s. Not run on a cluster yet.
- Pods: AFFiNE, Postgres (pgvector), Redis. One namespace.
- Migrations run at start (`self-host-predeploy`), same as homelab.

## Install

```bash
helm install affine ./deploy/affine -n affine --create-namespace \
  --set postgres.password='<strong-password>'
```

- Password with `@ : / ?` breaks the DB URL. Use letters and digits, or make secret `affine-postgres` (keys `password`, `url`) by hand and skip `--set`.
- Colima: add ingress-nginx first, or use `kubectl port-forward svc/affine 3010`.
- microk8s: `ingress` addon gives class `nginx` under the name `public`. Set `ingress.className=public` if `nginx` doesn't match.

## Not done

- Keycloak login: set OIDC in AFFiNE's config or admin panel. Not in the chart.
- Image tag `stable`: pin before real use.
