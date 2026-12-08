# Docker Google's Guetzli
Run Google's Guetzli within Docker.

Visit https://github.com/google/guetzli for Guetzli's full documentation

> [!NOTE]
> Guetzli is no longer maintained (the [upstream repo](https://github.com/google/guetzli) is archived). For new projects, consider [jpegli](https://github.com/google/jpegli), Google's successor. On this repo's samples, at equal quality, it made files 11-14% smaller than Guetzli in about a third of a second instead of about a minute. It's available as a Docker image at [jveldboom/docker-jpegli](https://github.com/jveldboom/docker-jpegli).
>
> The two tools' quality numbers don't match: to match Guetzli's `--quality 85`, use jpegli's `--distance 1.9` rather than `--quality 85`.
>
> [MozJPEG](https://github.com/mozilla/mozjpeg) is a widely packaged alternative. This image will keep working, but Guetzli itself will not receive updates.

## Usage
```sh
docker run --rm -v $(pwd):/data ghcr.io/jveldboom/docker-google-guetzli:latest \
  input.jpg output.jpg
```

## Run Examples
```sh
docker run --rm -v $(pwd):/data ghcr.io/jveldboom/docker-google-guetzli:latest \
  --quality 85 ./samples/bees.png ./samples/bees-out.jpg
```

Original | Processed with 85%
:------------: | :-------------:
![Original](./samples/bees.png)<br>177 KB | ![Processed](./samples/bees-out.jpg)<br> 22 KB
![Original](./samples/rose.jpg)<br>219 KB  | ![Processed](./samples/rose-out.jpg)<br> 103 KB

## Performance
Guetzli is intentionally slow — it tries many encodings to find the best compression. Expect processing to take **1 minute or more per megapixel**. It is best suited for batch or offline processing, not real-time use.

It also requires a minimum of **300 MB of memory per megapixel** of input image.

## Contributing

### Build the image locally
```sh
# build the image locally
docker build -t docker-google-guetzli .

# run locally built image
docker run --rm -v $(pwd):/data docker-google-guetzli \
  --quality 85 ./samples/bees.png ./samples/bees-out.png

# check size
docker image ls docker-google-guetzli
```
