# nl-portal-backend

![Version: 3.2.4](https://img.shields.io/badge/Version-3.2.4-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 3.1.6](https://img.shields.io/badge/AppVersion-3.1.6-informational?style=flat-square)

Nl Portal backend Helm chart to be used in Kubernetes clusters.

## Release notes

See [release notes](../release-notes/) for changes and migration steps per chart version.

## Requirements

Kubernetes: `>=1.23.0`

| Repository | Name | Version |
|------------|------|---------|
| oci://registry-1.docker.io/bitnamicharts | keycloak | ~15.1.2 |
| oci://registry-1.docker.io/bitnamicharts | postgresql | ~12.5.6 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{}` |  |
| autoscaling.enabled | bool | `false` |  |
| autoscaling.maxReplicas | int | `100` |  |
| autoscaling.minReplicas | int | `1` |  |
| autoscaling.targetCPUUtilizationPercentage | int | `80` |  |
| existingSecret | string | `nil` | Name of an existing Secret holding secret configuration variables. See `nl-portal-backend/templates/secret.yaml` as to what keys to set. |
| extraEnvVars | list | `[]` | Optionally specify extra list of additional volumes |
| extraVolumeMounts | list | `[]` | Optionally specify extra list of additional volumeMounts e.g: extraVolumeMounts:  - name: verify-certs    mountPath: /etc/ssl/certs/extra-certs/ |
| extraVolumes | list | `[]` |  |
| fullnameOverride | string | `""` |  |
| image.pullPolicy | string | `"IfNotPresent"` |  |
| image.repository | string | `"nginx"` |  |
| image.tag | string | `""` | Overrides the image tag whose default is the chart appVersion. |
| imagePullSecrets | list | `[]` |  |
| ingress.annotations | object | `{}` |  |
| ingress.className | string | `""` |  |
| ingress.enabled | bool | `false` |  |
| ingress.hosts[0] | string | `"your-nl-portal.example.com"` |  |
| ingress.tls | list | `[]` |  |
| livenessProbe.failureThreshold | int | `6` |  |
| livenessProbe.httpGet.path | string | `"/actuator/health/liveness"` |  |
| livenessProbe.httpGet.port | string | `"http"` |  |
| livenessProbe.initialDelaySeconds | int | `10` |  |
| livenessProbe.periodSeconds | int | `10` |  |
| livenessProbe.successThreshold | int | `1` |  |
| livenessProbe.timeoutSeconds | int | `1` |  |
| nameOverride | string | `""` |  |
| nodeSelector | object | `{}` |  |
| podAnnotations | object | `{}` |  |
| podLabels | object | `{}` |  |
| podSecurityContext | object | `{}` |  |
| readinessProbe.failureThreshold | int | `6` |  |
| readinessProbe.httpGet.path | string | `"/actuator/health/readiness"` |  |
| readinessProbe.httpGet.port | string | `"http"` |  |
| readinessProbe.initialDelaySeconds | int | `10` |  |
| readinessProbe.periodSeconds | int | `10` |  |
| readinessProbe.successThreshold | int | `1` |  |
| readinessProbe.timeoutSeconds | int | `1` |  |
| replicaCount | int | `1` |  |
| resources | object | `{}` |  |
| securityContext | object | `{}` |  |
| service.port | int | `80` |  |
| service.targetPort | int | `8080` |  |
| service.type | string | `"ClusterIP"` |  |
| serviceAccount.annotations | object | `{}` |  |
| serviceAccount.create | bool | `true` |  |
| serviceAccount.name | string | `""` |  |
| settings | object | `{"app":{"features":{"configurationPanel":{"applicationName":"","enabled":false,"token":null,"uri":""}},"logLevel":"INFO","security":{"cors":{"config":{"allowedHeaders":"","allowedMethods":"","allowedOrigins":""},"path":""},"endpoints":{"unsecured":""}}},"database":{"password":"","url":null,"username":"nlportal"},"keycloak":{"acceptedAudiences":null,"audience":null,"clientID":null,"clientSecret":null,"httpRelativePath":null,"realm":null,"tokenExchangeVersion":"v1","url":null,"version":null},"services":{"authentication":{"machtingsdienst":{"allMachtigingUuid":"","allowUnknownDiensten":false,"resourceUrl":""}},"berichten":{"enabled":false,"properties":{"berichtObjectTypeUrl":""}},"besluitenapi":{"enabled":false,"properties":{"clientId":"","secret":"","url":""}},"catalogiapi":{"enabled":false,"properties":{"clientId":"","secret":"","url":""}},"dmn":{"enabled":false,"properties":{"clientId":"","password":"","secret":"","ssl":{"enabled":false},"url":"","username":""}},"documentenapis":{"enabled":false,"properties":{"allowedMimeTypes":"","configurations":{"dummydoc":{"clientId":"","secret":"","url":""},"openzaak":{"clientId":"","documentTypeUrl":"","rsin":"","secret":"","ssl":{"enabled":false},"url":""}},"defaultDocumentApi":""}},"haalcentraal2":{"enabled":false,"properties":{"apiKey":"","bewoningApiUrl":"","brpApiUrl":"","brpFields":"","ssl":{"enabled":false}}},"haalcentraalHr":{"enabled":false,"properties":{"apiKey":"","ssl":{"enabled":false,"key":{"certChain":"","key":"","keyPassword":""},"trustedCertificate":""},"url":""}},"objectenapi":{"enabled":false,"properties":{"token":"","url":""}},"openklant2":{"enabled":false,"properties":{"contactgegevensApiUrl":"","digitalAdressenReferentie":"","klantinteractiesApiUrl":"","token":""}},"openproduct":{"enabled":false,"properties":{"dmn":{"clientId":"","password":"","secret":"","username":""},"productApiUrl":"","productTypeApiUrl":"","token":""}},"payment":{"direct":{"enabled":false,"properties":{"configurations":{"belastingzaken":{"apiKey":"","apiSecret":"","currency":"","language":"","pspId":"","returnUrl":"","webhookApiKey":"","webhookApiSecret":""}},"customTemplateUrl":"","shaOutParameters":"","showResultPage":false,"ssl":{"enabled":false},"url":"","webhookHeaders":"","webhookUrl":""}},"ogone":{"enabled":false,"properties":{"configurations":{"belastingzaken":{"currency":"","failureUrl":"","language":"","pspId":"","shaInKey":"","shaOutKey":"","shaVersion":"","successUrl":"","title":""}},"shaOutParameters":"","url":""}}},"prefill":{"enabled":false,"properties":{"prefillShaVersion":"","typeUrl":""}},"product":{"enabled":false,"properties":{"productDetailsTypeUrl":"","productInstantieTypeUrl":"","productTypeUrl":"","productVerbruiksObjectTypeUrl":""},"verbruiksObjectModificationEnabled":false},"taak":{"enabled":false,"properties":{"typeUrl":"","typeUrlV2":""}},"virusscan":{"clamav":{"enabled":false,"properties":{"hostname":"","port":3310}}},"zakenapi":{"enabled":false,"properties":{"clientId":"","secret":"","url":"","useNnpKvkQueryIdentificators":false,"zaakDocumentenConfig":{"statusWhitelist":"","vertrouwelijkheidsaanduidingWhitelist":""},"zaakTypesIdsExcluded":""}}},"theme":{"logo":"","style":""}}` | Application Settings |
| settings.app.features.configurationPanel.token | string | `nil` | If using existingSecret, set via key: CONFIGURATION_PANEL_TOKEN |
| settings.app.logLevel | string | `"INFO"` | TODO: what log levels are there? |
| settings.app.security | object | `{"cors":{"config":{"allowedHeaders":"","allowedMethods":"","allowedOrigins":""},"path":""},"endpoints":{"unsecured":""}}` | CORS configuration |
| settings.database.password | string | `""` | If using existingSecret, set via key: DATABASE_PASSWORD |
| settings.database.url | string | `nil` | Required: JDBC-style URL to a Postgres database, e.g. jdbc:postgresql://localhost:5432/nl-portal |
| settings.keycloak.acceptedAudiences | string | `nil` | Optional: comma separated list of audiences the backend accepts on incoming tokens. Leaving this empty means the backend accepts any token signed by the realm, whichever client it was issued for. Only set it when both the frontend client and the m2m client carry an audience mapper naming the m2m client, otherwise every request fails with a 401. |
| settings.keycloak.audience | string | `nil` | Audience used for Keycloak token exchange, naming the target client. Required when `tokenExchangeVersion` is `v1`, and templating fails without it. Optional for `v2`, where the m2m client supplies the claims itself; the value is only passed on when set, and it must then be an audience the m2m client can already produce. A leftover v1 value is rejected by Keycloak with `Requested audience not available`, so clear it when switching to `v2`. |
| settings.keycloak.clientID | string | `nil` | Required: Client ID for NL Portal backend |
| settings.keycloak.clientSecret | string | `nil` | If using existingSecret, set via key: KEYCLOAK_CLIENT_SECRET |
| settings.keycloak.httpRelativePath | string | `nil` | Else, you should configure this value if your Keycloak instance has a non-default `KC_HTTP_RELATIVE_PATH`. |
| settings.keycloak.realm | string | `nil` | Required: Keycloak Realm that holds the NL Portal users |
| settings.keycloak.tokenExchangeVersion | string | `"v1"` | Token exchange variant used by the backend: `v1` or `v2`. `v1` is the Keycloak legacy token exchange and is the default. `v2` is the Keycloak Standard Token Exchange, and requires Keycloak 26.2 or newer and NL Portal 3.1.0 or newer. |
| settings.keycloak.url | string | `nil` | Required: URL of Keycloak, without any route parameters (e.g. without /auth) |
| settings.keycloak.version | string | `nil` | N.B. this is not necessarily the same as the Keycloak Helm chart version. |
| settings.services.authentication.machtingsdienst.allowUnknownDiensten | bool | `false` | `true`: no restriction for a mandate whose diensten are all missing from `resourceUrl` (behaviour before NL Portal 3.1.6 / 4.0.2). |
| settings.services.authentication.machtingsdienst.resourceUrl | string | `""` | Location of the machtigingsdiensten JSON, e.g. `file:/config/machtigingsdiensten.json`. Left out of the configmap when empty. |
| settings.services.besluitenapi.properties.secret | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_BESLUITENAPI_PROPERTIES_SECRET |
| settings.services.catalogiapi.properties.secret | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_CATALOGIAPI_PROPERTIES_SECRET |
| settings.services.dmn.properties.password | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_DMN_PROPERTIES_PASSWORD |
| settings.services.dmn.properties.secret | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_DMN_PROPERTIES_SECRET |
| settings.services.documentenapis.properties.allowedMimeTypes | string | `""` | Comma-separated list of allowed MIME types for document upload |
| settings.services.documentenapis.properties.configurations.dummydoc.secret | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_DOCUMENTENAPIS_PROPERTIES_CONFIGURATIONS_DUMMYDOC_SECRET |
| settings.services.documentenapis.properties.configurations.openzaak.secret | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_DOCUMENTENAPIS_PROPERTIES_CONFIGURATIONS_OPENZAAK_SECRET |
| settings.services.haalcentraal2.properties.apiKey | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_HAALCENTRAAL2_PROPERTIES_APIKEY |
| settings.services.haalcentraal2.properties.brpFields | string | `""` | Comma-separated list of BRP fields to request (defaults to standard fields if not set) |
| settings.services.haalcentraalHr.properties.apiKey | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_HAALCENTRAAL_HR_PROPERTIES_APIKEY |
| settings.services.haalcentraalHr.properties.ssl.key.key | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_HAALCENTRAAL_HR_PROPERTIES_SSL_KEY_KEY |
| settings.services.haalcentraalHr.properties.ssl.key.keyPassword | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_HAALCENTRAAL_HR_PROPERTIES_SSL_KEY_KEYPASSWORD |
| settings.services.haalcentraalHr.properties.ssl.trustedCertificate | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_HAALCENTRAAL_HR_PROPERTIES_SSL_TRUSTEDCERTIFICATE |
| settings.services.objectenapi.properties.token | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_OBJECTENAPI_PROPERTIES_TOKEN |
| settings.services.openklant2.properties.token | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_OPENKLANT2_PROPERTIES_TOKEN |
| settings.services.openproduct.properties.dmn.password | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_OPENPRODUCT_PROPERTIES_DMN_PASSWORD |
| settings.services.openproduct.properties.dmn.secret | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_OPENPRODUCT_PROPERTIES_DMN_SECRET |
| settings.services.openproduct.properties.token | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_OPENPRODUCT_PROPERTIES_TOKEN |
| settings.services.payment.direct.properties.configurations.belastingzaken.apiKey | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_PAYMENT_DIRECT_PROPERTIES_CONFIGURATIONS_BELASTINGZAKEN_APIKEY |
| settings.services.payment.direct.properties.configurations.belastingzaken.apiSecret | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_PAYMENT_DIRECT_PROPERTIES_CONFIGURATIONS_BELASTINGZAKEN_APISECRET |
| settings.services.payment.direct.properties.configurations.belastingzaken.webhookApiKey | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_PAYMENT_DIRECT_PROPERTIES_CONFIGURATIONS_BELASTINGZAKEN_WEBHOOKAPIKEY |
| settings.services.payment.direct.properties.configurations.belastingzaken.webhookApiSecret | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_PAYMENT_DIRECT_PROPERTIES_CONFIGURATIONS_BELASTINGZAKEN_WEBHOOKAPISECRET |
| settings.services.payment.direct.properties.shaOutParameters | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_PAYMENT_DIRECT_PROPERTIES_SHAOUTPARAMETERS |
| settings.services.payment.ogone | object | `{"enabled":false,"properties":{"configurations":{"belastingzaken":{"currency":"","failureUrl":"","language":"","pspId":"","shaInKey":"","shaOutKey":"","shaVersion":"","successUrl":"","title":""}},"shaOutParameters":"","url":""}}` | Deprecated: Ogone e-Commerce is no longer supported by NL Portal and is removed in 4.0.0. Use `payment.direct` instead. |
| settings.services.payment.ogone.properties.configurations.belastingzaken.shaInKey | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_PAYMENT_OGONE_PROPERTIES_CONFIGURATIONS_BELASTINGZAKEN_SHAINKEY |
| settings.services.payment.ogone.properties.configurations.belastingzaken.shaOutKey | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_PAYMENT_OGONE_PROPERTIES_CONFIGURATIONS_BELASTINGZAKEN_SHAOUTKEY |
| settings.services.payment.ogone.properties.shaOutParameters | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_PAYMENT_OGONE_PROPERTIES_SHAOUTPARAMETERS |
| settings.services.product.verbruiksObjectModificationEnabled | bool | `false` | Deprecated: re-enables the `updateProductVerbruiksObject` GraphQL mutation, which is disabled by default as of NL Portal 3.0.5. This is an unsafe fallback for existing implementations, not a recommended configuration, and it is removed in 4.0.0. It only takes effect together with `enabled: true`. Migrate to the `openproduct` module and the `updateProduct` mutation instead. |
| settings.services.zakenapi.properties.secret | string | `""` | If using existingSecret, set via key: NLPORTAL_CONFIG_ZAKENAPI_PROPERTIES_SECRET |
| settings.services.zakenapi.properties.zaakTypesIdsExcluded | string | `""` | Comma-separated list of zaaktype UUIDs to exclude |
| startupProbe.failureThreshold | int | `90` |  |
| startupProbe.httpGet.path | string | `"/actuator/health"` |  |
| startupProbe.httpGet.port | string | `"http"` |  |
| startupProbe.periodSeconds | int | `10` |  |
| tolerations | list | `[]` |  |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
