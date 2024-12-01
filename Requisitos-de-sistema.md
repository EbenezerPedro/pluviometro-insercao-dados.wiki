# Requisitos de sistema de um pluviômetro

## Requisito funcional

RF1: Cadastro e autenticação de usuário

RF2: Inserção de dados -> permitir que usuários insiram manualmente os dados de medição (ex.: precipitação diária em mm).

RF3: Consulta e visualização de dados -> Exibir os dados coletados em forma de gráficos 

RF4: Geolocalização -> Inserir a localização onde a medição foi realizada

RF5: Validação de dados

## Requisito não funcional
RNF1: Segurança na autenticação segura

RNF2: Desempenho, processar e exibir grande volume de dados em tempo real

RNF3: Usabilidade, interface intuitiva e acessível para usuários com diferentes níveis de experiência técnica.

RNF4: Disponibilidade, garantia de uptime de 99,5%

## Regra de negocio

RN1: Somente usuários cadastrados podem inserir dados(RF1)

RN2: Validação da medição -> cada medição inserida deve conter uma unidade padrão(mm), data, hora, cidade, bairro...(RF2)

RN3: Controle de permissões -> Usuários colaboradores podem inserir e visualizar seus próprios dados, mas não excluí-los, apenas administrador pode editar ou excluir dados já validados.


[1.PROPOSTA](https://github.com/EbenezerPedro/pluviometro-insercao-dados/wiki/1.Proposta)

[CONCEITO DE UM PLUVIÔMENTRO](https://github.com/EbenezerPedro/pluviometro-insercao-dados/wiki/Conceito-de-um-pluvi%C3%B4metro)

[ARQUITETURA DO PROJETO](https://github.com/EbenezerPedro/pluviometro-insercao-dados/wiki/Arquitetura-do-projeto)

[FERRAMENTAS UTILIZADO NA CRIAÇÃO DE SISTEMA](https://github.com/EbenezerPedro/pluviometro-insercao-dados/wiki/Ferramentas-utilizado-na-cria%C3%A7%C3%A3o-de-sistema)

[INSTRUÇÕES DE EXECUÇÃO](https://github.com/EbenezerPedro/pluviometro-insercao-dados/wiki/Instru%C3%A7%C3%B5es-de-Execu%C3%A7%C3%A3o)

 

