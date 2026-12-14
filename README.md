
# Internship Board

A responsive and accessible internship board for Tarang Learning Collective, built using HTML, CSS and plain JavaScript.

## Live demo
- URL: Local demo (http://localhost:3000)
- Two-minute walkthrough: To be added.

## Run it on your computer

Needs Node.js 22.13 or newer.

```bash
cd starter
npx serve .
```

Open http://localhost:3000 in your browser.

## Tests

Run the tests using:

```bash
node --test
```

Test summary:

- Tests: 8
- Passed: 8
- Failed: 0

## Features

- Search internships by title, domain and skills.
- Filter internships by domain.
- Filter internships by work mode: Remote, Hybrid and On-site.
- View detailed internship information using the View Details button.
- Responsive layout for mobile, tablet and desktop.
- Accessible form labels and keyboard focus indicators.
- Loading, empty and error states.

## Screenshots

### Mobile view (360px)
![Mobile view](screenshots/mobile-360.png)

### Tablet view (768px)
![Tablet view](screenshots/tablet-768.png)

### Desktop view (1280px)
![Desktop view](screenshots/desktop-1280.png)

## Decisions and limits

- Used plain JavaScript without external frameworks.
- Used JSON to store internship data.
- Used separate filter functions to make searching and filtering easier to test.
- Used HTML dialog for displaying full internship details.
- Used CSS Grid and media queries for responsive layouts.
- Added keyboard focus indicators and reduced-motion support.

Future improvements:
- Add real internship application links.
- Add more advanced sorting options.
- Improve the internship details section.
