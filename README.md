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

## 📁 Estrutura do projeto

```
agencia-criativa-web/
├── index.html
├── css/
│   └── style.css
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
