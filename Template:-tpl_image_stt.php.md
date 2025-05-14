# Template: tpl_image_stt.php

## Purpose
This template file is responsible for rendering image posts/statuses in the social network. It handles:
- Displaying user posts with images
- Showing user reactions and comments
- Providing post management options (edit/delete/report)
- Implementing social sharing functionality

## Key Features
- Dynamic content rendering with RTL (Right-to-Left) support for Arabic text
- User reaction system with multiple emoji options
- Social media sharing integration (Facebook, etc.)
- Post management controls for owners/admins
- Responsive image display

## Database Interactions
- Queries the `forum` table for post content
- Checks the `options` table for image attachments
- Counts reactions from the `like` table
- Tracks comments from the `f_coment` table

## Usage Notes
- Requires Bootstrap 5 for styling
- Uses PDO for database connections
- Includes language support via the `$lang` variable
- Implements security checks via the `$s_st` parameter

## Dependencies
- `reaction_list.php` for reaction display
- Bootstrap 5 CSS/JS
- Font Awesome icons