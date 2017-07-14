1. Make a multidev on Pantheon to test or use the dev site with master branch if you don’t have access.
2. Download the [latest release](https://github.com/freeform/civicrm-drupal-pantheon/releases/latest) of `https://github.com/freeform/civicrm-drupal-pantheon/` and place in `sites/all/civicrm-drupal-pantheon` of the client site.
3. Download an unpatched version of CiviCRM and replace the old `sites/all/modules/civicrm`.
4. Do a git diff of `sites/all/modules/civicrm` to get a sense if there are any hacks which you might need to make into a patch for this file. (This can be tricky if some of those hacks are similar to what’s in the drush make file).
5. Check the drush make file.
6. Comment out patches not needed for this install. It shouldn’t hurt to keep the defaults.
7. For the first run use the same 4.7 patch version so we can see just changes made by this drush make file.
8. Go to the webroot.
9. Delete the civicrm project in civicrm-drupal-pantheon. `rm -r sites/all/modules/civicrm`
10. Run the drush make file with `drush make --no-core sites/all/civicrm-drupal-pantheon/civicrm_drupal_pantheon.make` which will appear in `sites/all/modules`.
11. Update the `civicrm.settings.php` file. Easiest is to copy `civicrm/templates/CRM/common/civicrm.settings.php.template` to `sites/default/civicrm.settings.php`. Copy the relevant details from the old settings file to this one.
12. Make sure CiviCRM extensions, custom php, custom templates are moved to folders setup under `sites/all/civicrm_custom`. The settings will only access them there unless you update the settings.
13. Commit the changes and push to Pantheon (either to the multidev branch or master).
14. Backup the database.
15. Clear the caches from Pantheon dashboard.
