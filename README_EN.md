# Love Confession · Customizable Interactive Web Template

<p align="center">
  <img src="assets/social-preview.png" alt="Customizable love confession web template with a 3D photo heart" width="100%">
</p>

Create a personal interactive confession with a date quiz, animated heart messages, a letter, and a 3D heart made from photos and short videos.

<p align="center">
  <a href="README.md">中文 README</a> ·
  <a href="使用说明.md">Chinese guide</a> ·
  <a href="tools.html">Visual editor file</a>
</p>

If this project helps you, please give it a **Star**. Fork it or use the template repository option to make your own version.

## Features

- Edit names, questions, personal memory cards, button responses, letters, and intro music in the browser.
- Build a 3D photo and video heart with a separate optional soundtrack.
- Interact with a mouse, touch screen, or optional camera gestures.
- Static HTML, CSS, and JavaScript. No npm install, build step, or backend.
- Selected media is read locally by the editor and is not sent to this project.

The bundled images are replaceable sample cards, not real couple photos.

## Quick start

Run a local server from the project folder:

<pre><code>python -m http.server 8000</code></pre>

Open <a href="http://localhost:8000/">http://localhost:8000/</a>. A local server enables camera permissions and more reliable asset loading.

1. Open <strong>tools.html</strong> and select the project’s <strong>index.html</strong>.
2. Edit the entry flow and download the generated <strong>index.html</strong>.
3. Select photos, videos, and optional music; download <strong>custom-tree.json</strong>.
4. Preview it in <strong>heart.html</strong>. Only replace the public <strong>tree.json</strong> after checking the media rights and contents.

See <a href="使用说明.md">使用说明.md</a> and <a href="手势操作教程.md">手势操作教程.md</a> for the full Chinese guides.

## GitHub Pages

Publish from the <strong>main</strong> branch and the repository root in <strong>Settings → Pages</strong>. The 3D page loads Three.js and MediaPipe from jsDelivr, so it needs an internet connection. Camera gestures require HTTPS and camera permission; mouse and touch work without a camera.

## Privacy and license

There is no backend. The editor reads selected files in the browser. Quiz answers are visible in the page source and are not access control. Do not publish private media or music you do not have permission to share.

MIT licensed. See <a href="LICENSE">LICENSE</a>.

