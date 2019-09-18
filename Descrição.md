Atividade de Engenharia de Software II

O problema consiste no desenvolvimento de um sisteminha bancário. Devem ser implementar as classes listadas a seguir, e algumas operações dentro delas. Essas operações vão ser chamadas pelo menu que tem em Main.java, se não estou enganado.

Lembrando que cada um tem que fazer pelos menos uma atividade,e também tem que mover o card (na guia **Projects**) de acordo com o avanço das atividades. Cada parte a ser desenvolvida tem uma issue aberta neste repositório. **Quando for desenvolver cada issue/funcionalidade**, depois de dar o clone, **tem que criar um branch** com o seu nome, seguido de **#** e o número da issue que você está desenvolvendo. 

Exemplos.: **nomeDesenvolvedor#numeroIssue** e **joao#1**

É importante colocar esse jogo da velha e o número correta da issue porque o github está monitorando automaticamente o avanço das issues com base nesse padrão. Sem contar que o objetivo dessa atividade é treinar a forma que vamos desenvolver daqui pra frente. Portanto: **play by the rules**!

Cliente:
* Nome
* Senha (se eu não me engano, o professor mudou de ideia no final e disse que não precisava mais desse campo)
* List<Conta>

Conta:
* Número
* Saldo
* List<Operações>

Operação
* Tipo: String
* Valor
* Transferência, Saque e Depósito