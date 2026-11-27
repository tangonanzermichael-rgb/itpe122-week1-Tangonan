# Browser DevTools Investigation: https://www.pagasa.dost.gov.ph

## B1. Elements Panel
- **Inspected element:** `<h1>` (main heading)
- **Attribute noted:** `class` (CSS class name of the heading)
- **Parent element:** `<div>` (container that holds the heading)
- **Screenshot:** `screenshots/b1-elements.png`

**After reload:**

My text change disappeared after reloading the page because DevTools only makes temporary changes in my browser. It does not change the original files stored on the website's server.

## B2. Styles Panel

**Computed / Applied Styles:**

- **color:** `rgb(0, 51, 102)` (dark blue)
- **font-family:** `Arial, sans-serif`
- **font-size:** `16px`

**Struck-through property:** Record one actual crossed-out CSS property.

The browser ignored this property because another CSS rule has higher priority or overrides the original declaration.

- **Screenshot:** `screenshots/b2-styles.png`

## B3. Network Panel

![Network request list](screenshots/b3-network.png)

| What I checked | My finding |
|---|---|
| Request URL | Actual HTML document URL |
| Request method | GET (verify in DevTools) |
| Status code | Record actual status |
| Content-Type (response header) | Record actual response header |
| Server (response header, if shown) | Record actual value or Not shown |
| Total number of requests | Record actual number |
| Total data transferred | Record actual amount |
| Load time (no throttling) | Record actual time |
| Load time (Slow 4G) | Record actual time |
| Largest file and its size | Record actual filename and size |

## B4. Reflection

The PAGASA website makes many requests because it needs different files to display the complete webpage. These files include HTML, CSS, JavaScript, images, weather information, and other resources. The Slow 4G test shows that people with weak internet connections in Davao Oriental may experience slower loading times. Large files and many requests can make the website take longer to load. This is why websites should be optimized to work properly even with slow internet connections.