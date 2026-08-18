# Summary

* A CDN system for Educational purpose.

# Archtecture (software stack)
* GSLB: [my workers-bub.com domain GSLB](https://github.com/martin-ray/gslb-prober)
* Edge server*3: ATS
* Gateway: nginx
* Cert tool: letsencrypt
* tunnel: [Zwidy](https://github.com/martin-ray/zwidy)
* backend: [jellyfin](https://jellyfin.org/)
* monitoring: grafana,prometheus,vector,opensearch
* IaC: Ansible
* CI/CD: github-actions
