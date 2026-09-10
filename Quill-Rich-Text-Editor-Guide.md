# Quill Rich Text Editor Guide

Welcome to MyAds!We're excited to bring you this comprehensive guide on how to make the most of the new rich text editor (Quill.js) available in MyAds v4.5.1.This update represents a quantum leap in the content creation experience, providing advanced editing tools and greater flexibility to format your posts and articles.

### What is the Quill.js editor?
Quill.js is a modern, open source rich text editor, designed to provide a smooth, feature-rich editing experience.It is integrated into MyAds to enhance your ability to easily create professional and engaging content, with full support for Arabic language (RTL) and day/night mode.

### Key features of Quill.js editor in MyAds v4.5.1:

1. **Modern editing experience:** Provides a clean and intuitive user interface, making it easier to write and format content.
2. **Full Arabic language (RTL) support:** The editor fully supports right-to-left text direction, ensuring an optimal typing experience for Arabic users.
3. **Day/Night Mode:** The editor automatically adapts to the night or day mode of the MyAds interface, providing visual comfort while working.
4. **Uploading images via AJAX:** You can now upload images directly from the editor using AJAX technology.Images are stored in the platform's `upload/` folder, and their direct links are embedded in the content, eliminating the use of `base64` encoding and improving page performance.
5. **Basic and advanced formatting tools:** The editor includes a wide range of formatting tools such as:
* Bold, Italic, and Underline text.
* Font types and sizes.
* Numbered and bulleted lists.
* Hyperlinks.
* Main and sub-headings.
* Blockquotes.
* Emojis.
6. **Flexibility and Extensibility:** Thanks to its open architecture, developers can extend the capabilities of Quill.js via MyAds' Hooks/Filters system, making it possible to add custom features to the editor.

### Where to use Quill.js in MyAds:
The Quill.js editor is enabled in many sections that require creating or modifying content, including:
* **Community Feed:** When creating new posts.
* **Forums:** When creating or modifying topics and responses.
* **Custom Static Pages:** When creating or editing pages such as “About Us” or “Privacy Policy”.
* **Knowledgebase articles:** When adding or modifying educational articles for store products.

### How to switch to the Quill.js editor (for admins):
As a site administrator, you can control the default editor used on your platform.To switch to Quill.js:
1. Go to the Admin Panel.
2. Go to “Settings”.
3. Find the “Rich Text Editor Switcher” option.
4. Choose `Quill` from the drop-down menu to save changes.

### Tips for MyAds users:
* **Take advantage of image formatting:** Use the direct image upload feature to include screenshots or illustrative charts in your content.
* **Organizing content:** Use headings and lists to organize your articles and posts, making them easier to read and understand.
* **External Links:** Add relevant links to enhance the credibility of your content and provide additional resources to readers.

### For developers:
You can explore `RichTextEditorService` and the Hooks/Filters system (`registered_rich_text_editors`, `active_rich_text_editor`, `render_custom_editor_assets`, `render_custom_editor_js`) to register and customize other text editors or add new functionality to Quill.js via the Plugins system.

We hope this guide helps you take full advantage of the new rich text editor in MyAds v4.5.1 to create more creative and interactive content.

---
*Original Knowledge Base Source: [دليل استخدام محرر النصوص الغني (Quill.js) في MyAds v4.5.1: تعزيز إبداعك وتنسيق المحتوى](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A7%D8%B3%D8%AA%D8%AE%D8%AF%D8%A7%D9%85%20%D9%85%D8%AD%D8%B1%D8%B1%20%D8%A7%D9%84%D9%86%D8%B5%D9%88%D8%B5%20%D8%A7%D9%84%D8%BA%D9%86%D9%8A%20%28Quill.js%29%20%D9%81%D9%8A%20MyAds%20v4.5.1:%20%D8%AA%D8%B9%D8%B2%D9%8A%D8%B2%20%D8%A5%D8%A8%D8%AF%D8%A7%D8%B9%D9%83%20%D9%88%D8%AA%D9%86%D8%B3%D9%8A%D9%82%20%D8%A7%D9%84%D9%85%D8%AD%D8%AA%D9%88%D9%89)*
