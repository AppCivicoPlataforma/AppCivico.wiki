---
### 1. Sobre o cadastro de usuários no metamodelo, na versão atual disponível o usuário é único em todo modelo.

Estamos avaliando se essa restrição será mantida ou se será feito algum tratamento adicional para o relacionamento entre um usuário e mais de um aplicativo.

A vinculação de um usuário com um app ocorre quando o usuário tem perfil para o app. Verifique os endpoints abaixo relativos a tipo de perfil:

http://mobile-aceite.tcu.gov.br/appCivicoRS/swagger/index.html?url=/appCivicoRS/v2/api-docs#!/aplicativos/recuperarTiposPerfilUsingGET

http://mobile-aceite.tcu.gov.br/appCivicoRS/swagger/index.html?url=/appCivicoRS/v2/api-docs#!/aplicativos/cadastrarTipoPerfilUsingPOST

http://mobile-aceite.tcu.gov.br/appCivicoRS/swagger/index.html?url=/appCivicoRS/v2/api-docs#!/pessoas/associarPerfilUsingPOST

http://mobile-aceite.tcu.gov.br/appCivicoRS/swagger/index.html?url=/appCivicoRS/v2/api-docs#!/pessoas/recuperarPerfilUsingGET

Adicionalmente, ao realizar o cadastro de um aplicativo, deve ser informado o usuário responsável por ele:

http://mobile-aceite.tcu.gov.br/appCivicoRS/swagger/index.html?url=/appCivicoRS/v2/api-docs#!/aplicativos/cadastrarAplicativoUsingPOST

***

### 2. Sobre as avaliações presentes no metamodelo, o endpoint

(GET) /rest/postagens/tipopostagem/{codTipoPostagem}/tipoobjeto/{codTipoObjetoDestino}/objeto/{codObjetoDestino}

Retorna média e quantidade de avaliações para determinado objeto. Para que esse valor esteja disponível, não é suficiente criar a postagem. É necessário criar também o conteúdo da postagem, por meio do endpoint

(POST) /rest/postagens/{codPostagem}/conteudos

Assim, sua aplicação deve criar, por meio do endpoint acima, um conteúdo com um valor numérico para o campo “valor”, conforme o JSON schema abaixo:
```json
{
  "JSON": "string",
  "texto": "string",
  "valor": 0
}
```