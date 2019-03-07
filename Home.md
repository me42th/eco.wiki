A arquitetura do sistema é composta por quatro camadas e inspirada no MVC
***


### CONTROLLERS

**Nome:** route_[SISTEMA]_[FUNCIONALIDADE].php <br>
**Localização:** pasta raiz do projeto <br>
**Responsabilidade:** gerenciar rotas, acionar classes ultilitárias, transmitir informação entre as partes do sistema, garantir a validação dos campos recebidos, determinar quais códigos js serão carregados pela view <br>
**Framework:** Slim <br>

### MODELS

**Nome:** [ENTIDADE].php <br>
**Localização:** vendor/main/php-classes/src/Model <br>
**Responsabilidade:** encapsular os dados de uma determinada entidade, fornecer acesso a informação para a controller, acessar o banco de dados, configurar a validação dos campos, emitir exceptions caso aja inconformidade com as informações recebidas <br>
**Framework:** nenhum <br>

### Views:

**Nome:** [FUNCIONALIDADE].html <br>
**Localização:** views/[SISTEMA] <br>
**Responsabilidade:** Exibir mensagens de erro enviadas pela controller, renderizar html dinâmicamente de acordo com os dados enviados pela controller, carregar arquivos js especificados pela controller <br>
**Framework:** rain <br>

### Apoio:

**Nome:** [SERVIÇO].php <br>
**Localização:** vendor/main/php-classes/src <br>
Responsabilidade: Prover serviços para as demais partes do sistema como: comunicação com sistemas externos, comunicação com banco de dados, envio de emails, validação, mensagens de sessão ou qualquer item que valha a pena ser isolado a fim de ser reultilizado no código <br>
**Framework:** diversos <br>