# 🪪 Gerador de Crachá Profissional — v1.1.0

Grande atualização visual e funcional em relação à **`v1.0.0` (25/08/2026)**, mantendo o padrão **ISO 7810 ID-1** (`53,98mm × 85,60mm`) intacto.

---

## ✨ Novidades e Interface
- **Visual Material 3 Tonal + Liquid Glass:** paleta dinâmica gerada automaticamente a partir da cor principal (`--accent-color` com `color-mix()`).
- **Barra inferior flutuante (estilo Health-Deck):** navegação em Liquid Glass com pílula deslizante e efeito mola (`cubic-bezier`).
- **Modo Tela Cheia acima do blog:** abre sobre a página com topo fixo e botão de **Maximizar / Minimizar** (ícone Material `fullscreen` / `fullscreen_exit`).
- **Painel deslizável (*bottom sheet*):**
  - Alça no topo para arrastar e redimensionar a altura do painel (mouse e toque) ou clicar para recolher/expandir.
  - **Escala automática do crachá** conforme a altura do painel e largura da tela (`0.45x` a `2.2x`).
  - Bloqueio inteligente de recolhimento excessivo quando o crachá já atingiu o tamanho máximo em telas pequenas.
  - Ao trocar de aba estando recolhido, o painel abre suavemente até `140px` mantendo a altura escolhida nas demais trocas.
- **Seletor compacto `Ambos / Frente / Verso`:**
  - Ícones SVG no lugar do texto, fechado e redondo (`36×36px`) por padrão.
  - Abre para a esquerda, fecha ao clicar fora e não altera a altura da barra superior.
  - Título `Gerador de Crachá` preservado e reduzido para `Crachá` apenas em telas muito estreitas (`≤ 360px`).
- **Ícones SVG padronizados:** removidos os emojis do sistema na barra superior, sub-abas (`Brasão`, `Contorno`, `Diagonais`, `Medidas`), navbar inferior e botões de exportar.
- **Controles renovados:**
  - Sliders M3 com trilho grosso (`12px`), barra de progresso preenchida e *thumb* vertical.
  - Alinhamento automático pela base em `.form-grid` (`align-items: end`), inclusive nos sliders alternados via JS.
  - Upload de arquivos estilizado com borda tracejada e botão pílula.
- **Seletor de cor personalizado (estilo study-vault):**
  - Bolinhas circulares com 7 presets rápidos + botão **`+`**.
  - Pop-up **Cor Personalizada** com prévia, campo HEX, sliders **Matiz / Saturação / Brilho**, botão **`Seletor do sistema`** e **`Aplicar`**.
  - Confirmação **`Descartar` / `Aplicar cor`** ao fechar com `✕`, clique fora ou `ESC` apenas quando a cor foi realmente alterada.
  - Ajuste automático de brilho/saturação ao mover **Matiz** saindo do preto (`#000000`) ou branco (`#ffffff`).
- **Persistência no `localStorage`:** salva automaticamente campos, cores, checkboxes, sliders, aba/sub-aba ativa, altura do painel e modo de visualização.
- **Botão Resetar para o padrão (`↺`):** modal de confirmação M3 / Liquid Glass que limpa o `localStorage` e restaura todos os valores originais (`defaultValue` / `defaultChecked`).
- **Título e favicon SVG** definidos automaticamente na aba do navegador.
- **Rodapé:** **`Versão 1.1.0`** (link para o GitHub) **`— Criado por Chyri`** (link para `chyri.com.br`).

---

## 🔍 Modal de Zoom
- Respeita o modo ativo (**`Ambos` / `Frente` / `Verso`**).
- Abre em **tela cheia** no celular e janelas pequenas (`≤ 768px`) sem cortar o topo.
- Crachá centralizado com `transform-origin: center center`.
- Barra de controles flutuante que **desaparece após 6s** sem interação e reaparece ao clicar ou mover o mouse.
- Zoom via **rodinha do mouse**, **setas do teclado** e **pinça**, padronizado entre **`40%` e `300%`**.

---

## 💾 Exportação e Prévias
- **PDF / Impressão:**
  - Prévia real do PDF gerada com **`jsPDF`** dentro de `<iframe>`.
  - Opção **`Dupla Face (2 págs.)`** e orientação **`Vertical` / `Horizontal`** dentro do modal (sempre mantendo o tamanho real **ISO 7810** `53,98mm × 85,60mm`).
  - Botões **`Imprimir`** (impressão vetorial nativa) e **`Salvar PDF`** (download direto).
- **SVG:** prévia vetorial em `<iframe>` com botões **`Frente`**, **`Verso`** e **`Ambos`**.
- **PNG:** modal abre imediatamente com **spinner circular Material 3**, renderiza sempre Frente e Verso e oferece **`Baixar Frente`**, **`Baixar Verso`** e **`Baixar Ambos`**.
- **HTML:** botão **`Abrir HTML`** abre diretamente em nova aba com barra de zoom própria (`transform: scale`, `40%–300%`), gestos de rodinha/setas/pinça e `@media print` em tamanho real ISO 7810.
- **Cards de ação:** todos os modais de exportação usam os **Cards Liquid Specular (Opção 6)** sem botão `Fechar` redundante.
- **Mobile:** grade **2×2** para os botões de exportar e crachás lado a lado (`flex-wrap: nowrap`) com escala automática.

---

## 🐛 Correções Principais
- **Faixa diagonal inferior no PNG:** corrigida definitivamente desenhando as faixas diretamente em **`<canvas>` 2D em resolução 4x** no `onclone` do `html2canvas`.
- **Faixas diagonais na tela:** sangria aumentada para `-2px` evitando linha branca em subpixel.
- **Bolinha de cor esticada:** corrigido `Cor dos Rótulos` (`#in-label-color`).
- **Arredondamento HSL:** corrigido falso alerta de alteração de cor ao abrir `#555555`.
- **Reset no Blogger:** trava contra re-salvamento no `localStorage` antes do `location.reload()` e restauração explícita de `defaultValue`.
- **Piscar na carga inicial:** primeira chamada de escala executada sem transição.
- **Canvas livre (`translate + scale`) e modo `Mão / Seta`:** adicionado no modal de zoom e no HTML exportado, com botão de **baixar HTML offline** na barra de zoom, barra **sticky** no PC em `300%`, zoom abrindo em **`100%`** por padrão e correção do escape `\\n` em `saveHtml()`.
- **Pinça ancorada e foco no cursor:** ponto focal da pinça fixado no `touchstart` e zoom da rodinha do mouse focado no ponteiro.
- **Prévia A4 e botões fixos:** prévia do PDF em proporção real **A4** (`210/297` e `297/210`), botões de exportação fixos na base do modal em PNG/SVG/PDF, e **impressão A4** com medidas exatas em `mm` para evitar página em branco na horizontal.
- **Título dinâmico na barra superior:** encurtamento animado para `Crachá` no celular enquanto o seletor de lado flutuante está aberto, com espaçamento restaurado.
