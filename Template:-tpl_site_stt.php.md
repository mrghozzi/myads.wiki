## tpl_site_stt.php - Site Status Template
### Purpose
This template file renders site/directory listings in the social network interface. It handles the display of:

- Site/directory information cards
- User interactions (reactions, comments)
- Sharing functionality
- Admin/owner management options
### Key Features
- Site Card Display : Shows site name, description, URL preview, and category
- User Interactions :
  - Reaction system with 8 emoji options (like, love, dislike, etc.)
  - Comment count display
  - Share functionality
- Admin Controls : Edit/delete options for owners/admins
- RTL Support : Automatic right-to-left text alignment for Arabic content
- Security : Protected by `$s_st` parameter check
### Database Interactions
Queries the following tables:

- `directory` - Main site/directory information
- `users` - User data for site owners
- `cat_dir` - Category information
- `like` - Reaction data
- `options` - Comment counts
### Technical Details
- Uses PDO for database connections
- Requires Bootstrap for styling
- Supports multilingual content via `$lang` variable
- Includes security checks via `$s_st` parameter
- Uses prepared statements for SQL queries
### Integration Points
- Works with `reaction_list.php` for reaction display
- Part of the main directory/site display system
- Compatible with the social network interface