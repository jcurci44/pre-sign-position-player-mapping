# Pre-Sign Position Player Mapping

Password-protected interactive concept using fictional players, academies and coaching content.

Deploy-only package for GitHub Pages. The map and sample content are AES-256-GCM encrypted. The shared password is delivered separately and is not stored in this repository. PBKDF2-SHA256 derives the encryption key with a random salt and 600,000 iterations.

Publish the main branch from the repository root. No build command or external app services are required.

This is a sample demo, not a production player database. Browser changes are local; Slack and Ivy are not connected. The static password gate does not provide individual user accounts or server-side access revocation. Keep the generated strong password; the encrypted payload can be downloaded for offline password guessing.
