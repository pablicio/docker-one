# Docker One

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/docker-one"><img src="docs/covers/docker-one.png" alt="Capa Docker One" width="280"></a>
</p>


Da sua máquina à produção, sem mistério. Imagem, container, rede, volume, Compose. É o livro que todos os Dockerfiles desta coleção assumem.

<p align="center">
  <a href="https://www.pensarbem.com.br/docker-one"><img src="https://img.shields.io/badge/Prévia-Pensar_Bem-009739?style=for-the-badge" alt="Prévia e compra"></a>
</p>

## Arquitetura

```mermaid
flowchart LR
  DEV[Máquina] --> IMG[Imagem]
  IMG --> CTR[Container]
  CTR --> CMP[Compose]
  CMP --> PROD[Produção]
```


## Como acompanhar o livro

Este título ensina a ferramenta no próprio ambiente — o terminal, o pipeline, a conta na nuvem. Não há uma imagem única que substitua isso. Abra `pt/capitulos/` no capítulo que está lendo e rode o exemplo; o livro mostra a saída esperada.



O código em português está em [`pt/`](pt/). `capitulos/` acompanha o livro; `projeto-final/`, quando existe, é o sistema no último capítulo.

## Com quem este livro conversa

- **[Linux One](../linux-one/)** — o processo, o filesystem, o `ps` dentro do container
- **[CI/CD One](../cicd-one/)** — o pipeline que constrói e publica esta imagem
- **[Cloud One](../cloud-one/)** — onde a imagem roda quando sai do notebook
- **[Java One](../java-one/)** — um dos sistemas que esta imagem empacota
- **[Python One](../python-one/)** — idem

## Licença

O código é MIT (Thiago Nogueira / Editora Pensar Bem). O texto, as capas e as artes dos livros são da editora.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [catálogo de tecnologia](https://www.pensarbem.com.br/tecnologia)
