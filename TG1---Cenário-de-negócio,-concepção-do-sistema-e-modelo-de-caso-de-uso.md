## Cenário de negócio / Concepção:

### 1. O problema ou oportunidade percebida:

```
Grande quantidade de reviews e opiniões espalhadas em diversos locais dificultando a obtenção de opinião 
consistente com relação a um produto serviço ou experiência.
```

### 2. A razão ou justificativa para esta demanda:
```
Aumento de compras e pesquisas online. Maior engajamento de consumidores online resulta em review final
mais preciso e relevante em um único local. Possibilidade de coleta de dados para melhoria contínua de 
serviço ou produto.
```

### 3. A descrição sucinta do produto de software que será produzido:

```
Desenvolvimento de uma aplicação web que funciona como um repositório universal de opiniões e notas 
sobre produtos ou serviços disponíveis.
```

### 4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto:

```
Consumidores em geral que adquiririam ou pretendem adquirir algum produto ou serviço, marcas e empresas 
que buscam feedback de seus produtos ou serviços, plataformas de venda que procuram melhorar seu 
portifólio de produtos a partir de reputação.
```

### 5. Identifique os principais critérios de qualidade para o produto:

```
Quantidade significativa de reviews, grande variedade de produtos avaliados, mecanismo de busca eficiente, 
volume substancial de acessos, filtros bloqueadores de conteúdos ofensivos ou ilícitos, critério de 
avaliação de notas considerando a presença de outliers, capacidade para armazenar grande número de 
comentários e notas.
```

## Modelo de caso de uso:

### 1. Identificar casos de uso de negócio por ator(cumprir metas do usuário):
<img width="884" alt="screenshot_1" src="https://user-images.githubusercontent.com/85071213/221245235-b0107dad-f9e9-426b-ab68-e343fb20cb97.png">

### 2. Descrever os casos de uso de forma resumida:

**Visualizar Avaliação:** 
```
O usuário acessa o site e seleciona um produto. O site mostra informações de nota e comentários do 
produto selecionado. O usuário navega pelas diversas avaliações disponíveis.
```

**Pesquisar Item:** 
```
O usuário acessa o site e digita as palavras-chave para a busca. O site exibe todos os resultados 
para a busca do usuário.
```

**Acessar Anúncio:** 
```
O usuário acessa alguma avaliação onde junto existe um anúncio para algum produto ou serviço 
fixada por um anunciante. O usuário seleciona o anúncio. O site redireciona o usuário para o 
site do anunciante.
```

**Criar Perfil:** 
```
O usuário ou marca acessa o formulário de criação de perfil. O usuário informa seus dados. 
O site cria um novo perfil para o usuário.
```

**Fazer Login:** 
```
O usuário informa os dados de login. O site valida as informações e efetua o login.
```

**Responder Avaliação:** 
```
A marca acessa as avaliações referente a seu produto ou serviço. A marca seleciona qual avaliação 
deseja responder. O site registra a resposta da marca.
```

**Analisar dados de desempenho:** 
```
A marca acessa a página com as estatísticas das avaliações. O site exibe informações a respeito 
da satisfação dos usuários.
```

**Postar Anúncio:** 
```
O anunciante acessa o site seleciona qual produto ou serviço o anúncio receberá. O site calcula
o valor e direciona o anunciante para o site de pagamento terceiro. O anunciante insere as 
informações que deverão conter no anúncio. O site confirma o pagamento e realiza a postagem do anúncio. 
```

**Analisar Postagem:**
```
O site filtra as avaliações buscando por conteúdos indesejados. O gerente do sistema acessa as avaliações 
que foram filtradas pelo site e decide se a mesma infringe alguma política da comunidade. O site, 
baseado na escolha do gerente, torna pública ou exclui a avaliação. O site notifica o usuário.
```

**Editar Avaliações:**
```
O gerente de sistema modifica alguma avaliação que contenha alguma informação incorreta ou imprópria. O site 
altera a avaliação e adiciona um alerta com relação a modificação feita.
```

