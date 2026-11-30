# Acessibilidade e interação

## Objetivos de aprendizagem
- Explicar os conceitos e sua aplicação prática.
- Reconhecer quando usar o recurso e quando evitá-lo.
- Executar e modificar o exemplo do módulo.

## Teoria e vocabulário
HTML nativo fornece semântica e comportamento de teclado. Garanta foco visível, ordem lógica, textos alternativos, contraste e rótulos. ARIA complementa HTML, não substitui elementos corretos.

## Exemplo comentado
O exemplo abaixo demonstra a sintaxe mínima do assunto. Altere os valores e observe o resultado no navegador.

```css
 .skip-link { position: absolute; left: -9999px; }
.skip-link:focus { left: 1rem; top: 1rem; background: white; }
:focus-visible { outline: 3px solid #2563eb; outline-offset: 3px; }
```

## Análise do exemplo
1. Identifique o elemento, seletor ou propriedade principal.
2. Explique o papel de cada atributo ou declaração.
3. Modifique um valor e compare o resultado.
4. Verifique comportamento com teclado, viewport estreito e zoom.

## Boas práticas e armadilhas
Teste Tab, Shift+Tab, Enter e Space. Não remova outlines sem substituto visível.

## Desafios de fixação
1. Reproduza o exemplo sem consultar a resposta.
2. Crie uma variação usando conteúdo próprio.
3. Descreva por escrito uma decisão de semântica ou layout.
4. Encontre um possível problema de acessibilidade e corrija-o.

## Referência
- [MDN Web Docs](https://developer.mozilla.org/pt-BR/)
