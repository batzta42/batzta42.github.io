# Isabel Carvalho — Soluções & Relações Comerciais

Website profissional da Isabel Carvalho, com áreas dedicadas a apresentação, currículo, portefólio e contacto. A angariação de clientes é uma possibilidade complementar, não um objetivo obrigatório.

## Estado do projeto

**Versão visual aprovada:** Boutique Relacional 2.3 — revisão mobile.

O repositório GitHub é **público**, mas a publicação do website pelo GitHub Pages permanece pendente de revisão. O conteúdo é parcialmente demonstrativo e **não está pronto para lançamento público**.

### Decisões visuais preservadas

- Desktop: composição original da Boutique Relacional 2.1, incluindo os cartões com monograma.
- Mobile (até 620 px): composição gráfica dos cartões oculta, para não ocupar o primeiro ecrã.
- Mobile: botões de contacto e currículo destacados e a frase «Uma marca pessoal. Diferentes oportunidades.» preservada imediatamente por baixo dos botões.
- Marca pessoal independente dos parceiros comerciais, com as cores do manual de identidade: bordô `#5A1F2B`, dourado `#D4A353` e creme `#F8F3EC`.

## Estrutura

- `index.html` — página única com navegação pelas secções.
- `styles.css` — estilos principais.
- `refinamentos-v2-1.css` — refinamentos de composição e navegação.
- `ajuste-mobile-v2-2.css` — layout mobile e mensagem restaurada na v2.3.
- `script.js` — menu, navegação e preparação local de mensagens.
- `assets/` — imagens de protótipo, a substituir pelos SVG originais aprovados quando disponíveis.
- `docs/PUBLICACAO_PENDENTE.md` — tarefas necessárias antes de tornar o site público.

## Testar localmente

Abra `index.html` num navegador. Não exige compilação nem dependências JavaScript externas. As fontes são carregadas do Google Fonts quando há ligação à internet.

## Limitações assumidas

- A apresentação curricular, os projetos e alguns textos ainda precisam de dados reais validados.
- O formulário **não envia mensagens**: apenas gera texto para copiar.
- O HTML inclui `noindex,nofollow` e identificações de protótipo, a rever na publicação.
- Os logótipos PNG foram derivados da versão de avaliação. A versão final deverá receber os ficheiros SVG originais.
- Ainda não existem contactos profissionais confirmados para publicação.

**Não ativar o GitHub Pages sem nova revisão e aprovação.** O código do repositório já é público.
