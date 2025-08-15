## Ordem de Livros — Projeto do curso Frontend Moderno (Formação Express)

Aplicação didática construída durante o curso Frontend Moderno da Formação Express. O objetivo é praticar fundamentos do SvelteKit 2 e Svelte 5, roteamento, composição de componentes, renderização de conteúdo em Markdown e estilização com Tailwind CSS 4.

### O que este projeto demonstra
- **SvelteKit 2 + Svelte 5**: rotas convencionais, `+layout.svelte`, carregamento de dados com `load` e composição de componentes.
- **Tailwind CSS 4** com plugin de **tipografia** para conteúdo rico (biografias de autores renderizadas a partir de Markdown).
- **Renderização de Markdown** com `marked` para exibir biografias com formatação.
- **Componentização**: cartões de séries, autores e itens de livros.
- **Ícones** com `@tabler/icons-svelte`.

---

## Pré‑requisitos
- Node.js 18+ (recomendado)
- npm 9+ (ou pnpm/yarn se preferir)

## Instalação e uso
```bash
npm install
npm run dev
# opcional: abrir no navegador automaticamente
npm run dev -- --open
```

### Build de produção
```bash
npm run build
npm run preview
```

### Verificação de tipos e projeto
```bash
npm run check
npm run check:watch
```

---

## Arquitetura e principais pastas
```
src/
  routes/
    +layout.svelte         # layout raiz (estrutura da página)
    +page.svelte           # página inicial (lista de séries)
    autores/
      +page.svelte         # listagem de autores
      [id]/
        +page.js           # loader de autor por id
        +page.svelte       # página de autor (biografia Markdown)
    series/
      [id]/
        +page.js           # loader de série por id
        +page.svelte       # página de série (livros da série)
  components/
    autor/                 # cartões e conteúdo de autores
    serie/                 # cartões e conteúdo de séries
    livro/                 # cartão de livro com link externo
    template/              # layout: cabeçalho, rodapé, área lateral
    shared/                # componentes compartilhados (ex.: título)
  constants/
    autores.js             # base local de autores
    series.js              # base local de séries e livros
  app.css                  # Tailwind CSS + utilitários do projeto
```

### Rotas
- `/` — lista as séries disponíveis.
- `/series/[id]` — detalhes da série e sua grade de livros.
- `/autores` — listagem dos autores.
- `/autores/[id]` — página do autor com biografia em Markdown.

### Componentes de destaque
- `components/serie/ItemSerie.svelte`: cartão de série
- `components/serie/ConteudoSerie.svelte`: detalhes da série e grade de livros
- `components/autor/ItemAutor.svelte`: cartão de autor
- `components/autor/ConteudoAutor.svelte`: biografia do autor (Markdown → HTML via `marked`)
- `components/livro/ItemLivro.svelte`: cartão do livro com link externo (Amazon)
- `components/template/Pagina.svelte`: layout com cabeçalho, conteúdo e área lateral

---

## Dados da aplicação
Os dados estão centralizados em arquivos JavaScript locais:
- `src/constants/autores.js`
- `src/constants/series.js`

Exemplo (autor):
```js
{
  id: "j-k-rowling",
  nome: "J.K. Rowling",
  imagem: "https://...",
  biografia: "# Título em Markdown..."
}
```

Exemplo (série):
```js
{
  id: "harry-potter",
  titulo: "Harry Potter",
  descricao: "Descrição...",
  autor: autores[0],
  ano: 1997,
  imagem: "https://...",
  livros: [
    { id: "harry-potter-e-a-pedra-filosofal", titulo: "...", autor: autores[0], ano: 1997, ordem: 1, imagem: "https://...", link: "https://..." }
  ]
}
```

> Observação: o campo `autor` nas séries referencia um objeto do array de `autores`, permitindo navegação cruzada entre páginas de séries e autores.

---

## Estilos
- Configurado em `src/app.css` com **Tailwind CSS 4** e o plugin `@tailwindcss/typography`.
- Utiliza classes utilitárias customizadas como `.botao`, `.botao.azul` e `.botao.vermelho`.

Recursos:
- [Documentação do SvelteKit](https://svelte.dev/docs/kit)
- [Svelte](https://svelte.dev)
- [Tailwind CSS](https://tailwindcss.com)
- [Tailwind Typography](https://tailwindcss.com/docs/typography-plugin)
- [marked](https://marked.js.org)
- [@tabler/icons-svelte](https://github.com/tabler/tabler-icons)

---

## Como adicionar conteúdo

### Adicionar um novo autor
1. Abra `src/constants/autores.js`.
2. Inclua um novo objeto com `id`, `nome`, `imagem` e `biografia` (suporta Markdown).
3. Garanta que o `id` seja único; ele será usado na rota `/autores/[id]`.

### Adicionar uma nova série (e livros)
1. Abra `src/constants/series.js`.
2. Inclua um novo objeto de série e defina o campo `autor` apontando para um autor existente em `autores`.
3. Adicione a lista `livros` com objetos contendo `id`, `titulo`, `autor`, `ano`, `ordem`, `imagem` e `link`.

---

## Limitações e próximas melhorias (sugestões)
- Dados estáticos em arquivos `.js` (sem backend/CRUD).
- Imagens servidas por URLs externas.
- Sem paginação/estado global;
- Possíveis evoluções: busca, filtros, paginação, persistência via API, testes, acessibilidade ampliada e internacionalização.

---

## Scripts disponíveis
- `npm run dev`: inicia o servidor de desenvolvimento (Vite).
- `npm run build`: build de produção.
- `npm run preview`: pré-visualização do build.
- `npm run check`: sincroniza o SvelteKit e roda `svelte-check` com o `tsconfig` do projeto.
- `npm run check:watch`: verificação contínua durante o desenvolvimento.

---

## Licença e uso
Projeto com fins educacionais no contexto do curso Frontend Moderno da Formação Express.
