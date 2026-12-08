# Docker One

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-6b7280?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-1D4ED8?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/docker-one"><img src="../docs/covers/docker-one-en.png" alt="Capa Docker One" width="280"></a>
</p>


From your machine to production, without the mystery. Image, container, network, volume, Compose. The book every Dockerfile in this collection assumes.

<p align="center">
  <a href="https://www.pensarbem.com.br/docker-one"><img src="https://img.shields.io/badge/Preview-Pensar_Bem-009739?style=for-the-badge" alt="Preview"></a>
</p>

## Architecture

```mermaid
flowchart LR
  DEV[Máquina] --> IMG[Imagem]
  IMG --> CTR[Container]
  CTR --> CMP[Compose]
  CMP --> PROD[Produção]
```


## How to follow the book

This title teaches the tool in the environment itself — the shell, the pipeline, the cloud account. There is no single image that replaces that. Open `pt/capitulos/` at the chapter you are reading and run the example; the book shows the expected output.



Portuguese sources are in [`pt/`](../pt/). `capitulos/` follows the book. `projeto-final/`, if it's there, is the system at the last chapter.

## How this book connects

- **[Linux One](../../linux-one/en/README.md)** — the process, the filesystem, `ps` inside the container
- **[CI/CD One](../../cicd-one/en/README.md)** — the pipeline that builds and publishes this image
- **[Cloud One](../../cloud-one/en/README.md)** — where the image runs once it leaves the laptop
- **[Java One](../../java-one/en/README.md)** — one of the systems this image packages
- **[Python One](../../python-one/en/README.md)** — same

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [technology catalog](https://www.pensarbem.com.br/tecnologia)
