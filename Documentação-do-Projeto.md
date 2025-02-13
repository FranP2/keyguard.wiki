<img src="https://github.com/user-attachments/assets/c34cd21c-f01e-482e-83e5-846a3fe9ce64" alt="chave.jp" width="280"/>

 # Controle de Posse de Chaves
# Levantamento de Requisitos

*CONTROLE DE MUDANÇA DE VERSÃO*
|Versao|Data|Mudança|Responsavel|
|---------|-----|-------|-----------|
|00.01|20/10/2024|Criação da Documentação|Maria Fernanda e Nivia|
|00.02|21/10/2024|Registro dos Requisitos|Maria Fernanda,Franciane,Nivia e Sthefanny|
|00.03|22/10/2024|Revisão dos Requisitos com Cliente|Maria Fernanda,Franciane,Nivia e Sthefanny|
|00.04|23/10/2024|Inclusão do Protótipos de interface|Maria Fernanda,Franciane,Nivia,Sthefanny e Kauê|
|00.05|24/10/2024|Versão revisada|Maria Fernanda,Franciane,Cruz Sthefanny,Nivia e Kauê|

*RESPONSÁVEL*
|Nome|Função|
|------|----------|
|Franciane Pereira|Líder e Back-end|
|Maria Fernanda|Back-end|
|Nivia Léticia|Designer|
|Kauê Rayan|Front-end|
|Cruz Sthefanny|Front-end|

## Sumário
1. Introdução
2. Escopo
3. Visão Geral do Produto	
4. Situação Atual	
5. Situação Proposta
6. Premissas
7. Restriçoẽs
8. Requisitos Funcionais
9. Requisitos Não Funcionais
10. Casos de Uso
11. Diagrama de Classes
12. Requisitos de Segurança
13. Plano de Testes
14. Cronograma do Projeto

# 1. Introdução
Este documento tem como objetivo descrever os requisitos para o desenvolvimento do sistema WEB de controle de chaves, que gerenciará o armazenamento e as informações relacionadas ao controle de chaves do **Instituto Federal de Educação, Ciência e Tecnologia do Piauí(Campus Angical)**.

# 2. Escopo
O projeto de controle de chaves inclui o desenvolvimento de um sistema web para digitalizar e automatizar o processo de gestão de chaves, acessível a partir de vários dispositivos e com acesso restrito a usuários cadastrados.

#  3. Visão Geral do Produto
Este documento descreve os requisitos do sistema WEB para o controle de chaves, que gerenciará o armazenamento e as informações relacionadas ao controle de chaves do **Instituto Federal de Educação, Ciência e Tecnologia do Piauí (Campus Angical)**.

# 4. Situação Atual
O controle de chaves é feito manualmente, por meio de registros  que informam quem retirou as chaves, juntamente com os dados e os cronogramas de retirada e devolução. Esse processo apresenta diversas limitações e problemas:
* Maior possibilidade de perdas ou erros na devolução das chaves.
* Dificuldade de identificar com precisão quem retirou e devolveu as chaves.
* O processo manual é ineficiente, consome tempo e compromete a agilidade.
* Registros em papéis podem ser danificados com o tempo, afetando a confiabilidade das informações.

# 5. Situação proposta
O Sistema WEB Controle de Chaves tem como objetivo modernizar e automatizar o gerenciamento de chaves, substituindo o processo manual e oferecendo as seguintes funcionalidades:
* Digitalização dos registros de retirada e devolução das chaves.
* Identificação precisa de quem retirou é devolveu as chaves.
* Eficiência operacional aumento da agilidade e eficiência no gerenciamento das chaves.
*  Apenas usuários cadastrados poderão acessar o sistema.
* Facilita o uso por administradores é usuários comuns.
* Acesso a partir de diversos dispositivos.

# 6.  Premissas
* Servidor Centralizado:

*  O sistema será executado em um servidor centralizado.
*  O servidor será responsável por gerenciar e controlar o acesso ao banco de dados.
*  Todos os usuários deverão estar logados no sistema para ter acesso aos dados.

# 7. Restrições
* Acesso Restrito:

*  Apenas usuários cadastrados poderão acessar o sistema.
*  Usuários não cadastrados serão bloqueados e não terão acesso ao banco de dados.

# 8. Requisitos Funcionais
* RF 1: Gestão de Usuário 
Descrição: Somente o moderador poderá cadastrar os usuários no sistema.
Entrada: Nome do usuário, email e senha.
Processo: O cadastro  no banco de dados.
Saída: Mensagem de confirmação ou erro: Erro ao realizar o cadastro. Verifique os dados inseridos e tente novamente.

#Tela De Gestão De Usuário

# Tela De Gestão De Usuário

## Dados do Usuário

| Campo      | Detalhe                                      |                                
|------------|----------------------------------------------|
| **Nome**   | Cruz Sthefanny                                |
| **CPF**    | 021.321.435-03                                |
| **E-mail** | caang.2023119minf0023@aluno.ifpi.edu.br      |
| **Senha**  | Sempre321                                     |
| **Telefone** | (86)9921-4334                               |

## Ações Disponíveis

| Ação                                          | Descrição                                                       |
|-----------------------------------------------|---------------------------------------------------------------|
| **Novo**                                      | Limpar a tela para inserir um novo usuário                    |
| **Cadastrar**                                 | Cadastrar um usuário                                           |
| **Pesquisar**                                 | Localizar os dados de um usuário já cadastrado                 |
| **Excluir**                                   | Excluir usuário                                               |

## Especificações dos Campos

