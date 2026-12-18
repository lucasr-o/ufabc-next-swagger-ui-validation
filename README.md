# Swagger UI validation fixture

This public repository contains a harmless OpenAPI document for testing whether
an external Swagger UI definition is loaded and whether the historical
DOMPurify mutation XSS vector is executed. The payload only calls
`alert(location.origin)` and does not collect or transmit data.

`openapi.json` is an OpenAPI definition in JSON. `swagger-config.json` is a
Swagger UI configuration document that points to it. The files are separate because
Swagger UI's `url` parameter accepts a definition, while `configUrl` accepts
a configuration document.

Use `?url=https://raw.githubusercontent.com/lucasr-o/ufabc-next-swagger-ui-validation/main/openapi.json`
to load the definition directly, or
`?configUrl=https://raw.githubusercontent.com/lucasr-o/ufabc-next-swagger-ui-validation/main/swagger-config.json`
to load it through the Swagger UI configuration.

The presence of this fixture does not establish a vulnerability in any site.
On modern Swagger UI versions the historical vector should be sanitized.

`swagger-config-v2.json` points to `openapi-v2.yaml`, which has a visible V2
marker and two harmless rendering probes. Seeing the V2 title confirms the
remote specification loaded. Only an alert displaying the current site origin
would establish script execution for one of these probes.

`swagger2-v3.yaml` reproduces the historical researcher example in Swagger 2.0
format. It uses the same harmless alert and a visible V3 marker. This checks
whether the OpenAPI 3.0 versus Swagger 2.0 rendering path changes the result.
