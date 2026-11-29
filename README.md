ANÁLISE DE SEGURANÇA CIBERNÉTICA: ESTUDO DE ATAQUES DE FORÇA BRUTA E ESTRATÉGIAS DE MITIGAÇÃO EM SERVIÇOS FTP, WEB E SMB

Projeto desenvolvido como parte do desafio de formação da DIO

1. INTRODUÇÃO

A segurança da informação é um dos principais desafios enfrentados pelas organizações na atualidade. Com o crescimento da utilização de sistemas digitais, aplicações web e serviços conectados à internet, proteger informações e mecanismos de autenticação tornou-se fundamental.

Entre as ameaças existentes, destacam-se os ataques de força bruta, que consistem em tentativas repetidas de descobrir credenciais de acesso por meio da utilização de diferentes combinações de usuários e senhas.

Esses ataques podem comprometer serviços de transferência de arquivos, aplicações web e compartilhamentos de rede, principalmente quando existem senhas fracas, ausência de políticas de bloqueio ou mecanismos insuficientes de proteção.

Neste projeto, será apresentado um estudo sobre ataques de força bruta, utilizando como referência o sistema Kali Linux e a ferramenta Medusa, além da análise de três cenários: FTP, aplicações web utilizando DVWA e compartilhamentos SMB.

O trabalho possui caráter educacional e documental, com foco na compreensão das vulnerabilidades, identificação dos riscos e apresentação de medidas preventivas.

2. OBJETIVOS
2.1 Objetivo geral

Compreender o funcionamento dos ataques de força bruta em diferentes serviços e estudar ferramentas utilizadas em auditorias de segurança, identificando vulnerabilidades e propondo medidas de proteção.

2.2 Objetivos específicos
Compreender o conceito de ataques de força bruta.
Conhecer as funcionalidades do Kali Linux.
Estudar a ferramenta Medusa e suas aplicações em auditorias de segurança.
Analisar os riscos relacionados à autenticação FTP.
Compreender vulnerabilidades em formulários de autenticação web.
Estudar os riscos associados ao protocolo SMB.
Entender o funcionamento de wordlists.
Identificar métodos de prevenção contra ataques de autenticação.
Desenvolver documentação técnica utilizando Markdown e GitHub.
3. METODOLOGIA

O desenvolvimento deste trabalho foi realizado por meio de pesquisa documental e estudo conceitual de segurança da informação.

A metodologia consistiu na análise de materiais técnicos, documentação oficial das ferramentas e estudo de cenários educacionais de vulnerabilidade.

Como adaptação à infraestrutura disponível, optou-se por não realizar a instalação de máquinas virtuais ou executar testes diretamente em sistemas vulneráveis.

Dessa forma, o projeto concentra-se na explicação dos conceitos, análise dos cenários propostos, exemplos didáticos e identificação de medidas de mitigação.

4. CONCEITO DE ATAQUE DE FORÇA BRUTA

O ataque de força bruta é uma técnica utilizada para tentar descobrir credenciais de autenticação por meio de múltiplas tentativas.

Nesse processo, diferentes combinações de senhas são testadas até que uma combinação válida seja encontrada ou que o mecanismo de autenticação impeça novas tentativas.

A eficiência desse tipo de ataque pode estar relacionada a fatores como:

Complexidade da senha.
Quantidade de combinações possíveis.
Capacidade de processamento.
Existência de mecanismos de bloqueio.
Limitação de tentativas de autenticação.
4.1 Ataque de dicionário

O ataque de dicionário utiliza uma lista previamente preparada de possíveis senhas.

Essas listas são conhecidas como wordlists e podem conter palavras comuns, combinações numéricas e senhas frequentemente utilizadas.

4.2 Password Spraying

O password spraying consiste em testar uma senha comum contra diferentes contas de usuários, em vez de testar muitas senhas contra uma única conta.

Essa técnica pode dificultar a identificação de tentativas suspeitas quando os mecanismos de segurança monitoram apenas o número de falhas por usuário.

4.3 Diferença entre os métodos

A força bruta tradicional explora diversas combinações de senhas para uma conta.

O ataque de dicionário utiliza uma lista de senhas previamente conhecida.

Já o password spraying utiliza poucas senhas contra diversas contas.

5. KALI LINUX

