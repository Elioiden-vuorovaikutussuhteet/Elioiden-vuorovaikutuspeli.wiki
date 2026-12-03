# Changing the Admin Password

## What you need
- bcrypt (comes with source codes dependencies, see [Getting Started](https://github.com/Elioiden-vuorovaikutussuhteet/Elioiden-vuorovaikutuspeli/wiki#getting-started))
- openshift [`oc` CLI](https://docs.openshift.com/container-platform/latest/cli_reference/openshift_cli/getting-started-cli.html) installed.
- university account that has access and rights to the openshift project
- For above use "oc auth can-i update secrets -n eliopeli" the check if you have rights
- Be in university network (e.g. eduroam on campus or eduVPN for off campus)
- more on openshift in the course [guide](https://github.com/HY-TKTL/TKT20007-Ohjelmistotuotantoprojekti/blob/master/openshift/README.md)

## Environment reference

| Item | Staging | Production |
|---|---|---|
| OpenShift web console URL | `?` | `?` |
| OpenShift API server URL (for `oc login`) | `https://api.ocp-test-0.k8s.it.helsinki.fi:6443/` | `https://api.ocp-prod-0.k8s.it.helsinki.fi:6443/` |
| Project / namespace | `eliopeli` | `eliopeli` |
| Secret name | `admin-auth` | `admin-auth` |
| Key inside the Secret | `ADMIN_PASSWORD_HASH` | `ADMIN_PASSWORD_HASH` |
| Deployment name(s) using the Secret | `server-staging-dep` | `server-prod-dep` |
| App URL (for testing the login) | `https://eliopeli-staging.ext.ocp-test-0.k8s.it.helsinki.fi/login` | `https://eliopeli-prod.ext.ocp-prod-0.k8s.it.helsinki.fi/login` |

## Changing the password
- Login to the project 
```bash 
oc login 'API server URL'
```
- see the respective urls for staging and production above

- Generate and store the hash with bcrypt (See [Getting Started](https://github.com/Elioiden-vuorovaikutussuhteet/Elioiden-vuorovaikutuspeli/wiki#getting-started)  -- bcrypt is a dependecy so with the source code installed you can run it in the directory)
```bash 
read -s -p "Password: " PW; echo
HASH=$(PW="$PW" node -e "require('bcrypt').hash(process.env.PW, 10).then(console.log)")
unset PW
oc set data secret/admin-auth ADMIN_PASSWORD_HASH="$HASH"
```
- this should give a password prompt and then sets it as the secret hash in openshift

- restart the deployments
```bash 
oc rollout restart deployment/<deployment-name>
```
- see deployment names in the table above