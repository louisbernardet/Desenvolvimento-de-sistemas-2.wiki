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
### Usuario: Cadastra / seleciona opação achar equipe
### Plataforma de jogo: envia solicitação para o SquadFinder com o perfil do usuario
### SquadFinder:analisa os jogadores disponieis e sugere um lista de jogadores compativeis  
## 3- Descrever 1 caso de uso crítico/mais importante do sistema de forma completa
### Caso de uso: Formação de Equies de Jogo
### Atores: 
### Usuario, Plataforma de jogo, SquadFinder
### Pré-condições:
### O usuario deve ter uma conta na plataforma de jogo
### A plataforma de jogo deve estar integrada com o SquadFinder
### Fluxo Principal:
### 1. O Usuário inicia sessão na Plataforma de Jogo.
### 2. O Usuário seleciona a opção para encontrar uma equipe.
### 3. A Plataforma de Jogo envia uma solicitação para a Plataforma Externa com o perfil do usuário.
### 4. A Plataforma Externa analisa os jogadores disponíveis e sugere uma lista de jogadores compatíveis.
### 5. O Usuário recebe as sugestões e convida jogadores para formar uma equipe.
### 6. Os jogadores aceitam os convites e formam a equipe com o Usuário.
### 7. A equipe entra no jogo juntos.
