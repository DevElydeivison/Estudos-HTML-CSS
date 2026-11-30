# Tipografia, cores e variáveis

## Objetivos de aprendizagem
- Explicar os conceitos e sua aplicação prática.
- Reconhecer quando usar o recurso e quando evitá-lo.
- Executar e modificar o exemplo do módulo.

## Teoria e vocabulário
Fontes legíveis, contraste suficiente e espaçamento consistente melhoram a leitura. Custom properties (`--token`) permitem reutilizar decisões visuais. `color-scheme` informa temas suportados.

## Exemplo comentado
O exemplo abaixo demonstra a sintaxe mínima do assunto. Altere os valores e observe o resultado no navegador.

```css
 :root { --ink: #172033; --accent: #075985; --space: 1rem; }
body { color: var(--ink); font: 1rem/1.6 system-ui, sans-serif; }
a { color: var(--accent); text-underline-offset: .2em; }
```

## Análise do exemplo
1. Identifique o elemento, seletor ou propriedade principal.
2. Explique o papel de cada atributo ou declaração.
3. Modifique um valor e compare o resultado.
4. Verifique comportamento com teclado, viewport estreito e zoom.

## Boas práticas e armadilhas
Não comunique informações importantes somente pela cor.

## Desafios de fixação
1. Reproduza o exemplo sem consultar a resposta.
2. Crie uma variação usando conteúdo próprio.
3. Descreva por escrito uma decisão de semântica ou layout.
4. Encontre um possível problema de acessibilidade e corrija-o.

## Referência
- [MDN Web Docs](https://developer.mozilla.org/pt-BR/)
