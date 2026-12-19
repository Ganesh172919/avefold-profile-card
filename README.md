# J GANESH KUMAR REDDY — Personal Profile

A responsive, standalone profile card built with OpenAI Codex for the AveFold Software Engineer practical assignment. All HTML, CSS, JavaScript, icons, and artwork are in `index.html`. No installation, build process, external fonts, or network connection is required.

**Live site:** <https://ganesh-avefold-profile.vercel.app>

**Source:** <https://github.com/Ganesh172919/avefold-profile-card>

## Open the page

Double-click `index.html` to open it in a modern browser such as Edge, Chrome, Firefox, or Safari.

For a local preview, run `python -m http.server 8000 --bind 127.0.0.1` from this folder and visit <http://127.0.0.1:8000>. Stop the server with Ctrl+C.

## Features

- Profile name, professional role, bio, and exactly three technical skills.
- Responsive desktop and mobile layouts with custom inline SVG artwork.
- Light/dark toggle: respects your system theme initially and saves an explicit choice when browser storage is available. If storage is blocked, switching still works for the current page.
- **Copy email:** copies the displayed email and confirms success. If clipboard access is unavailable or denied, an accessible dialog offers the selected address for manual copying.
- **Save contact:** downloads a `.vcf` contact card with the displayed name, role, and email. Open the file to import it into a contacts app.
- Keyboard focus indicators, a skip link, a live status message, reduced-motion support, and semantic HTML.

## Personalise before submitting

The profile uses the supplied name J GANESH KUMAR REDDY and email `kumarreddyganesh126@gmail.com`. The role, skills, bio, availability, and location are editable sample content. Adjust them to match your experience where appropriate.

Edit the marked areas in `index.html`. If you change the email, update both the text and `mailto:` destination on `#email-address`; copying and contact downloads automatically use the displayed text. Update the page title, meta description, initials artwork, and wordmark if changing the name.

## Manual verification

1. Open the page and use the theme toggle. Reload to confirm the choice persists when storage is available.
2. Click **Copy email**, then paste into a text editor to confirm the address. If the browser prevents copying, verify that the fallback dialog selects the address and closes with Done or Escape.
3. Click **Save contact** and open the downloaded `j-ganesh-kumar-reddy.vcf`; verify its name, role, and email.
4. Resize the browser to a narrow phone width and a wide desktop width. Confirm the card fits, text is readable, and controls remain usable.
5. Navigate with Tab, Shift+Tab, Enter, and Space. Check visible focus and dialog focus return.

## Verification results — 19 December 2026

Checked in the Codex in-app browser and desktop Google Chrome:

| Check | Result |
| --- | --- |
| Desktop at 1440 × 1000 and mobile at 390 × 844 | Card adapts between two columns and one column; no horizontal page overflow. |
| Light/dark toggle | Both themes render; the saved light preference survives a reload. |
| Keyboard controls | Space toggles the theme, with a visible focus outline. |
| Copy email | Success feedback appears for the displayed address; native clipboard copying was verified in Chrome during the initial implementation. |
| Clipboard denied by a test Permissions-Policy header | Manual-copy dialog opens with the address selected. Done and Escape close it and return focus to Copy email. |
| Browser storage blocked by a test CSP sandbox | Theme switching continues to work for the current page. |
| Save contact | A real `.vcf` file downloads; its contents include J GANESH KUMAR REDDY, Software Engineer, and `kumarreddyganesh126@gmail.com`. |
| Normal-page browser console | No warnings or errors recorded. |

The in-app browser's virtual clipboard could not verify native clipboard contents, so the initial copy implementation was checked separately in desktop Chrome. Temporary test pages and servers are separate from the delivered HTML. After personalisation, the full name was checked at a 390px mobile width and the downloaded contact card was inspected again.

## Deployment

The site is deployed to Vercel as a static HTML page. `vercel.json` specifies no framework, no build command, and the project root as the output directory. `.gitignore` excludes local deployment metadata and environment files; `.vercelignore` keeps the README and local metadata out of the deployed site.

To deploy updates with an authenticated Vercel CLI, run `vercel --prod` in this folder. Automatic deployments from GitHub are not configured: Vercel requires a GitHub login connection on the account before it can link this repository. The current production deployment does not depend on that connection.

## Assignment submission

Suggested description (after testing):

> I built a responsive personal profile card in one HTML file with a persistent light/dark theme, three technical skills, email copying with a fallback dialog, and a downloadable contact card. I tested desktop and mobile layouts, theme switching and persistence, keyboard navigation, email copying, and contact downloads.

Enter the email you use to sign in to ChatGPT/Codex in the assignment form. Take a real screenshot showing the Codex interface, your prompt, the completed response or task, and your device's date and time. Keep unrelated personal information out of the screenshot. The screenshot and form submission must be completed by you; this project does not submit anything.
