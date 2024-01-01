# 1 Introdução
## 1.1 Finalidade
Este documento tem como finalidade apresentar questões relacionadas à implementação arquitetural do projeto de Controle de Chaves, concebido no âmbito da disciplina de Análise e Projeto de Sistemas. O cliente principal para este projeto é a direção do IFPI - Campus Angical.
## 1.2 escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
# 2 Visão dos casos de uso
![Diagrama sem nome drawio](https://github.com/Mardhone/chaves/assets/123989682/bfddafe1-f8b1-4a61-a511-19152a8c50f9)

## 2.1 Atores de Casos de Uso
# Casos de Uso e Atores

| Atores         | Casos de Uso                        |
| -------------- | ----------------------------------- |
| Coordenador    | Autorizar Posse de Chave            |
| Professor      | Autorizar                           |
| Usuário        | Transferir Chave, Cadastrar Posse de Chave, Pesquisar Chave                     
| Vigilante      | Cadastrar Posse de Chave e  Retirar Posse de Chave              
## 2.2 Descrições de Caso de Uso
# Casos de Uso e Descrição

| Casos de Uso | Descrição                                               |
| ------------ | ------------------------------------------------------- |
| Conecte-se   | Entrar no sistema usando as credenciais do SUAP.       |

# 3 Visão Lógica
## 3.1 Classe
![Diagrama sem nome drawio](https://github.com/Mardhone/chaves/assets/123989682/fe8d7314-591a-45ac-beb6-ca3857d385f3)

## 3.2.1 Cartão CRC
![Captura de tela de 2023-11-29 09-21-42](https://github.com/Mardhone/chaves/assets/123989682/0d77499e-bf49-43a9-b53c-7e3720bfd7a4)
## 3.2.2 Lógica de responsabilidades 
**Classe:** Posse  
**Responsabilidade:** cadastrar() - Cadastrar a posse de uma chave para um usuário.
* Criar um objeto usuário com os Dados Repassados.
* Criar um objeto Chave com os dados repassados.
* Verificar se o usuário existe.
* Verificar se a chave existe.
* Verificar se a chave esta disponível.
* verificar autorização do usuário para a posse da chave.  
  
**Responsabilidade:** emaberto() - Listar as chaves não devolvidas.  
* verificar as posses sem data de devolução.
* criar uma lista de posses em aberto 
* Verificar se o usuário existe.
* Verificar se a chave existe.
* Exibir os dados dos usuários e das chaves da lista de posses em aberto.

**Responsabilidade:** retirar() - 
* Retirar uma chave associada a um usuário.
* Verificar se a chave está associada ao usuário.
* Registrar a devolução da chave.
* Atualizar o status da chave para disponível.

**Responsabilidade:** notificar() - 
* Notificar um usuário sobre a necessidade de devolver a chave.  
* Enviar mensagem ou alerta ao usuário.    

**Responsabilidade:** transferir() - 
* Transferir a posse de uma chave de um usuário para outro.  
* Verificar se o usuário atual tem autorização para transferir a chave.  

**Responsabilidade:** pesquisar() - 
* Pesquisar informações sobre uma chave ou usuário específico no sistema.