Campos|Exemplo de preenchimento|Descrição|Editável/Não editável
-------|------------------|----------------|--------------------|
|Nome|   Ana             |  Texto com 100 caracteres    | Não editável      |
|Cpf |123.333.456-01     |  Número inteiro  | Não editável      |
|E-mail|ana@gmail.com    |  texto alfanumérico | Não editável      |
|Senha|an12310           |texto alfanumérico   | Editável          |
|Telefone|(xx)xxx-xxx    | Sequência  numérica | Editável          |

|Fluxo Principal: Gestão de Usuário|
|-----------------------------------|
|O usuário acessa a Tela de Gestão de Usuários.|
|O usuário aciona o comando Novo para limpar a tela.|
|O usuário preenche os campos Ex: Nome, Cpf, E-mail, Senha,Telefone.|
|O usuário aciona o comando Cadastrar para confirmar.|
|O sistema salva as informações.|

* RF 2: Modificação de Cadastro de Usuário 
Descrição: O usuário entra com o campo onde ele deseja modificar e o modifica.
Entrada: Campo desejado e o novo dados.
Processo: Atualização do banco de dados.
Saída: Mensagem de confirmação do cadastro caso tenha sido efetuada com sucesso, senão, mensagem de erro: Erro ao atualizar os dados. Verifique se todos os campos foram preenchidos corretamente e tente novamente.

|Fluxo Principal: Gestão de Usuário   |
|-------------------------------------|
|1. Acessar a tela de cadastro: O usuário acessa a interface onde pode preencher os dados|
|2. Preencher Dados: O campo de Nome(exemplo: Ana)Outros campos como o e-mail e a senha. |
|3.Salvar os dados:O usuário clica no botão cadastrar para confirmar.                    |
|4.Confirmação de cadastro:A mensagem do sucesso exibida ao concluir o cadastro.         |

* RF 3: Exclusão do Cadastro de Usuário 
Descrição: O Moderador do site poderá excluir o cadastro dos usuários.
Processo: O sistema verifica se o usuário é cadastrado e se o usuário é excluído.
Saída: Mensagem de confirmação do cadastro caso tenha sido efetuada com sucesso, senão, mensagem de erro: Não foi possível excluir o cadastro. O usuário pode não existir ou já ter sido removido.

|Fluxos Alternativos:                 |
|---------------------------------------------------------------------------------------------|
|1. Alterar cadastro: O usuário seleciona um registro existente, para alterar os dados  necessários e salvar as alterações|
|2.Pesquisar usuários: O usuário pode buscar registros existentes com base em informações específicas(Ex: E-mail).|
|3.Deletar Cadastro:O usuário seleciona o registro e clicar no botão de delete para remover os dados.|

# 9. Requisitos Não Funcionais
* RNF 1: Software 
 O banco de dados utilizado será o MySQL, um sistema de gerenciamento de banco de dados relacional amplamente utilizado, robusto e confiável, capaz de armazenar informações sobre usuários, chaves e empréstimos de forma eficiente.
* RNF. 2: Linguagem de Programação
A interface será estruturada com HTML, CSS e JavaScript, enquanto o sistema será desenvolvido em Python, utilizando o Django para integração com o MySQL, proporcionando uma interação eficiente com o banco de dados.
* RNF 3: Hardware 
Servidor: O servidor hospeda o banco de dados MySQL e processará as requisições do sistema. Ele pode estar localizado no Instituto Federal ou em nuvem.
Máquinas Clientes: Os dispositivos dos usuários, como desktops, laptops e dispositivos móveis, serão usados para acessar a aplicação web e realizar as operações.

# 10. Casos De Uso

![fran2 drawio](https://github.com/FranP2/Projeto-keys/assets/155793272/c13b78c2-505b-454b-8318-e5678123eebc)



### Atores de casos de uso

Ator|Descrição|
|-------|----------|
|Usuário|É o perfil comum de acesso ao sistema; alunos e terceirizados.|
|Servidor|Docentes e Técnicos Administrativos.|
|Vigilantes|Perfil responsável por gerenciar posse das chaves.|
### Descrições de Casos de Uso
|Caso de uso|Descrição|
|-----------|---------------|
|Solicitar Autorização|Solicitar a Autorização da posse de uma chave.|
|Consultar a posse da chave|Consultar com quem está a chave.|
|Cadastrar posse da chave|Para registrar com quem está a chave.|
|Retirar posse da chave|Registrar a entrega da chave.|
|Manter a chave|Cadastrar e alterar os dados das chaves.|
|Autorizar posse da chave|Autorizar a liberação da chave.|
|Código da chave|Este caso de uso descreve a situação em que um departamento possui um código de chave único para o controle de todas as suas chaves, mas cada sala dentro do departamento tem uma chave diferente.|

# 11. Diagrama de Classes



![Diagrama sem nome drawio(3)](https://github.com/user-attachments/assets/7c0d3718-ee52-457a-8782-0d3d7f684dd1)

# 12. Requisitos de Segurança

* Autenticação de usuário para garantir que apenas usuários autorizados acessem o sistema.
* Criptografia de dados sensíveis para proteger informações pessoais e operacionais.
* Logs de atividades para monitoramento e auditoria.

# 13. Plano de Testes
* Teste de Unidade: Validar cada unidade de código individualmente.
* Teste de Integração: Verificar a interação entre diferentes módulos do sistema.
* Teste de Sistema: Avaliar o sistema como um todo para garantir que todos os requisitos sejam atendidos.
* Teste de Aceitação: Confirmar que o sistema atende às necessidades e expectativas do cliente.

# 14. Cronograma do Projeto

Fase | Data de Início | Data de Término
|-----|------------------|---------------|
|Levantamento de Requisitos | 13/12/2024 | 15/03/2025|
|Desenvolvimento | 01/10/2024 | 01/10/2024|
|Testes | 00/00/2025 | 00/00/2025|
|Implementação | 01/04/2025 | 10/06/2025|



