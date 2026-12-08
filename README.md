# Docker Google's Guetzli
Run Google's Guetzli within Docker.

Visit https://github.com/google/guetzli for Guetzli's full documentation

> [!NOTE]
> **Guetzli is no longer maintained, so for new work use [docker-jpegli](https://github.com/jveldboom/docker-jpegli) instead.** It runs [jpegli](https://github.com/google/jpegli), Google's successor to Guetzli, the same way this image runs Guetzli, for both amd64 and arm64.
>
> On this repo's samples, at the same measured quality, jpegli made files 11–14% smaller in about a third of a second, compared with about a minute for Guetzli. Its quality numbers don't match Guetzli's, so use `--distance` instead of `--quality`:
>
> ```sh
> # about the same quality as Guetzli --quality 85, in a smaller file
> docker run --rm -v $(pwd):/data ghcr.io/jveldboom/docker-jpegli:latest \
>   input.png output.jpg --distance 2.2
> ```
>
> `--distance 1.9` matches what Guetzli's `--quality 85` aims for and gives slightly better quality. See the [docker-jpegli README](https://github.com/jveldboom/docker-jpegli#coming-from-guetzli) for other quality levels.
>
> This image will keep working, but Guetzli itself won't receive updates (the [upstream repo](https://github.com/google/guetzli) is archived).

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
