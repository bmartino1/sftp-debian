# GHCR automated staging

AMD64 only; Debian testing (Forky) remains the base. Builds refresh base and APT packages, disable runtime updates during CI, and provision a disposable randomly generated SFTP user. SSHD and Fail2Ban health and security checks gate publication. CVE and SBOM reports are advisory. No real login or transfer is tested.

Main pushes and manual/scheduled runs update latest and dev together; PRs validate only. Monthly schedule: 28th at 09:37 UTC. Scheduled and manual runs create a YYYY.MM snapshot and evidence release. Every published build gets a unique timestamp/run/attempt tag. Evidence artifacts expire after 90 days; temporary tested-image artifacts after one day. Scheduled cleanup removes recognized automated versions and releases older than 365 days, protecting active aliases, retained manifest children and unknown or untagged versions. Cleanup failures are advisory. GitHub may disable scheduled workflows after 60 days of inactivity.

Set package visibility to public if desired after initial publication. Use docker-compose.ghcr.yml after reviewing its mounts and provisioning your own SFTP account in users.conf or via ADMIN_PASS. Preserve existing data. Promote the tested image to bmmbmm01/sftp2:latest manually. No Docker Hub credentials are stored in GitHub.
