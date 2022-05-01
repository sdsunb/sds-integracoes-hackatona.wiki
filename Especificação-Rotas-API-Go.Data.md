# Especificação Rotas API Go.Data

# 1. Objetivo
Este documento tem como objetivo especificar as principais rotas e dados necessários para o consumo da API do Go.Data, a partir do fluxo de inclusão de um novo caso.
# 2. Fluxos
Inicialmente, o principal fluxo é de inclusão de caso único. Para isto, é necessário realizar autenticação por meio da rota de login com as credenciais cadastradas no sistema, então realizar pequenas buscas de dados e, por fim, o POST para a criação do caso.
# 3. Funcionamento
##  3.1. Domínio
Hoje temos diversos domínios de funcionamento do Go.Data ativamente, e também temos um domínio para testes: o [https://inclusaodigital.unb.br/](https://inclusaodigital.unb.br/) . Para acessar as rotas, basta acrescentar **“/api”** e então a rota desejada, como por exemplo: 
 [https://inclusaodigital.unb.br/api/oauth/login](https://inclusaodigital.unb.br/api/oauth/login) . 

##  3.2. Aplicação
Para realizar a criação de um **caso **no sistema, o usuário deve estar vinculado a um **surto**. Hoje temos um surto chamado “COVID-19 GUARDIÕES DA SAÚDE” para testes de inclusão de casos do Guardiões da Saúde. Para buscar os surtos disponíveis basta utilizar a rota **/outbreaks** (GET), para buscar os casos de determinado surto basta utilizar a rota **/outbreaks/{outbreak_id}/cases** (GET) e para incluir um caso no surto basta utilizar a rota /

##  3.3. Banco de dados
O banco de dados utilizado pelo Go.Data é o MongoDB, um banco não relacional (NoSQL) orientado a documentos.

# 4. Rotas
As rotas a serem utilizadas estão especificadas nos tópicos e tabelas abaixo:
## 4.1. OAuth
> * Descrição: rota de autenticação no sistema.
> * Rota: /oauth/token
> * Tipo: POST 
> * Parâmetros:

> | Parâmetro | Response Content Type |  Parameter Content Type |  Parameter Type |  Obrigatório? |
> |-----------|-----------------------|-------------------------|-----------------|---------------|
> | data      |  application/json     |  application/json       | body            | Sim           |

Exemplo de requisição:

`{
  "username": "string",  
  "password": "string"
}`

Exemplo de resposta:

`{ "response": { "token_type": "bearer", "expires_in": 1800, "access_token": "dOtbydQTO0cpkCYgk1W4gcV1jX56pyrZclqXK9XsgQ7jPeDOuAnzPEYkqHmFQabn" } }`

## 4.2. Outbreaks

> * Descrição: rota de busca de surtos.
> * Rota: /outbreaks
> * Tipo: GET
> * Necessita autenticação: sim (Bearer token)
> * Parâmetros:

| Parâmetro | Response Content Type |  Parameter Content Type |  Parameter Type |  Obrigatório? |
|-----------|-----------------------|-------------------------|-----------------|---------------|
| filter    |  application/json     | String                  | query           | Não           |

> **Observação**: o parâmetro **filter**(também presente em outras rotas) é utilizado para filtrar “campos” (fields), “onde” (where), “incluso” (include), “ordem” (order), “offset” (deslocamento) e “limite” (limit) - deve estar em string codificada em **JSON**({ "alguma-coisa": "valor" }), como no exemplo abaixo.

Exemplo de Requisição:  

![/rotas-api/01.png](/sdsunb/sds-integracoes-hackatona/blob/add-cases-esus/img-docs/rotas-api/01.png "MarineGEO logo")
  
Exemplo de Resposta:

`[ { "name": " COVID-19 GUARDIÕES DA SAÚDE", "description": "Surto destinado à testes para integração com o Guardiões da Saúde.", "id": "9c172545-e003-4134-ac65-6af1a2111cb6" }, { "name": "COVID-19 TESTE", "id": "83a6de4f-61e5-4e2d-b137-b308f3cf253e" } ]`

## 4.3. Outbreak Cases

> * Descrição: rota de busca de casos de determinado surto. O surto deve estar como “ativo” para o usuário que realiza a requisição. 
> * Rota: /outbreaks/{id}/cases
> * Tipo: GET
> * Necessita autenticação: sim (Bearer token)
> * Parâmetros:

| Parâmetro         | Response Content Type |  Parameter Content Type |  Parameter Type |  Obrigatório? |
|-------------------|-----------------------|-------------------------|-----------------|---------------|
|  id (outbreak id) |  application/json     | String                  | path            | SIm           |
| filter            | application/json      |  String                 |  Query          |  Não          |

Exemplo de requisição:

`https://inclusaodigital.unb.br/api/outbreaks/9c172545-e003-4134-ac65-6af1a2111cb6/cases`

Exemplo de resposta:

`[ { "firstName": "string", "gender": "string", "isDateOfOnsetApproximate": true, "wasContact": false, "outcomeId": "string", "safeBurial": false, "burialPlaceName": "string", "burialLocationId": "string", "classification": "string", "riskLevel": "string", "riskReason": "string", "transferRefused": false, "questionnaireAnswers": {}, "vaccinesReceived": [ { "vaccine": "string", "date": "2020-11-27T13:33:50.551Z", "status": "string" } ], "pregnancyStatus": "string", "id": "string", "outbreakId": "string", "visualId": "string", "middleName": "string", "lastName": "string", "dob": "2020-11-27T13:33:50.551Z", "age": { "years": 0, "months": 0 }, "occupation": "string", "documents": [ { "type": "string", "number": "string" } ], "addresses": [ { "typeId": "LNG_REFERENCE_DATA_CATEGORY_ADDRESS_TYPE_USUAL_PLACE_OF_RESIDENCE", "country": "string", "city": "string", "addressLine1": "string", "postalCode": "string", "locationId": "string", "geoLocation": { "lat": 0, "lng": 0 }, "geoLocationAccurate": false, "date": "2020-11-27T13:33:50.552Z", "phoneNumber": "string", "emailAddress": "string" } ], "dateOfReporting": "2020-11-27T13:33:50.552Z", "isDateOfReportingApproximate": false, "dateOfLastContact": "2020-11-27T13:33:50.553Z", "dateOfInfection": "2020-11-27T13:33:50.554Z", "dateOfOnset": "2020-11-27T13:33:50.554Z", "dateBecomeCase": "2020-11-27T13:33:50.554Z", "dateRanges": [ { "typeId": "string", "centerName": "string", "locationId": "string", "comments": "string", "startDate": "2020-11-27T13:33:50.554Z", "endDate": "2020-11-27T13:33:50.554Z" } ], "classificationHistory": [ { "classification": "string", "startDate": "2020-11-27T13:33:50.554Z", "endDate": "2020-11-27T13:33:50.554Z" } ], "dateOfOutcome": "2020-11-27T13:33:50.554Z", "dateOfBurial": "2020-11-27T13:33:50.554Z", "followUpTeamId": "string", "deletedByParent": "string", "hasRelationships": false, "relationshipsRepresentation": [ { "id": "string", "active": true, "otherParticipantType": "string", "otherParticipantId": "string", "target": true, "source": true } ], "notDuplicatesIds": [ "string" ], "usualPlaceOfResidenceLocationId": "string", "createdAt": "2020-11-27T13:33:50.556Z", "createdBy": "string", "updatedAt": "2020-11-27T13:33:50.556Z", "updatedBy": "string", "createdOn": "string", "deleted": false, "deletedAt": "2020-11-27T13:33:50.556Z" } ]`

## 4.4. User
> * Descrição: rota de busca de usuário a partir do id.
> * Rota: /users/{user_id}
> * Tipo: GET
> * Necessita autenticação: sim (Bearer token)
> * Parâmetros:  
 
| Parâmetro     | Response Content Type |  Parameter Content Type |  Parameter Type |  Obrigatório? |
|---------------|-----------------------|-------------------------|-----------------|---------------|
|  id (user id) |  application/json     | String                  | path            | SIm           |
| filter        | application/json      |  String                 |  Query          |  Não          |

Exemplo de requisição:
`https://inclusaodigital.unb.br/api/users/{user_id}`

Exemplo de resposta:

`{ "id": "string", "firstName": "string", "lastName": "string", "roleIds": [ "string" ], "outbreakIds": [ "string" ], "activeOutbreakId": "string", "languageId": "english_us", "passwordChange": true, "institutionName": "string", "telephoneNumbers": { "LNG_USER_FIELD_LABEL_PRIMARY_TELEPHONE": "string" }, "settings": { "caseFields": [ "string" ], "dashboard": {} }, "securityQuestions": [ { "question": "LNG_SECURITY_QUESTION_1", "id": "string", "createdAt": "2020-11-27T23:53:51.130Z", "createdBy": "string", "updatedAt": "2020-11-27T23:53:51.130Z", "updatedBy": "string", "createdOn": "string", "deleted": false, "deletedAt": "2020-11-27T23:53:51.130Z" } ], "loginRetriesCount": 0, "lastLoginDate": "2020-11-27T23:53:51.130Z", "disregardGeographicRestrictions": false, "realm": "string", "username": "string", "email": "string", "emailVerified": true, "createdAt": "2020-11-27T23:53:51.130Z", "createdBy": "string", "updatedAt": "2020-11-27T23:53:51.130Z", "updatedBy": "string", "deleted": false, "deletedAt": "2020-11-27T23:53:51.130Z", "createdOn": "string" }`


## 4.5. Location

> * Descrição: rota de busca de locais (e sublocais) hierarquicamente.
> * Rota: /outbreaks/{outbreak_id}/locations/hierarchical
> * Tipo: GET
> * Necessita autenticação: sim (Bearer token)
> * Parâmetros:

| Parâmetro     | Response Content Type |  Parameter Content Type |  Parameter Type |  Obrigatório? |
|---------------|-----------------------|-------------------------|-----------------|---------------|
|  id (user id) |  application/json     | String                  | path            | SIm           |
| filter        | application/json      |  String                 |  Query          |  Não          |

Exemplo de requisição:

`https://inclusaodigital.unb.br/api/outbreaks/9c172545-e003-4134-ac65-6af1a2111cb6/locations/hierarchical`

Exemplo de resposta:
`[ { "location": { "name": "string", "synonyms": [ "string" ], "identifiers": [ { "code": "string", "description": "string" } ], "active": true, "populationDensity": 0, "parentLocationId": "string", "geoLocation": { "lat": 0, "lng": 0 }, "geographicalLevelId": "string", "id": "string", "createdAt": "2020-12-02T07:10:20.837Z", "createdBy": "string", "updatedAt": "2020-12-02T07:10:20.837Z", "updatedBy": "string", "createdOn": "string", "deleted": false, "deletedAt": "2020-12-02T07:10:20.837Z" }, "children": [ { "location": { "name": "string", "synonyms": [ "string" ], "identifiers": [ { "code": "string", "description": "string" } ], "active": true, "populationDensity": 0, "parentLocationId": "string", "geoLocation": { "lat": 0, "lng": 0 }, "geographicalLevelId": "string", "id": "string", "createdAt": "2020-12-02T07:10:20.837Z", "createdBy": "string", "updatedAt": "2020-12-02T07:10:20.837Z", "updatedBy": "string", "createdOn": "string", "deleted": false, "deletedAt": "2020-12-02T07:10:20.837Z" }, "children": [ {} ] } ] } ]`

## 4.6. Cases

> * Descrição: rota de inclusão de caso.
> * Rota: /outbreaks/{outbreak_id}/cases
> * Tipo: POST
> * Necessita autenticação: sim (Bearer token)
> * Parâmetros:

| Parâmetro         | Response Content Type |  Parameter Content Type |  Parameter Type |  Obrigatório? |
|-------------------|-----------------------|-------------------------|-----------------|---------------|
|  id (outbreak id) |  application/json     | String                  | path            | SIm           |
| data              | application/json      |  String                 |  body           |  Não          |

Exemplo de requisição:  
`https://inclusaodigital.unb.br/api/outbreaks/9c172545-e003-4134-ac65-6af1a2111cb6/cases`  

Body (Model JSON): acesse a model do objeto de caso na [API](https://inclusaodigital.unb.br/explorer/#!/outbreak/outbreak_prototype_create_cases) do Go.Data, em outbreaks > POST /outbreaks/{id}/cases.

![/rotas-api/02.png](/sdsunb/sds-integracoes-hackatona/blob/add-cases-esus/img-docs/rotas-api/02.png "MarineGEO logo")

Exemplo de resposta:

`{
  "firstName": "string",
  "gender": "string",
  "isDateOfOnsetApproximate": true,
  "wasContact": false,
  "outcomeId": "string",
  "safeBurial": false,
  "burialPlaceName": "string",
  "burialLocationId": "string",
  "classification": "string",
  "riskLevel": "string",
  "riskReason": "string",
  "transferRefused": false,
  "questionnaireAnswers": {},
  "vaccinesReceived": [
    {
      "vaccine": "string",
      "date": "2020-12-02T07:10:18.151Z",
      "status": "string"
    }
  ],
  "pregnancyStatus": "string",
  "id": "string",
  "outbreakId": "string",
  "visualId": "string",
  "middleName": "string",
  "lastName": "string",
  "dob": "2020-12-02T07:10:18.152Z",
  "age": {
    "years": 0,
    "months": 0
  },
  "occupation": "string",
  "documents": [
    {
      "type": "string",
      "number": "string"
    }
  ],
  "addresses": [
    {
      "typeId": "LNG_REFERENCE_DATA_CATEGORY_ADDRESS_TYPE_USUAL_PLACE_OF_RESIDENCE",
      "country": "string",
      "city": "string",
      "addressLine1": "string",
      "postalCode": "string",
      "locationId": "string",
      "geoLocation": {
        "lat": 0,
        "lng": 0
      },
      "geoLocationAccurate": false,
      "date": "2020-12-02T07:10:18.152Z",
      "phoneNumber": "string",
      "emailAddress": "string"
    }
  ],
  "dateOfReporting": "2020-12-02T07:10:18.152Z",
  "isDateOfReportingApproximate": false,
  "dateOfLastContact": "2020-12-02T07:10:18.152Z",
  "dateOfInfection": "2020-12-02T07:10:18.152Z",
  "dateOfOnset": "2020-12-02T07:10:18.152Z",
  "dateBecomeCase": "2020-12-02T07:10:18.152Z",
  "dateRanges": [
    {
      "typeId": "string",
      "centerName": "string",
      "locationId": "string",
      "comments": "string",
      "startDate": "2020-12-02T07:10:18.152Z",
      "endDate": "2020-12-02T07:10:18.152Z"
    }
  ],
  "classificationHistory": [
    {
      "classification": "string",
      "startDate": "2020-12-02T07:10:18.152Z",
      "endDate": "2020-12-02T07:10:18.152Z"
    }
  ],
  "dateOfOutcome": "2020-12-02T07:10:18.152Z",
  "dateOfBurial": "2020-12-02T07:10:18.152Z",
  "followUpTeamId": "string",
  "deletedByParent": "string",
  "hasRelationships": false,
  "relationshipsRepresentation": [
    {
      "id": "string",
      "active": true,
      "otherParticipantType": "string",
      "otherParticipantId": "string",
      "target": true,
      "source": true
    }
  ],
  "notDuplicatesIds": [
    "string"
  ],
  "usualPlaceOfResidenceLocationId": "string",
  "createdAt": "2020-12-02T07:10:18.152Z",
  "createdBy": "string",
  "updatedAt": "2020-12-02T07:10:18.153Z",
  "updatedBy": "string",
  "createdOn": "string",
  "deleted": false,
  "deletedAt": "2020-12-02T07:10:18.153Z"
}`

> Nota: O objeto “questionnaireAnswers” varia de acordo com o surto em questão, pois se tratam de campos criados e personalizados pelo administrador. Por isso, é necessário a especificação desse objeto para cada tipo de surto, e abaixo segue o modelo de preenchimento para o surto COVID-19 GUARDIÕES DA SAÚDE.

* QuestionnaireAnswers - Objeto

> * Nome da variável: raca_cor (Raça/cor)
> * Tipo: Vetor
> * Value - String
> * Opções: 

![/rotas-api/03.png](/sdsunb/sds-integracoes-hackatona/blob/add-cases-esus/img-docs/rotas-api/03.png "MarineGEO logo")

> * Nome da variável: profissional_da_saude (Profissional da saúde)
> * Tipo: Vetor
> * Value - String
> * Opções: 

![/rotas-api/04.png](/sdsunb/sds-integracoes-hackatona/blob/add-cases-esus/img-docs/rotas-api/04.png "MarineGEO logo")

> * Nome da variável: e_mail (E-mail)
> * Tipo: Vetor
> * Value - String
> * Opções: livre preenchimento


> * Nome da variável: se_foi_ao_hospital (Se foi ao hospital)
> * Tipo: Vetor
> * Value - String
> * Opções: 

![/rotas-api/04.png](/sdsunb/sds-integracoes-hackatona/blob/add-cases-esus/img-docs/rotas-api/04.png "MarineGEO logo")

> * Nome da variável: se_saiu_de_casa_nos_ultimos_14_dias (Se saiu de casa nos últimos 14 dias)
> * Tipo: Vetor
> * Value - String
> * Opções:   

![/rotas-api/04.png](/sdsunb/sds-integracoes-hackatona/blob/add-cases-esus/img-docs/rotas-api/04.png "MarineGEO logo")

> * Nome da variável: se_teve_contato_com_alguem_com_os_mesmos_sintomas (Se teve contato com alguém com os mesmos sintomas)
> * Tipo: Vetor
> * Value - String
> * Opções: livre preenchimento

> * Nome da variável: sintomas (Sintomas)
> * Tipo: Vetor
> * Value - Vetor de String
> * Opções: 

![/rotas-api/05.png](/sdsunb/sds-integracoes-hackatona/blob/add-cases-esus/img-docs/rotas-api/05.png "MarineGEO logo")
![/rotas-api/06.png](/sdsunb/sds-integracoes-hackatona/blob/add-cases-esus/img-docs/rotas-api/06.png "MarineGEO logo")

Exemplo de preenchimento do objeto:

`"questionnaireAnswers": { "raca_cor": [ { "value": "1" } ], "profissional_da_saude": [ { "value": "1" } ], "e_mail": [ { "value": "teste@email.com" } ], "se_foi_ao_hospital": [ { "value": "1" } ], "se_saiu_de_casa_nos_ultimos_14_dias": [ { "value": "1" } ], "se_teve_contato_com_alguem_com_os_mesmos_sintomas": [ { "value": "Não" } ], "sintomas": [ { "value": [ "16", "5", "3", "7", ] } ] },`


## 4.11. Version
> * Descrição: rota de busca da versão e dados do sistema
> * Rota: /system-settings/version
> * Tipo: GET
> * Necessita autenticação: não

Exemplo de resposta:

`{ "platform": "windows-x86", "version": "2.35.0", "build": "2008241320", "arch": "x64", "tokenTTL": 11800, "skipOldPasswordForUserModify": true, "captcha": { "login": false, "forgotPassword": false, "resetPasswordQuestions": false } }`

## Conclusão 
Conclui-se que por meio destas rotas de API que foram apresentadas nesse documento é totalmente possivel extrair/incluir dados no Go.data por meio dos End-points. Dessa forma, utilizando bibliotecas voltadas para conexões de API's é possivel desenvolver integrações com o Go.Data. 

## Referências
* Go.Data User Guide. Geneva: World Health Organization; 2020. Licence: CC BY-NC-SA 3.0 IGO. (Disponível na comunidade oficial do Go.Data)  
* LoopBack API Explorer, Go.Data API Explorer. Disponível em https://inclusaodigital.unb.br/explorer. Acesso em: 25/02/2022.