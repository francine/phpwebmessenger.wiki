An open source embeddable chat application for helpdesk.

> `TODO:` Translate to English

Visão Geral
-----------

Desenhado para interações de venda e assistência técnica o ChatDesk oferece tanto a ferramenta de chat incorporada na uma página ou aplicativo HTML quanto o serviço de mediação entre a ferramenta e o servidor [Jabber/XMPP](https://en.wikipedia.org/wiki/XMPP).

Sessão de Login
---------------

O ChatDesk suporta tanto o login por nome e email para usuários não registrados quanto a detecção automática do usuário logado na página ou aplicativo hospedeiro.

Estabelecimento de Chamado
--------------------------

Uma chamada de chat iniciada pelo usuário é encaminhada a todos os membros ativos de um grupo do Jabber/XMPP pelo serviço do ChatDesk e o primeiro membro do grupo a aceitar a chamada é conectado automaticamente ao usuário.

Histórico do Chat
-----------------

Seja para vendas ou assistência remota o histórico do chat pode ser valioso. O ChatDesk oferece suporte para incorporação do histórico em um novo chamado ou chamado já existe em ferramentas integradas.

Campos Personalizados
---------------------

A página de início do chat suporta campos personalizados para coleta de dados. Os dados coletados são repassados para o agente assim que a conexão é estabelecida e pode ser usado em triagem de chamado nas configurações do serviço do ChatDesk.

Acionamento pelo Agente
-----------------------

Cada instância do chat iniciada é publicada no sistema de notificação de presença do Jabber/XMPP e pode ser acionada diretamente por um agente.

Para usuários do chat ainda não identificados o ChatDesk estabelece uma sessão anônima e oferece ao usuário a oportunidade de se identificar a qualquer momento da conversação.

Interface RESTful
-----------------

O ChatDesk oferece uma série de recursos para consulta e integração de dados e operações pode meio de interface [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer).

Dentre as principais funcionalidades estão:

- Estatísticas de uso
- Agentes conectados
- Usuários de chat conectados
- Sessões de atendimento em andamento
- Histórico de chats encerrados






