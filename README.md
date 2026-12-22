# Barbearia do Pinguim

[![PHP - sintaxe](https://github.com/domgaga79/barbearia-do-pinguim/actions/workflows/php-lint.yml/badge.svg)](https://github.com/domgaga79/barbearia-do-pinguim/actions/workflows/php-lint.yml)


Sistema web de gestão de agendamentos, clientes e serviços de barbearia.

[Consultar serviços e agendar um horário](https://barbeariadopinguim.bacuridigital.com/)

## Funcionalidades documentadas

- Agendamento de horários e visualização de disponibilidade.
- Marcação de atendimentos e histórico.
- Cadastro e edição de clientes.
- Cadastro de serviços e definição de preços.
- Painel administrativo.

## Tecnologias

PHP, MySQL, HTML5, CSS3 e JavaScript.

## Instalação e segurança

Utilize um ambiente PHP e MySQL de desenvolvimento, configure o banco local e revise as dependências e regras de acesso antes de implantar. Não publique credenciais nem registros reais de clientes. A equivalência com o ambiente em produção e a execução integral ainda não foram verificadas nesta revisão.

## Portfólio

[Catálogo Bacuri Digital](https://github.com/domgaga79/bacuri-sistemas)

## Validação automatizada

O [workflow PHP lint](.github/workflows/php-lint.yml) verifica apenas a sintaxe PHP dos arquivos versionados com PHP 8.4. Não executa a aplicação, não acessa banco e não realiza deploy. Não comprova compatibilidade de runtime, instalação completa ou funcionamento das integrações.
