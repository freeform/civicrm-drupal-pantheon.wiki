1. Download the repository.
2. Either use the bundled version of CiviCRM with default patches, or rebuild by editing the drush make file `civicrm_drupal_pantheon.make` to ensure all the patches you want are enabled.
3. Run `drush make --no-core civicrm_drupal_pantheon.make` which will be installed in civicrm-drupal-pantheon/sites/all/modules/civicrm.
4. Move it to `WEBROOT/sites/all/modules/`.
5. Commit the code and push to the dev or multidev site.
6. Set the site to SFTP mode so CiviCRM can create the settings file.
5. Run the installer `<DRUPAL SITE>/sites/all/modules/civicrm/install/index.php`. It will prefill the install form with variables for `civicrm.settings.php`.
6. Double check `civicrm.settings.php`, adjust where needed (such as for a local environments) and commit.
7. Deploy to live!