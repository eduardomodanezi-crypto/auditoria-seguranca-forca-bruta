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
