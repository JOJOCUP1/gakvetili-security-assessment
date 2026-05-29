# Reconnaissance Notes

## Infrastructure

- **Frontend:** React + Vite, served via CloudFront + S3
- **Backend API:** AWS Application Load Balancer (eu-central-1)
- **CDN:** Cloudflare
- **Email:** Google Workspace (MX: smtp.google.com), Amazon SES

## Subdomains Discovered

- gakvetili.ge – main frontend
- api.gakvetili.ge – backend API (ALB)
- admin.gakvetili.ge – admin panel (internal VPC, not reachable externally)
- admin-api.gakvetili.ge – admin API (same ALB as main API)
- cdn.gakvetili.ge – Cloudflare
- www.gakvetili.ge – Cloudflare

## Internal Project Name

Internal naming convention observed: **memora** (visible in ALB name and S3 bucket names)

## Key Observations

- Admin panel is behind VPC firewall — not reachable externally
- API uses HTTPS with valid AWS-issued certificate
- Frontend assets served from CloudFront with long cache TTL
