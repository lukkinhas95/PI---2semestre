# Sistema de Gestão de Tarefas Acadêmicas 📚

Um aplicativo desktop moderno desenvolvido para auxiliar na organização de projetos acadêmicos, prazos de disciplinas e entregas de trabalhos. O sistema conta com uma interface gráfica elegante (Dark Mode), armazenamento em banco de dados e envio automático de alertas por e-mail para garantir que nenhum prazo seja perdido.

## 🚀 Funcionalidades

- **Dashboard Interativo:** Visão geral rápida com indicadores de tarefas (Totais, Concluídas, Pendentes e Atrasadas), além de um painel focado nas entregas dos próximos 7 dias.
- **Gestão de Tarefas (CRUD):** Cadastro, listagem, marcação de conclusão e exclusão de atividades.
- **Filtros e Relatórios:** Visualização de tarefas segmentadas por status e abas analíticas (Atrasadas, Por Prioridade e Estatísticas gerais).
- **Alertas Automatizados por E-mail:** - E-mail de confirmação de registro ao cadastrar uma nova tarefa.
  - Lembrete automático em segundo plano quando faltam exatamente **3 dias** para o prazo.
  - Aviso automático quando uma atividade passa da data e consta como **atrasada**.

## 🛠️ Tecnologias Utilizadas

- **[Python](https://www.python.org/):** Linguagem principal e lógica de negócio.
- **[CustomTkinter](https://customtkinter.tomschimansky.com/):** Criação da interface gráfica UI/UX moderna.
- **MySQL:** Banco de dados relacional para persistência dos cadastros e controle das notificações enviadas.
- **smtplib / email.mime:** Bibliotecas nativas do Python utilizadas para o disparo via SMTP do Gmail.

## ⚙️ Instalação e Execução

### 1. Pré-requisitos
Certifique-se de ter o Python 3.x e um servidor MySQL rodando na sua máquina. Você precisará instalar as dependências do projeto via terminal:

```bash
pip install customtkinter mysql-connector-python

1. Configuração do Banco de Dados

No arquivo Python principal, localize o dicionário DB_CONFIG e insira as credenciais de acesso do seu servidor MySQL (host, usuário e senha). O script possui uma função que criará o banco de dados sistema_tarefas e a tabela necessária automaticamente na primeira execução.

2. Configuração de E-mail (Notificações)

Para que os alertas funcionem, localize a sessão de configurações de e-mail no código e insira seu e-mail remetente e a Senha de App (recomendado para o Gmail):
Python

EMAIL_REMETENTE = "seu_email@gmail.com"
SENHA_REMETENTE = "sua_senha_de_app_aqui"

3. Executando a Aplicação
Bash

python nome_do_seu_arquivo.py

🔒 Segurança (Aviso Importante)

Este repositório foi submetido sem senhas reais no código fonte. Nunca faça commits contendo sua senha pessoal de e-mail ou credenciais raiz do seu banco de dados. Preencha esses dados apenas localmente na sua máquina.
