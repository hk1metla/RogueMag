# Rogue Mag

Rogue Mag is a static e-magazine website about web development, mobile technology and gaming. Shahzaib Naeem designed and built it in September 2023 with HTML, CSS and JavaScript.

![Rogue Mag home page](images/1.png)

## Pages

| Page | File | What it does |
| --- | --- | --- |
| Home | `index.html` | Hero section, three category cards and a promo video with a Watch Now / Pause button (`js/homeScript.js`) |
| About | `pages/about.html` | About the magazine and its founder, with an image carousel (`js/aboutscripts.js`) |
| Web, Gaming, Android | `pages/web.html`, `pages/gaming.html`, `pages/android.html` | Article cards with Read more toggles (`js/articles.js`) |
| Contact | `pages/contactUs.html` | Contact form, contact details and an embedded Google Map |
| Log in, Sign up | `pages/login.html`, `pages/signup.html` | Front-end forms only. Sign-up checks that every field is filled, the email format and the terms checkbox (`js/signup.js`) |
| Report | `pages/report.html` | Design report: inspiration, accessibility, usability, evaluation, resources, wireframe and mock-ups |

Each page has its own stylesheet in `styleSheet/`. The site wireframe is `images/homeWire.jpg` and screenshots of the finished pages are `images/1.png` to `images/7.png`.

![About the founder page](images/3.png)

## Run it locally

The pages link to each other with root-relative paths such as `/styleSheet/style.css`, so serve the folder from its root instead of opening the files directly:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Known issues in the 2023 version

These are left as they were so the repository matches the original files.

- The category cards on the home page link to `gaming.html`, `android.html`, `web.html` and `about.html` at the site root instead of `pages/`, so those links return 404. The navigation bar links work.
- The "Back to reading" buttons on the About page link to `pages/index.html`, which does not exist.
- The About page carousel refers to `images/img3.jpg`, which is not in the project.
- There is no back end. The log-in form does not load `js/login.js`, and after validation the sign-up form redirects to an external placeholder page and shows a leftover test alert.

## Files and dates

The files are the original versions, last modified on 17 September 2023. The HTML, CSS and JavaScript files keep their original Windows (CRLF) line endings.

## Credits

Code, text, page design and the report: Shahzaib Naeem. `images/metla.jpeg` is a photo of the author, and `images/1.png` to `images/7.png` are screenshots of this site.

As listed in the report, the photographs come from Unsplash and the home-page video from Mixkit. They remain the property of their creators. Icons are from Boxicons and Ionicons, and fonts from Google Fonts.

## Copyright

© 2023 Shahzaib Naeem. All rights reserved for the code, text and design. No licence is granted to copy or republish them.
