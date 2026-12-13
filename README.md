# Portfólio — artsbybiom

Site: https://artsbybiom.github.io

## Como adicionar obras

1. Envie as fotos (`.jpg`, `.png`, `.webp`) ou vídeos (`.mp4`, `.webm`) para a pasta `obras/`.
2. Acrescente cada uma em `obras/obras.json`, na ordem em que devem aparecer (a primeira fica no centro do mapa):

```json
[
  {
    "file": "obras/rio-ao-entardecer.jpg",
    "title": "Rio ao entardecer",
    "titleEn": "River at dusk",
    "desc": "Fotografia",
    "descEn": "Photograph",
    "year": "2026"
  }
]
```

`titleEn` e `descEn` são opcionais: aparecem para visitantes com o navegador em inglês.
Cada obra adicionada tira uma das 18 obras de exemplo do mapa, até não sobrar nenhuma.

## Logo

Envie um `logo.png` (fundo transparente) para a raiz do site: ele aparece no topo.

## Livro "N"

Enquanto a pasta `livro/` não existir aqui, as páginas vêm do livro publicado no FlipHTML5.
Para hospedar aqui: envie `livro/001.webp` … `livro/108.webp`, nessa ordem; o site passa a usá-las sozinho.
Para trocar a capa, substitua `livro/001.webp` (e `livro/108.webp`, a contracapa) mantendo o nome.
