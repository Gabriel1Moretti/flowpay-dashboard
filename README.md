# FlowPay — Dashboard

Tela única de demonstração do FlowPay, desenvolvida em HTML e Tailwind CSS a partir da captura do Figma. A interface usa os textos em inglês e os valores ilustrativos do protótipo.

## Abrir

Extraia o ZIP e abra `index.html` no navegador. A folha de estilos compilada está em `assets/styles.css`. A tela abre diretamente pelo arquivo e funciona offline.

O ícone de olho alterna a exibição do saldo. Os filtros All, PIX, Cards e Loans alternam a lista de transações. Os atalhos e as opções que representam outras telas são elementos visuais do protótipo.

## Editar

O conteúdo fica em `index.html` e os estilos ficam em `src/styles.css`. Para recompilar o CSS, use Node.js 20 ou superior:

```sh
npm ci
npm run build
```

Para a entrega da atividade, publique os arquivos em um repositório público e inclua o link no PDF. Mantenha `index.html` e `assets/styles.css` na estrutura de pastas original.
