# Cenário de negócio / Concepção:
## 1- O problema ou oportunidade percebida
### Devido a grande disponibilidade de diferentes jogos no mercado, os consumidores podem nao possuir amigos que jogam os memos jogos que ele então sera possivel achar grupos de pessoas que estao dispostas a fazer um time com desconhecidos para jogar algum jogo especifico juntos.
## 2- A razão ou justificativa para esta demanda
### Existem muitos tipos de jogos onde é necessário a cooperação entre os jogadores, como, por exemplo, jogos do gênero competitivo, como Counter-Strike: Source (CSS), Valorant, League of Legends (LoL) entre outros. Nestes jogos, a comunicação e o trabalho em equipe são essenciais para um bom desempenho. Com este aplicativo, os jogadores que não têm conhecidos que jogam um jogo específico podem encontrar novos companheiros de equipe para melhorar sua experiência de jogo.
## 3- A descrição sucinta do produto de software que será produzido
### Uma plataforma movel que serve como uma rede social mas com o intuito de criar grupos para se jogar jogos de video game juntos. No app tera varias abas de diferantes jogos onde os usuarios poderam fazer pedidos pra formação de grupos, o app identifica os jogo que esta em execusao no momento e linka o jogador como outros usuaios do app que tbem estao jogando no momento o mesmo jogo
## 4- Identifique os clientes, usuários e demais envolvidos/impactados com o produto
### Usuarios, desenvolvedores. administradores do sistema  e equipe de suporte
## 5- Identifique os principais critérios de qualidade para o produto.
### Experiencia do usuario, segurança de informações.
# Modelo de caso de uso:
## 1- Identificar casos de uso de negócio por ator (cumprir metas do usuário)
### Usuario: Criar conta, Fazer login, Navegar pela lista de jogos, Solicitar formação de grupo, Entrar em grupo, Verificar status do jogo, Receber notificações de novos membros no grupo.
### Administrador: Gerenciar usuários, Gerenciar jogos disponíveis, Monitorar atividades dos grupos.
## 3- Descrever 1 caso de uso crítico/mais importante do sistema de forma completa
### 1.Caso de uso: Solicitar formação de grupo
### a) Ator Principal:
### Usuario
### b) Stakeholders e Interesses:
### Usuário: Deseja formar um grupo para jogar um determinado jogo com outros jogadores.
### Administrador: Deseja monitorar as atividades de formação de grupos para garantir que elas ocorram de maneira organizada e segura.
### c) Pré-condições:
### O usuário deve estar autenticado no sistema
### d) Pós-condições:
### Um novo grupo é criado e o usuário é adicionado ao grupo
### e) Fluxo Principal:
### 1. O usuário navega até a lista de jogos.
### 2. O usuário seleciona um jogo para formar um grupo.
### 3. O usuário clica na opção para solicitar a formação de um grupo.
### 4. O sistema verifica o status do jogo atual.
### 5. O sistema cria um novo grupo e adiciona o usuário ao grupo.
### 6. O sistema notifica o usuário que o grupo foi criado com sucesso.
### f) Fluxo Alternativo:
### 1. Jogo não encontrado: Se o jogo selecionado pelo usuário não está disponível, o sistema informa o usuário e sugere outros jogos.
### 2. Falha na criação do grupo: Se houver um problema na criação do grupo, o sistema informa o usuário e pede para tentar novamente mais tarde.
### g) Diagrama de caso de uso:
![image](https://github.com/louisbernardet/Desenvolvimento-de-sistemas-2/assets/61275467/2ce7159a-dddf-48b7-ad71-a173a087f14d)

