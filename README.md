StrideLog - Fitness Tracker
Desfrute de uma jornada saudável com nosso app de monitoramento fitness! Registre suas atividades, acompanhe seu progresso e mantenha-se motivado com um design intuitivo e seguro.

Este projeto é um aplicativo móvel desenvolvido em Flutter que permite aos usuários monitorar suas atividades físicas. Ele utiliza um banco de dados local SQflite para persistência de dados e o provider para gerenciamento de estado.

🏃 Funcionalidades Principais
Autenticação de Usuário: Sistema completo de cadastro e login. As senhas são armazenadas de forma segura usando hashing (SHA-256).

Dashboard: Tela inicial com um resumo das estatísticas do usuário (atividades totais, tempo, distância) e uma lista de atividades recentes.

Registro de Atividades: Permite ao usuário adicionar novas atividades, especificando tipo (Corrida, Ciclismo, Academia, etc.), duração, distância, calorias e notas.

Tipos Personalizados: O usuário pode criar seus próprios tipos de atividade (ex: "Pilates", "Boxe").

Histórico e Filtro: Uma tela dedicada para visualizar, filtrar por tipo e excluir atividades passadas.

Perfil do Usuário: Tela para visualizar estatísticas gerais e fazer logout.

Persistência Local: Todos os dados de usuários e atividades são salvos localmente num banco de dados SQLite. A sessão do usuário é mantida usando shared_preferences.

🛠️ Tecnologias Utilizadas
Flutter (SDK >= 3.29.0)

Dart (SDK >= 3.8.0)

Provider: Para gerenciamento de estado.

SQflite: Banco de dados SQL local.

Shared Preferences: Para persistência da sessão de login.

Crypto: Para hashing de senhas (SHA-256).

Google Fonts: Para estilização da fonte.

🚀 Guia de Instalação e Configuração
Siga os passos abaixo para executar o projeto localmente.

1. Pré-requisitos
Você precisa ter o Flutter SDK instalado na sua máquina. (Consulte a documentação oficial do Flutter).

Um editor de código (como VS Code ou Android Studio).

Um emulador Android (via Android Studio) ou um dispositivo físico.

2. Clonar o Repositório

git clone <URL_DO_SEU_REPOSITÓRIO>
cd <NOME_DA_PASTA_DO_PROJETO>
3. Instalar Dependências
Este projeto usa pacotes Flutter que precisam ser baixados. Na raiz da pasta do projeto (onde está o pubspec.yaml), execute:


flutter pub get
Isso irá instalar o provider, sqflite, google_fonts e todas as outras dependências necessárias.

4. Configuração
Nenhuma configuração adicional é necessária.

O projeto está configurado para funcionar localmente sem a necessidade de chaves de API ou configuração de backend. O banco de dados sqflite (stridelog.db) será criado automaticamente no diretório de dados do aplicativo na primeira vez que você executá-lo.

5. Executando o Aplicativo
Certifique-se de que seu emulador esteja em execução ou que seu dispositivo físico esteja conectado e com o modo de desenvolvedor ativado.

Execute o comando para iniciar o aplicativo:

flutter run
O aplicativo será iniciado na tela de Splash, e então redirecionará para a tela de autenticação.

Crie uma nova conta para começar a usar.
