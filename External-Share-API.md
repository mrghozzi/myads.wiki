# External Share API

The MyAds platform offers an External Share API to enable site developers and content owners to easily share content from their sites directly to the MyAds community feed.This interface aims to improve users' experience by allowing them to pre-populate the MyAds post editor with specific information, saving time and encouraging engagement.

### What is the External Sharing API?
It is a script endpoint (`/share`) that allows you to create links or buttons on your external site that, when clicked, directs the user to a new MyAds post creation page with specific data (text, link, hashtags, mentions) automatically filled in the post editor.

### Endpoint
The main link of the sharing interface is:
`https://yourdomain.com/share`

Where `yourdomain.com` is your MyAds domain.

### Supported parameters (Query Parameters)
You can pass data to this endpoint using the Query Parameters in the URL:

1. **`text`**: (Optional) The body text that will be filled in in the post editor.It can include a description or message.
* **Example:** `?text=%20great article%20%20worth reading!`

2. **`url`**: (Optional) The URL of content you want to share.MyAds will automatically parse this link to create a Link Preview if available.
* **Example:** `?url=https://example.com/article`

3. **`hashtags`**: (Optional) Comma-separated hashtags (`,`) to add to the post.
* **Example:** `?hashtags=Technology,News,MyAds`

4. **`mentions`**: (Optional) Usernames separated by a comma (`,`) to indicate them in the post.These names must be present in the MyAds system.
* **Example:** `?mentions=mrghozzi,myads_bot`

5. **`type`**: (Optional) Hint for the type of post to create.The system may use this hint to improve the creation experience.Possible values ​​include `link` (default when `url` is present), `text`, `video_url`, and others.
* **Example:** `?type=video_url&url=https://youtube.com/watch?v=xyz`

### Usage examples
To create an effective share link, you must encode the parameter values using `urlencode` to avoid problems with special characters and spaces.

**1.Share simple text:**```html
<a href="https://yourdomain.com/share?text=%D9%84%D9%82%D8%AF%20%D9%88%D8%AC%D8%AF%D8%AA%20%D9%87%D8%B0%D8%A7%20%D8%A7%D9%84%D9%85%D9%88%D9%82%D8%B9%20%D8%A7%D9%84%D8%B1%D8%A7%D8%A6%D8%B9%20%D8%B9%D8%A8%D8%B1%20MyAds!">شارك على MyAds</a>
```**2.Share link with text:**```html
<a href="https://yourdomain.com/share?text=%D9%84%D8%A7%20%D8%AA%D9%81%D9%88%D8%AA%D9%88%D8%A7%20%D9%82%D8%B1%D8%A7%D8%A1%D8%A9%20%D9%87%D8%B0%D8%A7%20%D8%A7%D9%84%D9%85%D9%82%D8%A7%D9%84%20%D8%B9%D9%86%20%D8%A3%D8%AD%D8%AF%D8%AB%20%D8%A7%D9%84%D8%AA%D9%82%D9%86%D9%8A%D8%A7%D8%AA!&url=https://techblog.com/new-tech">شارك مقال التقنية</a>
```**3.Share a link with hashtags and mentions:**```html
<a href="https://yourdomain.com/share?text=%D8%B4%D8%A7%D9%87%D8%AF%D9%88%D8%A7%20%D9%87%D8%B0%D8%A7%20%D8%A7%D9%84%D9%81%D9%8A%D8%AF%D9%8A%D9%88%20%D8%A7%D9%84%D8%AA%D8%B9%D9%84%D9%8A%D9%85%D9%8A!&url=https://youtube.com/watch?v=myvideo&hashtags=%D8%AA%D8%B9%D9%84%D9%8A%D9%85,%D9%81%D9%8A%D8%AF%D9%8A%D9%88,MyAds&mentions=mrghozzi">شارك فيديو تعليمي</a>
```**4.Dynamic share button (using JavaScript):**
You can create a JavaScript function to dynamically generate the link:```javascript
function shareOnMyAds(text, url, hashtags, mentions) {
    let shareUrl = 'https://yourdomain.com/share?';
    if (text) shareUrl += 'text=' + encodeURIComponent(text) + '&';
    if (url) shareUrl += 'url=' + encodeURIComponent(url) + '&';
    if (hashtags) shareUrl += 'hashtags=' + encodeURIComponent(hashtags) + '&';
    if (mentions) shareUrl += 'mentions=' + encodeURIComponent(mentions) + '&';
    
    // إزالة '&' الزائدة في النهاية إذا وجدت
    if (shareUrl.endsWith('&')) {
        shareUrl = shareUrl.slice(0, -1);
    }
    
    window.open(shareUrl, '_blank');
}

// مثال للاستدعاء:
// shareOnMyAds('هذا محتوى جديد!', 'https://mysite.com/new-content', 'جديد,محتوى', 'user1,user2');
```### Important notes
* **URI Encode:** Always make sure to use `encodeURIComponent()` in JavaScript or a similar function in your programming language to encode parameter values.
* **Log in:** The user must be logged in to MyAds for the sharing interface to be fully functional.If you are not registered, you will be directed to the login page first and then to the post editor.
* **Security:** Do not pass any sensitive or personal data through this sharing interface.
* **Documentation:** For more details about other APIs and how to interact with MyAds, you can visit the MyAds developers page at `/developer`.

This interface is a powerful tool to connect your site to the MyAds community, which increases user interaction and the spread of your content.

---
*Original Knowledge Base Source: [دليل استخدام واجهة برمجة تطبيقات المشاركة الخارجية (External Share API) في MyAds](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A7%D8%B3%D8%AA%D8%AE%D8%AF%D8%A7%D9%85%20%D9%88%D8%A7%D8%AC%D9%87%D8%A9%20%D8%A8%D8%B1%D9%85%D8%AC%D8%A9%20%D8%AA%D8%B7%D8%A8%D9%8A%D9%82%D8%A7%D8%AA%20%D8%A7%D9%84%D9%85%D8%B4%D8%A7%D8%B1%D9%83%D8%A9%20%D8%A7%D9%84%D8%AE%D8%A7%D8%B1%D8%AC%D9%8A%D8%A9%20%28External%20Share%20API%29%20%D9%81%D9%8A%20MyAds)*
