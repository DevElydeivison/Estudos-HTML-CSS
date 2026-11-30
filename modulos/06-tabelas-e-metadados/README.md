# Tabelas e metadados

## Objetivos de aprendizagem
- Explicar os conceitos e sua aplicação prática.
- Reconhecer quando usar o recurso e quando evitá-lo.
- Executar e modificar o exemplo do módulo.

## Teoria e vocabulário
Tabelas são apropriadas para dados tabulares, não para layout. `caption`, `th` e `scope` dão contexto. `meta description` resume o conteúdo para mecanismos de busca, sem garantir exibição.

## Exemplo comentado
O exemplo abaixo demonstra a sintaxe mínima do assunto. Altere os valores e observe o resultado no navegador.

```html
<table><caption>Notas</caption><thead><tr><th scope="col">Aluno</th><th scope="col">Nota</th></tr></thead><tbody><tr><th scope="row">Ana</th><td>9</td></tr></tbody></table>
```

## Análise do exemplo
1. Identifique o elemento, seletor ou propriedade principal.
2. Explique o papel de cada atributo ou declaração.
3. Modifique um valor e compare o resultado.
4. Verifique comportamento com teclado, viewport estreito e zoom.

## Boas práticas e armadilhas
Use `thead`, `tbody` e `tfoot` para tabelas mais complexas.

## Desafios de fixação
1. Reproduza o exemplo sem consultar a resposta.
2. Crie uma variação usando conteúdo próprio.
3. Descreva por escrito uma decisão de semântica ou layout.
4. Encontre um possível problema de acessibilidade e corrija-o.

## Referência
- [MDN Web Docs](https://developer.mozilla.org/pt-BR/)
