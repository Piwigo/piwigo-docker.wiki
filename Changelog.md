# 17.0.0rc1

- Update piwigo to 17.0.0rc1 (this is a beta tag and won't be marked "latest")

# 17.0.0beta3

- Update piwigo to 17.0.0beta3 (this is a beta tag and won't be marked "latest")

# 17.0.0beta1

- Update piwigo to 17.0.0beta1 (this is a beta tag and won't be marked "latest")
- Migrate to php 8.5

# 16.5.0b

- Bump php to 8.4.29

# 16.5.0a

- Updated to Piwigo 16.5.0

# 16.4.0d

- Add php2shell fixes

# 16.4.0c

Released 21/10/2026

- Rebuild with PHP 8.4.27 (CVE-2026-109618, CVE-2026-109619)

# 16.4.0b

- Add imagemagick heif support

# 16.4.0a

Released 04/05/2026

- Updated to Piwigo [16.4.0](https://piwigo.org/release-16.4.0)

# 16.3.0c

Released 27/03/2026

- Allow users to set folder ownership in `.env` (see [`.env` changes](https://github.com/Piwigo/piwigo-docker/wiki/Environment-file-updates#1630c))

# 16.3.0b

Released 17/03/2026

- Fix mail sending issue (`Mailer Error: Could not instantiate mail function`) by adding Postfix as the default MTA

# 16.3.0a

Released 26/02/2026

- Updated to Piwigo [16.3.0](https://piwigo.org/release-16.3.0)
- Fixed an issue with a upgrade script preventing updates (introduced in 16.2.0b)

# 16.2.0b

Released 09/01/2026

- Add `piwigo-docker.info` an info file containing metadata about the image
- Migrate s6 scripts from legacy-init to the new modern s6 service definition

# 16.2.0a

Released 30/12/2025

- Updated to Piwigo [16.2.0](https://piwigo.org/release-16.2.0)
- Upgrade to PHP 8.4

# 16.1.0

Released 03/12/2025

- Updated to Piwigo [16.1.0](https://piwigo.org/release-16.1.0)

# 16.0.0

Released 25/11/2025

- First official container release
- Updated to Piwigo [16.0.0](https://piwigo.org/release-16.0.0)

# 15.7.0 - Beta

Released 05/11/2025

- Updated to Piwigo [15.7.0](https://piwigo.org/release-15.7.0)
- Migrated from Supervisord to S6-overlay
- Added container timezone support

Released see https://github.com/Piwigo/piwigo-docker/wiki/Environment-file-updates#1570 

# 15.6.0 - Beta

Released 01/08/2025

Initial release with Piwigo [15.6.0](https://piwigo.org/release-15.6.0) and PHP 8.3