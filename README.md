# Proxy Nginx pour VPS Afrique du Sud

Proxy Nginx déployé sur Google Cloud Run pour rediriger le trafic TCP vers le VPS en Afrique du Sud.

## Configuration
- **VPS cible** : À remplacer par l'IP de votre VPS en Afrique du Sud
- **Port d'écoute du proxy** : `8080`
- **Région VPS** : Afrique du Sud
- **Région Cloud Run** : `africa-south1` (Johannesburg) – alignée géographiquement
- **Type de proxy** : TCP Stream (Layer 4) avec keepalive
- **Usage** : Tunnel pour Xray/3x-ui (VPN)

## Déploiement
```bash
# Remplacer VPS_IP par l'adresse IP de votre VPS en Afrique du Sud
gcloud run deploy southafrica-proxy \
  --source . \
  --platform managed \
  --region africa-south1 \
  --allow-unauthenticated \
  --port 8080 \
  --memory 256Mi \
  --cpu 1 \
  --timeout 3600 \
  --service-account mboka-kitoko@project-35c16924-9301-4126-9f5.iam.gserviceaccount.com