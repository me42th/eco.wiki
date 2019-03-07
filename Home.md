A arquitetura do sistema é composta por:

* Controllers

Nome: route_[SISTEMA]_[FUNCIONALIDADE].php
Localização: pasta raiz do projeto
Responsabilidade: gerenciar rotas, acionar classes ultilitárias, transmitir informação entre as partes do sistema, garantir a validação dos campos recebidos, determinar quais códigos js serão carregados pela view
Framework: Slim

* Models

Nome: [ENTIDADE].php
Localização: vendor/main/php-classes/src/Model
Responsabilidade: encapsular os dados de uma determinada entidade, fornecer acesso a informação para a controller, acessar o banco de dados, configurar a validação dos campos, emitir exceptions caso aja inconformidade com as informações recebidas
Framework: nenhum

* Views:

Nome: [FUNCIONALIDADE].html
Localização: views/[SISTEMA]
Responsabilidade: Exibir mensagens de erro enviadas pela controller, renderizar html dinâmicamente de acordo com os dados enviados pela controller, carregar arquivos js especificados pela controller
Framework: rain

* Classes de apoio

Nome: [SERVIÇO].php
Localização: vendor/main/php-classes/src
Responsabilidade: Prover serviços para as demais partes do sistema como: comunicação com sistemas externos, comunicação com banco de dados, envio de emails, validação, mensagens de sessão ou qualquer item que valha a pena ser isolado a fim de ser reultilizado no código
Framework: diversos