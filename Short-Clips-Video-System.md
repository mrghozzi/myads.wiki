# Short Clips Video System

### Introduction

Welcome to the MyAds **Clips** system guide!This feature is a vital component of our integrated ad exchange and social network platform, and aims to enable you to easily create and share short, engaging videos with your community.Whether you want to showcase your skills, document special moments, or deliver quick and intense educational content, short clips provide an excellent visual way to express and interact.The system supports seamless creation and display of clips via the responsive web interface and native MyAds mobile app (developed using Flutter 3.27+), ensuring your content reaches a wide audience and providing a rich, comprehensive user experience under MyAds version **v4.5.2**.

## 1. Create short clips

You can easily create and upload your short clips across the platform, whether through the web interface or the MyAds mobile app:

### A.Via the web interface

1. **Access the post builder:** From the **Home Feed (Community Feed)** page, look for the “What's on your mind?” field.Or click the "Create a new post" button.
2. **Choose to upload video:** Click on the **Upload Video** or **Multimedia** icon that appears within the post creator options.This option will upload your short video clip (categorized as `s_type=14`).
3. **Upload Clip:** Choose the short video file you would like to share from your computer.
* **Important Note:** The video clip must adhere to the settings specified by the site administration regarding the maximum size and supported file types.MyAds supports popular video formats such as MP4 and WebM to ensure optimal compatibility.
4. **Add details:** Write an attractive and concise description of your clip.Use relevant **Hashtags** to increase exposure (e.g. `#Short_Clips`, `#MyAdsClips`), and you can tag other users using **@Mentions** to link them to your content.

### b.Via native MyAds mobile app (Flutter)

**Clips** built into MyAds (Flutter) provides a seamless and optimized experience for creating short video content right from your phone:

1. **Open the application:** Launch the MyAds application on your smart device (Android/iOS).
2. **Create content button (+):** Look for the content creation button (`+`), which is usually located in the bottom or top navigation bar of the app.
3. **Choose “Short Clip” or “Video”:** Choose this option to open the interface for recording or uploading short clips.
4. **Record or Upload:** You can either record a new video directly using your phone's camera, or choose a pre-existing clip from your photo gallery.
5. **Publishing:** After adding the description and **Hashtags**, publish your clip for the MyAds community to see.

## 2. Share and publish short clips

Once you've created your short, it's time to share it to maximize its reach and impact:1. **Privacy Settings:** When publishing the clip, you can select the appropriate privacy level.Short clips follow your profile's general privacy settings (**Public**, **Followers Only**, or **Private**).Note that profiles set to “for followers only” or “private” will automatically add a `noindex, nofollow` tag to the clip post’s Meta data to prevent search engines from indexing it, ensuring that the content is kept private.
2. **Description and Hashtags:** Write a clear and concise description that reflects the content of the clip.**Hashtags** are essential to increase the discoverability of your clip by interested users;For example, if your section is about 'SEO tips', use `#SEO_Tips` and `#SEO_Optimization`.
3. **Mention Users (@Mentions):** If your clip is about or includes specific users, you can tag them so they can be notified, expanding the reach of your content.
4. **Promoted Posts:** To increase views of your short clips and enhance their reach, you can use the **Promoted Posts” system** in exchange for **PTS** points to ensure they reach a wider audience within the **Main Feed (Community Feed)**.

## 3. Interact with short clips

Engagement is at the core of the MyAds social experience, and is a key part of the short clip system:

1. **Advanced viewing and interaction:** Short clips appear within the **Main Feed (Community Feed)** and on their dedicated Short Clips page (`/clips`).When you click on any clip, it will open in the **Immersive Clips Viewer** for an enhanced and innovative viewing experience.This experience is characterized by several elements:
* **Attractive profiles:** Users' profile photos appear on sections in a stylish hexagon design, with active status indicators and verified badges, reflecting the modern UI (Glassmorphism) in MyAds v4.5.2.
* **Improved readability:** Long section descriptions are automatically truncated with a “Show more/Show less” option to improve readability and avoid distraction.
* **Precise sharing:** The URL updates dynamically (such as `/clips#{id}`) as you scroll, allowing you to share specific links to clips directly.
You can interact with clips by **Liking (Reactions)** using emojis, adding **Comments**, or **Reposting** to share the clip with your followers.
2. **Comments:** Comments now appear in a sidebar panel integrated into your viewing experience, allowing you to interact effectively without leaving the video.Encourage yourself to leave constructive comments, ask questions, or provide support to the creators of the clips.
3. **Reactions:** Use the available emojis (such as like, love, laugh) to express your feelings about the content quickly and effectively.
4. **External Share API:** Short clips can be easily shared on external platforms (such as other social media) using the custom endpoint `/share`, enhancing the reach of your content to new audiences.

## 4. Tips for creating engaging and effective short clips

To make the most of MyAds' short clip system, follow these tips:* **Quality first:** Try to use high-quality videos as much as possible (image and audio resolution) to provide an excellent viewing experience and attract attention.
* **Engaging Content:** Focus on creating unique, entertaining, or educationally valuable content that quickly grabs viewers' attention within the first seconds.
* **Ideal Duration:** Keep your clips as short as possible.The most successful short clips are often between 15 seconds and 1 minute in length.
* **Interact with the audience:** Be interactive with your audience’s comments and messages on your clips to encourage more discussion and build a community around your content.
* **Content diversity:** Try different types of clips (educational, entertainment, diary, challenges) to see what your audience prefers and what gets the best engagement.
* **Search Engine Optimization (SEO):** Short clips are powered by `VideoObject` Schema.org Structured Data (**JSON-LD**), which helps search engines better understand and index your content, and increases the likelihood of your clips appearing in search results and video rankings.

### Conclusion

We invite you to explore this powerful feature and start creating your own unique clips and sharing them with the world, to interact and connect with the MyAds community in a new and innovative way.

---

---
*Original Knowledge Base Source: [دليل نظام المقاطع القصيرة (Clips) في MyAds: إنشاء، مشاركة، والتفاعل](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D9%86%D8%B8%D8%A7%D9%85%20%D8%A7%D9%84%D9%85%D9%82%D8%A7%D8%B7%D8%B9%20%D8%A7%D9%84%D9%82%D8%B5%D9%8A%D8%B1%D8%A9%20%28Clips%29%20%D9%81%D9%8A%20MyAds:%20%D8%A5%D9%86%D8%B4%D8%A7%D8%A1%D8%8C%20%D9%85%D8%B4%D8%A7%D8%B1%D9%83%D8%A9%D8%8C%20%D9%88%D8%A7%D9%84%D8%AA%D9%81%D8%A7%D8%B9%D9%84)*
