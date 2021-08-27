While the code is hosted on my server the update process is the following:

1. `php artisan backup:run`
2. `git pull`
_There's an auth issue with the command git pull that needs to be worked out, also right now we're pulling the dev branch._


3. `composer update`
4. `composer dump-autoload -o`
5. `php artisan cache:clear`
6. `php artisan config:clear`
7. `php artisan config:cache`
8. `php artisan route:clear`
9. `php artisan route:cache`
10. `php artisan migrate --force`
11. `php artisan db:seed --class=RolesAndPermissionsSeeder`
_We need to find a better way to set the permissions in the future so we don't have to empty the table and re-assign all the permissions and roles_


12. `php artisan db:seed --class=SettingsSeeder`
_Same as the permissions, we need to find a way to update the settings without overwriting the existing ones._


### Ultimately, we'll use the envoy script who does everything for us :)
