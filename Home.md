# CBMDF RPA

## Web Admin Interface

* Administrar funções do Daemon
* Autenticação integrada LDAP / OAuth
* Configuração de perfis e usuários

## Deamon

* Monitorar o diretório de scripts yaml
* Interpreta e executa os scripts yaml
* Criar robôs especificando as tarefas e suas respectivas etapas utilizando os plugins disponíveis, armazenando em arquivo yaml similiar ao GitHub actions.
* Iniciar, pausar e parar a execução de robôs
* Armazenar e recupera segredos (senhas, certificados...) em banco criptografado
* Visualizar logs e telas de execução
* Monitorar o tempo de execução e recursos consumidos pelos robôs (individualmente e no total)
* Importar certificado .p12

## Plugins

### Plugin (Abstract)
* Informar as ações disponíveis, seus parâmetros e retornos.
* Informa dependências, autor e versão

### Browser
* abrir URL
* clicar
* preencher

### Microsoft Exchange Server 2016 (Light mode)
* Pesquisar mensagem com filtros por remetente, título, data, com anexo etc.
* Baixar anexos

### Agenci@Net
* Consultar NF-e para um destinatário e **período**
* Baixar conjunto de NF-e XML geradas

### NF-e
* Exportar como CSV

### Comando de Terminal
* Executar com segurança comandos de terminal

### Unzip
* Descompactar arquivos .zip, .tar, .gz etc.

### SMTP
* Enviar e-mail

### Banco de Dados
* Dar carga em tabela a partir de arquivo CSV