O Kali Linux é uma distribuição Linux desenvolvida para atividades relacionadas à segurança da informação, testes de invasão, análise de vulnerabilidades e auditorias de sistemas.

A distribuição disponibiliza diversas ferramentas utilizadas por profissionais de segurança cibernética.

Entre suas principais características estão:

Ambiente voltado para testes de segurança.
Ferramentas de análise de redes.
Recursos para auditoria de autenticação.
Ferramentas de análise de vulnerabilidades.
Recursos para investigação e diagnóstico de segurança.

O Kali Linux é amplamente utilizado em ambientes educacionais e profissionais, devendo ser empregado somente em sistemas próprios ou com autorização explícita.

6. FERRAMENTA MEDUSA

O Medusa é uma ferramenta de auditoria de autenticação utilizada para avaliar a resistência de serviços contra tentativas automatizadas de descoberta de credenciais.

Sua arquitetura permite trabalhar com diferentes protocolos de autenticação, conforme os módulos disponíveis.

Entre os serviços associados à ferramenta estão:

FTP.
SMB.
SSH.
HTTP.

O Medusa permite que profissionais de segurança avaliem se os mecanismos de autenticação estão adequadamente protegidos.

6.1 Importância da ferramenta

A utilização de ferramentas de auditoria permite identificar falhas relacionadas a senhas fracas, ausência de controles de acesso e configurações inadequadas.

A identificação antecipada desses problemas possibilita a implementação de melhorias antes que vulnerabilidades sejam exploradas por agentes mal-intencionados.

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
8. ANÁLISE DO CENÁRIO WEB – DVWA

O DVWA (Damn Vulnerable Web Application) é uma aplicação web desenvolvida para fins educacionais, permitindo estudar vulnerabilidades comuns em sistemas web.

A plataforma apresenta diferentes cenários de vulnerabilidade e é utilizada para aprendizado de segurança de aplicações.

8.1 Vulnerabilidade em formulários de login

Formulários de autenticação podem ser alvos de tentativas automatizadas de descoberta de senhas.

Quando não existem mecanismos adequados de proteção, um sistema pode permitir diversas tentativas de autenticação sem restrições.

8.2 Principais riscos
Ausência de limitação de tentativas.
Senhas fracas.
Falta de autenticação multifator.
Mensagens de erro que revelam informações excessivas.
Ausência de monitoramento.
8.3 Medidas de prevenção
Implementar limitação de tentativas.
Utilizar autenticação multifator.
Aplicar políticas de senhas fortes.
Monitorar atividades suspeitas.
Implementar mecanismos de proteção contra automação.
Utilizar armazenamento seguro de senhas com algoritmos apropriados de hash e salt.
9. ANÁLISE DO CENÁRIO SMB

O SMB (Server Message Block) é um protocolo utilizado para compartilhamento de arquivos, impressoras e outros recursos em redes.

Esse protocolo é bastante utilizado em ambientes corporativos, principalmente em redes que utilizam sistemas Windows.

9.1 Possíveis vulnerabilidades
Senhas fracas.
Contas sem utilização.
Permissões excessivas.
Compartilhamentos expostos.
Falta de monitoramento.
Configurações inadequadas de autenticação.
9.2 Riscos do Password Spraying

O password spraying representa um risco para ambientes que possuem diversas contas de usuários.

Ao utilizar uma senha comum em diferentes contas, tentativas de acesso indevido podem ocorrer sem necessariamente provocar bloqueios imediatos.

9.3 Recomendações de segurança
Utilizar senhas individuais e fortes.
Implementar autenticação multifator quando disponível.
Monitorar tentativas de autenticação.
Restringir permissões de compartilhamento.
Desabilitar contas inativas.
Manter os sistemas atualizados.
Evitar exposição desnecessária do serviço SMB.
10. WORDLISTS

Wordlists são arquivos que armazenam listas de palavras ou combinações utilizadas em atividades de auditoria de senhas.

Esses arquivos são utilizados em testes controlados para avaliar se as políticas de senha de uma organização são suficientemente resistentes.

Exemplo didático de uma pequena wordlist:

text
senha123
admin123
empresa2026
teste123
usuario123


O exemplo demonstra como senhas previsíveis podem representar riscos à segurança.

Uma organização deve evitar a utilização de senhas comuns, sequências numéricas simples e informações pessoais facilmente identificáveis.

