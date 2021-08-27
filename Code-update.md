While the code is hosted on my server the update process is the following:

1. `php artisan backup:run`
2. `git pull`
3. `composer update`
4. `composer dump-autoload -o`
5. `php artisan cache:clear`
6. `php artisan config:clear`
7. `php artisan config:cache`
8. `php artisan route:clear`
9. `php artisan route:cache`
10. `php artisan migrate --force`
11. `php artisan db:seed --class=RolesAndPermissionsSeeder`
12. `php artisan db:seed --class=SettingsSeeder`