# Zifeng Zhou — Personal Website

Static academic and professional website for [zifeng-zhou.github.io](https://zifeng-zhou.github.io).

## Files

- `index.html` — profile, education, five research roles, two internships, medical application project, and teaching experience
- `styles.css` — responsive layout, navigation, and accessibility styles
- `script.js` — optional lightweight enhancements
- `assets/Zifeng_Zhou_AIML_Resume.pdf` — current AI/ML resume, used by both resume links
- `assets/profile_photo.jpg` — profile photograph

## Local preview

No build step or package installation is required. From the repository root:

```bash
python -m http.server 8000
```

Open `http://localhost:8000` and check both desktop and mobile layouts.

## GitHub Pages

The site is intended to deploy from `main` at the repository root. Keep the existing GitHub Pages configuration when updating content.

## Content maintenance

- Keep research role titles and dates consistent with the current resume.
- Rice MCS expected graduation: December 2027.
- Rice genomic foundation model RA: November 2026–present; LLM Agents and Agentic AI for Hardware Security RAs: September 2026–present.
- Medical application role: Co-Developer, June–August 2025. Teaching assistant role: August–December 2025.
- Describe ongoing research at the level of the project direction and completed work. Exclude unpublished experimental strategies, thresholds, dataset details, and preliminary findings.
- Do not add manuscript submission or acceptance claims without confirmation.
- Replace `assets/Zifeng_Zhou_AIML_Resume.pdf` when the resume changes so existing links continue to work.
- Keep the resume asset byte-for-byte identical to the owner's supplied PDF. Its contact information is included as provided; the HTML page itself displays email rather than a phone number.

## Checks before deployment

Verify the nine research, professional, project, and teaching roles; all date ranges; navigation anchors; the profile image; and both resume links. Check for horizontal overflow at mobile widths.
