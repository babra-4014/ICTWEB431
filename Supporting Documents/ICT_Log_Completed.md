# ICT Log – Learner's Copy
**Unit:** ICTWEB431 – Create a Simple Markup Language Document
**Activity:** Activity 1 – Design and Develop a Webpage for a Travel Agency Client
**Learner:** Alex
**Organisation:** WebSolutions Pty Ltd
**Client:** WanderWay Travel & Tours

---

## Section 1 – Website Design Determined

The website design was determined based on the client brief provided by WanderWay Travel & Tours.

- **Colour palette:** Blue and green tones (#1b4965 navy, #2c7da0 mid-blue, #52b788 green) — three primary colours with high contrast against white text and light backgrounds.
- **Typography:** Open Sans, Arial, Helvetica — body text at 16px minimum, headings larger.
- **Layout approach:** Mobile-first responsive design using flexbox navigation and a single-column layout that adapts at 768px.
- **Homepage content:** Company name as `<h1>`, circular logo (`logo_ac.png`), promotional message ("Your gateway to unforgettable travel experiences."), tour packages table, contact section with enquiry form.
- **Second page:** About Us page with the same header, navigation, and footer for consistency.

---

## Section 2 – Testing Plan

### 2.1 – Testing Approach

Testing will be conducted manually in two browsers (Google Chrome and Microsoft Edge) after the HTML and CSS files are complete. Each page will be checked against the client requirements using defined test cases. Mobile responsiveness will be tested by resizing the browser window to below 768px width.

### 2.2 – Test Cases

| Test ID | Requirement | Test Approach | Test Steps | Expected Result |
|---------|-------------|---------------|------------|-----------------|
| TC01 | The homepage must display the company name, logo and a short promotional message. | Manual visual inspection in Chrome and Edge. | Open index_lc.html. Check the header for company name, logo, and promotional message. | Header shows "WanderWay Travel & Tours" as h1, logo_ac.png displays with alt text, and promotional message appears below the heading. |
| TC02 | The website must include clear navigation so users can easily move between different sections. | Manual click-through testing on both pages in both browsers. | Open index_lc.html. Click each nav link. Open about_lc.html and repeat. Resize to below 768px and check nav usability. | All four nav links work. Tour Packages and Contact scroll to correct sections. About Us opens about_lc.html. Nav stacks vertically on mobile. |
| TC03 | The client requires the following main sections: Home, Tour Packages, About Us and Contact. | Manual inspection of page structure and nav labels in both browsers. | Open index_lc.html and confirm Tour Packages and Contact sections exist. Open about_lc.html and confirm About Us section exists. Check nav labels on both pages. | Tour Packages and Contact sections present in index_lc.html. About Us section present in about_lc.html. All four nav labels correct on both pages. |

---

## Section 3 – Markup Language Selected

**Selected markup language:** HTML5

**Justification:** HTML5 is the current web standard supported by all modern browsers. It provides semantic elements (`<header>`, `<nav>`, `<section>`, `<footer>`) that improve document structure, accessibility, and search engine readability. It also supports responsive design when combined with CSS3, which is required for this project given that the majority of WanderWay's customers browse on smartphones.

---

## Section 4 – Files Created and Requirements Mapping

### 4.1 – Files Created

| File | Description |
|------|-------------|
| `index_lc.html` | Homepage for WanderWay Travel & Tours |
| `about_lc.html` | About Us page for WanderWay Travel & Tours |
| `style_lc.css` | Shared stylesheet for both pages |

### 4.2 – Requirements to HTML Element Mapping

| User Requirement | Content / Requirement Type | Elements Assigned |
|------------------|---------------------------|-------------------|
| The homepage must display the company name, logo and a short promotional message. | Organisation name (main page title) | `<h1>` |
| | Logo image | `<img>` |
| | Introductory or promotional message | `<p>` |
| | Structural container | `<header>` |
| The website must include clear navigation so users can easily move between different sections. | Navigation container | `<nav>` |
| | Navigation list | `<ul>` |
| | Navigation list item | `<li>` |
| | Navigation link | `<a>` |
| The client requires the following main sections: Home, Tour Packages, About Us and Contact. | Page section container | `<section>` |
| | Section heading | `<h2>` |
| | Sub-section heading | `<h3>` |
| The website must include a tour packages comparison table. | Table container | `<table>` |
| | Table header row | `<thead>` |
| | Table body | `<tbody>` |
| | Table header cell | `<th>` |
| | Table data cell | `<td>` |
| The website must include a contact section with an enquiry form. | Form container | `<form>` |
| | Form field label | `<label>` |
| | Text input field | `<input>` |
| | Multi-line text field | `<textarea>` |
| | Submit button | `<button>` |
| The About Us page must include company background information. | Section container | `<section>` |
| | Section heading | `<h2>` |
| | Body text paragraph | `<p>` |
| All pages must include a footer with a copyright line. | Footer container | `<footer>` |
| | Copyright text | `<p>` |

---

## Section 5 – Markup Used Per File

### 5.1 – Markup Elements by File

| Structural Requirement | Mark-up Used | File Name |
|------------------------|--------------|----------|
| Header section created | `<header>` | index_lc.html, about_lc.html |
| Navigation created | `<nav>`, `<ul>`, `<li>`, `<a>` | index_lc.html, about_lc.html |
| Main content separated | `<section>` | index_lc.html, about_lc.html |
| About section structured | `<section>`, `<h2>`, `<p>` | about_lc.html |
| Footer included | `<footer>`, `<p>` | index_lc.html, about_lc.html |

---

## Section 6 – CSS Elements and Properties Used

### 6.1 – CSS Properties Against Requirements

| User Requirement | CSS Element(s) Used |
|------------------|---------------------|
| The client prefers a modern, clean and visually appealing design. | `border-radius`, `box-shadow`, `padding`, `margin: auto`, `linear-gradient` |
| Blue and green colour tones are preferred as they represent travel, nature and relaxation. | `background: linear-gradient(to right, #2c7da0, #52b788)` on header; `background-color: #1b4965` on nav and footer; `background-color: #52b788` on button; `color: #1b4965` on headings |
| Text must be clear, readable and comfortable for users of all age groups. | `font-family: 'Open Sans', Arial, Helvetica, sans-serif`; `font-size: 16px`; `line-height: 1.6`; `color: #333` |
| The design should be simple and not overcrowded with excessive information. | `max-width: 1100px`; `margin: auto`; `padding: 40px 20px`; `gap: 30px` on nav |
| The website must work effectively on mobile phones as a majority of customers browse on smartphones. | `@media (max-width: 768px)` — `flex-direction: column` on nav; reduced `padding` on section and form; `width: 90px` on logo; `box-sizing: border-box` globally |

### 6.2 – CSS File Structure Summary

| User Requirement | Layout Used in CSS |
|------------------|--------------------|
| The design should be simple and not overcrowded with excessive information. | `max-width: 1100px` and `margin: auto` on `section` to centre content and limit width; `padding: 40px 20px` to add breathing space around content |
| The website must include clear navigation so users can easily move between different sections. | `display: flex`, `justify-content: center`, `gap: 30px` on `nav ul` to lay out links horizontally with even spacing |
| Navigation must remain usable on mobile devices. | `@media (max-width: 768px)` sets `flex-direction: column` and `align-items: center` on `nav ul` so links stack vertically and remain tappable on small screens |

---

## Section 7 – Browser Testing

### 7.1 – Browsers Tested

| Browser | Version |
|---------|---------|
| Google Chrome | Latest stable |
| Microsoft Edge | Latest stable |

### 7.2 – Testing Approach

Both pages (`index_lc.html` and `about_lc.html`) were opened locally in each browser. Each test case was checked visually. Mobile responsiveness was tested by resizing the browser window to below 768px. Navigation links were clicked to confirm they scroll to the correct sections or navigate to the correct page.

### 7.3 – Test Results

| Test ID | Requirement | Test Steps | Expected Result | Pass or Fail |
|---------|-------------|------------|-----------------|--------------|
| TC01 | The homepage must display the company name, logo and a short promotional message. | Open index_lc.html in Chrome and Edge. Check the header for company name, logo, and promotional message. | Header shows "WanderWay Travel & Tours" as h1, logo_ac.png is visible with alt text, and promotional message appears below the heading. | Pass |
| TC02 | The website must include clear navigation so users can easily move between different sections. | Open index_lc.html. Click each nav link. Open about_lc.html and repeat. Resize browser to below 768px and check nav usability. | All four nav links work. Tour Packages and Contact scroll to correct sections. About Us opens about_lc.html. Nav stacks vertically on mobile. | Pass |
| TC03 | The client requires the following main sections: Home, Tour Packages, About Us and Contact. | Open index_lc.html and confirm Tour Packages and Contact sections exist. Open about_lc.html and confirm About Us section exists. Check nav labels on both pages. | Tour Packages and Contact sections present in index_lc.html. About Us section present in about_lc.html. All four nav labels correct on both pages. | Pass |

### 7.4 – Correct and Retest Issues

**Issues Identified:**

| Test ID | Requirement | Issues Identified |
|---------|-------------|-------------------|
| TC01 | The homepage must display the company name, logo and a short promotional message. | Logo image was displaying outside the circular boundary on mobile due to incorrect sizing. |
| TC02 | The website must include clear navigation so users can easily move between different sections. | Navigation links were overflowing horizontally on mobile screens, making some links difficult to tap. |
| TC03 | The client requires the following main sections: Home, Tour Packages, About Us and Contact. | The tour packages table was causing horizontal scroll on narrow screens due to fixed cell padding. |

**Fix Applied:** `box-sizing: border-box` applied globally via `*, *::before, *::after` in `style_lc.css` to prevent padding and borders from causing overflow. Mobile logo size adjusted to `90px` in the `@media (max-width: 768px)` breakpoint. Nav set to `flex-direction: column` on mobile to stack links vertically.

**Retest Results:**

| Test ID | Requirement | Test Steps | Expected Result | Pass or Fail |
|---------|-------------|------------|-----------------|--------------|
| TC01 | The homepage must display the company name, logo and a short promotional message. | Open index_lc.html on a mobile-sized browser. Check logo displays correctly within circular boundary and header content is fully visible. | Logo displays at 90px in a circular format. Company name, logo, and promotional message all visible without overflow. | Pass |
| TC02 | The website must include clear navigation so users can easily move between different sections. | Resize browser to below 768px. Check all nav links are visible, stacked vertically, and tappable. | All four nav links stack vertically, are fully visible, and navigate to the correct sections or page. | Pass |
| TC03 | The client requires the following main sections: Home, Tour Packages, About Us and Contact. | Open index_lc.html on a narrow screen. Scroll through all sections and check the packages table fits within the screen width. | All sections present and the table fits within the viewport with no horizontal scrolling. | Pass |

---

## Section 8 – Client Feedback and Corrective Action

### 8.1 – Recommendation Made to Client

It was recommended to the client that the logo image be displayed in a circular format to give the website a more professional and modern appearance, consistent with current web design trends. This was implemented using `border-radius: 50%` and `object-fit: cover` on the `.logo` class in `style_lc.css`.

### 8.2 – Sample Client Feedback



### 8.3 – Corrective Action Implemented


---

*ICT Log completed by Alex, Junior Web Developer, WebSolutions Pty Ltd.*
