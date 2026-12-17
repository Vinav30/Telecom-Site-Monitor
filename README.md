# Azure deployment starter

This template provisions a Log Analytics workspace, Azure Container Registry and Azure Container Apps managed environment. It does **not** deploy the application containers or PostgreSQL server yet.

## 1. Create base resources

```bash
az login
az group create --name rg-netpulse --location centralindia
az deployment group create \
  --resource-group rg-netpulse \
  --template-file infra/main.bicep
```

Read the ACR name and login server from deployment outputs. ACR admin credentials are disabled in this template; use a managed identity with `AcrPull`/`AcrPush` roles for deployments.

## 2. Build and push images

```bash
az acr login --name <ACR_NAME>
docker build -t <ACR_LOGIN_SERVER>/netpulse-api:1.0 ./services/api
docker build -t <ACR_LOGIN_SERVER>/netpulse-simulator:1.0 ./services/simulator
docker build -t <ACR_LOGIN_SERVER>/netpulse-temperature:1.0 ./services/temperature
docker build -t <ACR_LOGIN_SERVER>/netpulse-outage:1.0 ./services/outage
docker build -t <ACR_LOGIN_SERVER>/netpulse-alarm:1.0 ./services/alarm
docker build -t <ACR_LOGIN_SERVER>/netpulse-frontend:1.0 ./frontend
```

Push each image using `docker push <image-name>`.

## 3. Production architecture checklist

Before production deployment:
- Provision Azure Database for PostgreSQL Flexible Server with private networking, backups and HA appropriate to the workload.
- Store database credentials in Key Vault and use managed identities where supported.
- Create Service Bus topic/subscriptions for telemetry events; migrate workers from polling to event consumers.
- Deploy API and workers as internal Container Apps; expose only the frontend or a secured API gateway.
- Configure ingress, TLS, custom domain, health probes, scaling rules, resource requests/limits and revision strategy.
- Send application logs/metrics to Log Analytics and configure actionable alerts.
- Disable public database access and restrict network paths with private endpoints/VNet integration.

Do not put real credentials in source control or in image layers.
