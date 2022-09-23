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

- Correção do componente likert, onde foram modificados arquivos no front end do projeto;
- Correção do controller de QuestionAnswers, em basicamente foi redefinida a controladora das respostas do questionário, além de algumas alterações no código do front;
- Correção das questões de múltipla escolha, neste caso modificando o questionário não apenas para esse caso específico, mas também para reúso em outras partes do projeto;
- Criação das regras de negócio do questionário, onde foram realizadas modificações para notificar ao usuário se possuem campos faltantes no preenchimento, notificando-o com mensagem de sucesso e falha;
- Teste das regras de negócio e da rota de submissão, onde por último foram realizados os testes com o RSpec, modificando vários arquivos no ambiente  de factories.

# Responsabilidades e divisão de trabalhos
Nesta segunda Sprint, foram realizadas reuniões entre os membros para colaboração de forma conjunta, dessa forma foi otimizado o tempo de implementação e verificação de erros. Apesar disso, cada membro focou em uma das partes e realizou o commit, sendo 5 ao todo. Assim, a divisão dos envios ficou:
- Correção do componente likert: Matheus Felipe
- Correção do controller de QuestionAnswers: Matheus Alves
- Correção das questões de múltipla escolha: Igor David
- Criação das regras de negócio do questionário: Paulo Victor
- Teste das regras de negócio e da rota de submissão: Arthur Gabriel

# Política de branching
A política de branching utilizada foi gitflow.

# Considerações finais
Apenas a última funcionalidade de realização dos testes acabou atrasando um pouco, em virtude da complexidade da tarefa e a pouca experiência dos membros com o RSpec.
