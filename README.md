# Ace Block Roles

Restrict which editor blocks are available to each WordPress user role.

By Shane Rounce / AceMedia.

## Features

- Role-based block management: choose which blocks each role can insert in the block editor.
- Toggle all blocks on or off for a role within a category.
- Settings saved by AJAX, with no full page reload.
- JSON export and import, to back up settings or copy them to another site.
- Existing content is untouched: only the blocks offered in the editor are restricted.

## Requirements

- WordPress 6.6 or later
- PHP 7.4 or later (as stated in `readme.txt`)

## Installation

### From a release (recommended)

1. Download the zip from the [latest GitHub Release](https://github.com/AceMedia/Ace-Block-Roles/releases/latest).
2. In WordPress go to **Plugins > Add New > Upload Plugin**, choose the zip and click **Install Now**.
3. Click **Activate**.

### From source

```bash
git clone https://github.com/AceMedia/Ace-Block-Roles.git block-roles
cd block-roles
npm install
npm run build
npm run plugin-zip
```

Upload the generated zip, or copy the folder into `wp-content/plugins/` and activate it.

## Usage

1. Open **Block Roles** in the admin menu (administrators with the `manage_options` capability).
2. Tick the blocks each role should be allowed to use, or use Toggle All.
3. Save. The restriction is applied through the `allowed_block_types_all` filter.
4. Use the Export and Import buttons to move a configuration between sites as JSON.

## Configuration

Settings are stored in the `block_roles_settings` option. There are no further configuration files.

## Development

```bash
npm install
npm start       # watch
npm run build
npm run lint:js
npm run lint:css
npm run format
npm run plugin-zip
```

## Licence

GPL-2.0-or-later. See [LICENSE](LICENSE) and <https://www.gnu.org/licenses/gpl-2.0.html>.

Author: Shane Rounce / AceMedia. Repository: <https://github.com/AceMedia/Ace-Block-Roles>
