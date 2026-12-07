# Launchpad portfolio starter

A simple, fast personal website to show your work to clients and employers. It is plain **HTML and CSS**: no framework and no build step. It already works on phones, has a light and a dark theme (it follows the phone's setting), and is built to be easy to use with a screen reader.

You fill in your details, add your projects, and put it online for free with GitHub Pages.

## What you need

- Git and a GitHub account.
- A code editor, such as VS Code.

## How to start

1. On GitHub, click **Use this template** → **Create a new repository**. Make it **public**.
   Tip: if you name the repo `<your-username>.github.io`, your site address will be just `https://<your-username>.github.io/`.
2. Clone your copy:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
3. Open `index.html` in your browser (double-click it), or use the free "Live Server" extension in VS Code so the page reloads when you save.
4. Check your HTML at any time with the free [W3C validator](https://validator.w3.org/nu/#file): choose **File upload**, pick `index.html`, and click **Check**.

## What is in the project

```
index.html                     the whole page: hero, projects, about, contact
styles.css                     all the styles, with light and dark colours at the top
images/project-placeholder.svg the grey picture to replace with your screenshots
```

## Tasks

1. **Put in your name and town.** Replace every "Your Name" and "Your Town" in `index.html`, including the `<title>` and the description `<meta>` at the top. Keep the hero line short, like "I build websites for small businesses in Nakuru."
   Done when your browser tab and the hero show your name and town, and searching the file for "Your Name" finds nothing.
2. **Contact links.** Set your WhatsApp link in the `https://wa.me/2547XXXXXXXX` format: `254`, then your number without the first `0`, no `+`, no spaces. Set your email in the `mailto:` link and in the button text.
   Done when tapping "WhatsApp me" on your phone opens a chat with your number, and the email button opens a new email to you.
3. **Add your three projects.** For each card: the project name, one or two sentences on what it is and who it is for, the tools you used, the live link and the code link. If you have fewer than three, keep a card for "Coming soon" or delete it.
   Done when every link opens the right page and no card still says "Project one".
4. **Replace the placeholder pictures.** Take a screenshot of each project, crop it to about 640 × 400, save it in `images/` (for example `images/salon.png`), and change the `src`. Write `alt` text that says what the picture shows.
   Done when each card shows the real project, each image is under about 200 KB, and each `alt` text describes its picture.
5. **Write your About section.** 3 or 4 honest sentences, in your own words. Update the skills line.
   Done when a friend can read it and tell you what kind of work you want.
6. **Make it yours (optional).** Change the colours at the top of `styles.css`, in both the light and the dark block.
   Done when text is still easy to read in both themes. Test dark mode in Chrome DevTools: **⋮ → More tools → Rendering → Emulate CSS prefers-color-scheme**.
7. **Check the HTML.** Upload `index.html` to the [W3C validator](https://validator.w3.org/nu/#file).
   Done when it shows no errors (warnings are fine to ask your mentor about).
8. **Publish on GitHub Pages.** Push your work, then in your repo go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose branch **main** and folder **/ (root)**, then **Save**.
   Done when, after a minute or two, your site opens at `https://<your-username>.github.io/<your-repo-name>/` (the address is shown on the same Pages screen).
9. **Write a short case study for each project.** Add a file per project, for example `salon.html` (copy `index.html` and cut it down), and link to it from the card. Answer, in a few short paragraphs:
   - Who was it for, and what was their problem?
   - What did you build? Add one or two screenshots.
   - What was hard, and how did you solve it?
   - What would you do next?
   Done when each card links to a case study page and each new page passes the W3C validator with no errors.

## Using AI on this project

- **Ask the AI to explain and give hints, not to do the whole task.** Good: "What makes good alt text?" Bad: "Write my About section."
- **Understand every line** you keep. If you can't explain it, ask, or rewrite it yourself.
- **Never paste secrets** (passwords, API keys, tokens) into an AI chat.
- Free tools are fine, for example [OpenCode](https://opencode.ai) or [GitHub Copilot Free](https://github.com/features/copilot).
- Write your About text and case studies yourself. Clients want to hear you, not a chatbot.

This project has an `AGENTS.md` file. Many AI coding tools read it and will give you hints instead of full answers.

## Show it off

Edit the README of **your copy** and add:

1. A screenshot of your site on a phone.
2. Your live link: `https://<your-username>.github.io/<your-repo-name>/`.
3. Three lines on what you learned.

Then put the link in your WhatsApp status, your CV and your GitHub profile.

## License

MIT. See [LICENSE](LICENSE). The words and pictures you add are yours.
