1. Edit the version number in the drush make file. E.g. change 4.7.17 to 4.7.20.
2. Rerun `drush make --no-core civicrm_drupal_pantheon.make`.
3. Move `sites/all/civicrm-drupal-pantheon/sites/all/modules/civicrm` to `sites/all/modules/` to replace the old CiviCRM folder.
4.Commit and push to Pantheon.
5. Either run `terminus drush site.env civicrm-upgrade-db` or navigate to `http://<your_drupal_home>/civicrm/upgrade?reset=1`.