# TRUST. — The invisible infrastructure of money

A six-minute, 36-sequence educational film about a fictional R5,000 payment, the technology protecting it, and a hypothetical cryptographic incident. It uses animated photographic references, technical motion graphics, a persistent transaction trail, a local synthesized soundtrack and optional browser voice narration.

## Fast mobile deployment

Use the **standalone index.html** supplied separately if you want to upload just one file. It contains the same application, styles, timeline and code as the modular edition. It still requests external media over HTTPS.

For this ZIP edition:

1. Extract the ZIP using Samsung My Files. The files are at the ZIP root.
2. Create a public GitHub repository, e.g. `TRUST`, at https://github.com/new.
3. In the repository's Code tab, choose **Add file → Upload files**. Use your browser's Desktop site option if the mobile view hides this menu.
4. Select the extracted `index.html`, `film.css`, `film-data.js`, `film.js`, `README.md` and `CREDITS.md` together. Commit to `main`. Do not upload only the ZIP.
5. Go to **Settings → Pages → Build and deployment**. Select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
6. When GitHub displays your published URL, open it. It usually has the form `https://<username>.github.io/TRUST/`.

No build step, NPM, credentials, API key, or backend is required. If using an existing repository, the files must be at the selected Pages source root. Use the URL GitHub actually reports.

## Playback

Press Watch the film to request fullscreen. The player uses a landscape lock when supported and a CSS fullscreen fallback otherwise. On phones, landscape gives the best viewing area. Use Play/Pause, Restart, Seek, Speed, Sound and Voice as needed. Subtitles are always shown outside the animation. Voice narration is optional and depends on the browser's available speech voices.

## Media and limitations

The film uses public Wikimedia Commons photographs as moving cinematic plates, and attempts to stream a 480p derivative of the Wikimedia Foundation archive server footage. Media is sourced from URLs in `film-data.js`. The creation environment could not download these assets or verify their runtime delivery, so no external media binaries are bundled. A built-in illustrated fallback takes over if media is unavailable. The film plays without internet in fallback mode. No stock image is represented as an actual fictional-company location. Real-world media may be cropped or color-graded in display; see CREDITS.md and the in-app credits for attribution and licenses.

To remove external media dependencies, obtain permitted local copies from the credited file pages, place them in a folder called `media/`, and update each corresponding `MEDIA` entry in `film-data.js` (both `url` and `original`); set `MEDIA.footage.url` to the locally hosted video. These files are optional and not needed to run the existing player. For a standalone one-file deployment, edit the same embedded `MEDIA` object. No public API keys are needed.

The browser engine intentionally uses composited photography and motion graphics rather than live low-poly 3D. It is not a photorealistic custom 3D production; transitions are editorial cuts/fades and camera moves over photographs, with diagrams for invisible processes. The film's runtime is approximately 6:02.

## Structure

```
index.html     entry page and controls
film.css       responsive cinema layout
film-data.js   media sources, real demo ciphertext, timeline
film.js        renderer, playback, audio, optional speech
README.md      deployment guide
CREDITS.md     media credits and technical references
```

## Teaching scope

All companies and customer details are invented. The AI scenario is hypothetical. The example uses genuine AES-GCM teaching ciphertext (fixed public demonstration key/nonce, never production), simplified TCP byte ranges, illustrative physical signals and a TLS 1.3 conceptual flow. Recovering an RSA signing key alone does not decrypt past ephemeral-key sessions. The film does not implement actual network interception, credential capture or attack functionality. The bank's separate approval is an assumed independent business control, not a universal guarantee.
