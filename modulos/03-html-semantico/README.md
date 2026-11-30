# Semântica e organização

## Objetivos de aprendizagem
- Explicar os conceitos e sua aplicação prática.
- Reconhecer quando usar o recurso e quando evitá-lo.
- Executar e modificar o exemplo do módulo.

## Teoria e vocabulário
`header`, `nav`, `main`, `section`, `article`, `aside` e `footer` ajudam leitores e mecanismos de busca a compreender a página. Use apenas um `main` visível por documento e títulos consistentes.

## Exemplo comentado
O exemplo abaixo demonstra a sintaxe mínima do assunto. Altere os valores e observe o resultado no navegador.

```html
<header><nav aria-label="Principal"><a href="#conteudo">Conteúdo</a></nav></header>
<main id="conteudo"><article><h1>Notícia</h1><p>Texto da notícia.</p></article></main>
<footer><small>© 2026</small></footer>
```

## Análise do exemplo
1. Identifique o elemento, seletor ou propriedade principal.
2. Explique o papel de cada atributo ou declaração.
3. Modifique um valor e compare o resultado.
4. Verifique comportamento com teclado, viewport estreito e zoom.

## Boas práticas e armadilhas
`section` normalmente precisa de título; `div` é apropriado quando não existe significado específico.

## Desafios de fixação
1. Reproduza o exemplo sem consultar a resposta.
2. Crie uma variação usando conteúdo próprio.
3. Descreva por escrito uma decisão de semântica ou layout.
4. Encontre um possível problema de acessibilidade e corrija-o.

## Referência
- [MDN Web Docs](https://developer.mozilla.org/pt-BR/)
