Exibe todos os módulos cadastrados na empresa com as playlists

```
https://api.replay4.me/api/modules
```

## Informações

<table>
    <tbody>
        <tr>
            <td>Tipo</td>
            <td>GET</td>
        </tr>
        <tr>
            <td>Formato da resposta</td>
            <td>JSON</td>
        </tr>
        <tr>
            <td>Requer autenticação</td>
            <td>Não</td>
        </tr>
        <tr>
            <td>Limite de requisições</td>
            <td>Não</td>
        </tr>
        <tr>
            <td valign="top">Respostas</td>
            <td>
                <table>
                    <thead>
                        <tr>
                            <th>Código</th>
                            <th></th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>200</td>
                            <td>OK</td>
                        </tr>
                        <tr>
                            <td>403</td>
                            <td>Acesso negado</td>
                        </tr>
                        <tr>
                            <td>404</td>
                            <td>Módulo não encontrado</td>
                        </tr>
                        <tr>
                            <td>412</td>
                            <td>(Parametros incompletos)</td>
                        </tr>
                        <tr>
                            <td>417</td>
                            <td>Credenciais inválidas</td>
                        </tr>
                    </tbody>
                </table>
            </td>
        </tr>
    </tbody>
</table>

## Parâmetros

<table>
    <tbody>
        <tr>
            <td valign="top"><strong>client_id</strong></td>
            <td>
                <table>
                    <tr>
                        <td>Descrição</td>
                        <td>ID do cliente</td>
                    </tr>
                    <tr>
                        <td>Obrigatório</td>
                        <td>Sim</td>
                    </tr>
                </table>
            </td>
        </tr>
        <tr>
            <td valign="top"><strong>client_secret</strong></td>
            <td>
                <table>
                    <tr>
                        <td>Descrição</td>
                        <td>Token para autenticar usuário</td>
                    </tr>
                    <tr>
                        <td>Obrigatório</td>
                        <td>Sim</td>
                    </tr>
                </table>
            </td>
        </tr>
        <tr>
            <td valign="top"><strong>access_token</strong></td>
            <td>
                <table>
                    <tr>
                        <td>Descrição</td>
                        <td>Token de autenticação gerado para o usuário</td>
                    </tr>
                    <tr>
                        <td>Obrigatório</td>
                        <td>Não</td>
                    </tr>
                </table>
            </td>
        </tr>
        <tr>
            <td valign="top"><strong>status</strong></td>
            <td>
                <table>
                    <tr>
                        <td>Descrição</td>
                        <td>Por padrão, todas as playlists são retornadas (rascunhos e publicadas). Para retornar apenas as playlists publicadas, utilize a palavra chave "published" (recomendado). Ou "draft" para playlists não publicadas.</td>
                    </tr>
                    <tr>
                        <td>Obrigatório</td>
                        <td>Não</td>
                    </tr>
                </table>
            </td>
        </tr>
    </tbody>
</table>

## Resposta

```json
{
  "meta": {
    "code": 200,
    "msg": "OK"
  },
  "data": {
    "modules": [
      {
        "id": 21,
        "title": "Planejamento 2015",
        "status": "published",
        "slug": "planejamento-2015",
        "icon": "fa-book",
        "menu_order": 1,
        "type": "curso",
        "company_id": 11,
        "updated_at": "2015-09-03 14:24:44",
        "created_at": "2014-12-05 18:37:46",
        "materials": 0,
        "playlists": [
            {
                "embed_token": "550fdsfad739c2536yw2S0dsZ4gb8RZlBDtoDPTewF61QmWRpgfuJnY5f",
                "thumbnail": "//static.replay4me.dev/images/replay4me/Osf591zspxCuGRjXZRoBJ5481d21331d7f.jpg",
                "title": "Consectetur adipsi",
                "description": "Lorem ipsum dolor sit amet, consectetur adipisicing elit.",
                "status":"published",
                "done": "70"
            },
            {
                "embed_token": "550xd7316930eH6sdsdsxvC8odV7j6PexiLXp0UMnopaNDYo21kFHpfv",
                "thumbnail": "//static.replay4me.dev/images/replay4me/AexSnIDp2kH2MtCBbdF0z54b412dbadedf.jpeg",
                "title": "Lorem Ipsum",
                "description": " Natus maxime, mollitia maiores tenetur eaque, ad voluptates saepe, ratione dolorem aperiam architecto dolorum neque soluta quisquam alias minima doloribus esse. Aliquid?",
                "status": "draft",
                "done": "0"
            }
        ],
        "parent": [
              {
                "id": 33,
                "title": "Testes",
                "slug": "testes",
                "icon": "fa-book",
                "module_parent": 29,
                "menu_order": 0,
                "type": "curso",
                "company_id": 14,
                "created_at": "2015-01-12 21:24:51",
                "updated_at": "2015-04-10 02:31:42",
                "status": "published",
                "materials": 0,
                "parent": []
              }
            ]
      },
      {
        "id": 496,
        "title": "Teste Bruna",
        "status": "draft",
        "slug": "teste-bruna",
        "icon": "fa-folder-open",
        "menu_order": 6,
        "type": "curso",
        "company_id": 11,
        "updated_at": "2015-09-03 14:36:03",
        "created_at": "2015-09-03 13:31:14",
        "playlists": [
            {
                "embed_token": "550fdsfad739c2536yw2S0dsZ4gb8RZlBDtoDPTewF61QmWRpgfuJnY5f",
                "thumbnail": "//static.replay4me.dev/images/replay4me/Osf591zspxCuGRjXZRoBJ5481d21331d7f.jpg",
                "title": "Consectetur adipsi",
                "description": "Lorem ipsum dolor sit amet, consectetur adipisicing elit.",
                "status":"published",
                "done": "20"
            }
        ],
        "parent": []
      }
    ]
  }
}
```



## Exemplo de código (PHP)

```php
<?php
$ch = curl_init('https://api.replay4.me/api/modules?client_id=1235&client_secret=seu_client_secret&access_token=seu_access_token');
curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_HEADER => false
]);

$response = curl_exec($ch);

curl_close($ch);

$modules = json_decode($response);
```