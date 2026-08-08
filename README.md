# Vértice — Agência Criativa Web

Landing page da agência criativa fictícia **Vértice**, desenvolvida para a tarefa
de refatoração de CSS do módulo, aplicando a metodologia **BEM (Block, Element,
Modifier)** e boas práticas de organização, reuso e manutenção de estilos.

## 🎯 Objetivo da refatoração

- Organizar o CSS em seções lógicas (variáveis, reset, layout, componentes,
  seções, responsividade), com comentários indicando cada bloco.
- Padronizar a nomenclatura das classes seguindo BEM
  (`.bloco__elemento--modificador`), eliminando seletores de ID e seletores
  aninhados profundos.
- Extrair valores repetidos (cores, espaçamentos, tipografia) para
  **variáveis CSS** (`:root`), reduzindo repetição e facilitando ajustes
  globais.
- Criar **componentes reutilizáveis** (`.btn`, `.card`, `.form__input`) usados
  em múltiplas seções, em vez de estilos duplicados por seção.
- Reduzir a especificidade dos seletores, evitando `!important`, IDs no CSS
  e cadeias de seletores muito específicas.
- Garantir **responsividade completa** com breakpoints para tablet (900px) e
  mobile (640px), incluindo menu hambúrguer funcional em telas pequenas.

## 🧪 Etapa 2 — Migração para SASS

O CSS foi convertido para **SASS**, dividido em partials organizados por
responsabilidade e compilado via Node.js.

### Estrutura dos partials (`scss/`)

| Arquivo               | Responsabilidade                                             |
|------------------------|---------------------------------------------------------------|
| `_variaveis.scss`      | Cores, tipografia, espaçamentos, breakpoints                  |
| `_mixins.scss`         | Mixins reutilizáveis (`respond-to`, `button-base`, `grid-columns`, `section-spacing`, `flex-between`) |
| `_base.scss`           | Reset, tipografia base, utilitários globais (`.container`, `.section-title`) |
| `_layout.scss`         | Header, hero, seções da página e footer                       |
| `_componentes.scss`    | Botões, cards, depoimento e formulário (componentes BEM reutilizáveis) |
| `estilos.scss`         | Arquivo principal — importa todos os partials com `@use`      |

### Recursos SASS aplicados

- **Variáveis** para cores, espaçamentos e tipografia (`_variaveis.scss`).
- **Mixins** reutilizáveis: `button-base` (estrutura comum dos botões),
  `respond-to($breakpoint)` (media queries), `grid-columns($n)`
  (grids responsivos), `section-spacing()` e `flex-between()`.
- **Operadores**: `math.div()` para calcular espaçamentos proporcionais
  (ex.: metade do espaçamento padrão em `.section-title` e `.portfolio__info`).
- **Aninhamento** moderado com `&` para elementos e modificadores BEM
  (ex.: `.card { &__title {...} &:hover {...} }`).
- **`@use`** (sintaxe moderna) em vez de `@import`, com namespaces
  (`variaveis as v`, `mixins as m`) para deixar explícita a origem de
  cada variável/mixin usado.

### Compilar o SASS

```bash
npm install       # instala o compilador sass (devDependency)
npm run build      # compila scss/estilos.scss -> css/estilos.css
npm run watch       # compila automaticamente a cada alteração
```

O `index.html` referencia diretamente o CSS já compilado (`css/estilos.css`),
então o site funciona mesmo sem rodar o build — o comando só é necessário
para quem for alterar os arquivos `.scss`.

## 📁 Estrutura do projeto

```
agencia-criativa-web/
├── index.html
├── package.json
├── scss/
│   ├── _variaveis.scss
│   ├── _mixins.scss
│   ├── _base.scss
│   ├── _layout.scss
│   ├── _componentes.scss
│   └── estilos.scss
├── css/
│   └── estilos.css        (gerado via `npm run build`)
├── js/
│   └── script.js
└── README.md
```

## 🧱 Convenção BEM utilizada

| Padrão                        | Exemplo                          |
|-------------------------------|-----------------------------------|
| Bloco                         | `.card`, `.hero`, `.form`         |
| Elemento (`__`)               | `.card__title`, `.hero__subtitle` |
| Modificador (`--`)            | `.btn--primary`, `.btn--ghost`    |

Componentes como `.btn` e `.card` são intencionalmente genéricos e
reutilizados em diferentes seções (serviços, contato), evitando estilos
duplicados por contexto.

## 📱 Responsividade

O layout foi testado em três faixas principais:

- **Desktop** (> 900px): grids de 3 a 4 colunas.
- **Tablet** (≤ 900px): grids reduzidos para 2 colunas.
- **Mobile** (≤ 640px): layout em coluna única e menu de navegação retrátil.

## 🚀 Como visualizar

Basta abrir o arquivo `index.html` em qualquer navegador — não há
dependências externas além das fontes do Google Fonts.

---

Projeto desenvolvido como exercício de refatoração de CSS (Módulo M11/M12).
