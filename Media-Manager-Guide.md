# Media Manager Guide

Available starting with version v4.4.0 and continuing in the latest stable version v4.5.4, MyAds Media Manager is a crucial central management tool for website administrators, giving them complete, efficient and secure control over all uploaded media assets.Whether these assets are images, videos, audio files, documents, or any other type of digital attachments, this manager ensures organized content management, keeping your site healthy and efficient.

---

### 1. What is Media Manager?

MyAds Media Manager is an integrated admin dashboard designed to simplify the process of managing your site's digital content.Enables you to:

* **Comprehensive, unified view:** View all system-wide uploaded files in one place, to provide a clear, unified view of all your digital assets.
* **Instant Preview:** Preview video and audio files directly within the interface to quickly identify their content without having to open them in external applications.
* **Smart and safe renaming:** Easily change file names to improve organization or boost SEO with descriptive names.The system automatically updates all links associated with the file in the database to ensure that no content is broken.
* **Permanent and Protected Deletion:** Securely and permanently remove files from your system, ensuring that all references and associated links in the database are removed to prevent broken links or orphan files.These operations are performed only within the folders designated for uploading, which enhances the security of the system and protects it from potential vulnerabilities.
* **Advanced search and filtering:** Quickly identify specific files using multiple criteria such as name, type, owner, or upload date, making it easier to access the desired content effectively.

This manager aims to provide an organized and secure digital storage environment for your site, improving its performance and facilitating daily management tasks.

### 2. Access the media manager

To access Media Manager and start managing your site files, follow these steps in the administration dashboard:

1. Log in to your manager account.
2. Go to the administration control panel via the path `/admin`.
3. In the side menu, find the “**Tools**” or “**Management**” section.
4. Click on **Media Manager, or you can go directly to the path: `/admin/media`.

You will be directed directly to the Media Manager page, where you have all the tools needed to effectively manage your media assets within an integrated interface.

### 3. Interface overview

When you enter the media manager, you will find an intuitive and powerful user interface that shows you:* **File List:** A detailed display of all uploaded files in an organized table format, including the following basic information for each file:
* **Thumbnail preview:** A thumbnail view of visible files (such as images) or an identifying icon for other file types (such as documents or audio files).
* **File name:** The current name of the file, with the ability to modify it.
* **Type:** The specified file type (example: `image/jpeg`, `video/mp4`, `application/pdf`).
* **Size:** File size (such as bytes, kilobytes, or megabytes) to track space consumption.
* **Owner:** The name of the user who uploaded the file, to facilitate tracking the source.
* **Upload Date:** The date and time the file was uploaded.
* **Search and Filter Bar:** Allows you to quickly and effectively select specific files based on name, type, owner, or other criteria.
* **Action buttons:** For each file, you will find icons or buttons that allow you to perform specific operations such as rename or delete.

### 4. Main features and how to use them

#### A.Browse and monitor files
The main interface of the media manager enables you to easily monitor all uploaded files, including their types, sizes, and the users responsible for uploading them.This regular monitoring helps maintain content quality, prevent unauthorized use of storage space, and identify unnecessary files to improve site performance.

#### b.Rename files
If you need to change the name of a file, whether to improve SEO, correct a typo, or standardize nomenclature:
1. Find the file you want to rename in the list.
2. Click on the “**Rename**” icon (usually a pencil icon).
3. A dialog box will appear asking you to enter the new name for the file.
4. Make sure to choose a descriptive and appropriate name (keeping keywords in mind for SEO optimization if possible), then click “**Save**”.

> **Link Preservation Feature:** The system automatically updates all links associated with this file in the database (such as links within posts and comments) to ensure that no content is broken after renaming it.This advanced feature fully protects your site integrity and user experience from broken links.

#### c.Delete files
To delete a file that is no longer wanted or necessary to free up storage space or remove old content:
1. Find the file you want to delete in the list.
2. Click on the “**Delete**” icon (usually the trash can icon).
3. A confirmation dialog box will appear.**IMPORTANT NOTICE:** Please read the confirmation message carefully before proceeding.Deleting certain files may directly affect the content of users' posts or other sections of your site if they are still using them.**Deletion cannot be undone.**
4. After confirmation, the file will be securely deleted from your system and storage.> **MyAds secure deletion mechanism:** MyAds adopts an improved secure deletion mechanism, which begins by removing all references to the file from the database, and then physically deleting it from the file system.The system ensures that deletions occur **exclusively** within the folders designated for uploading (`public/upload/`), protecting sensitive system files from any unauthorized access or accidental deletion (such as settings files or basic script files).This significant security improvement, introduced starting with v4.4.0 and continuing in the latest platform releases such as v4.5.4, significantly reduces the possibility of "orphaned files" or broken links, keeps the database and storage space clean and ensures optimal platform performance.

### 5. Best practices for media management

* **Regular Monitoring:** Review your media assets regularly to ensure all content is relevant, up-to-date, and compliant with your site policies.This also helps identify any unnecessary large files that can be removed to free up storage space and improve download speed.
* **Good Organization:** Use the renaming features to keep file names clear and consistent.This makes it easier to search and manage in the future and can improve SEO for some file types (such as images) by using descriptive keywords in their names.
* **Be careful when deleting:** Before deleting any file, make absolutely sure that it is no longer used anywhere vital on your site to avoid breaking links or spoiling the user experience.It is always advisable to double check before making a deletion decision.

---

### Conclusion

A core and ongoing feature from v4.4.0 to the latest v4.5.4, MyAds Media Manager provides an essential and powerful tool for all website administrators to fully control their media assets.Through comprehensive monitoring, secure link-preserving renaming, and careful deletion within a safe and defined environment, you can keep your site organized, efficient, and free of clutter, enhancing the overall quality of your users' experience and ensuring the long-term sustainability of your digital content.

---
*Original Knowledge Base Source: [إدارة الأصول الإعلامية في MyAds: دليل استخدام مدير الوسائط (Media Manager)](https://www.adstn.ovh/kb/myads:%D8%A5%D8%AF%D8%A7%D8%B1%D8%A9%20%D8%A7%D9%84%D8%A3%D8%B5%D9%88%D9%84%20%D8%A7%D9%84%D8%A5%D8%B9%D9%84%D8%A7%D9%85%D9%8A%D8%A9%20%D9%81%D9%8A%20MyAds:%20%D8%AF%D9%84%D9%8A%D9%84%20%D8%A7%D8%B3%D8%AA%D8%AE%D8%AF%D8%A7%D9%85%20%D9%85%D8%AF%D9%8A%D8%B1%20%D8%A7%D9%84%D9%88%D8%B3%D8%A7%D8%A6%D8%B7%20%28Media%20Manager%29)*
