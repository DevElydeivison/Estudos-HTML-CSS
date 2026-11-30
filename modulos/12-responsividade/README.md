# Mobile first e media queries

## Objetivos de aprendizagem
- Explicar os conceitos e sua aplicação prática.
- Reconhecer quando usar o recurso e quando evitá-lo.
- Executar e modificar o exemplo do módulo.

## Teoria e vocabulário
Comece pelo menor viewport e adicione melhorias com `min-width`. Imagens flexíveis, tipografia com `clamp()` e containers fluidos evitam quebra. Teste teclado e zoom de 200%.

## Exemplo comentado
O exemplo abaixo demonstra a sintaxe mínima do assunto. Altere os valores e observe o resultado no navegador.

```css
 .layout { display: grid; gap: 1rem; }
img { max-width: 100%; height: auto; }
h1 { font-size: clamp(1.8rem, 5vw, 3.5rem); }
@media (min-width: 48rem) { .layout { grid-template-columns: 2fr 1fr; } }
```

## Análise do exemplo
1. Identifique o elemento, seletor ou propriedade principal.
2. Explique o papel de cada atributo ou declaração.
3. Modifique um valor e compare o resultado.
4. Verifique comportamento com teclado, viewport estreito e zoom.

## Boas práticas e armadilhas
Media queries devem responder ao conteúdo, não apenas a modelos específicos de aparelhos.

## Desafios de fixação
1. Reproduza o exemplo sem consultar a resposta.
2. Crie uma variação usando conteúdo próprio.
3. Descreva por escrito uma decisão de semântica ou layout.
4. Encontre um possível problema de acessibilidade e corrija-o.

## Referência
- [MDN Web Docs](https://developer.mozilla.org/pt-BR/)
