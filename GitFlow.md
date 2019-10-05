Querida programadora, utilizaremos o seguinte GitFlow:

* Criar branch develop a partir da Master;
* Criar branch da tarefa a partir da develop;
  * Padrão de nomes:
      * feature/nomeDev_resumoTask
      * hotfix/nomeDev_resumoBugTask
* Após concluir o desenvolvimento da task, abrir Pull Request para mergear a sua branch com a develop;
  * Mínimo de duas integrantes devem fazer o code review.
* Deletar branch após o merge;
* Abrir Pull Request da develop com a Master conforme as features forem entregues.


Exemplo gráfico de GitFlow:
![gitflow](https://wac-cdn.atlassian.com/dam/jcr:2bef0bef-22bc-4485-94b9-a9422f70f11c/02%20(2).svg?cdnVersion=612)