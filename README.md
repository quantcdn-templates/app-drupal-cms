# Drupal CMS Template for Quant Cloud

[![Deploy to Quant Cloud](https://www.quantcdn.io/img/quant-deploy-btn-sml.svg)](https://dashboard.quantcdn.io/deploy/app/app-drupal-cms)

This template provides a ready-to-deploy [Drupal CMS](https://www.acquia.com/blog/drupal-cms) (formerly Starshot) installation optimized for Quant Cloud.

## What is Drupal CMS?

Drupal CMS is the next generation of Drupal, designed for **UI-managed workflows**. Key features include:

- **Project Browser** - Install modules and themes directly from the admin UI
- **Automatic Updates** - Keep core, modules, and themes updated automatically
- **Recipes** - Apply pre-packaged configurations for common use cases
- **AI Features** - AI-powered site building, content suggestions, and more
- **Modern Admin UI** - Clean, intuitive interface with drag-and-drop dashboards

## Architecture: Mutable Codebase

Unlike traditional Drupal deployments with immutable containers, **Drupal CMS requires a mutable filesystem** to support its UI-managed features.

### How It Works

1. **Container Image** - Contains Drupal CMS source at `/usr/src/drupal-cms/`
2. **Persistent Volume** - Shared filesystem volume mounted at `/opt/drupal/`
3. **First Boot** - Entrypoint script copies source files to volume if empty
4. **Subsequent Boots** - Uses existing files from persistent volume
5. **UI Updates** - Module installs, updates, and Recipe applications persist to shared filesystem

This pattern is similar to the WordPress approach, allowing the application to manage itself while maintaining container-based deployment.

## Local Development

```bash
# Install dependencies
cd src && composer install && cd ..

# Copy override file (required for local development)
cp docker-compose.override.yml.example docker-compose.override.yml
# Note: This enables testing of entrypoint scripts (like 00-copy-drupal-cms.sh) that 
# normally run via Quant Cloud's platform wrapper. It also mounts your local src/ 
# directory for live code changes and disables opcache for faster development.

# Start services
docker compose up -d

# Access site
open http://localhost

# View logs
docker compose logs -f drupal-cms

# Access Drush
docker compose exec drupal-cms drush status

# Shell access
docker compose exec drupal-cms bash

## Deployment to Quant Cloud

The template is pre-configured for Quant Cloud:

- ✅ ARM64-optimized builds
- ✅ Shared-filesystem-backed persistent volume for `/opt/drupal/`
- ✅ Environment-specific builds (dev vs production)
- ✅ Automatic redeployment on git push
- ✅ Database syncing between environments

## Configuration

### Environment Variables

Standard Drupal database variables are automatically provided by Quant Cloud:

- `DB_HOST` - Database hostname
- `DB_DATABASE` - Database name
- `DB_USERNAME` - Database username
- `DB_PASSWORD` - Database password
- `DB_PORT` - Database port (default: 3306)

### Installer lock

Once the Drupal installer has finished, Apache refuses `/install.php` and `/core/install.php` with a 403. `.docker/quant/entrypoints/05-drupal-installer-lock.sh` asks drush at startup whether the installer has finished (`install_task` is `done`). If it has not (a new site, or an install in progress), the script checks again in the background and locks the installer as soon as setup finishes, so the browser install still works.

- `QUANT_DRUPAL_INSTALLER` - Set to `open` and redeploy to keep the installer reachable, for example to reinstall a site. Remove it afterwards.
- `QUANT_DRUPAL_INSTALLER_CHECK_INTERVAL` - Seconds between checks while the site is not installed (default: `30`)

### Custom Entrypoints

Add custom initialization scripts to `.docker/quant/entrypoints/` - they run on container startup.

### PHP Configuration

Customize PHP settings in `.docker/quant/php.ini.d/` - see README.md in that directory.

## Important Notes

### Persistent Volume Required

The entire `/opt/drupal/` directory must be persistent (shared filesystem in Quant Cloud) to support:
- UI-based module/theme installation
- Automatic updates
- Recipe applications
- Custom code added through admin UI

### Updates Through UI vs CI/CD

With Drupal CMS, you can choose:

1. **UI-Managed** (Default) - Use Project Browser and Automatic Updates
2. **CI/CD-Managed** - Disable UI updates and manage through git/composer

To disable UI updates, add to `settings.php`:
```php
$settings['allow_authorize_operations'] = FALSE;
```

### Settings files

- `settings.php` lives on the volume. You can edit it, and the container never overwrites a file you edited.
- `settings.quant.php` ships in the image at `/usr/src/drupal-cms/`. It holds platform settings: database, trusted hosts, reverse proxy and cache. Each deploy updates it, so changes reach running environments.
- `settings.php` includes `settings.quant.php`. Add your own settings below the include to override the platform values. Patterns you add to `trusted_host_patterns` are kept.
- Older volumes: if `settings.php` is exactly a version this template shipped, the container replaces it with the new one. If you changed it, the container does NOT modify it. It writes `settings.php.quant-new` next to it and logs a warning on every start. To migrate, copy your own settings into `settings.php.quant-new` below the include, then rename it to `settings.php`. Until you do, platform settings changes (for example trusted hosts) do not reach that environment.

### Private files

The private file system (`private://`) lives at `/opt/drupal/private`. It is on the persistent volume, so it survives redeploys and is included in Quant Cloud filesystem backups. It is outside the docroot (`/opt/drupal/web`), so Apache never serves it.

- `settings.quant.php` sets `file_private_path`. Set `DRUPAL_PRIVATE_PATH` on an environment to change it, or set `$settings['file_private_path']` below the include in `settings.php`.
- The container creates the directory at start, including on volumes initialised before this setting existed. Run `drush cr` once after the deploy so Drupal registers `private://`.
- An environment whose `settings.php` does not include `settings.quant.php` yet (see "Older volumes" above) does not get the setting until you migrate it.
- Never point `file_private_path` at a directory under `sites/default/files`. That is the public files directory.
- Use Quant Cloud backups for the database and files. Do not schedule modules such as backup_migrate to write database dumps into `private://`.

### Container Rebuilds

When rebuilding containers:
- Source files in image at `/usr/src/drupal-cms/` are updated
- Existing persistent volume at `/opt/drupal/` is preserved
- To start fresh, delete the shared filesystem volume

### Local MySQL and TLS

If `mysql`, `mysqldump` or Drush fails locally with `ERROR 2026 (HY000): TLS/SSL error: self-signed certificate in certificate chain`:

- The base image's MariaDB client verifies the server certificate by default, and the local MySQL container uses a self-signed one. Drupal itself (PDO) still connects.
- The override mounts `.docker/mysql-local.cnf` (`skip-ssl` for the CLI clients) and sets the `DRUSH_COMMAND_*_OPTIONS_EXTRA` variables (Drush passes its own `--defaults-file`). Copy both from `docker-compose.override.yml.example` if your override predates them.
- This is local only. On Quant Cloud the clients verify the managed database certificate.

## Learn More

- [Drupal CMS Official Site](https://new.drupal.org/drupal-cms)
- [Drupal CMS Blog Post](https://www.acquia.com/blog/drupal-cms)
- [Starshot Initiative](https://drupal.org/about/starshot)
- [Dries' Launch Article](https://dri.es/drupal-cms-1-released)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test with both local development and Quant Cloud deployment
5. Check coding standards
6. Submit a pull request

## License

This template is released under the MIT License. See LICENSE file for details.

## Support

For Quant Cloud support, contact [support@quantcdn.io](mailto:support@quantcdn.io)
