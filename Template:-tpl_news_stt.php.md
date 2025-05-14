# Template: tpl_news_stt.php

## Purpose
This template file is responsible for rendering news posts in the system. It handles:
- Displaying news articles with their titles and content
- Showing publication timestamps
- Formatting text with hashtag support

## Key Features
- Clean, responsive news post layout
- Automatic timestamp conversion (shows "ago" time)
- Hashtag detection and linking (#tags become clickable)
- Fixed-height preview design for consistent appearance

## Database Interactions
- Queries the `news` table for content (only active posts with status=1)
- Uses prepared statements for security

## Usage Notes
- Requires Bootstrap for styling
- Uses PDO for database connections
- Includes Arabic language support (RTL text handling)
- Implements security checks via the `$s_st` parameter

## Visual Elements
- Uses a standard news cover image (`cover_news.jpg`)
- Displays news title prominently
- Shows formatted text content with proper spacing
- Includes clock icon with publication time