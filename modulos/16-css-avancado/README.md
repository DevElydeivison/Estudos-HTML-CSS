# CSS moderno: layers, container queries e :has()

## Objetivos de aprendizagem
- Explicar os conceitos e sua aplicação prática.
- Reconhecer quando usar o recurso e quando evitá-lo.
- Executar e modificar o exemplo do módulo.

## Teoria e vocabulário
`@layer` organiza precedência de estilos; `@container` responde ao tamanho de um componente; `:has()` seleciona conforme descendentes. Progressive enhancement mantém funcionalidade em navegadores sem algum recurso.

## Exemplo comentado
O exemplo abaixo demonstra a sintaxe mínima do assunto. Altere os valores e observe o resultado no navegador.

```css
 @layer base, components;
@layer base { body { font-family: system-ui; } }
@layer components { .panel { container-type: inline-size; } @container (min-width: 32rem) { .panel__content { display: grid; grid-template-columns: 1fr 2fr; } } }
```

## Análise do exemplo
1. Identifique o elemento, seletor ou propriedade principal.
2. Explique o papel de cada atributo ou declaração.
3. Modifique um valor e compare o resultado.
4. Verifique comportamento com teclado, viewport estreito e zoom.

## Boas práticas e armadilhas
Verifique compatibilidade dos recursos modernos conforme navegadores-alvo.

## Desafios de fixação
1. Reproduza o exemplo sem consultar a resposta.
2. Crie uma variação usando conteúdo próprio.
3. Descreva por escrito uma decisão de semântica ou layout.
4. Encontre um possível problema de acessibilidade e corrija-o.

## Referência
- [MDN Web Docs](https://developer.mozilla.org/pt-BR/)
