# HTML5 Banner Creative/Production Overview
> This document outlines some the of gotchas that have been presented thus far in regards to designing and developing HTML5 banner ads.

## LCD File Size Limits
- Max zip file size: 300k (CSS, HTML and Javascript libraries = ~100k)
- Max number of files in zip: 100
- Max index file size: 64k

Images should be delivered from the designer fully compressed to meet the file size limitations required. There is no longer secondary compression that happens in the production process. A conversation should happen between the developer and designer to figure out how much the Javascript libraries, CSS and HTML weigh in order to ensure that the designer knows what the final compression should be for images used within the banner.

For more on image optimization, see [Image Optimization Best Practices](https://razorfish-nw.atlassian.net/wiki/display/ADDEVSTAN/Image+Optimization+Best+Practices).


## Browser Matrix
For more, see [Razorfish HTML5 Banner matrix](https://razorfish-nw.atlassian.net/wiki/display/ADDEVSTAN/HTML5+RF+Standard+Browser+Matrix). 

**Note:** This is a living document and will change with software and technology shifts.


## Packaging The Ad
The recommendation is to package all of the code and necessary files (e.g. images, CSS, JavaScript) within a zip file. Making the ad self-contained within the zip will reduce rendering latencies, issues with blocked resources, and make the ad independent from a network connection. Whenever possible, include all code within the HTML file itself. Within the same zip file, refer to a relative path within the HTML code to reference assets (image, CSS, and Javascript files).


## Fonts
Unless you are using a font that is declared web safe (See [Font Stack](http://www.cssfontstack.com/) for more.), fonts need to be included in the final zip file that is delivered. And for the designers, it's not just an OTF and TTF world anymore. The following web font formats will need to be delivered in the final package.

- **EOT:** Mostly for Internet Explorer as it has supported this proprietary Embedded OpenType (EOT) standard from the late 1990s.
- **WOFF:** Mostly for Mozilla browsers. Unlike EOT, the Web Open Font Format (WOFF) is in the process of being standardized as a recommendation by the W3C which published WOFF as a working draft back in July 2010.
- **TTF:** Mostly for versions of Chrome and Safari. TrueType is a font standard developed in the late 1980s, by Apple and Microsoft. TrueType is the most common font format for both the Mac OS and Microsoft Windows operating systems.
- **OTF:** Mostly for versions of Chrome and Safari. OpenType is a format for scalable computer fonts. It was built on TrueType, and is a registered trademark of Microsoft. OpenType fonts are used commonly today on the major computer platforms.

Why aren't SVGs included? Basically, because they weigh more. Read about SVGs vs. TTFs [here](http://blog.pictonic.co/post/32869817328/svgs-are-cool-but-icon-fonts-are-just-10-of).

Side note: For banners, if the font is hosted on a font streaming service e.g. TypeKit, the font endpoint URL will need to be sent to the ad server and whitelisted. And beware that some ad servers aren't set up to handle this technique yet. 

For more, see [Fonts & Icons](https://razorfish-nw.atlassian.net/wiki/display/ADDEVSTAN/HTML5+Ad+Development+Standards#HTML5AdDevelopmentStandards-Fonts&Icons) in our internal HTML5 tech-focused guide.


## What can I do with HTML5?
To start gathering ideas, use the following queries:

- [Insert Adjective] CSS animations
- [Insert Adjective] canvas animations

After you find something cool, check out <http://caniuse.com> for whether or not certain tags/elements are supported. See the Browser Matrix above for more. 


## Fallback/Backup Experience or Image
It is common practice to use the \<noscript\> tag in order to handle the fallback experiece for when a user's browser has Javascript enabled or when it doesn't support client-side scripting. 

This tag supports an image or a version of the experience that doesn't use Javascript to be loaded. See page 14 of the [IAB HTML5 Guide](http://www.iab.net/html) for more. 

Side note: If your ad contains CSS animations, these will still play even though Javascript is disabled. In these situations, you may need to include your \<noscript\> tag above the elements containing the CSS animations. Otherwise, you may never see the \<noscript\> content.


## Flash &#10137; HTML5 Conversion Tools
A current best practice is to stay away from these. The HTML generated from these converters is hard to read and makes updating the content in the future very difficult and time consuming. 


## IAB Guide: Best Practices
See <http://www.iab.net/html5> for more.


## IAB Guide: Work In Progress
See the public comment draft of the IAB HTML5 standards at <https://docs.google.com/spreadsheets/d/1iVZvlqcq5_c7jVi0uzUUXzybMnozAPbhlV3RaRwnqVA/edit#gid=1623465156>.
 

## Glossary of Terms
Below are some common terms being thrown around when discussing HTML5 ads.

**HTML5** – An acronym for Hypertext Markup Language, version 5. HTML5 extends earlier versions to include tags for processing video, audio, canvas, an other embedded audio and video items without requiring proprietary plug-ins and APIs. HTML5 has been used as an alternative to developing and executing interactions similar to those using Adobe Flash but with very different technology.

**Javascript libraries** – A collection of pre-written code used to simplify development of web-based applications.

**Minification** – The practice of removing unnecessary characters from code to reduce its size, removing unnecessary spacing, and optimizing the CSS code; thus improving load times. 

**Caching** – The practice of temporarily storing files on local servers for quick retrieval the next time the file is needed. Cached files supply an old copy that may not be up to date with the file stored at the original source, but are often necessary for improving page load performance.

**CDN (Content Delivery Network)** – An acronym for Content Distribution Network, a CDN is a system of geographically dispersed servers used to provide web content to a browser or other client. Files are strategically pulled from a server on the network based on the location of the user, the requesting server, and the delivery server of the CDN to provide the best delivery performance.
> These typically are used to store common Javascript libraries (e.g. jQuery), images, fonts and videos. Their special caching ability allows them to speed up the time that a webpage takes to load. That is, if the webpage being visited contains the cached content. 

**Font Subsetting** – Subdivision of a font package into smaller packages that can be delivered in a more efficient manner and decrease total file size.  
> See [this demo](http://www.fontsubsetter.com/en-US/Adsdemo) for a better understanding.

**DOM (Document Object Model)** - The Document Object Model (DOM) is a cross-platform and language-independent convention for representing and interacting with objects in HTML, XHTML, and XML documents. The nodes of every document are organized in a tree structure, called the DOM tree.
> Want to see this? Right click in your browser and select Inspect Element.

**Supporting files** – In the context of HTML file loads, supporting files are files that the browser needs to reference in order to execute display of file contents and any interactions. Examples of supporting files include JavaScript libraries, font libraries, CSS files, and others.

**Z-index** – Enumerated layers of elements and content on a publisher’s webpage. Consideration of the z-element in page content design such as navigation, imagery, and ads is important for providing a seamless experience when page content overlaps (i.e. an expanding ad with a z-index that is lower [on the z-index scale] than navigational elements may give the appearance that page navigational elements are showing through the expanded portions of the ad).

For more, see the extensive [glossary of terms](https://docs.google.com/spreadsheets/d/1iVZvlqcq5_c7jVi0uzUUXzybMnozAPbhlV3RaRwnqVA/edit?usp=sharing). **Note:** This document is the IAB draft and things are likely to change.