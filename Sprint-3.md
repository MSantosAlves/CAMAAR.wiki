# Issue 48

# Grupo:

### Arthur Gabriel de Oliveira Guimarães - 180030329

### Igor David Morais - 180102141

### Matheus Felipe Magalhães de Assis - 190035242

### Matheus Santos Alves - 180025163

### Paulo Victor de Oliveira Magalhães - 190018682

# Scrum Master
Nesta Sprint, o Scrum Master foi o Igor David.

# Product Owner
Nesta Sprint, não houve Product Owner.

# Funcionalidades
Para essa etapa o trabalho desenvolvido a cerca da issue (a qual constitui um bug nas questões do tipo likert) teve foco na refatoração e documentação do código, assim as funcionalidades implementadas foram:

- Obtenção de um ABC Score menor que 20 por método;
- Obtenção de uma Cobertura dos testes (RSpec) maior que 90%. De fato, a cobertura obtida foi de 100% tal como elucida a imagem a seguir.
- Elaboração do Happy Path e Sad Path nas features do Cucumber;
- Documetação do código com RDoc;


# Responsabilidades e divisão de trabalhos
Nesta terceira Sprint, foram realizadas reuniões entre os membros para colaboração de forma conjunta, dessa forma foi otimizado o tempo de implementação e verificação de erros.

- Arthur e Matheus Santos ficaram responsáveis por separar a função create da controladora do questionário em alguns métodos como receber parâmetros, informar caso o usuário não complete um campo em específico dos tipo likert, múltipla escolha e discursiva
- Igor tentou fazer os testes de complexidade ciclomática, porém devido ao fato de erros ao rodar a gema (Tentamos rodar tanto metric_full quanto saikuro e ambos deram erro, provavelmente devido ao fato de ser uma gema antiga e não ter compatibilidade com versões mais atuais do ruby)
- Matheus Felipe e Paulo Victor implementaram as features do Happy e Sad Path
- Matheus Santos garantiu 100% da cobertura do RSPEC
- Arthur implementou a documentação pelo RDOC
- 

# Política de branching
A política de branching utilizada foi gitflow.

# Considerações finais
O resultado obtido atingiu as expectativas, o bug foi corrgido e a página está funcionando. Graças a refatoração agora é possível de se ter uma maior legibilidade do código que está mais estruturado e bem modularizado.
