# Arquitetura, manutenção e design systems

## Objetivos de aprendizagem
- Explicar os conceitos e sua aplicação prática.
- Reconhecer quando usar o recurso e quando evitá-lo.
- Executar e modificar o exemplo do módulo.

## Teoria e vocabulário
Separe tokens, reset, layout, componentes e utilitários. Nomes previsíveis e estilos locais reduzem conflitos. BEM é uma convenção útil; CSS Modules e frameworks são alternativas, não exigências.

## Exemplo comentado
O exemplo abaixo demonstra a sintaxe mínima do assunto. Altere os valores e observe o resultado no navegador.

```css
 :root { --radius-card: 1rem; }
.product-card { border-radius: var(--radius-card); }
.product-card__title { font-weight: 700; }
.product-card--featured { border: 2px solid currentColor; }
```

## Análise do exemplo
1. Identifique o elemento, seletor ou propriedade principal.
2. Explique o papel de cada atributo ou declaração.
3. Modifique um valor e compare o resultado.
4. Verifique comportamento com teclado, viewport estreito e zoom.

## Boas práticas e armadilhas
Documente decisões de design e evite criar classes diferentes para o mesmo padrão.

## Desafios de fixação
1. Reproduza o exemplo sem consultar a resposta.
2. Crie uma variação usando conteúdo próprio.
3. Descreva por escrito uma decisão de semântica ou layout.
4. Encontre um possível problema de acessibilidade e corrija-o.

## Referência
- [MDN Web Docs](https://developer.mozilla.org/pt-BR/)
