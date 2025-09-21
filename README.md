Overview

Veritas Lens is a single‑page prototype that demonstrates how an AI tool could help people evaluate links for misinformation.
It includes a simulated analysis flow with credibility scoring, bias and emotion flags, and an alert for AI‑generated images.
This is a front‑end only demo; all results are hard‑coded for illustration.
Live Demo Flow

Enter or pick a URL, click Analyze, watch a short progress animation, then see simulated results.
Results include: credibility score (animated gauge), bias level with note, emotional language level with note, possible AI image alert, and evidence highlights.
You can copy a text summary or download it as a .txt file.
What’s Included

Hero with call‑to‑action
Feature grid (Credibility Score, Bias Detector, Image Forensics, etc.)
Simple “How It Works” guide (3 steps)
Interactive Demo (URL input, analysis, results)
Footer with quick links
Tech Stack

Tailwind CSS via CDN for styling
Vanilla JavaScript for all interactivity
Single responsive HTML file (self‑contained; no build tools)
How to Use

Open the HTML file in any modern browser.
In the demo section:
Paste a URL or click a suggested chip.
Click Analyze to simulate analysis.
Review the score, flags, and evidence.
Use “Copy summary” or “Download as TXT” if desired.
Use the nav links (Features, How it works, Demo) to jump around the page.
Customization

Colors and theme: adjust Tailwind utility classes (teal/blue theme) to match your brand.
Demo outcomes: update the demoOutcomes array to change scores, labels, notes, and evidence.
Copy and labels: edit the text in the hero, features, and guide sections.
Icons: SVGs are inline; you can swap or tweak them freely.
Accessibility and UX

Clear visual hierarchy and spacing for readability.
High‑contrast blue/teal palette for trust and clarity.
Focus states on interactive elements.
Results panel updates without full page reload; staggered animations for clarity, not distraction.
Limitations (Important)

Demo only: No real network calls or actual content analysis. All results are simulated.
No login, no tracking, no external APIs.
Image uploads are not supported; the image alert is simulated.
Security and Privacy Notes

No external navigation is forced; all external links (if added) should open in a new tab.
No sensitive data is collected.
Clipboard use is limited to copying the demo summary on user action.
Performance

Lightweight single file with minimal scripts.
Animations use CSS and requestAnimationFrame for smoothness.
Selective DOM updates to avoid flashing or layout jumps.
Publishing (Canva)

Click “Use in a design” to place this Canva Code in a design.
To share as a website, open it in the Canva editor and choose “Publish website.”
You can copy/paste the Canva Code element into any other Canva design.
Troubleshooting

If Tailwind styles aren’t loading, ensure internet access to the CDN.
If the gauge doesn’t animate, try a modern browser (Chromium, Firefox, Safari).
If clipboard copy fails, your browser may block it—use the Download button instead.
File Structure

Single HTML file with:
Head: Tailwind CDN + minimal custom CSS
Body: Sections for Header, Hero, Features, How It Works, Demo, Footer
Script: All demo logic inline at the bottom
