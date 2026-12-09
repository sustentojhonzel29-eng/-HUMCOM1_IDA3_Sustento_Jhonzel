# Design Notes: 2026 Honda City RS Buyer's Guide

## 1. Target Audience
First-time and young-family car buyers in the Philippines who want a clear, jargon-free comparison of one sedan before visiting a dealer. They browse mostly on phones.

## 2. Persuasive Goal and Elements
Goal: get visitors to book a no-obligation test drive. Visitor benefit: a confident, informed decision. Elements used:
- Tunneling: the Buying Guide gives four ordered steps that lead to the form.
- Reduction: price, colors and savings are shown in one table and one chart.
- Authority: specs and prices come from the official Philippine sheet; Honda and ASEAN NCAP links are provided.
- Clear CTAs: "Book a test drive" appears on Home, Specs, Price, Guide and Contact.

## 3. POUR Accessibility Findings
- Perceivable: every image has descriptive alt text; the chart has a title, description and a table version; text contrast is above 4.5:1.
- Operable: a skip link, visible focus outlines and a fully keyboard-usable nav and form.
- Understandable: every input has a label, a hint and a plain-language error; the active page is marked in the nav.
- Robust: semantic HTML (header, nav, main, footer, table headers) and validated markup work across browsers and screen readers.

## 4. Design Trade-offs
1. Web fonts vs speed: Oswald and Inter give the site a sporty identity but add a small download; fallback fonts keep text readable if they fail.
2. Native validation vs custom scripts: I used HTML5 validation and CSS error messages, which are lighter and accessible, but less customizable than JavaScript.

## 5. Ethical Consideration
No fake scarcity, countdowns or hidden costs. Prices are labeled as subject to confirmation, financing as subject to bank approval, and the site says there is no obligation to buy. The form asks only for what is needed and requires consent.

## 6. Credits
- Specs, prices and features: official Philippine 2026 Honda City RS sheet.
- Fonts: Oswald and Inter via Google Fonts (SIL Open Font License).
- Images and video: (list the source and permission for each file you add).
- Links: Honda Philippines, ASEAN NCAP.
