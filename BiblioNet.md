Projeto para a disciplina de Desenvolvimento de Sistemas II do 3º semestre de Sistemas de Informação - Universidade Presbiteriana Mackenzie.

**Integrantes:**
* Geovanna da Silva Lima - 10420059
* Pedro Henrique Mansano Fernandes - 10388037
* Priscila Raquel Herculano Correia - 10420400
* Matheus Ricardo de Oliveira Silva - 10418754
* Guilherme Soares Santos - 10428380

## Sumário
1. [Problema ou oportunidade percebida](#1-problema-ou-oportunidade-percebida)
2. [Razão ou justificativa para esta demanda](#2-razão-ou-justificativa-para-esta-demanda)
3. [Descrição sucinta do produto de software](#3-descrição-sucinta-do-produto-de-software)
4. [Clientes, usuários e demais envolvidos](#4-clientes-usuários-e-demais-envolvidos)
5. [Principais critérios de qualidade](#5-principais-critérios-de-qualidade)
6. [Modelo de caso de uso](#6-modelo-de-caso-de-uso)

## 1. Problema ou oportunidade percebida
Atualmente, bibliotecas e centros de leitura enfrentam desafios na gestão de empréstimos de livros, como a falta de controle sobre prazos de devolução, dificuldade em rastrear a disponibilidade de livros e ineficiência na comunicação com usuários. Há uma oportunidade de modernizar e automatizar esses processos, tornando-os mais ágeis e confiáveis por meio de um sistema de gerenciamento centralizado.

## 2. Razão ou justificativa para esta demanda
A partir dessa problemática, a criação de um sistema automatizado de gerenciamento de empréstimos é crucial para melhorar a eficiência administrativa e proporcionar uma experiência mais satisfatória aos usuários. O sistema permitirá controle sobre prazos, reservas de livros, histórico de empréstimos e facilitará a comunicação entre biblioteca e leitores, contribuindo para a organização e acessibilidade das informações.

## 3. Descrição sucinta do produto de software
O sistema de gerenciamento de empréstimos de livros será uma solução digital que permitirá o cadastro de usuários e livros, a gestão dos empréstimos e devoluções, a emissão de lembretes automáticos sobre prazos e a disponibilização de relatórios sobre sua circulação. O produto contará com funcionalidades como reserva de livros, renovação do empréstimo, consulta de disponibilidade e notificações automáticas.

## 4. Clientes, usuários e demais envolvidos
A partir da ideia elaborada temos como cliente, usuário e demais envolvidos:

* **Clientes**: Bibliotecas públicas, bibliotecas universitárias, bibliotecas escolares.
* **Usuários**: Bibliotecários, administradores do sistema e leitores.
* **Demais envolvidos**: Administradores institucionais, desenvolvedores do sistema, equipe de suporte técnico, autores e editores.

## 5. Principais critérios de qualidade
Alguns critérios observados são:

1. Usabilidade: A interface do sistema deve ser intuitiva, fácil de navegar e acessível para usuários com diferentes níveis de familiaridade tecnológica.
2. Eficiência: O sistema deve ser rápido na execução de suas funcionalidades, com tempos de resposta adequados para consultas e atualizações.
3. Segurança: Deve garantir a proteção dos dados dos usuários e do acervo, com mecanismos de controle de acesso e criptografia de informações sensíveis.
4. Confiabilidade: O sistema deve funcionar sem interrupções, com baixo índice de falhas e disponibilidade 24/7.
5. Escalabilidade: O sistema deve ser capaz de crescer para atender a um número crescente de usuários e acervos sem perda de desempenho.
6. Manutenção: O código do sistema deve ser modular e de fácil manutenção, permitindo atualizações e correções com mínima interferência no funcionamento.

## 6. Modelo de caso de uso

### 6.1. Casos de uso de negócio por ator

#### **Leitor:**
1. **Realizar cadastro:** O Leitor pode criar uma conta no sistema fornecendo suas informações pessoais.
2. **Realizar login:** O Leitor pode acessar sua conta no sistema usando suas credenciais.
3. **Atualizar cadastro:** O Leitor pode modificar suas informações pessoais cadastradas no sistema.
4. **Visualizar catálogo:** O Leitor pode ver a lista completa de livros disponíveis na biblioteca.
5. **Pesquisar livros:** O Leitor pode procurar por livros específicos no sistema.
6. **Visualizar detalhes do livro (<<extend>>):** O Leitor pode acessar informações detalhadas de um livro após visualizá-lo no catálogo ou após pesquisar.
7. **Reservar livros (<<extend>>):** O Leitor pode reservar livros após encontrá-los no catálogo ou após realizar uma pesquisa.
8. **Renovar livro (<<extend>>):** O Leitor pode renovar o prazo de um livro emprestado que foi reservado anteriormente.

#### **Administrador:**
1. **Gerenciar reservas:** O Administrador pode revisar, aprovar ou cancelar reservas feitas pelos leitores.
2. **Manter livros:** O Administrador pode adicionar, remover ou atualizar informações sobre os livros no catálogo.
3. **Gerenciar empréstimos:** O Administrador pode acompanhar o status dos empréstimos, incluindo registro, devolução e aplicação de multas, se aplicável.

### 6.2. Descrição dos casos de uso

#### **Leitor:**
1. **Realizar cadastro:**
   - **Descrição:** Permite que o Leitor crie uma conta no sistema fornecendo informações como nome, e-mail, e senha. Após o cadastro, o usuário pode acessar outras funcionalidades do sistema.

2. **Realizar login:**
   - **Descrição:** Permite que o Leitor acesse o sistema inserindo seu nome de usuário e senha. Após o login, o Leitor pode realizar operações como visualizar o catálogo, reservar livros, etc.

3. **Atualizar cadastro:**
   - **Descrição:** Permite que o Leitor altere suas informações pessoais cadastradas no sistema, como nome, e-mail, e senha.

4. **Visualizar catálogo:**
   - **Descrição:** Permite que o Leitor veja a lista completa de livros disponíveis na biblioteca, podendo navegar entre os diferentes títulos disponíveis.

5. **Pesquisar livros:**
   - **Descrição:** Permite que o Leitor busque por livros específicos no sistema, utilizando critérios de busca como título, autor, ou categoria.

6. **Visualizar detalhes do livro (<<extend>>):**
   - **Descrição:** Permite que o Leitor veja informações detalhadas de um livro, como autor, sinopse, e disponibilidade, após ter visualizado o catálogo. Este caso de uso é uma extensão de "Visualizar catálogo".

7. **Reservar livros:**
   - **Descrição:** Permite que o Leitor reserve um livro disponível ou atualmente emprestado. A reserva pode ser feita após visualizar o catálogo ou realizar uma pesquisa.

8. **Renovar livro (<<extend>>):**
   - **Descrição:** Permite que o Leitor estenda o prazo de devolução de um livro que ele já possui. Esta funcionalidade só pode ser utilizada para livros que foram reservados anteriormente. Este caso de uso é uma extensão de "Reservar livros".

#### **Administrador:**
1. **Gerenciar reservas:**
   - **Descrição:** Permite que o Administrador revise, aprove ou cancele reservas feitas pelos Leitores. O Administrador pode verificar a disponibilidade do livro e decidir sobre a aprovação da reserva.

2. **Manter livros:**
   - **Descrição:** Permite que o Administrador adicione, remova ou atualize informações sobre os livros no catálogo da biblioteca. Isso inclui ajustar quantidades de exemplares, corrigir informações ou retirar títulos obsoletos.

3. **Gerenciar empréstimos:**
   - **Descrição:** Permite que o Administrador acompanhe o status dos empréstimos realizados pelos Leitores. O Administrador pode registrar novos empréstimos, processar devoluções e aplicar multas ou outras penalidades em caso de atraso.

### 6.3. Especificação do principal caso de uso 
A Especificação do Caso de Uso descreve as interações entre os atores e o sistema, mostrando as funcionalidades específicas que o sistema deve fornecer para atender às necessidades dos usuários. No projeto BiblioNet o principal caso de uso seria a reserva de livro. Dessa forma temos as seguintes especificações:

![image](https://github.com/user-attachments/assets/53d729e1-a2ab-4909-a064-7a337ae34019)

![image](https://github.com/user-attachments/assets/9e05f0f2-5c2a-4fcd-8f94-0050e7a662d6)

![image](https://github.com/user-attachments/assets/9c6ce4be-800f-406a-8cb0-bbd4dfd4ddd4)

![image](https://github.com/user-attachments/assets/a3c7092a-178e-432d-90d8-7ed755aec5c1)

### 6.4. Diagrama de Caso de Uso
Segundo Guedes (2018), um DCU apresenta uma linguagem de fácil compreensão, fazendo com que todos entendam o funcionamento de um sistema. Além disso, um DCU é utilizado na análise de requisitos e funcionalidades de um sistema, sendo um modelo de orientação em seu desenvolvimento. Posto isto, o seguinte DCU foi construído para auxiliar nesses aspectos.

![Diagrama em branco](https://github.com/user-attachments/assets/7487405b-0821-4ced-94fa-73b32ed450a6)



