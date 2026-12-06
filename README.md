# Projeto Chalé Hotel

Página institucional estática do "Chalé Hotel" (nome usado no site), feita com HTML e CSS. É um exercício de layout: estrutura com topo, menu, área principal, área lateral e rodapé.

## O que a página contém

- Topo com logo, botão "Reservar" e menu (Home, História, Imprensa, Gastronomia, Contato)
- Área principal com conteúdo e depoimentos
- Área lateral com destaques de Apartamento, Restaurante e Piscina
- Rodapé

Os links do menu e dos destaques são provisórios (apontam para `#` ou ficam vazios); apenas a Home aponta para `index.html`.

## Estrutura

```text
.
├── index.html     # Página única
├── css/style.css  # Estilos
└── img/           # Fotos e texturas/fundos usados no layout
```

## Como executar

Não há dependências nem etapa de build. Abra `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Tecnologias

HTML5 e CSS3.
