# Template: tpl_post_stt.php

## Purpose
This template file handles the rendering of social posts in the system. It provides:
- Complete post display with user information
- Interactive reaction and comment features
- Post management options (edit/delete/report)

## Key Features
- Responsive post layout with user avatar and info
- Advanced reaction system with 8 emoji options
- Comment count and linking functionality
- Right-to-left (RTL) text support for Arabic content
- Hashtag detection and linking (#tags become clickable)
- Post management dropdown for owners/admins

## Database Interactions
- Queries `forum` table for post content (only active posts)
- Checks `users` table for author information
- Counts reactions from `like` table
- Tracks comments from `f_coment` table
- Uses prepared statements for security

## Technical Details
- Uses Bootstrap for responsive styling
- Implements PDO for database connections
- Includes language support via `$lang` variable
- Has security checks via `$s_st` parameter
- Uses SVG icons for visual elements

## Integration Points
- Includes `reaction_list.php` for reaction display
- Works with the main forum/status system
- Supports both regular posts and sponsored content