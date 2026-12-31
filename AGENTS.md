# AGENTS.md

Regras obrigatórias para qualquer agente/IA trabalhando neste repositório (`chyri1/cracha`):

## Regra Principal — Commit Automático
- **Sempre faça commit no GitHub (`chyri1/cracha`) após editar qualquer arquivo do projeto**, a menos que o usuário peça explicitamente no prompt para **não** commitar/enviar.
- **Previews temporários (`preview-*.html`):** quando for limpar previews, faça um commit adicionando-os para registro histórico e outro commit logo em seguida removendo-os da branch atual (sem incluí-los nos releases).
- Ao atualizar um arquivo existente, busque o `sha` atual via `gh api` antes de enviar o `PUT`.
- Escreva mensagens de commit claras e em português (ex.: `feat: ...`, `fix: ...`, `docs: ...`).

## Convenções do Projeto
- O arquivo principal é `index.html`, projetado para funcionar diretamente no **Blogger** ou no navegador.
- Mantenha as dimensões do crachá no padrão **ISO 7810 ID-1** (`53.98mm × 85.60mm`) intactas ao alterar o estilo da interface.
- Preserve a correção do `html2canvas` (`onclone` convertendo SVGs diagonais em `<img>` para manter a faixa inferior fiel ao SVG e PDF).
- Evite expor dados pessoais sensíveis reais (como CPF) em exemplos futuros.