11. EXEMPLOS DIDÁTICOS DE CONTROLES DE SEGURANÇA

Uma das maneiras de prevenir ataques de força bruta é estabelecer um limite de tentativas de autenticação.

Exemplo conceitual em Python:

python
tentativas = 0
limite = 5

while tentativas < limite:
    senha = input("Digite sua senha: ")
    
  if senha == "SenhaForte!2026":
        print("Autenticação realizada.")
        break
        
  tentativas += 1
    print("Credenciais inválidas.")
    
if tentativas == limite:
    print("Limite de tentativas atingido.")


Esse exemplo é meramente didático e demonstra a lógica de limitação de tentativas. Não representa um sistema de autenticação pronto para produção, pois utiliza senha fixa e não implementa controles reais de segurança.

12. ESTRATÉGIAS DE PREVENÇÃO E MITIGAÇÃO

A prevenção contra ataques de força bruta exige a aplicação de diferentes mecanismos de segurança.

As principais recomendações são:

Senhas fortes: utilizar credenciais longas, exclusivas e difíceis de prever.

Autenticação multifator: adicionar uma segunda etapa de verificação para dificultar acessos indevidos.

Limitação de tentativas: controlar a quantidade e a frequência de falhas de autenticação.

Monitoramento: acompanhar registros de acesso e identificar comportamentos suspeitos.

Bloqueio temporário: aplicar controles contra tentativas excessivas de autenticação, evitando também bloqueios abusivos de contas.

Atualizações: manter sistemas e serviços atualizados para corrigir vulnerabilidades conhecidas.

Controle de permissões: conceder somente os acessos necessários para cada usuário.

13. COMPARAÇÃO DOS CENÁRIOS
Cenário	Principal risco	Medida de proteção
FTP	Credenciais fracas e transmissão sem criptografia	SFTP/FTPS e senhas fortes
Web/DVWA	Tentativas repetidas de login	Limitação de tentativas e MFA
SMB	Acesso indevido a contas e compartilhamentos	Controle de acesso e monitoramento

A comparação demonstra que, apesar das diferenças entre os serviços, todos dependem de mecanismos de autenticação adequadamente configurados.

14. RESULTADOS E APRENDIZADOS

O desenvolvimento deste estudo possibilitou compreender os principais conceitos relacionados aos ataques de força bruta e às vulnerabilidades presentes em mecanismos de autenticação.

Foi possível identificar como serviços FTP, aplicações web e compartilhamentos SMB podem apresentar riscos quando não possuem controles de segurança adequados.

Também foi possível compreender a finalidade do Kali Linux, a aplicação da ferramenta Medusa em auditorias de autenticação e a importância das wordlists nos testes de segurança.

A análise dos cenários demonstrou que medidas como autenticação multifator, monitoramento, senhas fortes e limitação de tentativas são fundamentais para reduzir os riscos.

15. CONCLUSÃO

A realização deste projeto contribuiu para ampliar o conhecimento sobre segurança da informação e mecanismos de autenticação.

O estudo dos ataques de força bruta permitiu compreender como credenciais frágeis podem comprometer sistemas e serviços, demonstrando a importância de políticas adequadas de segurança.

A análise dos cenários FTP, Web e SMB também evidenciou que diferentes serviços possuem riscos específicos, exigindo medidas de proteção compatíveis com suas características.

Como adaptação à infraestrutura disponível, o projeto foi desenvolvido por meio de pesquisa e documentação técnica, sem instalação de máquinas virtuais ou execução de ataques em ambientes reais.

Conclui-se que a segurança dos sistemas depende não apenas de ferramentas tecnológicas, mas também de boas práticas, monitoramento contínuo e conscientização dos usuários.

16. REFERÊNCIAS
Kali Linux.
Documentação oficial. https://www.kali.org/docs/
Medusa.
Repositório oficial. https://github.com/jmk-foofus/medusa
DVWA.
Repositório oficial. https://github.com/digininja/DVWA
Microsoft Learn.
Documentação sobre SMB. https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview
OWASP.
Authentication Cheat Sheet. https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
GitHub Docs.
Documentação oficial. https://docs.github.com/

Observação metodológica: Este projeto apresenta um estudo documental e conceitual. Os cenários descritos são análises educacionais, não resultados de ataques efetivamente executados.
