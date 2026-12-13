# Portfolio

Plain HTML and CSS. No frameworks, no build step, no JavaScript.

## Files
- `index.html` home page: grid of short looping previews
- `info.html` information page
- `projects/*.html` one page per project
- `style.css` the only stylesheet
- `media/<project>/` web-sized video and stills
  - `preview.mp4` + `cover.jpg`: 6-second muted loop for the home grid (Lost & Found: 11 seconds, alternating shots from both films)
  - `film.mp4` + `film.jpg` (or `clip-01.mp4`...): the full piece on the project page

Originals stay on the external drive. Only web-sized copies live here.

## Preview locally

    cd ~/Desktop/Claude/portfolio
    python3 -m http.server 8000

then open http://localhost:8000 . Press Ctrl+C to stop.
