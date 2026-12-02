# nl-portal-frontend

![Version: 4.0.0](https://img.shields.io/badge/Version-4.0.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 4.0.0](https://img.shields.io/badge/AppVersion-4.0.0-informational?style=flat-square)

Nl Portal frontend Helm chart to be used in Kubernetes clusters.

## Release notes

See [release notes](../release-notes/) for changes and migration steps per chart version.

## Requirements

Kubernetes: `>=1.23.0`

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{}` |  |
| autoscaling.enabled | bool | `false` |  |
| autoscaling.maxReplicas | int | `100` |  |
| autoscaling.minReplicas | int | `1` |  |
| autoscaling.targetCPUUtilizationPercentage | int | `80` |  |
| existingSecret | string | `nil` |  |
| extraEnvVars | list | `[]` | Optionally specify extra list of additional volumes |
| extraVolumeMounts | list | `[]` | Optionally specify extra list of additional volumeMounts |
| extraVolumes | list | `[]` | Optionally specify extra list of additional volumes |
| fullnameOverride | string | `""` |  |
| image.pullPolicy | string | `"IfNotPresent"` |  |
| image.repository | string | `"ghcr.io/nl-portal/nl-portal-frontend"` |  |
| image.tag | string | `""` |  |
| imagePullSecrets | list | `[]` |  |
| ingress.annotations | object | `{}` |  |
| ingress.className | string | `""` |  |
| ingress.enabled | bool | `false` |  |
| ingress.hosts[0] | string | `"chart-example.local"` |  |
| ingress.tls | list | `[]` |  |
| livenessProbe.failureThreshold | int | `6` |  |
| livenessProbe.httpGet.path | string | `"/"` |  |
| livenessProbe.httpGet.port | int | `8081` |  |
| livenessProbe.initialDelaySeconds | int | `40` |  |
| livenessProbe.periodSeconds | int | `10` |  |
| livenessProbe.successThreshold | int | `1` |  |
| livenessProbe.timeoutSeconds | int | `1` |  |
| nameOverride | string | `""` |  |
| nodeSelector | object | `{}` |  |
| podAnnotations | object | `{}` |  |
| podLabels | object | `{}` |  |
| podSecurityContext | object | `{}` |  |
| readinessProbe.failureThreshold | int | `6` |  |
| readinessProbe.httpGet.path | string | `"/"` |  |
| readinessProbe.httpGet.port | int | `8081` |  |
| readinessProbe.initialDelaySeconds | int | `20` |  |
| readinessProbe.periodSeconds | int | `10` |  |
| readinessProbe.successThreshold | int | `1` |  |
| readinessProbe.timeoutSeconds | int | `1` |  |
| replicaCount | int | `1` |  |
| resources | object | `{}` |  |
| securityContext | object | `{}` |  |
| service.port | int | `80` |  |
| service.targetPort | int | `8081` |  |
| service.type | string | `"ClusterIP"` |  |
| serviceAccount.annotations | object | `{}` | Annotations to add to the service account |
| serviceAccount.create | bool | `true` | Specifies whether a service account should be created |
| serviceAccount.name | string | `""` | If not set and create is true, a name is generated using the fullname template |
| settings | object | `{"backendProxy":{"enabled":false,"url":""},"backendUrl":"","oidc":{"autoIdleSessionLogout":true,"clientID":null,"idleTimeoutMinutes":15,"postLogoutRedirectUrl":null,"realm":null,"redirectUrl":null,"url":null}}` | Application Settings |
| settings.backendProxy.enabled | bool | `false` | Proxy `/graphql` and `/api` from the frontend container to the backend. |
| settings.backendProxy.url | string | `""` | Required when enabled: scheme, host and port of the backend service, no path (e.g. http://nl-portal-backend:80). |
| settings.backendUrl | string | `""` | Backend URL. Empty string: relative `/graphql` and `/api`. These only reach the backend when the nl-portal-backend ingress serves the same host, or when backendProxy is enabled. |
| settings.oidc | object | `{"autoIdleSessionLogout":true,"clientID":null,"idleTimeoutMinutes":15,"postLogoutRedirectUrl":null,"realm":null,"redirectUrl":null,"url":null}` | ------------------------------------------------------------------------- |
| settings.oidc.autoIdleSessionLogout | bool | `true` | Enable automatic logout after idle timeout |
| settings.oidc.clientID | string | `nil` | Required: OIDC Client ID for the frontend |
| settings.oidc.idleTimeoutMinutes | int | `15` | Idle timeout in minutes before automatic logout |
| settings.oidc.postLogoutRedirectUrl | string | `nil` | If not specified, defaults to ${frontend_url} |
| settings.oidc.realm | string | `nil` | Required: OIDC Realm that contains users for NL Portal |
| settings.oidc.redirectUrl | string | `nil` | If not specified, defaults to ${frontend_url}/keycloak/callback |
| settings.oidc.url | string | `nil` | Note: For Keycloak versions <17, you must append /auth to this URL. |
| startupProbe.failureThreshold | int | `30` |  |
| startupProbe.httpGet.path | string | `"/"` |  |
| startupProbe.httpGet.port | int | `8081` |  |
| startupProbe.periodSeconds | int | `10` |  |
| tolerations | list | `[]` |  |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
