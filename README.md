# Shop pictures service B

Second pictures service for the merch shop. It serves the SVG Silhouette
design pictures (105 themes, ~375 MB) so the streaming site's deploy stays
under Railway's ~500 MB upload cap.

- Service A (live-streaming-website) keeps the existing pictures (~194 MB).
- Service B (this one) serves only the SVG Silhouette pictures.
- The shop page loads pictures by URL, so SVG themes point at this
  service's address and everything else points at service A. Customers
  see no difference.

Deploy (needs a fresh Railway account token from Nicholas each time):

```
cd ~/workspace/shop-pictures-svg
RAILWAY_API_TOKEN=<token> ~/.railway/bin/railway up --service <service-b-id> --detach
```

Health check: GET /health returns {"ok":true}.
Pictures: GET /shop-lib/<theme>/<slug>.webp
