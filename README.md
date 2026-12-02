# khalilvelinov.site

Personal page: two hands from Michelangelo's *Creation of Adam*, drawn with ASCII
characters on a `<canvas>`, fly toward each other, spark, and type my name.

Plain HTML + JavaScript. No frameworks, no build step.

## Run locally

```bash
cd public
python3 -m http.server 8010 --bind 127.0.0.1
```

Open http://localhost:8010.

## How `public/hands.png` was made

Source: [Michelangelo – Creation of Adam](https://commons.wikimedia.org/wiki/File:Michelangelo_-_Creation_of_Adam_(cropped).jpg), public domain.

```bash
mkdir -p art && cd art
curl -L -o adam.jpg 'https://upload.wikimedia.org/wikipedia/commons/5/5b/Michelangelo_-_Creation_of_Adam_%28cropped%29.jpg'
magick adam.jpg -crop 880x330+850+540 +repage hands_in.jpg
docker run --rm --user "$(id -u):$(id -g)" -e U2NET_HOME=/models -e NUMBA_CACHE_DIR=/tmp \
  -v ~/.cache/rembg:/models:Z -v "$PWD":/work:Z \
  danielgatis/rembg:2 i -m u2net /work/hands_in.jpg /work/hands.png
cp hands.png ../public/
```

