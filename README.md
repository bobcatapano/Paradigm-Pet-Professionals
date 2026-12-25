# Live Demo
<a href="https://d3nlb5xg1jbq3b.cloudfront.net/State_and_Cities_WebSite/index.html" target="_blank" rel="noopener noreferrer">Open Link</a>

<img width="762" height="531" alt="pet_professional" src="https://github.com/user-attachments/assets/0be16a17-9785-47b5-95ac-61101e0c04f6" />

# Paradigm Pet Professionals

A prototype website for **Paradigm Pet Professionals**, a fictional pet store. This project was created for a class at Western Governors University (WGU) and is not a real business.

## Overview

The site shows how a pet store's web presence could be organized. It has a home page and separate pages for the main product categories (dogs, cats, and fish) and a contact page. It is a front-end prototype built with static HTML and CSS. It does not have a back end or a database.

## Pages

| Page | File | Purpose |
|------|------|---------|
| Home | `index.html` | Landing page and entry point to the rest of the site |
| Dogs | `dogs.html` | Dog-related products and services |
| Cats | `cats.html` | Cat-related products and services |
| Fish | `fish.html` | Fish and aquarium products and services |
| Contact | `contact.html` | Ways to get in touch with the store |

## Project Structure

```
Paradigm-Pet-Professionals/
├── css/                      # Stylesheets
├── images/                   # Images used across the site
├── midfidelity_wireframe/    # Mid-fidelity wireframes that guided the design
├── index.html
├── dogs.html
├── cats.html
├── fish.html
├── contact.html
└── .gitattributes
```

## Running the Site Locally

No build tools or dependencies are needed.

1. Clone the repository:
   ```bash
   git clone https://github.com/bobcatapano/Paradigm-Pet-Professionals.git
   ```
2. Open the project folder.
3. Open `index.html` in any modern web browser.

## Known Limitations

- **The search field is not functional yet.** The search box is part of the page layout, but the search feature has not been implemented. As a prototype, it shows where search would go and how it would look. Entering a query does nothing.
- **All content is placeholder content.** The business, products, and contact details are fictional.
- **The site is static.** There is no back end, shopping cart, user accounts, or checkout.

## Planned Improvements

- Implement the search field. A simple option is client-side JavaScript that filters site content. A fuller option is a back-end search over a product catalog.
- Add a real product catalog and detail pages.
- Make the contact page work with a form handler.
- Improve accessibility and mobile responsiveness.

## Design Process

The `midfidelity_wireframe` folder contains the mid-fidelity wireframes the pages were designed from. The wireframes show the intended layout and the HTML/CSS pages implement it.

## Academic Note

This repository was created for coursework at Western Governors University. It is a prototype for learning purposes only, and the organization it represents does not exist.
