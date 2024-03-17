### Fetching Docker Images
You can find my container images hosted on dockerhub:
- [discord-super-pal](https://hub.docker.com/r/adamhurm/discord-super-pal)
  - `docker pull adamhurm/discord-super-pal`
- [discord-spin-the-wheel](https://hub.docker.com/r/adamhurm/discord-spin-the-wheel)
  - `docker pull adamhurm/discord-spin-the-wheel`

<br />

### Building Docker Images
You can also build the images yourself:
```bash
git clone --recursive git@github.com:adamhurm/discord-super-pal-of-the-week.git

# Super Pal
docker build -t adamhurm/discord-super-pal -f Dockerfile.super-pal .

#Spin the Wheel
docker build -t adamhurm/discord-spin-the-wheel -f Dockerfile.spin-the-wheel .
```
