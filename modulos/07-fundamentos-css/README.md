# Seletores, cascata e especificidade

## Objetivos de aprendizagem
- Explicar os conceitos e sua aplicação prática.
- Reconhecer quando usar o recurso e quando evitá-lo.
- Executar e modificar o exemplo do módulo.

## Teoria e vocabulário
CSS aplica declarações a seletores. A cascata considera origem, importância, camadas, especificidade e ordem. Prefira classes e seletores simples; evite `!important` como solução habitual.

## Exemplo comentado
O exemplo abaixo demonstra a sintaxe mínima do assunto. Altere os valores e observe o resultado no navegador.

```css
body { font-family: system-ui, sans-serif; line-height: 1.6; }
.card { color: #172554; background: #eff6ff; padding: 1rem; }
.card:hover { background: #dbeafe; }
```

## Análise do exemplo
1. Identifique o elemento, seletor ou propriedade principal.
2. Explique o papel de cada atributo ou declaração.
3. Modifique um valor e compare o resultado.
4. Verifique comportamento com teclado, viewport estreito e zoom.

## Boas práticas e armadilhas
`#id` tem maior especificidade que `.classe`, mas isso não torna IDs melhores para estilização.

## Desafios de fixação
1. Reproduza o exemplo sem consultar a resposta.
2. Crie uma variação usando conteúdo próprio.
3. Descreva por escrito uma decisão de semântica ou layout.
4. Encontre um possível problema de acessibilidade e corrija-o.

## Referência
- [MDN Web Docs](https://developer.mozilla.org/pt-BR/)
