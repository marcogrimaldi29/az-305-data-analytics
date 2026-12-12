# Accessibility

I want everyone studying the data and analytics side of AZ-305 to be able to read and get around these notes, including people who use a keyboard instead of a mouse, a screen reader, screen magnification, high zoom or any other assistive technology. This statement covers what the site does today, how it was last checked, where it still falls short, and how to tell me about a barrier.

> [!NOTE]
> **Target: [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/).** This is the goal that guides the work, not a claim of conformance. The site has been checked against it by me, as described under [Latest Check](#-latest-check), not audited by a third party.

---

## ✅ What's in Place

- **Keyboard:** every link and control works from the keyboard and shows a visible focus indicator. Buttons, including **Back to Home**, **Back to top** and the previous/next page buttons, and anything that scrolls sideways get a solid outline in the site's violet. A **Skip to main content** link comes first on every page. Wide tables, code blocks and diagrams that scroll sideways can take keyboard focus, so you can scroll them with the arrow keys.
- **Search:** the number of results is announced as you type. **Tab** moves through the results, which are ordinary links, and the arrow keys highlight a result that **Enter** opens.
- **Screen readers:** each page declares its language and uses landmarks for the header, the main navigation, search, the main content and the footer. The previous/next links sit in a labelled navigation region, the sidebar marks the page you're on, and the **Menu** button says whether the menu is open. **Copy code** buttons have text labels, and each checkbox in the cheatsheet's checklists is named after its item. Headings follow in order without skipping levels.
- **Images and diagrams:** every image has alt text. Each diagram is named after the section it sits in, for example *"Diagram: Decision Tree — Choosing the Right Service"*, so a screen reader announces what it is. If JavaScript is off, you see the diagram's text definition instead of an empty box.
- **Colour and contrast:** all text, including code highlighting and search results, meets the WCAG AA contrast ratio of 4.5:1. Links in running text are underlined in their own colour, so colour is never the only signal, and the lines and arrows in diagrams reach at least 3:1 against the page.
- **Zoom and small screens:** the layout reflows down to 320 pixels wide (the equivalent of 400% zoom) without the page scrolling sideways, and the sidebar becomes a menu. Diagrams stop shrinking once their labels reach 12 pixels, and scroll sideways inside their box from there.
- **Print:** printing leaves out the sidebar, the header and the page buttons, so only the notes are printed.

## 🔍 Latest Check

**December 10, 2026.** I checked all ten pages with [axe-core](https://github.com/dequelabs/axe-core) 4.14.1 against the WCAG 2.0, 2.1 and 2.2 Level A and AA rules and axe's best-practice rules, at desktop width (1,280 pixels) and at 320 pixels, loading each page fresh and waiting for every diagram to finish drawing. The site has a single dark theme, so there was no second theme to check. I also ran it with search open and showing results at both widths, with a result highlighted by the arrow keys, and with the navigation menu open on a narrow screen.

axe marks some text as "needs review" when it can't work out the background, so I measured that text separately: the sidebar's current-page link and the **Start Studying** button on their gradients, the arrows in the page buttons, the labels inside diagram boxes and every kind of text in the search results. I also checked the home page from 320 to 1,600 pixels wide, and measured the contrast of diagram lines and the rendered size of diagram labels. By hand, I checked the Tab order forwards and backwards from the top of a page, that every focused element shows an indicator and that nothing hidden can take focus, the search box's focus indicator, reflow at 320 pixels, keyboard scrolling of wide content, table and heading markup, and alt text.

The first pass found these WCAG failures:

- **Contrast (1.4.3):** the **Start Studying** button's text (2.4–3.0:1), the page name above each search result (2.4:1) and the search box's placeholder (2.9–3.3:1)
- **Use of colour (1.4.1):** links in running text stood out from body text by colour alone (2.1:1), with an underline that was barely visible (1.5:1)
- **Non-text contrast (1.4.11):** the lines and arrows in all nine diagrams (1.2:1)
- **Resize text (1.4.4):** diagrams shrank to fit the column, taking their labels down to as little as 4 pixels on desktop and under 2 pixels on a phone
- **Focus visible (2.4.7):** buttons showed focus only as a faint glow (about 1.0:1)
- **Non-text content (1.1.1):** diagrams had no accessible name
- **Name, role and value (4.1.2):** the 21 checkboxes on the cheatsheet page had no name

It also found two best-practice gaps: search didn't announce how many results it found, and the sidebar didn't mark the current page for screen readers.

All of them were fixed. A re-check of the same pages, widths and states found no violations. Every measured text now reaches at least 5.1:1, diagram lines reach 5.8:1, and diagram labels stay at 12 pixels or more.

Automated tools catch only part of what matters, so treat this as a self-assessment, not a guarantee.

## 💻 Supported Environments

The site is built for current versions of Microsoft Edge, Google Chrome, Mozilla Firefox and Apple Safari, on desktop and mobile. If something doesn't work with NVDA, JAWS, Narrator, VoiceOver, TalkBack or another assistive technology, treat it as a bug and report it.

## ⚠️ Known Limitations

- **Not yet tested by a screen-reader user.** The checks above are automated or done by keyboard. Nobody has yet worked through the notes with NVDA, JAWS or VoiceOver.
- **No automated check runs when the site is built,** so a later change could introduce a problem that stays until the next manual check.
- **Diagrams are drawn as images.** A screen reader gets each diagram's name, plus the explanation in the text around it, but it may not be able to follow the diagram's structure box by box.
- **Wide diagrams and tables scroll sideways** rather than shrinking the text. On a phone, every diagram does. You can scroll them with the keyboard, but it can still be awkward with a screen magnifier.
- **Search highlights results silently.** A result highlighted with the arrow keys isn't announced by screen readers. Press **Tab** to move through the results instead.
- **Dark theme only.** There's no light theme to switch to. Your browser's or operating system's reading and contrast settings still work.
- **English only.** The notes follow the English version of the exam and Microsoft's English documentation.

## 🐞 Reporting a Barrier

If something gets in your way, please [open an issue](https://github.com/marcogrimaldi29/az-305-data-analytics/issues/new?template=ISSUE_TEMPLATE.md), choose **Site bug** (or **Device issue** if it only happens on one device), and start the title with **"Accessibility:"**.

It helps to include:

- What you were trying to do, and what got in the way
- A link to the page or section
- Your device, operating system and browser
- Any assistive technology you use, with its version if you know it
- A screenshot or recording, only if you're comfortable sharing one

You never need to share anything about your own functional diversity, only what went wrong. If you can't use GitHub, send me a private message on [LinkedIn](https://www.linkedin.com/in/marco-grimaldi29/) instead, starting it with **"Accessibility: AZ-305 Data & Analytics Deep Dive"**.

## 🔄 What Happens Next

Barriers that stop you reading or moving around the notes come first, ahead of other site bugs and content suggestions. I maintain the site on my own, so fixes are best effort, as the [contributing guide](https://github.com/marcogrimaldi29/az-305-data-analytics/blob/main/.github/CONTRIBUTING.md) explains. If a fix will take a while, I'll suggest a workaround on the issue where there is one.

---

*Last reviewed: December 10, 2026.*
