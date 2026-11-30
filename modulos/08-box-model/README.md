# Box model e unidades

## Objetivos de aprendizagem
- Explicar os conceitos e sua aplicação prática.
- Reconhecer quando usar o recurso e quando evitá-lo.
- Executar e modificar o exemplo do módulo.

## Teoria e vocabulário
O modelo de caixa contém conteúdo, padding, borda e margin. `box-sizing: border-box` facilita dimensionamento. `rem` acompanha o tamanho raiz; `%` depende do contexto; `vw`/`vh` usam viewport.

## Exemplo comentado
O exemplo abaixo demonstra a sintaxe mínima do assunto. Altere os valores e observe o resultado no navegador.

```css
*, *::before, *::after { box-sizing: border-box; }
.container { width: min(100% - 2rem, 72rem); margin-inline: auto; }
.card { padding: 1.5rem; border: 1px solid #cbd5e1; border-radius: .75rem; }
```

## Análise do exemplo
1. Identifique o elemento, seletor ou propriedade principal.
2. Explique o papel de cada atributo ou declaração.
3. Modifique um valor e compare o resultado.
4. Verifique comportamento com teclado, viewport estreito e zoom.

## Boas práticas e armadilhas
Evite larguras fixas que causem rolagem horizontal em celulares.

## Desafios de fixação
1. Reproduza o exemplo sem consultar a resposta.
2. Crie uma variação usando conteúdo próprio.
3. Descreva por escrito uma decisão de semântica ou layout.
4. Encontre um possível problema de acessibilidade e corrija-o.

## Referência
- [MDN Web Docs](https://developer.mozilla.org/pt-BR/)
