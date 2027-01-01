# 🪪 Gerador de Crachá Profissional

Gerador de crachás no padrão **ISO 7810 ID-1** (`53,98mm × 85,60mm`), desenvolvido em HTML, CSS e JavaScript puro para funcionar diretamente no **Blogger** ou no navegador.

> **Versão atual:** `v1.1.0` • **Demo / Site:** [chyri.com.br](https://www.chyri.com.br/)

---

## ✨ Funcionalidades
- **Frente e Verso personalizáveis:** nome, função, subfunção, lotação, matrícula, admissão, CPF, brasão e foto.
- **Estilo visual completo:** cores, bordas, arredondamento, contornos de texto e faixas diagonais em SVG com ajuste independente.
- **Interface Material 3 Tonal + Liquid Glass:**
  - Paleta dinâmica gerada automaticamente a partir da cor principal (`color-mix`).
  - **Barra inferior flutuante** com pílula deslizante e ícones SVG padronizados.
  - **Modo Tela Cheia** acima do blog com botão de maximizar/minimizar e topo fixo.
  - **Painel deslizável (*bottom sheet*)** com escala automática do crachá conforme a altura do painel e bloqueio inteligente de recolhimento em telas pequenas.
  - **Seletor compacto `Ambos / Frente / Verso`** com ícones SVG, abertura para a esquerda e fechamento ao clicar fora.
  - **Seletor de cor personalizado** com bolinhas de preset, sliders HSL, campo HEX, opção de seletor do sistema e confirmação *Descartar / Aplicar cor*.
- **Persistência automática:** salva campos, aba ativa, altura do painel e modo de visualização no `localStorage`, com modal de **Resetar para o padrão**.
- **Modal de Zoom:** centralizado (tela cheia em celulares), com auto-ocultamento dos controles em 6s, zoom por rodinha do mouse, setas do teclado e pinça (`40%–300%`).
- **Prévia antes de exportar:**
  - **PDF / Impressão** real via `jsPDF` (ISO 7810 em A4), com **Dupla Face**, **Vertical / Horizontal**, prévia em `<iframe>` e download direto ou impressão vetorial.
  - **SVG** vetorial (prévia e download de Frente, Verso ou Ambos).
  - **PNG** em alta resolução via `html2canvas` (spinner Material 3, faixas diagonais renderizadas em `<canvas>` 2D 4x e download de Frente, Verso ou Ambos).
  - **HTML único** com barra de zoom própria (`transform: scale`) e `@media print` em tamanho real ISO 7810.

---

## 🛠️ Tecnologias
- HTML5 / CSS3 (`color-mix`, variáveis CSS, Liquid Glass, layout responsivo)
- JavaScript (ES6) + `localStorage`
- [html2canvas](https://html2canvas.hertzen.com/) para exportação em PNG
- [jsPDF](https://github.com/parallax/jsPDF) para geração direta de PDF

---

## 🚀 Como usar
1. Abra o arquivo `index.html` no navegador ou incorpore o código em uma página/postagem do **Blogger**.
2. Edite os dados, cores e posicionamento nas abas da barra inferior (**Frente**, **Verso**, **Design**, **Exportar**).
3. Use a aba **Exportar** para visualizar a prévia e baixar ou imprimir em **PDF**, **SVG**, **PNG** ou **HTML**.

---

## 📦 Histórico de Versões
- **`v1.1.0`** — Interface Material 3 Tonal + Liquid Glass, barra inferior flutuante, modo tela cheia, painel deslizável com escala automática, seletor de cor personalizado, persistência no `localStorage`, modal de zoom com gestos, prévia real de PDF (`jsPDF` com Vertical/Horizontal), prévia SVG/PNG com downloads separados e correção definitiva da faixa diagonal inferior no PNG.
- **`v1.0.0`** *(25/08/2026)* — Versão inicial do Gerador de Crachá Profissional para Blogger (`index-antigo.html`).

---

## 📄 Licença
Distribuído sob a licença presente em [`LICENSE`](./LICENSE).
