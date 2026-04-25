# Plano de Correção - Tela de Login

## Problemas Identificados

### index.html
- Estrutura HTML quebrada: divs `toggle-container` e `toggle` duplicadas e mal aninhadas
- Ícones sociais todos dentro de um único `<a>`, deveriam ser separados
- Classes inconsistentes com CSS (`toggle-panel` no HTML vs `toggle-panel1` no CSS)

### style.css
- Gradiente sintaxe inválida: `linear-gradient(right, ...)` → `linear-gradient(to right, ...)`
- Classes inexistentes no HTML: `.social-icon`, `.toggle-panel1`, `.toggle-right1`
- Unidade faltando: `transform: translateX(10)` sem `%` ou `px`
- Layout dos painéis: `width: 23%` muito pequeno; falta `height: 100%`, `justify-content: center`, `padding`

### script.js
- Arquivo vazio — falta JavaScript para alternar entre Sign In e Sign Up

## Passos

- [x] Corrigir estrutura HTML (divs, classes, ícones)
- [x] Corrigir CSS (gradiente, classes, tamanhos, posições)
- [x] Criar JavaScript para toggle da animação
- [ ] Testar resultado final

