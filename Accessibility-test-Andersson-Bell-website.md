Accessibility test of the ADSB website

# Introduction

I run tests on the [Andersson Bell](https://adsb.co.kr/) website, this is a website of South-Korean designer clothing. Andersson Bell is a kind of mix between the Scandinavian and Korean cultures, to explain it in short. I chose this site as this is my favorite brand and they're collections attract me.

The tests will be primarily focused on accessibility, as this is a really important topic right now in this current sprint in school. I'll be testing using Chrome's Lighthouse. Lighthouse runs a lot of tests against a website, and then generates a report on how well the page did. After that, you can use the failing tests as indicators on what can be improved on a site. 
After that I will be running some manual tests. For example, I will use my Tab to go through the page. To see if a keyboard only user can navigate properly through the website. 
On top of that I will use a screen reader to guide me through the page, and I will be discussing the interactive elements as well as the headings and landmarks.
At last, I'll provide information about the coloring and contrasting.

# Lighthouse test

![ADSB % lighthouse analyzer 'setup'](https://i.imgur.com/luel5nv.png)

In Google Chrome you can find a built in page analyzer. You can use this to gain more knowledge about your site's performance, accessibility, best practices, SEO and progressive web app. But in this document we will be covering accessibility only.

After running the Lighthouse test, the first thing that i saw was this: ![Lighthouse test score](https://i.imgur.com/FsiyalD.png)

75% sounds good, but what changes to the code can we make to get this score up? 

There are three errors showing concerning the names and labels. In Lighthouse, whenever they find a point of improvement, you can open up a point of notice, and it will show more info on the relevant point on what the 'failing elements' exactly are, and how to change this for the better.

![Lighthouse point of notices](https://i.imgur.com/ksbn9HF.png)





