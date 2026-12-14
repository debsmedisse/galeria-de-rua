# Galeria de Rua — Fragmentos Marginais

Protótipo de web app instalável (PWA) vinculado à pesquisa **Fragmentos Marginais**, voltado à cartografia afetiva, troca comunitária e registro de manifestações urbanas nos territórios de **Viçosa**, **Ubá** e **Ipatinga** (Minas Gerais).

## Funcionalidades do protótipo

- **Porta de entrada & Regras da comunidade:** tela inicial com senha simbólica de roda e modal de combinados sobre sigilo, cuidado territorial e convivência.
- **Mapa interativo (Leaflet + OpenStreetMap):** visualização de registros por cidade, diferenciando pontos marcados e regiões aproximadas.
- **Feed & Comentários:** listagem filtrável por cidade com seção de comentários (com nome, vulgo ou modo anônimo).
- **Novo registro (+):** formulário com prévia de imagem, escolha de cidade, localização exata ou aproximada, ajuste de pino em mini-mapa e técnica identificada.
- **Busca por palavra-chave:** filtro combinado por cidade e termo em local, autoria, técnica, data e comentários.
- **Pesquisa e regras completas:** apresentação do projeto *Fragmentos Marginais*, link externo para o site da pesquisa e diretrizes detalhadas de circulação.

## Estrutura de arquivos para o GitHub

```text
.
├── index.html
├── manifest.webmanifest
├── sw.js
├── .gitignore
├── README.md
└── icons/
    ├── icon-192.png
    ├── icon-512.png
    └── icon-maskable-512.png
```

## Publicação no GitHub Pages (PWA instalável)

1. Suba os arquivos acima para um repositório no GitHub (com `index.html` na raiz).
2. Acesse **Settings > Pages** no repositório e publique a partir da branch principal na raiz (`/ (root)`).
3. Abra o link `https://<usuario>.github.io/<repositorio>/` no navegador:
   - **Android / Chrome / Edge:** use a opção *Instalar aplicativo* ou *Adicionar à tela inicial*.
   - **iPhone / Safari:** toque em *Compartilhar* e depois em *Adicionar à Tela de Início*.

## Limitações conhecidas do protótipo

- **Sem backend / banco de dados:** os registros e comentários adicionados durante o uso ficam na memória da sessão atual do navegador e não são sincronizados entre dispositivos nem salvos permanentemente após recarregar.
- **Senha no front-end:** o código de acesso no JavaScript atua apenas como combinados da roda em ambiente estático, não como autenticação segura.
