7. ANÁLISE DO CENÁRIO FTP
O FTP (File Transfer Protocol) é um protocolo utilizado para transferência de arquivos entre computadores por meio de uma rede.

Um dos riscos relacionados ao FTP é a utilização de credenciais fracas ou configurações inadequadas de autenticação.

7.1 Possíveis vulnerabilidades
Senhas simples ou previsíveis.
Ausência de limitação de tentativas.
Contas sem necessidade de utilização.
Falta de monitoramento de autenticação.
Utilização de FTP sem criptografia.
7.2 Riscos identificados
Caso um serviço FTP esteja configurado inadequadamente, um invasor poderá tentar descobrir credenciais válidas e obter acesso não autorizado aos arquivos disponíveis.

Além disso, o FTP tradicional não protege adequadamente as credenciais durante a transmissão.

7.3 Recomendações de segurança
Substituir FTP tradicional por SFTP ou FTPS, conforme a necessidade.
Utilizar senhas fortes.
Restringir o acesso por endereço de rede.
Desabilitar contas desnecessárias.
Monitorar tentativas de autenticação.
Implementar políticas de bloqueio.
