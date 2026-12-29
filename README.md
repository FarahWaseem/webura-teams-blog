# Webura website

A responsive eight-page website for Webura, a digital agency in Gaza. I built the frontend during my remote internship there, from August to November 2025.

**[View the live site](https://farahwaseem.github.io/webura-teams-blog/)**

## Pages

Home, About, Services, Projects, Teams, Blog, Blog details and FAQ.

## Features

- Light and dark themes, with a matching logo for each
- Mobile menu and layouts for phones, tablets and desktops
- Project filters with a details window
- Testimonials carousel with buttons, autoplay and swipe
- Search window shared by all pages
- Contact form that checks each field and shows clear errors

The contact form is a frontend demo. It checks the fields but isn't connected to a server yet.

## Built with

HTML5, CSS3 (Grid, Flexbox and custom properties) and JavaScript, with Font Awesome icons and the Poppins font. There is no framework or build step.

## Structure

```
index.html            home page
html/                 the other seven pages
assets/css/shared/    header, footer, themes and shared components
assets/css/           one file for each page
assets/js/shared/     menu, theme switch and search
assets/js/            one file for each page that needs it
```

## Run it

Open `index.html` in a browser, or run `python -m http.server` and visit <http://localhost:8000>.
