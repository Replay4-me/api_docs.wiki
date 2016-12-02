Exibe todos os módulos cadastrados na empresa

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
        "id": 1981,
        "title": "Academia de Geomarketing",
        "status": "published",
        "slug": "academia-de-geomarketing",
        "icon": "fa-folder-open",
        "menu_order": 0,
        "type": "curso",
        "company_id": 22,
        "updated_at": "2016-11-04 19:36:18",
        "created_at": "2016-10-04 20:08:02",
        "materials": 0,
        "short_description": "",
        "long_description": "",
        "thumbnail": null,
        "level": "",
        "module_duration": "",
        "requirements": "",
        "image": null,
        "video_url": null,
        "topics": null,
        "instructor": "",
        "parent": [
          {
            "id": 1982,
            "title": "Cursos para clientes",
            "slug": "cursos-para-clientes",
            "icon": "fa-folder-open",
            "module_parent": 1981,
            "menu_order": 0,
            "type": "curso",
            "company_id": 22,
            "created_at": "2016-10-04 20:08:22",
            "updated_at": "2016-12-01 15:44:28",
            "status": "published",
            "materials": 0,
            "short_description": "Breve descrição",
            "thumbnail": "//static.replay4me.dev/images/geofusion/84qwGkpoUttuwHNlQl7X584021e2d604a.png",
            "long_description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut rhoncus est eros, in egestas arcu pharetra vitae. Cras tincidunt a felis at molestie. Donec non nisi ac libero scelerisque elementum. Suspendisse vulputate viverra finibus. Donec in consequat mi. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Sed a eleifend urna. Vestibulum euismod auctor ex, at molestie sem sodales sit amet. Donec sodales rutrum sem ac finibus. Aliquam erat volutpat.\r<br/>\r<br/>Donec imperdiet dui ac justo posuere, vel viverra urna interdum. Duis ornare leo nunc, vel dapibus ex faucibus eget. Nunc vestibulum tristique lorem, vel pellentesque lacus viverra quis. Aenean vehicula turpis eu velit cursus, in sollicitudin lectus aliquet. Mauris posuere, augue nec hendrerit sagittis, odio diam mattis velit, ut aliquet mi purus at risus. Proin vel arcu at eros pellentesque porta. Phasellus quam ex, ornare eget tortor id, dignissim dictum ante. Nulla facilisi.",
            "level": "Básico",
            "module_duration": "2:30",
            "requirements": "Nenhum",
            "image": "//static.replay4me.dev/images/geofusion/0cWieQofnJs8LZphsPx9584021e2dc6fe.jpg",
            "instructor": [
              {
                "name": "Joana",
                "img": "//static.replay4me.dev/images/geofusion/aqtYpEvaQGLJbmTPflEI58401f71be126.png"
              },
              {
                "name": "Marcos",
                "img": "//static.replay4me.dev/images/geofusion/Tsm5a2Ns1kmtvgCnoE9j58402120b1a84.png"
              },
              {
                "name": "Maria",
                "img": "//static.replay4me.dev/images/geofusion/aboJdAj0dLuvjAzDQ8s45840200d532f9.png"
              },
              {
                "name": "João",
                "img": "//static.replay4me.dev/images/geofusion/bDNNKl8h3f6PAcRajjQA584060ae8f2ba.png"
              }
            ],
            "video_url": "https://www.youtube.com/watch?v=zWaoXWZRsZg",
            "topics": [
              "1 - Topico A",
              "2 - Tópico B",
              "4 - Tópico D",
              "5 - Tópico E"
            ],
            "instructorPhoto": null,
            "parent": [
              {
                "id": 224,
                "title": "Curso Básico",
                "slug": "curso-basico",
                "icon": "fa-folder-open",
                "module_parent": 1982,
                "menu_order": 0,
                "type": "curso",
                "company_id": 22,
                "created_at": "2015-06-15 12:14:30",
                "updated_at": "2016-11-30 15:29:03",
                "status": "published",
                "materials": 0,
                "short_description": "Tudo sobre o OnMaps: cases e aplicações, conceitos fundamentais, dados e funcionalidades. ",
                "thumbnail": "//static.replay4me.dev/images/geofusion/OljsgFCWcoo8Zkk5gb6C583eb5bd32d89.jpg",
                "long_description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer quis nulla ut ante molestie suscipit. Donec bibendum dictum justo, ut tempor sapien suscipit sed. Donec consectetur faucibus enim at aliquam. Phasellus vulputate neque in posuere venenatis. Mauris eros metus, tincidunt consequat justo et, vulputate facilisis orci. Aliquam erat volutpat. In viverra ornare pellentesque. Vestibulum auctor odio at mattis dapibus. Cras sagittis ultricies blandit. Donec nulla leo, feugiat et nibh vitae, tempus auctor erat.\r<br/>\r<br/>Maecenas iaculis, urna id blandit egestas, lorem lacus ultrices ex, nec dignissim sapien nisi nec risus. Integer tellus elit, hendrerit id molestie id, elementum et risus. Quisque id blandit erat. Quisque orci mauris, hendrerit sit amet mattis eget, posuere id sem. Nulla sed sem at massa dapibus sagittis. Nulla vulputate placerat odio, vitae malesuada tortor gravida sit amet. Etiam semper finibus eros at porttitor. Aenean vitae bibendum nulla, mattis dictum nisi. Integer lobortis viverra ornare.",
                "level": "Básico",
                "module_duration": "2:40",
                "requirements": "Nenhum",
                "image": "//static.replay4me.dev/images/geofusion/hWZBg5UBTFyvUA3G5Uf3583eb5bd73fcf.png",
                "instructor": null,
                "video_url": "",
                "topics": null,
                "instructorPhoto": null,
                "parent": []
              }
            ]
          }
        ]
      }
    ]
  }
}
```



## Exemplo de código (PHP)

```php
<?php
$ch = curl_init('https://api.replay4.me/api/modules?client_id=1235&client_secret=seu_client_secret');
curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_HEADER => false
]);

$response = curl_exec($ch);

curl_close($ch);

$modules = json_decode($response);
```