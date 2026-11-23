# DO.MO Pinheiros — Apresentação do projeto

Apresentação interativa do projeto **DO.MO Pinheiros**, desenvolvida pela **Troianos**. Ela percorre o projeto do térreo ao 2º pavimento, com renders, plantas, modelo 3D navegável e os principais números da obra.

> Página única em HTML, sem dependências de build: imagens e scripts estão embutidos no próprio arquivo.

## Conteúdo

- **Abertura**
- **Os pavimentos**: Térreo, 1º pavimento e 2º pavimento
- **Ambientes**: Recepção e lounge, Musculação, Cardio, Vestiários, Spa e jardim, Bar e restaurante, Terraço coberto
- **Iluminação e comandos**
- **O projeto em números**
- **Obrigado**

## Como navegar

| Ação | Tecla / gesto |
|---|---|
| Próximo slide | `→`, `Page Down` ou `Espaço` |
| Slide anterior | `←` ou `Page Up` |
| Tela cheia | botão de tela cheia na interface |
| Modelo 3D | arrastar para girar, scroll para zoom |

## Rodar localmente

Basta abrir o arquivo HTML no navegador. Ou, para servir localmente:

```bash
npx serve .
```

## Deploy na Vercel

1. Suba este repositório no GitHub.
2. Na Vercel, clique em **Add New → Project** e importe o repositório.
3. Em **Framework Preset**, escolha **Other**. Não há comando de build nem diretório de saída a configurar.
4. Clique em **Deploy**.

> **Importante:** a Vercel serve o `index.html` na raiz do domínio. Renomeie o arquivo para `index.html` antes de subir. Assim a apresentação abre direto no link principal. Sem isso, ela só fica acessível em `/DO_MO_Pinheiros_-_apresentacao.html`.

## Estrutura

```
.
├── index.html   # apresentação completa (HTML + CSS + JS + imagens embutidas)
└── README.md
```

## Observações

- O arquivo tem cerca de **32 MB** porque as imagens estão embutidas. Isso fica abaixo do limite de 100 MB por arquivo do GitHub, então não precisa de Git LFS.
- As fontes (Jost e IBM Plex Mono) são carregadas do Google Fonts, então é preciso conexão com a internet para exibi-las corretamente.

---

© Troianos. Todos os direitos reservados. Projeto desenvolvido para o DO.MO Pinheiros.
