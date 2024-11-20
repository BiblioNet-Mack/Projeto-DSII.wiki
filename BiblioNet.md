Projeto para a disciplina de Desenvolvimento de Sistemas II do 3º semestre de Sistemas de Informação - Universidade Presbiteriana Mackenzie.

**Integrantes:**
* Geovanna da Silva Lima - 10420059
* Guilherme Soares Santos - 10428380
* Matheus Ricardo de Oliveira Silva - 10418754
* Pedro Henrique Mansano Fernandes - 10388037
* Priscila Raquel Herculano Correia - 10420400

## Sumário
1. [Problema ou oportunidade percebida](#1-problema-ou-oportunidade-percebida)
2. [Razão ou justificativa para esta demanda](#2-razão-ou-justificativa-para-esta-demanda)
3. [Descrição sucinta do produto de software](#3-descrição-sucinta-do-produto-de-software)
4. [Clientes, usuários e demais envolvidos](#4-clientes-usuários-e-demais-envolvidos)
5. [Principais critérios de qualidade](#5-principais-critérios-de-qualidade)
6. [Modelo de caso de uso](#6-modelo-de-caso-de-uso)
7. [Modelo de domínio](#7-modelo-de-domínio)
8. [Prototipação](#8-prototipação)
9. [Análise de Requisitos](#9-análise-de-requisitos)
10. [Modelos de interação com aplicação de padrões GRASP](#10-modelos-de-interação-com-aplicação-de-padrões-GRASP)
11. [Modularização - Diagrama de componentes](#11-modularização---diagrama-de-componentes)
12. [Arquitetura do sistema](#12-arquitetura-do-sistema)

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
Com isso temos o seguinte modelo de caso de uso do projeto BiblioNet. 

### 6.1. Casos de uso de negócio por ator

#### **Leitor:**
1. **Realizar cadastro:** O Leitor acessa a página de cadastro, preenche seus dados pessoais (nome, e-mail, senha) e confirma a criação de sua conta. O sistema valida os dados e registra o novo usuário.
2. **Realizar login:** O Leitor insere suas credenciais (e-mail e senha) na página de login. O sistema verifica a autenticidade das informações e, se corretas, permite o acesso ao ambiente de usuário.
3. **Atualizar cadastro:** O Leitor acessa sua conta, seleciona a opção de atualização de perfil, modifica suas informações pessoais (ex.: nome, e-mail) e salva as alterações. O sistema valida e atualiza os dados.
4. **Visualizar catálogo:** O Leitor navega pelo catálogo de livros, podendo visualizar a lista completa de títulos disponíveis na biblioteca. O sistema exibe informações básicas de cada livro, como título e autor.
5. **Pesquisar livros:** O Leitor utiliza a função de busca, inserindo critérios como título, autor ou categoria. O sistema filtra o catálogo e retorna uma lista de livros que correspondem aos critérios fornecidos.
6. **Visualizar detalhes do livro (<<extend>>):** O Leitor seleciona um livro do catálogo ou dos resultados de pesquisa e acessa uma página com informações detalhadas, como sinopse, autor, ano de publicação e disponibilidade atual.
7. **Reservar livros:** O Leitor escolhe um livro disponível no catálogo, solicita a reserva e confirma a operação. O sistema registra a reserva, atualiza a disponibilidade do livro e envia uma confirmação ao usuário.
8. **Realizar empréstimo (<<extend>>):** O Leitor retira o livro fisicamente na biblioteca. O sistema registra automaticamente a operação de empréstimo no momento da retirada e define a data de devolução para 15 dias após a data da retirada. O sistema atualiza a disponibilidade do livro e notifica o usuário sobre a data de devolução.
9. **Renovar livro (<<extend>>):** O Leitor acessa sua lista de empréstimos, seleciona o livro que deseja renovar e solicita a extensão do prazo. O sistema verifica a elegibilidade e, se permitido, renova o prazo de devolução.

#### **Bibliotecário:**
1. **Gerenciar reservas:** O Bibliotecário acessa a lista de reservas pendentes, revisa as solicitações, verifica a disponibilidade dos livros e aprova ou cancela as reservas conforme necessário. O sistema atualiza o status das reservas.
2. **Manter livros:** O Bibliotecário acessa o módulo de gerenciamento de catálogo, onde pode adicionar novos títulos, atualizar informações (ex.: número de exemplares) ou remover livros obsoletos. O sistema reflete as mudanças no catálogo.
3. **Gerenciar empréstimos:** O Bibliotecário monitora os empréstimos ativos, registra novos empréstimos, processa devoluções e aplica multas em caso de atraso. O sistema atualiza o histórico do usuário e o status dos livros.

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

8. **Realizar empréstimo (<<extend>>):**
   - **Descrição:** Permite que o Leitor retire fisicamente um livro reservado na biblioteca. Ao realizar a retirada, o sistema registra automaticamente a operação de empréstimo e define a data de devolução para 15 dias após a data da retirada. O sistema atualiza a disponibilidade do livro e notifica o usuário sobre a data de devolução.

9. **Renovar livro (<<extend>>):**
   - **Descrição:** Permite que o Leitor estenda o prazo de devolução de um livro que ele já possui. Esta funcionalidade só pode ser utilizada para livros que foram reservados anteriormente. Este caso de uso é uma extensão de "Reservar livros".

#### **Bibliotecário:**
1. **Gerenciar reservas:**
   - **Descrição:** Permite que o Bibliotecário revise, aprove ou cancele reservas feitas pelos Leitores. O Bibliotecário pode verificar a disponibilidade do livro e decidir sobre a aprovação da reserva.

2. **Manter livros:**
   - **Descrição:** Permite que o Bibliotecário adicione, remova ou atualize informações sobre os livros no catálogo da biblioteca. Isso inclui ajustar quantidades de exemplares, corrigir informações ou retirar títulos obsoletos.

3. **Gerenciar empréstimos:**
   - **Descrição:** Permite que o Bibliotecário acompanhe o status dos empréstimos realizados pelos Leitores. O Bibliotecário pode registrar novos empréstimos, processar devoluções e aplicar multas ou outras penalidades em caso de atraso.

### 6.3. Especificação do principal caso de uso 
A Especificação do Caso de Uso descreve as interações entre os atores e o sistema, mostrando as funcionalidades específicas que o sistema deve fornecer para atender às necessidades dos usuários. No projeto BiblioNet o principal caso de uso seria a reserva de livro. Dessa forma temos as seguintes especificações:

![image](https://github.com/user-attachments/assets/628b57a1-c25b-4cd2-8e40-c215bbc9c6d1)

![image](https://github.com/user-attachments/assets/db45b386-569e-4479-8851-965da1f727b8)

![image](https://github.com/user-attachments/assets/db4cdce2-0a2e-4ff4-9467-029f567b3c93)

![image](https://github.com/user-attachments/assets/c76347fb-4748-4601-9d48-fb4a84cdb086)

### 6.4. Diagrama de Caso de Uso
Segundo Guedes (2018), um DCU apresenta uma linguagem de fácil compreensão, fazendo com que todos entendam o funcionamento de um sistema. Além disso, um DCU é utilizado na análise de requisitos e funcionalidades de um sistema, sendo um modelo de orientação em seu desenvolvimento. Posto isto, o seguinte DCU foi construído para auxiliar nesses aspectos.

![image](https://github.com/user-attachments/assets/ef72c5cc-509e-4c48-8e45-0b12b3dc415b)

## 7. Modelo de domínio
A modelagem do sistema de gerenciamento de empréstimos de livros foi realizada com base em dois pilares principais: os casos de uso elaborados durante a fase inicial do projeto e a adaptação de padrões de análise usados em sistemas de e-commerce. Essa combinação permitiu a criação de um modelo flexível, robusto e focado nas necessidades específicas das bibliotecas, mas que também tira proveito de boas práticas amplamente aplicadas no mercado digital.

![image](https://github.com/user-attachments/assets/8407791e-9d97-41f5-b084-8c19fd457e77)

Inspirando-se em padrões de e-commerce, o acervo foi tratado como um catálogo de produtos, com funcionalidades de busca e filtros. A reserva de livros se assemelha a um carrinho de compras, enquanto os empréstimos foram modelados como pedidos em um e-commerce. Adaptações importantes incluíram o bloqueio de livros durante a reserva, notificações automáticas sobre prazos e multas, e o histórico de empréstimos, similar ao histórico de pedidos em lojas virtuais.

### 7.1. Análise dos atributos
A partir do modelo construído, a seguinte Análise dos Atributos detalha as principais características de cada entidade do sistema.

![image](https://github.com/user-attachments/assets/08fe8a53-dd77-4345-ba6f-1c5d80af2680)

## 8. Prototipação
Na primeira imagem, é apresentada a tela inicial do nosso aplicativo, evidenciando algumas de suas principais funcionalidades. No topo da interface, observa-se a conta do usuário, um elemento necessário para a reserva de livros e a identificação do cliente. Após realizar o login/criar uma nova conta, o usuário é direcionado a diversas opções de navegação que facilitam a busca pelo livro desejado.

A página inicial oferece filtros avançados por gêneros literários, o que otimiza a experiência de busca. Além disso, são exibidas recomendações personalizadas baseadas nas avaliações e críticas mais populares, promovendo os títulos de maior destaque no mundo da literatura. 

Vale observar a navegação intuitiva proporcionada pela barra de menus localizada na parte inferior da tela, permitindo a transição rápida entre diferentes seções do aplicativo. Essa estrutura garante uma experiência de uso simples e eficiente, melhorando a interação com o fluxo digital e o processo de reserva de livros.

![iPhone 14 Plus - 1 (1)](https://github.com/user-attachments/assets/9299ef2c-e62b-42e0-9f1d-ebd28e53d4ff)

Já na segunda imagem, ao acessarmos a tela de "Busca" de nosso aplicativo, são observadas funcionalidades adicionais que tornam a pesquisa por livros ainda mais prática e atrativa. Na parte superior da página, destacam-se os nomes dos mais renomados autores da literatura mundial. O aplicativo se mostra bastante interativo, permitindo que, com um simples clique na foto de cada autor, o usuário seja direcionado para uma página dedicada às obras mais famosas do autor em questão.

Além do filtro por gênero literário já mencionado, a tela de busca conta com uma barra de pesquisa localizada no topo, possibilitando ao usuário verificar rapidamente a disponibilidade dos livros desejados.

Outro elemento que enriquece a experiência do usuário é a apresentação dos livros com uma breve descrição ao lado esquerdo da imagem da capa. Essa característica tem como objetivo despertar o interesse do leitor, incentivando-o a explorar mais detalhes sobre a obra em questão.

![iPhone 14 Plus - 3](https://github.com/user-attachments/assets/fb7d3899-7a91-4a73-b6f7-34f03c50406f)

Na terceira imagem, observamos o que ocorre quando o usuário seleciona um livro específico de seu interesse, como o título "1984" de George Orwell, nesse
caso. Ao clicar no livro desejado, a breve descrição apresentada na tela anterior se expande, revelando informações mais detalhadas sobre a obra em questão.

Nesta página, além de um resumo completo do livro, o usuário pode visualizar o número de capítulos, o total de curtidas e o número de leituras da obra. Esses dados fornecem uma visão mais ampla sobre a popularidade e a relevância do título. Também está presente nessa página o botão de "Reservar", que facilita o processo de reserva do livro, garantindo uma experiência prática e eficiente para o usuário.

![iPhone 14 Plus - 4](https://github.com/user-attachments/assets/bde81bca-5d9a-4229-b172-7f864cb7a26f)

A quarta imagem apresenta a tela seguinte, exibida após o usuário selecionar o botão "Reservar" mencionado anteriormente. Nesta nova página, o leitor tem a possibilidade de escolher os dias em que deseja alugar o livro, respeitando, claro, a disponibilidade da obra.

Uma vez definida a data de reserva, o usuário pode concluir o processo clicando no botão "Confirmar", garantindo assim a garantia da obra escolhida. Esse fluxo simples e direto visa proporcionar uma experiência eficiente e intuitiva, facilitando a gestão de reservas.

![iPhone 14 Plus - 5 (1)](https://github.com/user-attachments/assets/4cc79985-aea4-44c3-adcf-3b8eff5b1f2a)

Na quinta e última imagem, é exibida a página "Empréstimos" do nosso aplicativo, que apresenta os livros atualmente emprestados e em leitura pelo usuário. Nessa tela, o usuário tem a opção de renovar o empréstimo dos livros, permitindo que permaneça com a obra por um período maior, caso necessário.

Além disso, logo abaixo de cada título, é indicada a data de devolução, auxiliando o usuário a se organizar para não perder o prazo de devolução e não ser multado.

Além das páginas já mencionadas, o aplicativo também conta com a seção "Curtidos", onde são armazenados os livros que o usuário favoritou, para que possa facilmente encontrá-los e considerá-los para possíveis futuras reservas. Por fim, a página de "Configurações" oferece suporte tanto para questões relacionadas ao usuário quanto à plataforma em si, proporcionando uma área dedicada à resolução de problemas e ao auxílio ao cliente.

![iPhone 14 Plus - 6 (2)](https://github.com/user-attachments/assets/d465bf0d-c861-4c1a-917e-d5b1f341a248)

Para ter mais detalhes do protótipo é possível acessar o Figma pelos seguintes links:

[Projeto BiblioNet](https://www.figma.com/design/8E92pM1y8HPF9zd9I6rshW/BiblioNet?node-id=0-1&m=dev&t=WJtzGg63YghH2VNs-1)

[Protótipo Navegável](https://www.figma.com/proto/8E92pM1y8HPF9zd9I6rshW/BiblioNet?node-id=0-1&t=WJtzGg63YghH2VNs-1)

## 9. Análise de Requisitos
A análise de requisitos apresenta as funcionalidades, permissões e restrições internas ao sistema, com as requisições para utilização deste. Esta seção expõe as Regras de Negócio (RN), Requisitos Não Funcionais (RNF) e Requisitos Funcionais (RF).

### 9.1. Regras de Negócio
As regras de negócio são políticas adotadas pela empresa em relação ao seu sistema, são as condutas técnicas que a aplicação deve seguir conforme o negócio, sendo de extrema importância no conceito da fase de definição dos requisitos. Dessa forma, as seguintes regras foram elaboradas:

![image](https://github.com/user-attachments/assets/1d97435a-3592-4a1a-a26d-579019b8f3b5)

### 9.2. Requisitos Não Funcionais
Os requisitos não funcionais, atuam como critérios na seleção e composição de uma arquitetura de software, descrevendo como o sistema realizará suas funcionalidades. Assim, os requisitos do sistema BiblioNet foram criados:

**Segurança**
* **RNF01 - Autenticação Obrigatória:** Toda utilização requer autenticação do usuário.
* **RNF02 - Autenticação Multifator (MFA):** Para servidores da biblioteca, a autenticação deve ser realizada utilizando autenticação multifator (MFA).
* **RNF03 - Acesso com Base no Perfil do Usuário:** O sistema deve restringir o acesso a diferentes funcionalidades com base no perfil do usuário (leitor, bibliotecário).
* **RNF04 - Criptografia de Dados:** O sistema deve criptografar dados sensíveis dos usuários, como senhas e informações pessoais.
* **RNF05 - Política de Privacidade:** O sistema deve implementar uma política de privacidade clara, que informe os usuários sobre como seus dados serão coletados, armazenados e utilizados, conforme a LGPD (Lei Geral de Proteção de Dados).

**Usabilidade**
* **RNF06 - Interface Clara e Intuitiva:** A interface do usuário deve ser projetada para ser clara, simples e intuitiva, com uma estrutura de navegação que facilite o acesso rápido às funcionalidades principais, como busca de livros, reserva, renovação e visualização de informações do usuário.
* **RNF07 - Acessibilidade em Diferentes Dispositivos:** O sistema deve ser acessível e funcional em diferentes dispositivos e tamanhos de tela, incluindo desktops, tablets e smartphones.
* **RNF08 - Padrões de Design:** Seguir um padrão de design simples. Deve-se utilizar ícones e menus que sejam autoexplicativos e consistentes em toda a aplicação.
* **RNF09 - Feedback Visual e Auditivo:** Fornecer feedback visual e/ou auditivo (opcional) para ações realizadas pelo usuário, como confirmações de ações (reserva de livro, atualização de cadastro) e mensagens de erro claras.
* **RNF10 - Acessibilidade e Inclusão:** O sistema deve ser projetado para ser acessível a todos os usuários, incluindo aqueles com deficiência. Deve seguir as diretrizes de acessibilidade da Web (WCAG), oferecendo suporte a leitores de tela, teclas de atalho e navegação simplificada por teclado. 

**Confiabilidade**
* **RNF11 - Tolerância a Falhas:** O sistema BiblioNet é projetado com redundância em componentes críticos. Em caso de falha de um servidor, o sistema  redireciona automaticamente o tráfego para servidores de backup, garantindo a continuidade do serviço sem interrupções perceptíveis para o usuário.
* **RNF12 - Logs de operações:** O sistema mantém registros detalhados de todas as operações como reservas, empréstimos e alterações no catálogo. Esses logs ajudam a perceber falhas e facilitam a recuperação de informações em caso de erros no sistema, fornecendo uma auditoria confiável.
* **RNF13 - Monitoramento:** o aplicativo conta com um sistema de monitoramento contínuo, que detecta automaticamente possíveis falhas ou degradação de desempenho. Caso um problema seja detectado, alertas são gerados para que a equipe de suporte possa agir imediatamente, minimizando o impacto no usuário.
* **RNF14 - Backup:** A implementação de backups periódicos garante que os dados do sistema possam ser restaurados rapidamente em caso de falhas críticas. Esses backups são armazenados em locais seguros, e procedimentos de restauração são testados regularmente para garantir que os dados possam ser recuperados sem perda significativa de informações.
* **RNF15 - Consistência de Dados:** Mecanismos para garantir a consistência de dados em operações paralelas, como reservas simultâneas.  Procedimentos de reconciliação periódica para verificar a integridade do catálogo e registros de empréstimos.

**Desempenho**

Velocidade, facilidade e processamento isento de erros são de importância primordial no processamento da reserva e na atualização do status do livro, pois o leitor precisa saber se sua reserva foi confirmada e, outros usuários precisam saber se há ainda exemplares disponíveis. Caso contrário o leitor pode tentar reservar o mesmo livro mais de uma vez e outros usuários podem reservar um livro que não está mais disponível. Causando erros no sistema e uma má experiência.

Tempo de resposta
* **RNF16 - Tempo de Processamento de Reservas:** O sistema deve processar reservas em menos de 1 segundo, garantindo que os usuários recebam confirmações de reserva rapidamente.
* **RNF17 - Atualização de Status em Tempo Real:** O status dos livros deve ser atualizado em tempo real, com uma latência máxima de 1 segundo, para que a disponibilidade esteja sempre refletida corretamente no sistema.

Escalabilidade
* **RNF18 - Capacidade de Usuários Simultâneos:** O sistema deve ser escalável o suficiente para suportar inúmeros usuários acessando e utilizando o sistema simultaneamente, sem afetar o tempo de resposta. Por exemplo, o sistema deve ser capaz de suportar até 500 usuários simultâneos sem comprometer o desempenho.
* **RNF19 - Expansão do Catálogo:** O sistema deve ser capaz de gerenciar um aumento no número de livros cadastrados, passando de centenas para milhares de itens no catálogo, sem impactar a velocidade de busca e navegação pelos usuários. 

### 9.3. Requisitos Funcionais
Os requisitos funcionais descrevem o comportamento de uma função do sistema ou seus recursos. Segundo Sommerville (2018), "o requisito especifica o que o software deve fazer em termos de tarefas e serviços aos usuários, descrevendo em detalhes as funções do sistema, suas entradas, saídas e execuções".

![image](https://github.com/user-attachments/assets/c80fe405-1573-475f-8c38-05e9ed4488ca)

## 10. Modelos de interação com aplicação de padrões GRASP
A partir do modelo de caso de uso, foi possível desenvolver o seguinte diagrama de sequência.

![Diagrama de Sequencia](https://github.com/user-attachments/assets/05693746-4296-41d8-aa7a-b566e5ebaa80)

Na construção, aplicamos os padrões GRASP para definir adequadamente responsabilidades aos objetos, os padrões utilizados foram:
1. **Criador**: No diagrama de sequência, o ator `Leitor` solicita a reserva por `ctlReserva`, que registra uma instância de `Reserva`. Assim, `ctlReserva` assume a responsabilidade de criação da reserva. Por sua vez, a classe `Reserva` contém instâncias de `LivroReservado`, o que justifica que a criação de cada `LivroReservado` também seja de sua responsabilidade. 

2. **Especialista na Informação**: A classe `Catalogo` é responsável por gerenciar e fornecer informações sobre os livros. Assim, `ctlReserva` solicita o método `getLivro()` de `Catalogo` para obter os dados de um livro específico, e também utiliza `atualizarLivro()` para manter as informações atualizadas. Esse design aproveita o princípio do `Especialista`, uma vez que `Catalogo` possui o conhecimento necessário sobre os livros.

3. **Acoplamento Baixo**: No processo de reserva, `ctlReserva` solicita a `Catalogo` informações sobre os livros através do método `getLivro()` e atualiza o status do livro com `atualizarLivro()`. Esse design evita que `Reserva` ou `Leitor` acessem diretamente `Catalogo`, o que mantém o acoplamento baixo entre as classes. O `ctlReserva` serve como intermediário, garantindo que as classes só se comuniquem mediante interfaces controladas.

4. **Controlador**: A classe `ctlReserva` atua como um controlador, centralizando o fluxo de operações de reserva iniciadas pelos leitores. Sua função é coordenar as solicitações entre o usuário (Leitor) e outras classes do sistema, como `Catalogo` e `Reserva`, isolando a lógica de controle da interface de usuário. Por não representar um conceito do domínio do problema, mas sim apoiar o fluxo interno do sistema, `ctlReserva` também pode ser vista como uma classe de "fabricação", focada em organizar e gerenciar o comportamento do sistema.

5. **Coesão Alta**: As responsabilidades relacionadas à reserva são concentradas em `ctlReserva`, que lida com a criação de `Reserva`, verificação de irregularidades, e confirmação com `viewReserva`. Isso promove a coesão, já que `ctlReserva` concentra todas as funções relevantes para o processo de reserva em uma única classe, facilitando a manutenção e o entendimento do sistema.

## 11. Modularização - Diagrama de componentes
A partir do que já foi construído, elaboramos uma visão de alto nível do projeto, utilizando o diagrama de componentes, também descrevemos o motivo dos componentes estarem conectados.

![BiblioNet](https://github.com/user-attachments/assets/6598338e-52da-4c3d-b4b8-c3c4570cd98e)

1. **AutenticadorUsuario – Interface0 – SGBD**: O AutenticadorUsuario precisa consultar o SGBD para verificar credenciais de login e gerenciar dados de usuários. A Interface0 permite ao AutenticadorUsuario acessar o serviço do banco de dados para verificar a identidade dos usuários, armazenar novas credenciais, atualizar informações de autenticação e gerenciar sessões de usuários.

2. **SGBD – Interface1 – GerenciadorCatalogo**: O GerenciadorCatalogo utiliza o SGBD para gerenciar o acervo de livros. Ele precisa acessar o serviço banco de dados para armazenar, atualizar e recuperar informações sobre os itens no catálogo (ex., adicionar um novo livro, atualizar o número de exemplares disponíveis, remover livros do catálogo). A Interface1 serve como ponto de acesso entre o GerenciadorCatalogo e o SGBD para essas operações.
 
3. **SGBD – Interface2 – GerenciadorEmprestimo**: O GerenciadorEmprestimo utiliza o SGBD para gerenciar dados relacionados aos empréstimos de livros. A Interface2 permite que o GerenciadorEmprestimo acesse o banco de dados para registrar novos empréstimos, atualizar status de devoluções, consultar histórico de empréstimos de um usuário e manter o controle sobre os livros emprestados e disponíveis. Essa interação garante que os dados de empréstimo estejam sempre atualizados e sincronizados com o acervo.

4. **GerenciadorEmprestimo – Interface3 – GerenciadorCatalogo**: O componente GerenciadorEmprestimo depende do GerenciadorCatalogo para verificar a disponibilidade de livros no catálogo antes de disponibilizar uma reserva. A interface Interface3 representa essa interação, onde o GerenciadorEmprestimo consulta o GerenciadorCatalogo para gerenciar corretamente as reservas de livros.

5. **GerenciadorEmprestimo – Interface4 – GerenciadorReserva**: O GerenciadorReserva trabalha em conjunto com o GerenciadorEmprestimo para administrar o processo de reserva de livros antes do empréstimo. A Interface4 representa a comunicação entre esses dois componentes, onde o GerenciadorEmprestimo verifica com o GerenciadorReserva se há uma reserva ativa para um livro antes de disponibilizá-lo para empréstimo. Essa interação assegura que as reservas sejam respeitadas, evitando conflitos na disponibilidade dos livros.

## 12. Arquitetura do sistema
Para a escolha da arquitetura escolhemos a "Arquitetura em camadas", porque organiza o sistema de forma clara e modular, separando responsabilidades como interface do usuário, lógica de negócios e persistência de dados. Essa abordagem facilita a manutenção, testes e futuras expansões, além de ser amplamente conhecida e suportada por tecnologias populares. É uma solução prática e eficiente para o escopo atual do sistema.

![Diagrama em branco (2)](https://github.com/user-attachments/assets/635a9036-798d-4eab-9530-2e194d5c134c)