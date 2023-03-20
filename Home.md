# Especificação de Requisitos

## Histórico de Revisões
![Capturar](https://user-images.githubusercontent.com/85071213/226386327-0f95f1b9-62c3-4a1e-8c92-62787218d24c.PNG)

## Requisitos Funcionais
**[RF001] Postar Avaliação** 

O usuário deve ser capaz de enviar sua avaliação do produto que foi selecionado. A avaliação deve incluir a nota geral em formato de número de estrelas. 
```
Prioridade: Essencial	   
```
 
**[RF002] Visualizar Avaliação** 

O usuário deve ser capaz de acessar o site, escolher um produto e visualizar todas as avaliações que já foram postadas. 
```
Prioridade: Essencial
```
 
**[RF003] Pesquisar Item** 

O sistema deve oferecer um mecanismo de busca que permita o usuário entrar palavras-chave e buscar um produto e receber de volta uma lista com os itens relacionados. 
```
Prioridade: Essencial 
```

**[RF004] Acessar Anúncio** 

O usuário deve ser capaz de acessar por meio de uma avaliação um anúncio fixado por um anunciante, sendo redirecionado ao anúncio em questão. 
```
Prioridade: Importante  
```
 
**[RF005] Criar Perfil** 

O sistema deve ser capaz de receber dados pessoais dos usuários e efetuar registro criando uma conta que permite o usuário interagir dentro do ambiente do site. 
```
Prioridade: Essencial 
```
 
**[RF006] Fazer Login** 

O usuário deve ser capaz de inserir seus dados pessoais para entrar em sua conta.	 
```
Prioridade: Essencial
```
 
**[RF007] Responder Avaliação** 

A marca deve ser capaz de visualizar e responder a avaliação emitida pelo usuário sobre seu produto. 
```
Prioridade: Essencial
```

**[RF008] Analisar dados de desempenho**

O sistema deve produzir um relatório gerencial do desempenho geral de uma determinada marca dentro do site. 
```
Prioridade: Desejável  
```
 
**[RF009] Postar Anúncio** 

O anunciante deve ser capaz de publicar um anúncio referente ao seu produto ou serviço. 
```
Prioridade: Essencial 
```
 
**[RF010] Analisar Postagem**

O sistema deve ser capaz de filtrar as avaliações buscando conteúdo indesejado, permitindo que o gerente do sistema as acesse e decida se a mesma infringe alguma política da comunidade.   	 
```
Prioridade: Essencial
```

**[RF011] Editar avaliações** 

O gerente do sistema deve ser capaz de editar as avaliações dos posts. 
```
Prioridade: Essencial
```

## Requisitos Não Funcionais
**[RNF001] Login**

O usuário deve estar logado para postar ou comentar em uma avaliação. 
```
Prioridade: Importante
```

**[RNF002] Autenticação Gerente** 

A autenticação do gerente deve ocorrer utilizando fator de dupla autenticação. 
```
Prioridade: Importante 
```

**[RNF003] Proteção de dados** 

O sistema deve atender a LGPD. 
```
Prioridade: Essencial
```

**[RNF004] Autenticação Usuário** 

A senha sempre deve ser requisitada para acesso a conta do usuário.	 
```
Prioridade: Essencial
```

### Usabilidade
O sistema deve prever acessibilidade com funções como transformação de texto em som para deficientes visuais, utilizar cores que não dificultem a leitura de pessoas com daltonismo, incluir opções para pesquisa com voz no caso de pessoas com deficiências visuais e motoras e possuir um design intuitivo. 

### Confiabilidade 
**Facilidade de recuperação**
 
Caso ocorra um erro inesperado no sistema de avaliações ou anúncios, o sistema deve ser capaz de buscar maneiras para resolver o problema por meio de protocolos locais, de modo a poder prosseguir com o fluxo normal.  

**Desempenho**
 
O sistema deve possibilitar um grande número de acessos simultâneo. O site também deve estar preparado para lidar com datas importantes para o comércio (Black Friday, Natal, Semana do consumidor) onde o fluxo de acessos geralmente é maior.  