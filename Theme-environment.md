## Development environment

`nvm install 18.16.0` or: `nvm use 18.16.0`

`node -v 18.16.0`

`npm -v 9.6.5`

Check available tasks under `/var/www/html/wp-content/themes/genesis-child-chapters/`

`gulp --tasks`

## Creating a new theme release
- Create a new Git tag named v1.2.3 or 1.2.3.
- Point the update checker under `/wp-content/themes/genesis-child-chapters-main/functions.php` to the production branch `main`
- Update version under ‎plugin-update-checker/examples/theme.json and push to repository