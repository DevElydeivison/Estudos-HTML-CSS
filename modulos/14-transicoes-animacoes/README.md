# Transições, transformações e movimento

## Objetivos de aprendizagem
- Explicar os conceitos e sua aplicação prática.
- Reconhecer quando usar o recurso e quando evitá-lo.
- Executar e modificar o exemplo do módulo.

## Teoria e vocabulário
`transition` interpola mudanças de propriedades; `transform` desloca, gira ou escala sem alterar fluxo. Respeite `prefers-reduced-motion` para pessoas sensíveis a movimento.

## Exemplo comentado
O exemplo abaixo demonstra a sintaxe mínima do assunto. Altere os valores e observe o resultado no navegador.

```css
 .button { transition: transform .2s ease, background-color .2s ease; }
.button:hover { transform: translateY(-2px); }
@media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation-duration: .01ms !important; transition-duration: .01ms !important; } }
```

## Análise do exemplo
1. Identifique o elemento, seletor ou propriedade principal.
2. Explique o papel de cada atributo ou declaração.
3. Modifique um valor e compare o resultado.
4. Verifique comportamento com teclado, viewport estreito e zoom.

## Boas práticas e armadilhas
Evite animar propriedades que causam relayout intenso, como width, quando transform resolve.

## Desafios de fixação
1. Reproduza o exemplo sem consultar a resposta.
2. Crie uma variação usando conteúdo próprio.
3. Descreva por escrito uma decisão de semântica ou layout.
4. Encontre um possível problema de acessibilidade e corrija-o.

## Referência
- [MDN Web Docs](https://developer.mozilla.org/pt-BR/)
