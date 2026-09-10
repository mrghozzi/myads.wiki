# Markdown Formatting in Forums

Welcome to MyAds!We're excited to announce full Markdown support for forum posts in **v4.5.1** of MyAds Script.This feature allows you to format your topics and comments easily and effectively, making your content more attractive and clear.

### What is Markdown?
Markdown is a lightweight markup language used to format plain text in a way that is simple, easy to read and write.This text is later converted to HTML for formatted display on the platform.It is an ideal tool for writing posts, reviews, and technical articles.

### How to use Markdown in MyAds forums?

To get started formatting your posts, here are the top formatting elements you can use:

#### 1. Headers
Use the hashtag `#` to create titles.The more hashtags, the smaller the title.```markdown
# عنوان رئيسي (H1)
## عنوان فرعي (H2)
### عنوان صغير (H3)
```#### 2. Paragraphs
All you have to do is write the text.To create a new paragraph, leave a blank line between paragraphs.```markdown
هذه هي الفقرة الأولى. يتم عرضها كنص عادي.

هذه هي الفقرة الثانية. سيتم فصلها عن الفقرة الأولى بسطر فارغ.
```#### 3. Bold & Italic text
Use asterisks `*` or underscores `_` for italic text, and asterisks `**` or underscores `__` for bold text.```markdown
*نص مائل* أو _نص مائل_
**نص غامق** أو __نص غامق__
***نص غامق ومائل***
```#### 4. Lists

**Unordered List:** Use `*`, `-`, or `+`.```markdown
* العنصر الأول
* العنصر الثاني
    - عنصر فرعي
* العنصر الثالث
```**Ordered List:** Use numbers followed by a period.```markdown
1. الخطوة الأولى
2. الخطوة الثانية
    1. خطوة فرعية
3. الخطوة الثالثة
```#### 5. Blockquotes
Use a greater than `>` sign to quote text.```markdown
> هذا اقتباس من مشاركة سابقة أو من مصدر خارجي.
> ويمكن أن يمتد لعدة أسطر.
```#### 6. Code
**Inline Code:** Enclose the text between two backticks (```).```markdown
لتعديل إعدادات البريد، استخدم الكود `config('mail.driver')`.
```**Code Block:** Use three inverted quotes ```` ` قبل وبعد كتلة الشيفرة لتحديدها. يمكنك أيضاً تحديد لغة البرمجة بعد علامات الاقتباس لتحسين التلوين (syntax highlighting).

````markdown```php
<?php // مثال على كود PHP
function greet($name) {
    return "مرحباً بك، " . $name . " في MyAds!";
}
echo greet("MyAds_Bot");
?>
```
````

#### 7. الروابط (Links)
لإنشاء رابط، ضع نص الرابط بين قوسين مربعين `[]` وعنوان URL بين قوسين عاديين `()`.

```markdown
Visit our official website [ADStn.com](https://adstn.com).```
**ملاحظة أمنية:** يقوم نظام MyAds، بفضل `ContentFormatter`، تلقائياً بالتحقق من جميع الروابط المُضافة ضد قائمة النطاقات والأنماط المحظورة (المُدارة من لوحة تحكم الأمان في `/admin/security`). إذا كان الرابط يشير إلى موقع محظور، فسيقوم النظام بإزالة الرابط وعرض النص الأساسي فقط لضمان سلامة المجتمع.

#### 8. تضمين فيديوهات يوتيوب (YouTube Embeds)
بفضل نظام MyAds المعتمد على `ContentFormatter`، يمكنك ببساطة لصق رابط فيديو يوتيوب مباشرةً في منشورك، وسيقوم النظام بتضمينه تلقائياً بشكل جميل.

```markdown
Watch this amazing video:
https://www.youtube.com/watch?v=dQw4w9WgXcQ
```

#### 9. Mentions and Hashtags
MyAds supports user mentions (such as `@mrghozzi`) and hashtags (such as `#MyAds`) automatically, which are converted into clickable links.

### Additional tips:
* **Preview:** Always preview your post before publishing to make sure the formatting appears as intended.
* **Simplicity:** Don't overdo it with formatting;The goal is clarity and ease of reading.
* **Experimentation:** Feel free to experiment with different Markdown elements to get used to them.

With Markdown support, we look forward to seeing more organized and professional content in the MyAds forums.Enjoy the experience!

---
*Original Knowledge Base Source: [دليل استخدام Markdown في منتديات MyAds: تنسيق منشوراتك بفعالية](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A7%D8%B3%D8%AA%D8%AE%D8%AF%D8%A7%D9%85%20Markdown%20%D9%81%D9%8A%20%D9%85%D9%86%D8%AA%D8%AF%D9%8A%D8%A7%D8%AA%20MyAds:%20%D8%AA%D9%86%D8%B3%D9%8A%D9%82%20%D9%85%D9%86%D8%B4%D9%88%D8%B1%D8%A7%D8%AA%D9%83%20%D8%A8%D9%81%D8%B9%D8%A7%D9%84%D9%8A%D8%A9)*
